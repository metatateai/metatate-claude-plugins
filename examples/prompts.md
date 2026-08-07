# Example Prompts

Use these examples after a plugin is installed and its `metatate` MCP server
is connected. The first section is for the Metatate Cloud plugin (`metatate`),
the second for the Snowflake Native App plugin (`metatate-snow`).

## Metatate Cloud

Asset references on Metatate Cloud are structured lowercase identifiers. The
examples below use the Customer 360 demo domain that ships with the public
Metatate examples (`master.public.customers` and friends) — replace
them with your own governed assets.

### Discover Governed Context

```text
/metatate:discover-context
Show governed assets I can inspect, with their scenario keys.
```

```text
/metatate:discover-context
Find governed assets in database master, schema public.
```

```text
/metatate:discover-context
Which governed assets contain PII? Page through them if there is more than one
page.
```

Filters (`domain`, `sensitivity`, `pii`, `compliance_tag`) are applied
server-side; pages carry a `next_cursor` that must be resent with the same
filters.

### Inspect Data Meaning

```text
/metatate:inspect-data
Explain the governed meaning of master.public.customers.
```

```text
/metatate:inspect-data
What does the email column mean in master.public.customers, and what
sensitivity, PII, or masking facts are known?
```

### Inspect Governance Rules

```text
/metatate:inspect-rules
Which rules apply to master.public.customers?
```

### Authorize Data Use

```text
/metatate:authorize-use
Can we use master.public.customers for renewal-risk analytics
reporting?
```

```text
/metatate:authorize-use
Can we use master.public.customers for a marketing email campaign?
```

Expect a deny here when the Customer 360 prohibited-use policy is published.

```text
/metatate:authorize-use
Can we export master.public.customers to SALESFORCE in the US for
consumers in the EU?
```

A destination-aware transfer rule answers this: SALESFORCE typically returns
conditional with approval and anonymize-first conditions, while ADS_PLATFORM
returns deny. Note the `decision_id` in the answer.

```text
/metatate:authorize-use
Can we use master.public.customers as retrieval context for our
support RAG assistant?
```

AI workloads resolve through the agent-lane `ai.*` scenario keys the asset
lists in `discover_context` (here `ai.retrieval_context`); the full-estate
sample also publishes `ai.training` and `ai.inference` rules.

### State The Purpose — It Changes The Answer

`purpose_key` is evaluated, not just recorded. On the Customer 360 full estate the
`sharing.internal` rule for `customers` permits exactly one use,
`analytics.reporting`, so the same asset and the same scenario answer three
different ways:

```text
/metatate:authorize-use
Can we share master.public.customers internally
(scenario sharing.internal)? Do not state a purpose.
```

```text
/metatate:authorize-use
Same question, scenario sharing.internal, purpose analytics.reporting.
```

```text
/metatate:authorize-use
Same question, scenario sharing.internal, purpose marketing.advertising.
```

Measured against the live demo estate:

| Purpose | Answer |
| --- | --- |
| omitted | `review_required` / `require_review`, `can_proceed_now: false` |
| `analytics.reporting` | `answered` / `allow`, `can_proceed_now: true` |
| `marketing.advertising` | `review_required` / `require_review`, `can_proceed_now: false` |

An omitted purpose is not neutral: where usage rules apply, it yields review
rather than a permitted-uses allow. A purpose that does not match does not ride
that allow either.

Purpose reaches usage rules and nothing else. `ai.inference` on the same table
is governed by an AI rule with no usage rule participating, so there the answer
is `allow` whether or not a purpose is passed — purpose adds no restriction
where no usage rule applies, and it can never erase a mask, transfer condition,
or AI restriction from another policy.

### Purpose-Bound Agent Data Windows

The Customer 360 sample puts agent access to `master.public.customers` on
rolling windows and `product.public.product_usage_events` on reproducible
date-of windows:

```text
/metatate:authorize-use
As the bound agent role, authorize research.general access to
master.public.customers. Report the exact access window.
```

```text
/metatate:authorize-use
As the bound agent role, authorize commercial.general access to
product.public.product_usage_events as of 2026-07-30T00:00:00Z. Pass that
timestamp as data_access_context.as_of and report the exact access window.
```

Research receives 90 days; commercial work receives 30. `master` uses a
server-anchored rolling window, while `product` uses the explicit as-of
anchor. Missing purpose or missing required as-of context fails closed with
`access_window_context_required`.

Then validate SQL with the same purpose and data-access context. A predicate
wider than the returned bound must fail; the plugin must never approximate it.

### Validate Query Context

```text
/metatate:validate-query
Validate this SQL for renewal-risk reporting:

select region, count(*) as customers, avg(arr) as avg_arr
from master.public.customers
group by region;
```

```text
/metatate:validate-query
Validate this SQL for a marketing campaign:

select customer_name, email
from customers;

Default database master, default schema public.
```

The same SQL can pass for one intent and fail for another — always state the
purpose.

```text
/metatate:validate-query
Validate this SQL for fine-tuning our churn model (scenario ai.training):

select customer_name, email, arr, region
from master.public.customers;
```

An AI intent pulls the agent-lane rules into the verdict alongside the column
rules the query touches.

### Explain A Decision

```text
/metatate:explain-decision
Explain decision <decision_id-from-a-previous-authorize-answer> and tell me
what policy evidence mattered.
```

```text
/metatate:explain-decision
Reopen authorization <authorization_id-from-a-previous-authorize-answer>. What
purpose and actor role did it evaluate under, and is that publication still
current?
```

```text
/metatate:explain-decision
Explain validation <validation_id-from-a-previous-validate-answer> and list the
per-finding results.
```

The `decision_id` explains a published rule; `authorization_id` and
`validation_id` reopen the durable record of a past answer, including the
purpose and actor role it used. Records never contain the raw SQL or the raw
intended-use text.

### Request Steward Review

Only useful with a token that carries the `request` scope. The plugin asks for
confirmation before filing anything.

```text
/metatate:request-access
That marketing use was denied. File a review request for it, citing that
authorization.
```

Claude should show what it is about to file and wait for your go-ahead. If the
use has since become allowed, the server refuses with `use_not_blocked` and
writes nothing.

```text
/metatate:check-request
What happened to request <request_id>?
```

```text
/metatate:check-request
The exception was granted — retry that authorization using it.
```

A granted, `active` exception is retried through `authorize_use` with
`satisfied_conditions`. Only trust it if the new answer cites the exception in
`satisfied_exceptions`.

### Review A Local Change

```text
/metatate:policy-review
Review the SQL changes in this branch and identify any governed data risks.
```

```text
/metatate:release-gate
Run an advisory Metatate release gate for this PR.
```

## Snowflake Native App

### Discover Governed Context

```text
/metatate-snow:discover-context
Show governed assets I can inspect. If you need to narrow the search, ask me
for a database, schema, domain, sensitivity level, or compliance tag.
```

```text
/metatate-snow:discover-context
Find governed assets in database <database_name> and schema <schema_name>.
```

### Inspect Data Meaning

```text
/metatate-snow:inspect-data
Explain the governed meaning of <fully-qualified-governed-table>.
```

```text
/metatate-snow:inspect-data
What does column <column_name> mean in <fully-qualified-governed-table>, and
what sensitivity or PII facts are known?
```

### Inspect Governance Rules

```text
/metatate-snow:inspect-rules
Which rules apply to <fully-qualified-governed-table> for <your-intended-use>?
```

### Authorize Data Use

```text
/metatate-snow:authorize-use
Can role <your-snowflake-role> read <fully-qualified-governed-table> for
<your-intended-use>?
```

```text
/metatate-snow:authorize-use
Can role <your-snowflake-role> export columns <column_list> from
<fully-qualified-governed-table> to <destination-system> in
<destination-jurisdiction> for <your-intended-use>?
```

### Validate Query Context

```text
/metatate-snow:validate-query
Validate this SQL for <your-intended-use> by role <your-snowflake-role>:

select <column_list>
from <fully-qualified-governed-table>
where <business-filter>
limit 10;
```

### Explain A Decision

```text
/metatate-snow:explain-decision
Explain decision DECISION_123 and tell me what policy evidence mattered.
```

### Review A Local Change

```text
/metatate-snow:policy-review
Review the SQL changes in this branch and identify any governed data risks.
```

```text
/metatate-snow:release-gate
Run an advisory Metatate release gate for this PR.
```
