# Metatate for Claude Code

This Claude Code plugin adds Metatate governance workflows that use the
Metatate Cloud MCP server — the hosted, cross-platform Metatate workspace.

> Running the Metatate Snowflake Native App instead? Install the
> `metatate-snow` plugin — see
> [`plugins/metatate-snow/README.md`](../metatate-snow/README.md).

No Metatate workspace yet?
[Create a free account](https://app.getmetatate.com/sign-up?ref=claude-plugins)
and load the Customer 360 sample workspace from the dashboard's "New here?"
banner to get a governed workspace in minutes — the starter sample publishes
5 governed tables under 6 policies, and "Load the full estate" expands it to
12 catalog tables and 20 policies for the review and release-gate workflows.

## What It Does

The plugin adds Claude Code commands for:

- Discovering governed data context and canonical scenario keys.
- Inspecting data meaning and active governance rules.
- Asking Metatate whether a proposed data use is allowed — stating *why* with a
  structured `purpose_key`, which is evaluated and can change the answer.
- Validating SQL or query context before execution or release.
- Explaining a prior decision: a published rule, an authorization answer, or a
  query validation.
- Filing a steward review request when a use is blocked, and checking its
  outcome.
- Running advisory policy reviews and release gates.

### What It Changes In Your Workspace

Most of these commands only read published governance. Two of them record
evidence, and one writes workflow state — worth knowing before you wire them
into automation:

| Commands | Effect on your workspace |
| --- | --- |
| `discover-context`, `inspect-data`, `inspect-rules`, `explain-decision`, `check-request` | Read only. Nothing is written. |
| `authorize-use`, `validate-query` | Return an advisory answer **and** record it as a durable, citable decision record, so it can be re-explained later. |
| `request-access` | Files a review request in your workspace's steward inbox. Requires a token with the `request` scope, and the plugin asks you to confirm before every call. |

`policy-review` and `release-gate` compose the tools above, so they inherit the
same effects — they read and they record decision evidence, and they are
explicitly barred from filing steward requests.

No command modifies your policies, deployments, publications, or governed data,
and none executes, rewrites, or blocks a query. Every decision is advisory.

## Install

Install from the public marketplace:

```text
/plugin marketplace add metatateai/metatate-claude-plugins
/plugin install metatate@metatate-claude-plugins
```

## Connect The MCP Server

The plugin supplies commands and skills. The MCP connection must be
registered separately in Claude Code.

You need two values from your workspace's MCP page
(`https://<workspace-host>/<workspace>/mcp`):

- the MCP endpoint URL, from the Connect tab
- an access token, from the Tokens tab (admin/owner only; shown exactly once;
  revocable)

Register the endpoint with the token (this matches the snippet the Connect
tab renders):

```bash
claude mcp add-json --scope user metatate '{"type":"http","url":"<mcp-server-url>/mcp","headers":{"Authorization":"Bearer <your-access-token>"}}'
```

There is no OAuth flow: the bearer token is the whole handshake. Treat it like
a password — never commit it or paste it into shared logs, and revoke it in
the Tokens tab if it is ever exposed.

Every tool call is metered and logged server-side with allow-listed fields
only (asset path, scenario key, answer state, decision — never SQL or
intended-use text). Workspace admins can review per-token request history
under MCP → Tokens → View requests.

If you cloned the marketplace repository, you can register without putting the
token in shell history:

```bash
./plugins/metatate/bin/metatate-cloud-mcp-add \
  --url https://<workspace-mcp-host> \
  --config-scope user \
  --run
```

`--run` reads the token from `METATATE_MCP_TOKEN` or a hidden prompt.

## Commands

- `/metatate:discover-context`
- `/metatate:inspect-data`
- `/metatate:inspect-rules`
- `/metatate:authorize-use`
- `/metatate:validate-query`
- `/metatate:explain-decision`
- `/metatate:request-access`
- `/metatate:check-request`
- `/metatate:policy-review`
- `/metatate:release-gate`

The plugin expects the MCP server to expose the nine Metatate Cloud tools:

| Tool | Requires scope | Advertises `readOnlyHint` |
| --- | --- | --- |
| `discover_context` | `read` | `true` |
| `get_decision_context` | `read` | `true` |
| `inspect_data_meaning` | `read` | `true` |
| `inspect_governance_rules` | `read` | `true` |
| `authorize_use` | `read` | `true` |
| `validate_query_context` | `read` | `true` |
| `explain_why` | `read` | `true` |
| `request_access` | `request` | `false` |
| `check_request` | `read` | `true` |

`authorize_use` and `validate_query_context` advertise `readOnlyHint: true` and
never change governed state, but they do write a durable decision record for the
answer they return. `request_access` is the only tool that writes workflow
state, and it advertises that honestly.

## Token Scopes

Workspace tokens are issued with `read`, or with `read` plus `request`. A
read-only token drives eight of the nine tools; `request_access` answers
`insufficient_scope` on it. Ask a workspace admin for a `request`-scoped token
only if you want the review-request workflow — everything else works without
it.

For full setup instructions, see the marketplace README and docs:

- `docs/metatate-cloud-install.md`
- `docs/troubleshooting.md`
