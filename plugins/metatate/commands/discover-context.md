---
description: Find governed Metatate assets and their canonical scenario keys by database, schema, domain, sensitivity, PII, or compliance tag.
---

# Discover Governed Context

Use the `metatate` MCP tool `discover_context`.

All filters are optional and all are applied server-side: `database`, `schema`,
`domain` (normalized lowercase identifiers), `sensitivity`, `pii` (boolean),
and `compliance_tag`. `sensitivity` and `pii` match the published
classification baseline; `compliance_tag` matches published metadata tags or
compliance rules; `domain` matches published business-context rules.

Paging: `limit` accepts 1–200 (default 100). An `answered` page carries
`next_cursor` — pass it back verbatim as `cursor` for the next page **and
resend the same filters**, because the cursor pins the publication and position
only, not the filter set. If the workspace publishes a new deployment mid-walk
the cursor answers `cursor_expired`: restart discovery without a cursor rather
than trying to repair it.

An `answered` result lists governed assets with `ref`
(`{database, schema, table, column}`), `instruction_count`, and
`scenario_keys` — the canonical scenario keys valid for follow-up calls.
Summarize the assets and the best next Metatate inspection step. On
`not_enough_published_state`, relay `reason_code` and `next_actions`
verbatim; do not guess.

This tool reports published coverage, not current effectiveness — it is
deliberately blind to policy validity windows. Use `authorize_use` or
`get_decision_context` to learn whether governance is in force right now.
