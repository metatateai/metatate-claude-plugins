---
description: Review governed policy coverage and likely gaps for a data asset, query, workflow, or intended use.
---

# Metatate Policy Review

Use local repository context to identify candidate data assets or SQL when
needed, then use Metatate MCP tools for governed facts.

Preferred sequence:

1. `discover_context` for unclear assets (each asset lists its
   `scenario_keys`).
2. `get_decision_context` (`asset`, optional `scenario_key`) for each likely
   governed table.
3. `inspect_data_meaning` and `inspect_governance_rules` for sensitive assets.
4. `authorize_use` or `validate_query_context` when the user asks if work can
   proceed.

When the work involves AI — RAG ingestion, model training, inference,
embeddings, or agent pipelines — check the asset's agent-lane `ai.*` scenario
keys from `discover_context` (for example `ai.retrieval_context`,
`ai.training`, `ai.embedding_storage`) so agent-lane rules participate in the
review, not just generic scenario keys.

On steps 4's calls, pass a registry `purpose_key` when the review has a stated
reason for the data use (for example `ai.training`, `analytics.reporting`,
`marketing.advertising`). Purpose is decision-bearing: reviewing without one
can report review-required where a stated purpose would have been allowed, and
vice versa. Say which purpose you evaluated under.

`not_enough_published_state` answers ARE the gap findings — report their
`reason_code` and `unresolved_targets` as missing coverage, not as failures.
A `not_currently_effective` reason is a different finding: governance exists
for that asset and scenario but is outside its validity window right now.

Return existing coverage, gaps, questions for governance, and recommended next
review steps. Do not create or deploy policy, and do not file steward requests
from a review sweep — `/metatate:request-access` writes to a real review queue
and needs the user's explicit go-ahead per request.
