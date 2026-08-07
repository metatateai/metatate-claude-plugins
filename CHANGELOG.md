# Changelog

Entries are per plugin from 0.2.0 onward. Versions 0.1.0–0.1.3 describe the
Snowflake plugin (now `metatate-snow`) before the marketplace carried two
plugins.

## metatate 0.4.0

- Added purpose-bound `access_window` guidance for rolling and date-of data
  access, including `data_access_context.as_of` and fail-closed SQL proof.
- Added the `research.general` and `commercial.general` purpose keys.
- Renamed the public sample estate from AcmeCloud to Customer 360 and aligned
  its asset references with the `master` and `product` databases.

## metatate 0.3.0

Re-grounds the Metatate Cloud plugin on the shipped MCP contract. The previous
release documented seven read-only tools; the server now exposes nine, two of
them write durable evidence and one writes workflow state, and `purpose_key` is
decision-bearing. Every claim below is grounded in the shipped server contract.

- **Nine tools, not seven.** Added the request lane — `request_access` and
  `check_request` — to the skill, both READMEs, and the marketplace entry.
- **Removed "all tools are read-only".** That sentence was false. The skill,
  both READMEs, and the commands now state the three real groups: six pure
  reads; `authorize_use` and `validate_query_context`, which return an advisory
  answer *and* record a durable, citable decision record; and `request_access`,
  the one workflow write. Eight of nine advertise `readOnlyHint: true`;
  `request_access` advertises `false`. What stayed true is stated alongside:
  no tool modifies policies, instructions, publications, serving rows, or
  governed data, and none executes, rewrites, or blocks a query.
- **`purpose_key` is decision-bearing.** Documented on `authorize_use` and
  `validate_query_context` with its exact semantics — matched against authored
  permitted/prohibited uses by normalized exact key or category equality; a
  prohibited match denies, a permitted match can allow, and an unmatched or
  absent purpose yields review rather than a permitted-uses allow. Both bounds
  are stated too: that review outcome arises only where a usage rule
  participates, and purpose can never erase another rule family's restriction.
  Includes the closed 14-key v1 registry, the category tokens, and an explicit
  warning that `purpose_key` and `scenario_key` are separate vocabularies that
  share some spellings (`ai.training`, `ai.inference`, `analytics.reporting`, …).
- **New `/metatate:request-access`,** which requires explicit user confirmation
  before every call, shows what will be filed, and reads back `eligibility`,
  `resubmitted`, `note_recorded`, and the `not_eligible` reasons
  (`use_not_blocked`, `open_request_limit`). `/metatate:policy-review` and
  `/metatate:release-gate` are barred from filing requests from a sweep.
- **New `/metatate:check-request`,** the read-only status loop, including using
  a granted exception via `satisfied_conditions: [{kind: "approval",
  exception_id}]` and the rule that `not_verified` is one uniform result.
- **Current `explain_why` contract.** Three kinds discriminated by `kind`, with
  kind-specific ids (`decision_id` / `authorization_id` / `validation_id`),
  strict input so the id must match the kind, the actor read from the nested
  `provenance.actor.bound_role`, and `provenance.publication.is_current`.
  Replaces the stale claim that validation explanations answer `not_supported`.
- **`discover_context` filters and paging.** `domain`, `sensitivity`, `pii`, and
  `compliance_tag` are evaluated server-side — the previous copy told Claude not
  to send them. Documented `limit`, `cursor` / `next_cursor` (resend the same
  filters), `cursor_expired`, and that discovery reports published coverage, not
  current effectiveness.
- **Evaluation provenance and validity windows.** `evaluated_at`,
  `evaluated_purpose`, and `evaluated_actor_role` on both decision tools; the
  actor role comes only from the token's bound role and a token with none fails
  closed; and the `not_currently_effective` answer reason — governance exists
  but is outside its validity window — which is not the same finding as nothing
  being published.
- **New error codes** documented: `insufficient_scope` and `cursor_expired`,
  plus token-scope guidance (`read`, or `read` plus `request`) in the plugin
  README, root README, install guide, and troubleshooting table.
- Security notes now cover the decision-record raw-content split: records hold
  normalized, redacted evidence only; raw SQL and raw intended-use text live in
  a separate admin/owner-only store behind a workspace privacy switch and are
  never returned by any tool.
- The Snowflake plugin (`metatate-snow`) is untouched. It does not implement the
  purpose registry or the request lane, and none of the above is advertised
  there.

## metatate 0.2.1

- Replaced the README demo animation with the Metatate Cloud contract:
  snake_case tool names, structured asset references, an `answered`
  CONDITIONAL cross-border decision with a uuid `decision_id`, and publication
  provenance. The previous image predated the 0.2.0 split and showed the
  Snowflake contract under `/metatate:` commands.
- Documented the MCP request log: every tool call is recorded server-side with
  allow-listed fields (asset path, scenario key, answer state, decision —
  never SQL or intended-use text), and workspace admins can review per-token
  history under MCP → Tokens → View requests (README, install guide,
  troubleshooting, and the skill).
- Refreshed the AcmeCloud sample-workspace copy for the two-tier loader:
  starter sample (5 tables, 4 policies, one live publication) and "Load the
  full estate" (9 tables, 15 policies, 103 published instruction rows).
- Taught the scenario-lane model (`platform` / `agent` / `human`, with
  `scenario_lane` echoed in answers) and the agent-lane `ai.*` keys in the
  skill, `policy-review`, `release-gate`, and the example prompts.
- Corrected the troubleshooting guidance: the Cloud server accepts hyphenated
  tool names as 1:1 aliases — Snowflake-shaped flat arguments are what fail
  (`invalid_parameters`).

## metatate 0.2.0

- New plugin for **Metatate Cloud** (the hosted workspace MCP server). The
  eight commands and the `metatate-governance` skill teach the Metatate
  Cloud contract: snake_case tool names (`discover_context`, …),
  structured asset references (`{"database", "schema", "table", "column"}`),
  the typed three-state answer model (`answered` / `review_required` /
  `not_enough_published_state` with stable `reason_code`s), canonical
  scenario-key discipline, transfer context on `authorize_use` and
  `validate_query_context`, intent-aware query validation, and
  `decision_id` → `explain_why` chaining.
- Added `bin/metatate-cloud-mcp-add`, which registers the bearer-token MCP
  connection without putting the access token in files or shell history
  (reads `METATATE_MCP_TOKEN` or a hidden prompt in `--run` mode).
- Added `docs/metatate-cloud-install.md` and Metatate Cloud sections to the
  README, troubleshooting guide, and example prompts.

## metatate-snow 0.2.0

- Renamed the Snowflake Native App plugin from `metatate` to `metatate-snow`
  (directory `plugins/metatate-snow/`, commands `/metatate-snow:*`).
  Workflows, tool contract, helper, and Snowflake OAuth setup are unchanged.

## 0.1.3

- Refined the README opening, feature summary, and plugin metadata to align
  with Metatate's structured context, portable decision layer, and agent
  coordination positioning.

## 0.1.2

- Added the full no-clone `claude mcp add-json` registration command to the
  main README, so marketplace-only installers do not need a local checkout to
  configure MCP.

## 0.1.1

- Added quick access to the Metatate Snowflake Marketplace listing from the
  main README prerequisites.
- Reworked smoke tests and example prompts to discover governed assets first
  and use customer-specific placeholders instead of demo table names.

## 0.1.0

- Initial public Metatate Claude Code plugin marketplace.
- Added governed data discovery, inspection, authorization, query validation,
  decision explanation, policy review, and release gate commands.
- Added Snowflake-managed MCP setup documentation.
- Added OAuth role-scoped MCP registration guidance using
  `session:role:<snowflake-role>`.
- Added GitHub Actions validation for the marketplace, plugin, helper script,
  role-scoped OAuth output, and Markdown docs.
