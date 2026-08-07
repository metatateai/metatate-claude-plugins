# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A Claude Code **plugin marketplace** that ships two plugins surfacing Metatate governed data workflows in Claude Code:

| Plugin | Platform | MCP layer it targets |
| --- | --- | --- |
| `metatate` (`plugins/metatate/`) | Metatate Cloud (hosted workspace) | Metatate Cloud MCP server, `POST <mcp-server-url>/mcp`, bearer `mtt_` access token |
| `metatate-snow` (`plugins/metatate-snow/`) | Snowflake Native App | Snowflake-managed MCP server, normally `METATATE_APP.CORE.METATATE_MCP`, Snowflake OAuth |

There is no application runtime here. The repo is plugin manifests, command/skill markdown, two Bash helpers, and docs. The "behavior" lives in (a) what Claude does when it reads the command and skill markdown, and (b) the MCP tools exposed by the target server — not in this codebase.

Users install exactly ONE of the two plugins. Before 0.2.0 the `metatate` name belonged to the Snowflake plugin; the CHANGELOG's 0.1.x entries cover that history. The READMEs deliberately carry no migration framing (no pre-split installs existed) — do not reintroduce it.

## Validation commands

CI runs in `.github/workflows/validate.yml`. To reproduce locally:

```bash
# Validate marketplace + plugin manifests (needs Claude Code installed)
claude plugin validate .
claude plugin validate plugins/metatate
claude plugin validate plugins/metatate-snow

# Syntax-check the MCP registration helpers
bash -n plugins/metatate/bin/metatate-cloud-mcp-add
bash -n plugins/metatate-snow/bin/metatate-mcp-add

# Smoke-test the Snowflake helper's role-scoped OAuth output (no Snowflake call made)
plugins/metatate-snow/bin/metatate-mcp-add \
  --account-url https://example.snowflakecomputing.com \
  --client-id TEST_CLIENT_ID \
  --snowflake-role METATATE_CLAUDE_USER \
  --config-scope user
# Expect output containing: `claude mcp add-json` and `session:role:METATATE_CLAUDE_USER`

# Smoke-test the Cloud helper's print mode (no token may ever be printed)
METATATE_MCP_TOKEN=mtt_0000000000000000000000000000000000000000000000000000000000000000 \
plugins/metatate/bin/metatate-cloud-mcp-add --url https://mcp.example.test --config-scope user
# Expect: `claude mcp add-json`, a URL ending in /mcp, the mtt_<your-access-token>
# placeholder — and NEVER the value of METATATE_MCP_TOKEN.

# Markdown lint (config: .markdownlint.json — MD013/line-length disabled)
npx --yes markdownlint-cli2 "**/*.md"
```

## Architecture

Two-layer split — keep these separate when editing:

1. **Plugin layer (this repo).** Adds slash commands and a skill to Claude Code. Pure prompt-engineering artifacts; no code execution beyond the helper scripts.
2. **MCP layer (NOT in this repo).** One server per platform, registered by the user:
   - **Metatate Cloud:** stateless streamable-HTTP MCP at `POST <mcp-server-url>/mcp`; auth is a workspace-issued bearer token (`Authorization: Bearer mtt_…`) carrying scopes `{read}` or `{read, request}`. **NINE** snake_case tools: `discover_context`, `get_decision_context`, `inspect_data_meaning`, `inspect_governance_rules`, `authorize_use`, `validate_query_context`, `explain_why`, `request_access`, `check_request`. Structured snake_case inputs and the typed three-state answer model (`answered` / `review_required` / `not_enough_published_state`). Hyphenated names are accepted on `tools/call` as 1:1 aliases and rewritten to canonical (`tools/list` shows only snake_case); strict schemas reject unknown/Snowflake-shaped argument keys with `invalid_parameters`. Every call is metered and logged server-side (allow-listed fields; never SQL or `use` text), viewable per token in the workspace MCP module.
     - **Mutation posture — never write "all tools are read-only"; it is false.** SIX are operationally pure reads (`discover_context`, `get_decision_context`, `inspect_data_meaning`, `inspect_governance_rules`, `explain_why`, `check_request`). `authorize_use` and `validate_query_context` advertise `readOnlyHint: true` but write a durable decision-ledger record for every answer — the write is AWAITED, and a failed write fails the call with `internal_error`. `request_access` is the ONE workflow write (`readOnlyHint: false`, requires the `request` scope). So: EIGHT advertise `readOnlyHint: true`, SIX are pure reads, ONE is the workflow write. What IS true of all nine: they never modify policies, instructions, publications, serving rows, or governed data, and never execute/rewrite/block a query. Always state both halves — "records evidence" without "does not touch your governed data or policies" reads as alarming, and "read-only" is simply false.
     - **`purpose_key` is decision-bearing** on `authorize_use` and `validate_query_context` only (closed 16-key registry). It is matched against authored permitted/prohibited uses by normalized exact key or category equality: a prohibited match denies, a permitted match can allow, and an unmatched or ABSENT purpose yields review instead of a permitted-uses allow — but ONLY where a `usage_guidance` row participates, and it can never erase another instruction family's restriction. `access_window` is a separate restriction family: pass `data_access_context.as_of` when the policy requires a date-of anchor, then prove the returned bound in SQL. Never restate the retired "purpose never changes the decision" claim (removed from the wire by metatate-saas #384). `request_access` has no purpose parameter and never will — it derives purpose from the ledger record it cites. `purpose_key` and `scenario_key` are separate closed vocabularies that share some spellings; never move a value between the two slots.
     - **The Cloud plugin must require explicit user confirmation before `request_access`** — it writes to a real steward queue, and it is barred from `policy-review` / `release-gate` sweeps. `check_request` may be polled read-only.
   - **Snowflake:** Snowflake's managed MCP server registered by the Metatate Native App; tools are hyphenated (`discover-context`, …) with flat scalar arguments (`table_name`, `columns_csv`, `sql_text`) and a `{status, data, errors}` envelope.

### Plugin contents (both `plugins/metatate/` and `plugins/metatate-snow/`)

- `.claude-plugin/plugin.json` — plugin manifest. `version` here MUST stay aligned with that plugin's entry in `.claude-plugin/marketplace.json` at repo root and with the plugin's release git tag.
- `commands/*.md` — one slash command per file. Each is a thin prompt that names the MCP tool to call and the arguments to collect. Frontmatter `description` becomes the command description in Claude Code. Eight basenames are shared by both plugins; `request-access` and `check-request` are **Cloud-only** (the Snowflake app has no request lane) — do not port them to `plugins/metatate-snow/`.
- `skills/metatate-governance/SKILL.md` — the master behavior contract for that platform. Documents the full MCP tool signatures and rules like "treat Metatate as source of truth". When editing any command, cross-check against the SAME PLUGIN's skill so contracts stay consistent — and never port argument shapes across plugins: the platforms' contracts differ by design (structured `asset`/`ref` objects vs flat `table_name`; `use` free text vs `operation`/`intended_use`; typed answer states vs status envelope).
- `bin/` — the registration helper. `metatate-cloud-mcp-add` (Cloud) takes `--url` and reads the access token from `METATATE_MCP_TOKEN` or a hidden prompt in `--run` mode; print mode only ever prints the `mtt_<your-access-token>` placeholder. `metatate-mcp-add` (Snowflake) generates the `claude mcp add`/`add-json` invocation with Snowflake OAuth; the role-scoped branch emits a `session:role:<ROLE>` scope, which Snowflake requires so OAuth doesn't fall back to the user's default role or secondary `ALL`.

### Marketplace root (`.claude-plugin/marketplace.json`)

Lists both plugins. Plugin names must be unique within the marketplace (validation rejects duplicates). Adding a plugin = new entry here + new directory under `plugins/`.

## Editing notes specific to this repo

- **Tool contracts live in each plugin's `SKILL.md`.** If you change a command's argument set, update both `commands/<name>.md` and the matching bullet in that plugin's `skills/metatate-governance/SKILL.md`. Drift between them silently misleads Claude at runtime.
- **The Cloud contract's source of truth is the metatate-saas repo** — read it at `origin/main`, not a possibly-stale working tree. The canonical inventory is `MCP_TOOLS` / `TOOL_CONTRACTS` (`packages/mcp-core/src/tools.ts`, `src/contracts.ts`); wire shapes are `packages/mcp-core/src/schemas/*`; the customer-facing narrative is `docs/mcp.md`; error codes are `services/mcp-server/src/errors.ts`; the purpose registry is `packages/contracts/src/purpose.ts` and scenario keys are `packages/contracts/src/scenario.ts`. Governing docs: `docs/policy-model-mcp-tools-product-contract.md`, `docs/mcp-request-lane-product-contract.md`, `docs/mcp-decision-ledger-product-contract.md`, `docs/verified-satisfaction-product-contract.md`, `docs/purpose-registry-product-contract.md`, ADR-0009/0010/0011/0012/0013. The web app's Connect-tab snippet (`apps/web/lib/mcp/connection.ts`) is canonical — keep the `claude mcp add-json` snippets in this repo byte-consistent with it.
- **The Snowflake plugin does NOT have the Cloud feature set.** Classify every field against the Snowflake contract independently; shared punctuation does not imply a shared disposition. Snowflake's `explain-why` supports both `decision_id` (from `authorize-use`) and `validation_id` (from `validate-query-context`). It does not expose the Cloud purpose registry, Cloud `authorization_id` receipt, request lane, or Cloud-only error vocabulary, so never advertise `purpose_key`, `authorization_id`, `request_access`, `check_request`, `insufficient_scope`, or `not_currently_effective` in `plugins/metatate-snow/`. If Snowflake copy needs correcting, do it in its own change with Snowflake-grounded evidence — not as a side effect of a Cloud update.
- **Slash-command name = filename, namespaced by plugin.** `plugins/metatate/commands/authorize-use.md` → `/metatate:authorize-use`; `plugins/metatate-snow/commands/authorize-use.md` → `/metatate-snow:authorize-use`. The README, plugin READMEs, and `examples/prompts.md` all list both command sets; keep them in sync when adding/removing commands.
- **Version bumps are per-plugin and four-way.** Bump `plugins/<name>/.claude-plugin/plugin.json#version`, the matching `.claude-plugin/marketplace.json` entry, add a CHANGELOG section under that plugin's heading, and tag `metatate-vX.Y.Z` or `metatate-snow-vX.Y.Z`. (Tags `v0.1.0`–`v0.1.3` predate the split.)
- **Never put secrets in command examples or the helpers.** The Snowflake helper routes the client secret through Claude Code's interactive prompt — don't add a `--client-secret <value>` style flag. The Cloud helper must never gain a `--token <value>` flag, must never print a real token in print mode, and reads the token only from the env var or a hidden prompt in `--run` mode.
- **The MCP server alias stays `metatate` on BOTH platforms** (helper defaults and all docs). Command bodies referring to "the `metatate` MCP tool …" mean the server alias, not the plugin name — do not rename those references when touching the Snowflake plugin.
- **OAuth redirect URI is load-bearing (Snowflake).** `http://localhost:8080/callback` must match between Snowflake's `OAUTH_REDIRECT_URI` and the helper's `--callback-port` (default 8080). If you change one default, change the docs in lockstep.
