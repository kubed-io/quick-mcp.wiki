# Resource wait: `?wait=` on a library read, design (2026-12-09)

> **History.** Proposed 2026-12-09. Dr K picked B of the
> [task resources](2026-12-09-task-resources-design.md) design: no `task://` in kubed-mcp for now,
> and one shared feature instead, a standard `?wait=` on library reads. Option A's `?wait=` rules,
> decision 4 of that design, were the draft. Dr K answered the open questions on 12-09: see
> Decided. **Built 12-09 in #192**, part of Epic 11 (#176), from the
> [plan](2026-12-09-resource-wait-plan.md); not released yet. Its rows live in the spec:
> [resources](../specs/resources.md) RES-16 to RES-21 and [delivery](../specs/delivery.md) DLV-20.
> Read the body as the design; the spec has the present.
> **Overtaken:**
> - Decision 6's other query parameters, "dropped", and open question 1: #194 made any
>   undeclared query a miss (RES-25), so `?wait=1s&x=1` on a waiting item is that miss, and only
>   `?wait=` alone is read (RES-20).
> - Decision 7's stop is the HTTP server's (RES-21): stdio has no drain, and a session that ends
>   cancels its reads.
> - Decision 1's `waits` on a collection or a special is Python's `TypeError` where the node is
>   declared, since `collection()` and `special()` take no `waits`, not a `LibraryError` (RES-16).
> - Decision 1's example returned `job.changed.wait`, a bound method and not an awaitable; it now
>   reads `job.changed.wait()`. A hook that returns anything but `None` or an awaitable answers
>   `-32603` (RES-18).

## Goal

A reader asks a resource "tell me when this changes" with `?wait=30s`, and no server writes the
long poll itself. kubed-mcp parses the value, caps it, times it, cancels it and answers. The
library says only what a change is for one item.

## The two callers

The 2-user rule (a feature is shared only with two callers) holds, and today each caller would
write the same code:

- **Hotline** reads a message's task at `a2a://tasks/{id}?wait=` (Epic 7, hotline #63, #64). It
  replaces `get_task`'s `wait_seconds`. The task is waiting while it is `working`, and changes
  when it leaves that state.
- **selenium-flow** serves `workspace://current/control{?wait}` and `session://{name}/control`
  in place of its `await_control` tool. The control is waiting while a person holds the browser,
  and changes when it is handed back.

Both want one format, one cap, one bad-value rule, release on cancel and release on shutdown, and
both read the same through `read_resource` when a client has no resources. Nothing else here is
shared with a task scheme, so none is made (the other design's option A).

## Decided

**1. A library opts an item in.** `item(path, waits=<hook>)`, where `waits` names a method of the
library. A plain item never waits, and `?wait=` on it is the unknown query of 6.

```python
class Jobs(Library):
    scheme = "jobs"

    @item("{id}", waits="settled")
    async def read(self, caller, id): ...

    async def settled(self, caller, id):
        job = await self.load(caller, id)
        if job.done:
            return None                 # not waiting: answer at once
        return job.changed.wait()       # awaitable: returns when the value changes
```

The waits hook has the item hook's shape, `(self, caller, <the path's variables>)`, and runs for
the same caller. It returns `None` when the value is not in a waiting state, or an awaitable that
finishes when the value changes. That is the library's whole part: it decides what "changed"
means (the heartbeat text that moves every 15 seconds need not count), and it subscribes before
it checks the state, in the one call, so no change is lost between the check and the wait. kubed-
mcp never polls and never compares values. `waits` on a collection or a special, or a hook of
the wrong shape, is a `LibraryError`.

**2. The query is `{?wait}`, on the item.** A waiting item's template is listed as
`jobs://{id}{?wait}` (RFC 6570 form-style query), so a client that expands templates knows the
parameter exists. The library does not write it: kubed-mcp adds it to the template row of an item
that has `waits`. Completion of `wait` gives nothing. Without `waits` the template stays as
declared.

**3. Formats.** A whole number then `ms`, `s` or `m`, or a bare number of seconds: `30s`,
`1500ms`, `2m`, `30`. `0` is no wait. Fractions, signs, spaces and other units are not taken.

**4. The answer.** A read with `?wait=`:
- calls the waits hook; on `None` it answers at once, as a plain read would;
- otherwise it waits for the awaitable, the wait's end or the server's stop, whichever is first;
- then reads the item as a plain read does, for the same caller, and answers that: the value as
  it is after the wait, nothing about whether it timed out. A reader that wants to know compares
  the value, as it must anyway.

**5. The cap.** `Library.wait_cap` is a number of seconds: 30 from kubed-mcp, and a library sets
its own. A longer wait is cut to the cap and still
answered: the reader reads again. The default sits under the common 60 second proxy and tool
timeouts, so a clamped read is never a client's timeout. Dr K, 12-09: the library's, 30 s default, accepted; one
server config key was the alternative and is not taken.

**6. A bad value and Epic 11's Q6.** An invalid `wait` is ignored, the read answers at once, and
it is logged once at warning as DLV-5 logs a bad input (`query parameter wait`, the value cut to
64 characters). Q6 asked whether a query on a library address is a miss. This resolves it for
`wait` only: a known parameter on an item that waits is honoured, and every other query
parameter stays as Epic 11 rules it, dropped. Q6 is still Dr K's for the others; a miss for
unknown ones changes nothing here.

**7. Cancellation and stop.** A cancelled request stops waiting at once and holds nothing; the
awaitable is cancelled, so a library's subscription is released in its own `finally`. A server
that stops answers every waiting read at once with the value as it then is, before the drain.
A wait holds one request, not the server: a library's reads run on the event loop and never
block on it.

**8. Behind a gateway prefix.** GW-4 takes the prefix off before the library sees the address, and
the query rides with the path: `kb+jobs://x?wait=30s` waits as `jobs://x?wait=30s` does. The
answer's text is written by RES-13, as any library text. A gateway's own timeout is the
gateway's; kubed-mcp can only keep the cap under it (5). Through `read_resource` the tool takes
the same address and waits the same (DLV-20), so a client without resources long-polls too; its
tool timeout is the client's.

**9. What does not change.** Listing, folders, indexes and completion never wait; `wait` is read
only on an item's own read. A hook's `NotFound` before a wait is the standard miss at once. The
waits hook consumes what it consumes: a library whose read has an effect (RES-10) does not opt in.

## Why this passes the 2-user rule

| Piece | Used by |
|---|---|
| the `?wait=` query, its formats, the cap, clamping | Hotline, selenium-flow |
| the `waits` hook (change signal), `{?wait}` on the template | Hotline, selenium-flow |
| release on cancel and on stop | Hotline, selenium-flow |
| `Library.wait_cap` | Hotline, selenium-flow (each its own number) |

## Not decided here

- `task://` or any task scheme. Back in [task resources](2026-12-09-task-resources-design.md)
  option A, if a second caller of tasks appears.
- A wait on a collection's listing, or on a special. No caller.
- Push, `resources/subscribe` or a notification as a wait. A subscription is a second feature.

## Decided, Dr K, 12-09

1. **The cap's home is the library.** `Library.wait_cap`, 30 s by default, a library sets its own
   (RES-19). No server config key, no per-item cap until a caller needs one.
2. **The default cap is 30 s**, under the common 60 s proxy and tool timeouts.
3. **The waits hook is an awaitable the library returns** (RES-16), not a predicate kubed-mcp polls.
4. **The answer does not say it timed out** (RES-18). A caller that needs it reads a field of its
   own value.

## Open questions for Dr K

1. **A miss for the other queries (Epic 11's Q6).** Still open. `wait` is honoured either way.
