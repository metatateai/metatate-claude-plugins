---
description: Explain a prior Metatate decision — a published rule, an authorization answer, or a query validation.
---

# Explain Metatate Decision

Use the `metatate` MCP tool `explain_why`. It takes exactly one of three
shapes, discriminated by `kind`. The input is strict, so the id key must match
the kind — sending `decision_id` with `"kind": "authorization"` is
`invalid_parameters`.

- `{"kind": "decision", "decision_id": "<uuid>"}` — explain a published
  instruction row. `authorize_use` returns the winning `decision_id`, every
  cited instruction record carries its own, and `validate_query_context`
  findings carry theirs. Returns the `explanation`, the cited `record`,
  `current` (whether the row is in the current publication), and the
  publication provenance.
- `{"kind": "authorization", "authorization_id": "<uuid>"}` — explain a prior
  `authorize_use` answer from its durable record. Returns `answer_state`,
  `decision`, `reason_code`, the `evaluated` inputs (asset, scenario, transfer
  context, recorded `purpose_context`), `cited_decision_ids`,
  `satisfied_exception_ids`, and `provenance`.
- `{"kind": "validation", "validation_id": "<uuid>"}` — explain a prior
  `validate_query_context` answer. Returns `answer_state`, `verdict`,
  `reason_code`, `statement_kind`, `query_fingerprint`, the per-finding
  summary, the recorded `purpose_context`, and `provenance`.

Never fabricate a uuid. An unknown or another workspace's id answers
`asset_not_found` — the server does not distinguish the two.

On the two record kinds, read the actor from the nested
`provenance.actor.bound_role` (alongside `provenance.actor.kind` and
`provenance.actor.name`) — it is not a top-level field. It is the immutable
snapshot of the role the evaluation actually used, so it stays correct even
after the token is rotated or deleted. Also relay
`provenance.publication.is_current`: a decision made under a publication that
is no longer current may not reproduce today.

Records never contain the raw SQL or the raw `use` text — if the user wants
those, say they are not exposed by this tool.

Summarize the explanation, the cited evidence, whether it reflects current
published state, and the provenance.
