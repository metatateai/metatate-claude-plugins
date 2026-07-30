---
description: File a steward review request for a blocked Metatate data use — asks for confirmation first, because it writes to a real review queue.
---

# Request Steward Review

Use the `metatate` MCP tool `request_access`.

**This is the one Metatate tool that writes workflow state a human will act
on.** It files a durable review request in the workspace's steward inbox. Get
explicit user confirmation in this turn before calling it. Never file one
speculatively, never as an automatic follow-up to a deny or review answer, and
never in a loop over several assets.

## Before Calling

1. There must be a prior `authorize_use` answer that did **not** allow the use,
   and you need its `authorization_id`. If you do not have one, run
   `/metatate:authorize-use` first. The request cites that record; there is no
   way to request access for an asset in the abstract.
2. Show the user what will be filed: the asset, the scenario, the decision that
   blocked it, and the optional `note` text if any.
3. Ask for confirmation, and wait for it.

## The Call

```json
{"source": {"kind": "authorization", "id": "<authorization_id>"}, "note": "<optional>"}
```

That is the whole input. There is no purpose, role, or priority parameter —
the server derives the request's scope from the cited record, and identity from
the token. A `note` is optional free text for the steward; it is trimmed and
capped at 2000 characters.

This tool requires the `request` token scope. A read-only token answers
`insufficient_scope`: report that the workspace admin must issue or rotate a
token granting the scope, and do not retry.

## Reading The Answer

`state: "submitted"` — the request exists. Report `request_id` (the user needs
it to check back), `eligibility` (`exception_grantable` means a steward could
grant an exception; `not_waiverable` means the block is not waivable and the
remedy is a policy change), `resubmitted` (`true` means an identical live
request already existed and absorbed this one — nothing was duplicated),
`note_recorded` (`false` means the workspace's privacy setting dropped the
note; say so rather than implying the steward will read it), and
`request_expires_at`.

`state: "not_eligible"` — nothing was written. Relay the `reason_code`:

- `use_not_blocked`: the server re-evaluated the cited record against current
  published state and the use is now proceedable. Re-run
  `/metatate:authorize-use` and show the user the fresh answer.
- `open_request_limit`: this token already holds the maximum live open
  requests. Existing requests must be resolved first.

Then tell the user to track the outcome with `/metatate:check-request` using
the `request_id`. The tools never notify — checking is how outcomes arrive.

Filing a request changes no policy, deployment, or governed data. It creates a
review task, nothing more.
