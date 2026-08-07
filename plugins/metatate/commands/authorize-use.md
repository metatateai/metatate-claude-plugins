---
description: Ask Metatate whether a proposed data use is allowed, denied, conditional, or needs review.
---

# Authorize Data Use

Use the `metatate` MCP tool `authorize_use`.

Collect or infer:

- `asset`: `{"database": ..., "schema": ..., "table": ...}` (add `"column"`
  when the question is column-specific)
- `use`: the user's intended use, verbatim free text
- `purpose_key`: the structured reason for the use, whenever the user states
  one. This is **decision-bearing** — it is matched against the policy's
  authored permitted and prohibited uses, so a prohibited match denies, a
  permitted match can allow, and an unmatched or omitted purpose yields review
  instead of a permitted-uses allow wherever usage rules apply. Pass only a
  registry key: `analytics.reporting`, `operations.support`, `fraud.detection`,
  `compliance.reporting`, `compliance.audit`, `marketing.advertising`,
  `marketing.personalization`, `ai.training`, `ai.evaluation`, `ai.inference`,
  `ai.third_party_export`, `sharing.external`, `sharing.third_party`,
  `security.incident_response`, `research.general`, `commercial.general`.
  Anything else is rejected outright — never
  invent one, and never move a `scenario_key` value into this slot because it
  looks similar
- optional `scenario_key`: only a canonical key already seen in
  `discover_context` output — never invent one. This is a different vocabulary
  from `purpose_key` even where the spellings overlap
- transfer context whenever data leaves the platform (export, send, share):
  `operation`, `destination` (`{"system": ..., "jurisdiction": ...}`), and
  `consumer_jurisdiction` as short identifier tokens, so transfer rules
  answer destination-specifically. For these transfer questions also pass the
  asset's transfer scenario key (usually `residency.cross_border_transfer`)
  as `scenario_key` — free text like "export" can map to a different
  scenario and miss the transfer rules
- `data_access_context: {"as_of": "<ISO-8601 timestamp>"}` when the proposed
  use needs a reproducible date-of access window. Rolling windows are anchored
  by the server at `evaluated_at`; do not supply a client clock as their anchor
- `satisfied_conditions` only when the user has a granted exception id to
  cite: `[{"kind": "approval", "exception_id": "<uuid>"}]`. The server verifies
  it; a `not_verified` echo means it did not apply, and the server will not say
  why

Report the decision, `decision_id`, `authorization_id`, reason, obligations,
conditions (approval, anonymize-first, role), prohibitions, `next_actions`,
`can_proceed_now`, publication provenance, and the evaluation context
(`evaluated_at`, `evaluated_purpose`, `evaluated_actor_role`). Offer
`/metatate:explain-decision` on the returned ids. On `scenario_unresolved`,
fetch the asset's `scenario_keys` via `discover_context` and ask the user to
pick — do not retry with a guessed key.

If the answer includes an `access_window` condition, report its `time_column`,
`window_type`, `lookback_days`, `anchor_at`, and `lower_bound_at`. Missing
purpose/as-of/role context fails closed as
`review_required / access_window_context_required`; never widen or approximate
the window.

The answer is advisory; never present it as enforcement. Metatate does record
the answer as a durable, citable decision record before returning it — that is
evidence about the decision, not a change to any policy, deployment, or
governed data.

If the answer blocks the work and the user wants to pursue it, mention
`/metatate:request-access` — and do not file a request without asking first.
