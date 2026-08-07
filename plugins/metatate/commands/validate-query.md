---
description: Validate SQL or query context against active Metatate governance before execution or release.
---

# Validate Query Context

Use the `metatate` MCP tool `validate_query_context`.

Pass query text as `sql`. Supply `default_database` and `default_schema` when
the SQL has unqualified table names. Pass the intent — a known canonical
`scenario_key`, or the user's purpose as free-text `use` — whenever one is
stated: without intent, only always-applicable read controls and rules on
columns the query references participate in the verdict. Add the transfer
context (`operation`, `destination`, `consumer_jurisdiction`) when the query
feeds an export.

When authorization returns an `access_window`, pass the same
`data_access_context` used for authorization when the policy is date-of
anchored. For a rolling window, the server uses its own evaluation timestamp.
A time-window query must prove a lower bound on the policy's exact
`time_column`; an absent, wider, ambiguous, `OR`, or negated predicate fails
closed rather than being approximated.

Pass `purpose_key` whenever the user states why the query runs. It is
**decision-bearing here too** — the same SQL can validate differently under
different purposes, because purpose is matched against the policy's authored
permitted and prohibited uses. A prohibited match denies, a permitted match can
allow, and an unmatched or omitted purpose yields review rather than a
permitted-uses allow wherever usage rules apply. Use only a registry key (the
same closed list as `/metatate:authorize-use`); anything else is rejected and
the call never runs. `purpose_key` and `scenario_key` are separate vocabularies
— do not put one in the other's slot.

Report the `pass` / `warn` / `fail` verdict, `validation_id`, and the per-ref
findings with their instructions, `finding_id`s, and `decision_id`s. Also relay
the evaluation context (`evaluated_at`, `evaluated_purpose`,
`evaluated_actor_role`). A finding with `status: "evaluated"` and
`decision: null` means nothing published applies to that query's shape or
intent. On `query_unresolved_identifier`, ask for the defaults instead of
rewriting the SQL.

The verdict is advisory: this tool never executes, rewrites, or blocks the
query. It does record the validation as a durable, citable record before
returning — cite it later with `/metatate:explain-decision` using the
`validation_id`. The stored record never contains the raw SQL, only a
privacy-safe fingerprint of the evaluation.
