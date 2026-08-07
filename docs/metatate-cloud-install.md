# Claude Code Install Guide (Metatate Cloud)

This guide is for users of **Metatate Cloud** — the hosted Metatate workspace.
Using the Snowflake Native App instead? See
[claude-code-install.md](claude-code-install.md).

No workspace yet?
[Create a free Metatate Cloud account](https://app.getmetatate.com/sign-up?ref=claude-plugins),
create a workspace, and load the **Customer 360 sample workspace** from the
dashboard's "New here?" banner — the starter sample publishes a governed demo
domain (5 tables, 6 policies, one live publication) that every step in this
guide works against, and **Load the full estate** expands it to 12 catalog
tables and 20 policies for the `policy-review` and `release-gate` workflows.

## Values You Need

From your workspace's MCP module at
`https://<workspace-host>/<workspace>/mcp`:

- The MCP endpoint URL, shown on the **Connect** tab.
- An access token, issued on the **Tokens** tab. Issuing tokens requires the
  workspace admin or owner role; the token is shown exactly once, can carry an
  optional expiry, and can be revoked at any time.

The token looks like `mtt_` followed by 64 hex characters. Treat it like a
password: never commit it, never paste it into shared logs or chat, and revoke
it in the Tokens tab if it is ever exposed.

### Which Scope To Issue

Tokens carry either `read`, or `read` plus `request`:

- **`read`** drives eight of the nine tools — discovery, inspection,
  authorization, query validation, explanation, and request status. Start here.
- **`request`** additionally allows `request_access`, the one tool that writes
  workflow state: it files a review request in the workspace's steward inbox.
  Without it, `/metatate:request-access` answers `insufficient_scope` and
  nothing is filed.

Issue `read`-only tokens unless the user needs to file review requests. Scopes
are fixed at issuance, so adding `request` later means issuing or rotating the
token and re-registering the server.

## 1. Install The Plugin

Open Claude Code and add the marketplace:

```text
/plugin marketplace add metatateai/metatate-claude-plugins
```

Install the plugin:

```text
/plugin install metatate@metatate-claude-plugins
```

Restart Claude Code if prompted.

## 2. Register The MCP Server

If you cloned the marketplace repository locally, register without putting the
token in shell history:

```bash
./plugins/metatate/bin/metatate-cloud-mcp-add \
  --url https://<workspace-mcp-host> \
  --config-scope user \
  --run
```

`--run` reads the token from the `METATATE_MCP_TOKEN` environment variable, or
prompts for it with input hidden. The helper accepts the base URL or the full
`/mcp` endpoint and normalizes either.

If you do not have a local clone, register the equivalent MCP config directly
— this is the same snippet your workspace's Connect tab renders, with your
endpoint and token filled in:

```bash
claude mcp add-json --scope user metatate '{"type":"http","url":"<mcp-server-url>/mcp","headers":{"Authorization":"Bearer <your-access-token>"}}'
```

Note that pasting a real token into a terminal command records it in shell
history; prefer the helper's `--run` mode.

## 3. Confirm The Connection

There is no OAuth step — the bearer token is the whole handshake. Open Claude
Code and check the MCP menu:

```text
/mcp
```

The `metatate` server should show as connected immediately. To check the
endpoint itself, the health route needs no token:

```bash
curl -sS https://<workspace-mcp-host>/health
```

## 4. Confirm It Works

Run:

```text
/metatate:discover-context
```

Example prompt:

```text
Show governed assets I can inspect. If you need to narrow the search, ask me
for a database or schema.
```

Metatate returns governed assets as `database.schema.table` references with
their canonical scenario keys. Pick one asset, then test a decision workflow:

```text
/metatate:authorize-use
```

Example:

```text
Can we use <database>.<schema>.<table> for <your-intended-use>?
```

Claude should call the Metatate Cloud tools and return an advisory decision
with rationale, any obligations or conditions, a `decision_id` (the published
rule that decided it), and an `authorization_id` (the durable record of the
answer). Feed either to `/metatate:explain-decision` to see the evidence.

State *why* you want the data and the answer can change — purpose is evaluated,
not just logged:

```text
Can we use <database>.<schema>.<table> for churn model training?
Purpose ai.training.
```

## 5. What Gets Written

Worth knowing before wiring these commands into automation:

- Discovery, inspection, explanation, and request-status calls read published
  state and write nothing.
- `authorize_use` and `validate_query_context` record each answer as a durable,
  citable decision record. That is what lets `/metatate:explain-decision` reopen
  a decision weeks later. The record holds normalized, redacted evidence only —
  never raw SQL and never the raw intended-use text.
- `request_access` files a review request in the workspace's steward inbox. It
  needs a `request`-scoped token, and the plugin asks you to confirm before every
  call. It is never fired from a policy-review or release-gate sweep.

Nothing in the plugin modifies your policies, deployments, publications, or
governed data, and nothing executes, rewrites, or blocks a query. Every decision
is advisory.

Workspace admins can also see the calls you just made: open MCP → Tokens and
follow the token's **View requests** link. Each entry shows the asset,
scenario key, answer state, decision, and error code — SQL and intended-use
text are never logged.

## Updating

Update the marketplace metadata:

```text
/plugin marketplace update metatate-claude-plugins
```

Then update the plugin from Claude Code's plugin UI, or reinstall it if your
Claude Code version does not expose update actions in the UI.

## Removing

Remove the MCP server:

```bash
claude mcp remove metatate
```

Then uninstall the plugin:

```text
/plugin uninstall metatate@metatate-claude-plugins
```

Finally, revoke the access token in the workspace Tokens tab — removing the
local registration does not invalidate the token.
