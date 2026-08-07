---
name: metatate-governance
description: Use when a user asks about Metatate governed data context, data meaning, policy rules, data-use authorization, query validation, decision explanation, access requests, or release readiness on Metatate Cloud (the hosted workspace MCP server).
---

# Metatate Governance (Metatate Cloud)

Use this skill when a user asks about governed data context, data meaning,
policy rules, data-use authorization, query validation, decision explanation,
steward access requests, or release readiness against a Metatate Cloud
workspace.

## Which Server

These rules cover the Metatate Cloud MCP server, normally registered as
`metatate` (tools appear as `mcp__metatate__<tool>`). It lists snake_case tool
names (`discover_context`) and takes structured asset references. The Metatate
Snowflake Native App plugin (`metatate-snow`) covers the Snowflake-managed
server instead, which lists hyphenated tool names (`discover-context`) and
takes flat `table_name` strings — do not mix the two contracts. Nothing in
this document describes the Snowflake app.

If the connected server's `tools/list` schemas differ from this document, the
live schemas win.

## What These Tools Do And Do Not Change

There are **nine** tools. They are not uniformly read-only — treat the three
groups differently:

| Group | Tools | Effect |
| --- | --- | --- |
| Pure reads | `discover_context`, `get_decision_context`, `inspect_data_meaning`, `inspect_governance_rules`, `explain_why`, `check_request` | Read published state. Change nothing. |
| Advisory + durable evidence | `authorize_use`, `validate_query_context` | Return an advisory answer **and** record a durable, citable decision record. |
| Workflow write | `request_access` | Submits a review request into a real steward queue. |

Eight of the nine advertise `readOnlyHint: true`; `request_access` honestly
advertises `readOnlyHint: false`.

What is true of **all nine**: they never modify your policies, instructions,
publications, or serving rows, never touch governed data, and never approve,
publish, mask, block, execute, rewrite, or push anything. Every decision is
advisory — never present one as enforcement.

What `authorize_use` and `validate_query_context` additionally do: the answer
is written to Metatate's decision ledger before it is returned, so it can be
cited and re-explained later. The write is awaited — if it fails the tool call
fails with `internal_error` rather than returning an unrecorded answer. Say
"Metatate recorded this decision so it can be cited later" when it matters.
Do not call these tools read-only, and do not make the evidence sound
alarming either: they record facts about the answer, not changes to governed
data or policy.

## Confirm Before `request_access`

`request_access` is the one tool that writes workflow state a human will see.
It files a durable review request in the workspace's steward inbox.

- **Never call it without explicit user confirmation in the current turn.**
  State the asset, the scenario, what the answer was, and what will be filed,
  then ask. A user saying "find out if we can use X" is not consent to file a
  request.
- Never call it speculatively, as an automatic follow-up to a deny or
  `review_required` answer, inside a `/metatate:policy-review` or
  `/metatate:release-gate` sweep, or in a loop over several assets.
- If a call is refused (`insufficient_scope`, `not_eligible`), report the
  refusal. Do not retry, and do not try another asset to get a write through.
- `check_request` is a plain read and may be polled without asking — but keep
  polling occasional; every call is metered.

## Wire Conventions

- Every input and output key is snake_case. There are no camelCase aliases.
- Assets are structured references using the catalog's normalized lowercase
  names — `{"database": ..., "schema": ..., "table": ..., "column": ...}`
  (`column` optional) — never dotted `db.schema.table` strings.
- `inspect_data_meaning` takes the reference as `ref`; every other
  asset-taking tool takes it as `asset`.
- Every input schema is strict: an unknown key is `invalid_parameters`. There
  is no caller-supplied `actor_role` / `bound_role` / `role`, and no
  caller-supplied `purpose_category` or `registry_version` — those are
  server-derived.
- One exception to snake_case: cited records' `parameters` carry the authored
  policy DSL verbatim, with camelCase keys such as `destinationSystems`.

## Tool Contract

- `discover_context`: all filters optional — `database`, `schema`, `domain`,
  `sensitivity`, `pii`, `compliance_tag`. All are evaluated server-side.
  Paging: `limit` (1–200, default 100) and `cursor`. An answered page carries
  `next_cursor` (non-null when more remain) — pass it back verbatim **and
  resend the same filters**; the cursor pins the publication and position, not
  the filters. A cursor invalidated by a new publication is `cursor_expired`:
  restart without a cursor. Answers list governed assets with
  `instruction_count` and canonical `scenario_keys`.
- `get_decision_context`: `asset` and/or `proposed_use`, optional
  `scenario_key`; `proposed_use` alone answers `not_supported` (there is no
  deterministic asset resolution and the tool never guesses). Answers rank
  every applicable instruction, give `effective_decision`, include structured
  `business_context` (owner, steward, domain, purpose) when published, and
  carry `evaluated_at`. Rules are served **as authored** — no purpose or role
  substitution.
- `inspect_data_meaning`: required `ref`. Plain-object output with no answer
  state: meaning, data type, classification, PII, and masking facts.
- `inspect_governance_rules`: required `asset`, optional `scenario_key`. Also
  served as authored, and carries `evaluated_at`.
- `authorize_use`: required `asset` and free-text `use` (max 2000 chars);
  optional `scenario_key`, `purpose_key` (see below), `data_access_context`
  (`{"as_of": "<ISO-8601 timestamp>"}`), `on_behalf_of`,
  `satisfied_conditions`, and transfer context — `operation`, `destination`
  (`{"system": ..., "jurisdiction": ...}`, at least one field), and
  `consumer_jurisdiction` — as short identifier tokens (max 64 chars). With
  transfer context, transfer rules are evaluated destination-specifically
  (authored order, first match wins; unmatched context falls to the authored
  default). A destination-resolved transfer answer can return
  `decision: "conditional"` with the specific `conditions` (approval,
  anonymize-first). Answers carry `authorization_id` — the durable ledger
  record — alongside `decision_id`, the winning serving row.
- `validate_query_context`: required `sql` (max 100k chars); optional
  `default_database`, `default_schema`, an intent (`scenario_key` or `use`),
  `purpose_key`, `data_access_context`, `on_behalf_of`, and the same transfer context. Without
  intent, only always-applicable read controls and rules on columns the query
  references participate; `SELECT *` pulls column rules in. Answers carry
  `validation_id` and a `finding_id` per finding.
- `explain_why`: a discriminated union on `kind` — see below.
- `request_access`: `{"source": {"kind": "authorization", "id": "<uuid>"},
  "note": "<optional>"}` and nothing else. Requires the `request` token scope.
  See the confirmation rule above.
- `check_request`: `{"request_id": "<uuid>"}`. Read-only; needs only `read`.

## Purpose Keys (`purpose_key`)

Only `authorize_use` and `validate_query_context` accept `purpose_key`. It is
the caller's structured reason for the use, from a closed global registry.

**It is decision-bearing — it can change the answer.** It is matched against
the published policy's authored permitted/prohibited uses by normalized exact
key or category equality:

- a matching prohibition denies;
- a matching permitted entry can allow;
- no match, an unmapped legacy use string, or an **absent** `purpose_key`
  yields `require_review` instead of a permitted-uses allow, so a
  purpose-blind call never rides a permitted-uses allow.

That review outcome arises **only** where a `usage_guidance` row participates
in the answer. Where no such row participates, purpose adds no restriction and
leaves the answer unchanged.

Purpose substitutes that one instruction family and nothing else. It can never
erase a deny, mask, condition, retention, transfer, or AI restriction from
another family, and `can_proceed_now` stays `false` while any restrictive
non-purpose row survives. Purpose alone never unlocks anything.

Purpose is also recorded as decision evidence (`evaluated_purpose` in the
answer) and scopes verification of a granted exception.

The current registry keys:

```text
analytics.reporting        operations.support        fraud.detection
compliance.reporting       compliance.audit          marketing.advertising
marketing.personalization  ai.training               ai.evaluation
ai.inference               ai.third_party_export     sharing.external
sharing.third_party        security.incident_response research.general
commercial.general
```

Category tokens (the part before the dot) are `analytics`, `operations`,
`fraud`, `compliance`, `marketing`, `ai`, `sharing`, `security`, `research`,
`commercial`, `custom`.

Rules for using it:

- Pass a `purpose_key` whenever the user states why they want the data. It is
  optional in the schema but omitting it is not neutral — where usage rules
  exist, an absent purpose is treated as unproven.
- Exact match only. `AI.TRAINING`, `ai_training`, a padded value with leading
  or trailing whitespace, and anything outside the list are rejected as
  `invalid_parameters` and the call never runs. Never invent a key.
- **`purpose_key` and `scenario_key` are different vocabularies that share
  some spellings.** `ai.training`, `ai.inference`, `ai.evaluation`,
  `analytics.reporting`, and `operations.support` are valid in both slots and
  mean different things — *which canonical question* versus *why*. Keys like
  `fraud.detection` or `marketing.advertising` are purposes only;
  `purpose.prohibited_use` or `residency.cross_border_transfer` are scenarios
  only. Never copy a value from one slot to the other because it looks right.
- `request_access` has no purpose parameter and never will — it derives
  purpose from the ledger record it cites.
- `on_behalf_of` (optional, both tools) is audit metadata only. It is
  decision-neutral: putting a role name in it changes nothing, and it is never
  echoed back.

## Purpose-Bound Data Access Windows

An `access_window` instruction is an enforceable restriction independent of
`usage_guidance`. The policy selects a window from the exact token-bound actor
role plus `purpose_key`:

- `rolling` windows are anchored at the server's `evaluated_at` timestamp;
- `as_of` windows require `data_access_context: {"as_of": "<ISO-8601>"}`;
- missing purpose/as-of context, a role mismatch, or an unmatched rule fails
  closed with `review_required / access_window_context_required`.

Relay the returned `access_window` condition exactly: `time_column`,
`window_type`, `lookback_days`, `anchor_at`, and `lower_bound_at`. For SQL,
call `validate_query_context` with the same purpose and data-access context. A
query passes only when its predicate proves a bound no wider than the policy
window; an absent, broader, ambiguous, `OR`, or negated bound fails. Never
derive a client-side clock anchor or claim authorization alone proves the SQL
stayed inside its window.

## Explaining Decisions (`explain_why`)

`explain_why` takes exactly one of three shapes. The input is strict, so the
id key must match the `kind`:

- `{"kind": "decision", "decision_id": "<uuid>"}` — a published serving row.
  Answers `answered` or `review_required` with the `explanation`, the cited
  `record`, `current` (does the row belong to the current publication), and
  `publication`.
- `{"kind": "authorization", "authorization_id": "<uuid>"}` — a prior
  `authorize_use` evaluation. Returns `answer_state`, `decision`,
  `reason_code`, `evaluated` (asset, scenario, transfer context, and the
  recorded `purpose_context`), `cited_decision_ids`,
  `satisfied_exception_ids`, and `provenance`.
- `{"kind": "validation", "validation_id": "<uuid>"}` — a prior
  `validate_query_context` evaluation. Returns `answer_state`, `verdict`,
  `reason_code`, `statement_kind`, `query_fingerprint`, per-finding summaries,
  the recorded `purpose_context`, and `provenance`.

On both ledger kinds, `provenance` is
`{evaluated_at, evaluator_version, envelope_version, actor, publication}`. The
actor is **nested**: `provenance.actor.bound_role` (with
`provenance.actor.kind` and `provenance.actor.name`) — it is not a top-level
field, and it is an immutable snapshot taken at evaluation time.
`provenance.publication.is_current` tells you whether the publication that
produced the answer is still the current one.

Ledger records never contain raw SQL or raw `use` text — do not ask
`explain_why` for the original query. Reopening a ledger id from a later
session is expected and supported. An unknown or foreign id is
`asset_not_found`.

## Answer States

`inspect_data_meaning` and `check_request` return plain objects. Every other
tool answers one of three states:

- `answered`: current published instruction rows are sufficient. Summarize the
  decision or verdict, the cited instructions, and publication provenance.
- `review_required` (`reason_code`: `decision_requires_review` or
  `conflicted_published_state`): present every conflicting source from
  `conflict.sources` — never rank or hide one.
- `not_enough_published_state` (`reason_code`: `no_current_publication`,
  `no_published_instruction_state`, `unresolved_published_target`,
  `scenario_unresolved`, or `not_currently_effective`): relay `reason_code`,
  `unresolved_targets`, and `next_actions` verbatim and stop. Missing state is
  a typed answer, not an error and not a decision.

`not_currently_effective` is distinct from the others: governance for that
asset and scenario **exists but is outside its validity window right now**.
Say that, rather than "nothing is published".

`authorize_use` and `validate_query_context` also state their evaluation
context on every state: `evaluated_at` (the instant the answer filtered at),
`evaluated_purpose` (the recorded purpose triple, or `null`), and
`evaluated_actor_role` (the token's bound role, or `null`). The actor role
comes only from the token — never from tool input. A token with no bound role
fails closed on role-addressed allows, so when `evaluated_actor_role` is
`null` and the answer turned on a role, say so.

## Scenario And Intent Discipline

- Scenario keys are canonical and dotted (for example `purpose.prohibited_use`,
  `ai.training`, `residency.cross_border_transfer`). Never invent one. Valid
  sources: `discover_context` output (`scenario_keys`), keys echoed in prior
  answers, or the user.
- Keys group into three lanes — `platform`, `agent`, and `human` — and
  decision answers echo the winning `scenario_lane`. For AI workloads (RAG,
  training, inference, embeddings, agent pipelines) prefer the asset's
  agent-lane `ai.*` keys when discovery lists them — for example
  `ai.retrieval_context`, `ai.training`, `ai.inference`,
  `ai.embedding_storage`, `ai.prompt_context`, `ai.tool_use`,
  `ai.agent_workflow` — instead of a generic human-lane purpose key.
- Without a known key, pass the user's purpose as free-text `use`; the server
  maps it deterministically (explicit key first, then use mapping, then the
  `residency.cross_border_transfer` default when destination context is
  present) and never guesses.
- On `scenario_unresolved`, fetch the asset's `scenario_keys` and ask the user
  to pick.
- For transfer questions, pass the asset's transfer scenario key (usually
  `residency.cross_border_transfer`) explicitly alongside the destination
  context. The automatic destination fallback applies only when the use text
  maps to nothing — words like "export" map to `export.external` and can miss
  the transfer rules.
- Pass intent to `validate_query_context` whenever the user states a purpose,
  and transfer context whenever data leaves (export, send, share, train
  elsewhere).

## Conditions, Exceptions, And The Request Loop

A `conditional` answer carries `conditions` — the specific things that must be
satisfied (`approval_required`, `anonymize_first`, `role_restricted`,
`ai_restriction`). Only `approval_required` and `anonymize_first` are
satisfiable by an exception; `role_restricted` and `ai_restriction` are never
satisfiable and keep `can_proceed_now: false`.

The loop, when the user wants to pursue blocked work:

1. `authorize_use` returns a non-allow answer with an `authorization_id`.
2. **Ask the user whether to file a request.** If yes, `request_access` citing
   that `authorization_id`. The server re-evaluates the cited record against
   current serving state first — an answer that has since become proceedable
   is refused as `not_eligible` / `use_not_blocked` with nothing written, and
   hitting the open-request cap is `not_eligible` / `open_request_limit`.
   A `submitted` answer carries `request_id`, `eligibility`
   (`exception_grantable` or `not_waiverable`), `resubmitted` (an identical
   live request was absorbed rather than duplicated), `note_recorded` (whether
   the optional note was actually stored — the workspace privacy switch
   decides), and `request_expires_at`.
3. `check_request {request_id}` for the outcome: `status`
   (`open`/`resolved`/`withdrawn`/`expired`), `resolution_kind`
   (`exception_granted`/`denied`/`policy_change_required`), and, when granted,
   `exception` with its read-time `state`
   (`active`/`expired`/`revoked`).
4. If an `active` exception came back, retry `authorize_use` with
   `satisfied_conditions: [{"kind": "approval", "exception_id": "<uuid>"}]`.
   The server verifies it (subject, liveness, scope) — a `not_verified` echo
   means it did not apply, and the server deliberately does not say why. Never
   claim an exception was consumed unless the answer cites it in
   `satisfied_exceptions`.

Requests belong to the token that filed them. A token sees only its own; a
foreign request is indistinguishable from not found, and a rotated token
cannot see its predecessor's requests. Stewards resolve requests in the web
app; the tools never reveal steward identity or note text.

Conflicted state and insufficient published state are never fixed by an
exception — their remedy is authoring plus republish, which is what a
`policy_change_required` resolution means.

## Decision And Record IDs

- `authorize_use` returns `decision_id` (the winning serving row) and
  `authorization_id` (the durable ledger record). They are different ids with
  different `explain_why` kinds — do not swap them.
- `validate_query_context` returns `validation_id` plus a `finding_id` per
  finding.
- Every cited instruction record carries its own `decision_id`.
- Include ids and `publication.publication_id` in user-facing summaries when
  they are returned. Never fabricate a uuid.

## Errors

Closed error codes with fixed messages:

- `unauthorized` (uniform 401): the token is missing, expired, revoked, or
  wrong — the server never says which. Direct the user to mint a new token in
  the workspace MCP page (Tokens tab) and re-register the server.
- `insufficient_scope`: the token lacks the scope the tool requires. In
  practice this is `request_access` on a read-only token. A workspace admin
  must issue or rotate a token that grants the `request` scope. Report it and
  do not retry.
- `auth_unavailable` (503): infrastructure, not the token. Retry later.
- `rate_limited` (429): per-token limit. Wait `Retry-After` seconds and retry
  at most once; never hammer.
- `quota_exceeded`: the workspace's metered MCP-call quota is exhausted
  (every tool call meters one call). Stop calling and point the user at their
  plan and usage.
- `cursor_expired`: a `discover_context` cursor no longer matches the current
  publication. Restart discovery without a cursor.
- `query_unresolved_identifier`: supply `default_database` and
  `default_schema` instead of rewriting the SQL.
- `not_supported`, `asset_not_found`, `invalid_parameters`, `read_failed`,
  `query_parse_failed`, `output_validation_failed`, `internal_error`: report
  the code plainly and adjust inputs where possible.

## Behavior

- Treat Metatate as the source of truth for policy, catalog, authorization,
  validation, and explanation.
- Do not infer authorization from policy text alone when `authorize_use` or
  `validate_query_context` can answer.
- Keep local repository analysis separate from Metatate facts. Use local files
  to identify candidate tables, SQL, dbt models, migrations, and code paths,
  then call Metatate tools for governed context.
- Do not request or expose raw row-level data by default.
- Every answer is advisory; never present one as enforcement.
- Every tool call is metered and logged server-side with allow-listed fields
  (asset path, scenario key, answer state, decision, error code — never SQL,
  `use` text, or request notes); workspace admins can review per-token request
  history in the MCP module's Tokens tab.
