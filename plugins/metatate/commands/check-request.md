---
description: Check the status of a Metatate steward access request and use a granted exception.
---

# Check An Access Request

Use the `metatate` MCP tool `check_request` with
`{"request_id": "<uuid>"}`. This is a plain read — it changes nothing and needs
only the `read` token scope.

The `request_id` comes from a `request_access` answer or from the user. Never
fabricate one. A token sees only the requests it filed itself: another token's
request is indistinguishable from one that does not exist, and a rotated token
cannot see requests its predecessor filed.

Report:

- `status` — `open`, `resolved`, `withdrawn`, or `expired`. Status is derived at
  read time, so an open request past `request_expires_at` reports `expired`.
- `resolution_kind` — `exception_granted`, `denied`, or
  `policy_change_required`. The last one is not a dead end: it means the block
  is fixed by correcting and republishing policy, not by an exception.
- `exception` — present when granted: `exception_id`, `expires_at`, and a
  read-time `state` of `active`, `expired`, or `revoked`.
- `eligibility`, `asset`, `scenario_key`, `created_at`, `resolved_at`, and
  `request_expires_at` for context.

The tool never returns note text and never names the steward who resolved the
request. Do not speculate about either.

## Using A Granted Exception

If `resolution_kind` is `exception_granted` and the exception `state` is
`active`, the use can be retried: call `authorize_use` again with the original
inputs plus

```json
{"satisfied_conditions": [{"kind": "approval", "exception_id": "<uuid>"}]}
```

The server verifies the exception itself — subject, liveness, and scope. Watch
the echo: `verified` means it applied; `not_verified` is one uniform result for
every failure cause and the server deliberately does not say which. Only claim
the exception was consumed when the answer cites it in `satisfied_exceptions`.
An exception scoped to a purpose applies only when the retry passes the
matching `purpose_key`.

Polling is fine, but keep it occasional — every tool call is metered against
the workspace quota.
