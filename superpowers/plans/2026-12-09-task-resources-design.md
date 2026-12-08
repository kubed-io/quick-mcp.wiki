# Task resources: design (2026-12-09)

> **History.** Considered 2026-12-09. Dr K picked B: no `task://` in kubed-mcp until a second
> caller needs it. The shared `?wait=` moved to the new design,
> [resource wait](2026-12-09-resource-wait-design.md). Option A's rows were never added to the
> spec. Checked against fastmcp 4.2.7, fastmcp-tasks 4.2.7, pydocket 0.33.2 and mcp 2.3.0, and
> SEP-2663 as modelcontextprotocol.io serves it on 2026-12-09. The body below is kept as it was.
>
> Dr K, 12-09: MCP tasks are a client opt-in, not a resource; no `task://` until a real need comes
> up.
>
> **Do not execute: this plan is history.**

## Goal

Dr K, 12-09: tasks are an extension like the other kinds, so make them a resource. kubed-mcp
already runs MCP tasks (TSK-1 to TSK-15); it could also serve each one as `task://<task_id>`,
with the same toggles as skills, prompts and agents. A client without the tasks extension sees
its tasks in `resources/list`; one with it does not, and still reads them by URI. `?wait=30s`
long-polls, standardised in kubed-mcp, so no caller writes it. Resources are how hooks and other
third parties read a server, so each server in the family would serve tasks the same way.

The two callers named for the 2-user rule:

- **Hotline** runs `send_message` as an MCP task. Its read would link to the A2A task it wraps,
  `a2a://tasks/{id}`: "the same thing in two places with different context". Hotline's own
  `task://<task_id>` moves to `a2a://tasks/{id}` in its Epic 7, so kubed-mcp would own `task://`.
- **selenium-flow**: a call refused while a person has the browser registers a "wait for
  hand-back" task, replacing its `await_control` tool (its 2026-12-09 control-without-await
  design, branch `control-tasks`).

Dr K then asked whether this is sound on its merits. Three caveats came back (Found, last three
items), and the design is now a choice between two options.

## Found

What FastMCP and kubed-mcp already do.

- **The protocol.** SEP-2663 (`io.modelcontextprotocol/tasks`) has three methods, `tasks/get`,
  `tasks/update` and `tasks/cancel` (`fastmcp_tasks/extension.py:158`). `tasks/list` and
  `tasks/result` are gone (`fastmcp_tasks/handlers.py:13`). SEP-2663 dropped the list because its
  scope "cannot be defined": without an authorization context the task id is "the only line of
  defense", and SEP-2567 removed sessions, so "there is no other natural scope". So a task
  listing exists nowhere today; option A adds one, and must scope it.
- **Statuses.** `working`, `input_required`, `completed`, `failed`, `cancelled`
  (`fastmcp_tasks/models.py:259`). Docket's states map onto them (`handlers.py:75`);
  `input_required` is a completed leg with outstanding input requests (`handlers.py:327`), and a
  cancel marker outranks the execution's state (`handlers.py:324`).
- **What `tasks/get` returns.** `taskId`, `status`, `statusMessage`, `createdAt`,
  `lastUpdatedAt`, `ttlMs`, `pollIntervalMs` (`models.py:262`), plus exactly one of `result` (the
  inlined `CallToolResult`), `error` or `inputRequests` (`models.py:311`). `statusMessage` is the
  execution's progress message (`handlers.py:368`), which `heartbeat` writes (TSK-11).
- **Ids.** Server-made: `secrets.token_urlsafe(32)`, 43 characters of `A-Z a-z 0-9 - _`
  (`fastmcp_tasks/creation.py:83`). Case matters; pydantic's `AnyUrl` keeps it in
  `task://<id>` (checked in the venv).
- **The requester.** FastMCP scopes a task by the access token: `client_id|sub`, or `client_id`,
  or None when there is no token (`fastmcp_tasks/context.py:48`). The scope is in every key
  (`fastmcp_tasks/keys.py:79`, `:197`), so a lookup under another scope finds nothing, and
  missing, expired and not-yours give one error, `Task <id> not found` (`handlers.py:85`). Every
  anonymous caller shares the scope None: there, the id is the only guard.
- **Capability.** The client declares the extension per request in `_meta`, and FastMCP reads
  it only on the modern protocol (`extension.py:180`, `:290`). kubed-mcp already resolves it per
  request as `Resolved.extensions` (`kubed/mcp/delivery.py:498`, DLV-11). Every Claude Code
  client declares `tasks` on every request (DLV-15's table).
- **Storage and TTL.** Docket keeps an execution's state for `execution_ttl` (pydocket
  `docket.py:126`; kubed-mcp's default 900 s, TSK-13). FastMCP's metadata keys live
  `execution_ttl` plus 15 minutes (`creation.py:48`, `:116`) and slide on every `tasks/get`
  (`handlers.py:163`). The engine is the store's: `memory://` or `redis.url`
  (`kubed/mcp/tasks.py:381`), Docket named `<prefix>-tasks` (`tasks.py:391`, TSK-15).
- **Change events.** Docket publishes each execution's state and progress on pub/sub, and
  `Execution.subscribe()` yields them (pydocket `execution.py:1075`), on both engines.
- **kubed-mcp's hooks.** `_Tasks` subclasses `TasksExtension` (`kubed/mcp/tasks.py:70`);
  `work=` functions register on every replica's worker (`tasks.py:123`, TSK-9); `carry=` writes
  headers before FastMCP's snapshot (`tasks.py:251`, TSK-6). FastMCP folds its `tools/call`
  interceptor after the middleware chain (`fastmcp/server/extensions.py:16`), so `_Tasks` sees
  each `CreateTaskResult` and anything the tool body raises.
- **Reserved schemes.** The plugins' four (PLUG-72, `kubed/mcp/plugins.py:784`); Epic 11 adds
  `RESERVED_SCHEMES` for libraries (`skill`, `prompt`, `agent`, `rule`, `ui`; RES-5, on
  `issue-176`). The gateway writes `skill://` and the plugin schemes (`kubed/mcp/gateway.py:28`).
- **Epic 11 left** a `task=True` tool's result text plain under a gateway prefix (RES-14), and
  asks whether a query on a library address should be a miss (its open questions).
- **The callers today.** Hotline's `send_message` is `TaskConfig(mode="optional")`
  (`hotline kubed/hotline/mcp/tools.py:414`) on kubed-mcp's `TasksComponent`. selenium-flow's
  `await_control` is its only task tool (`selenium-flow kubed/selenium_flow/mcp/tools.py:432`),
  on its own in-memory `TasksExtension` subclass (`mcp/waiting.py`). mcp-kb has no task tool.

### The three caveats

1. **The second caller is thin.** Hotline uses MCP tasks, which kubed-mcp already serves, but it
   would not read a resource view of them: its waiting is `a2a://tasks/{task_id}?wait=<seconds>`
   in its own `a2a://` library ("as `get_task`'s `wait_seconds` did", hotline #63; the library is
   #64). A Hotline client without the extension runs `send_message` inline (caveat 2), so it has
   no MCP task to list; one with it polls `tasks/get`. Hotline's only use is `related`, a link it
   could equally put in its own read. No other second use was found: mcp-kb has no task tool,
   and selenium-flow's `run_flow` is not a task tool and no open issue or design makes it one
   (and it would be the same caller). So selenium-flow is the only user of `task://` resources,
   and the rule wants two.
2. **A client without the tasks extension creates no MCP task.** FastMCP's interceptor runs an
   `optional` tool inline when the request did not opt in (`extension.py:320`, `:323`), refuses a
   `required` one with -32021 (`:307`), and treats a pre-2026 handshake as not opted in (`:290`).
   So under Dr K's listing rule a client never lists a tool task of its own: it only has tool
   tasks when it declares the extension, which hides them. "Listed for clients without the
   extension" only ever shows tasks the server starts itself, today selenium-flow's hand-back
   wait.
3. **Requester-only scoping limits "exposed to hooks and third parties".** The requester is the
   token's `client_id|sub` (`context.py:48`). A hook or a third party with its own client id is
   another requester, and sees only its own tasks; an anonymous one lists none (SEP-2663's
   reason). A hook sees an agent's tasks only by sharing its identity, through the same token or
   a server's `owner=` (option A, decision 3) that maps both to one key.

## The options

### (A) `task://` in kubed-mcp

Decisions 1 to 11 below. kubed-mcp serves every task as a resource, lists it per declaration,
standardises `?wait=`, and lets a server start a task that is not a tool call.

- For: one shape across the family; a third party reads every server's tasks the same way; the
  `?wait=` rules live in one place; selenium-flow's ruling 2 (a refusal is a task creation for a
  Tasks client) needs `_Tasks`'s hooks, which only kubed-mcp has.
- Against: by the caveats, one caller uses it; the listing only ever shows started tasks; the
  hook audience is narrower than the motivation says. About twelve spec rows, a per-requester
  index in Docket's Redis, and wraps of `tasks/get` and `tasks/cancel`, which TSK-1 has avoided
  so far.

### (B) Nothing in kubed-mcp yet

selenium-flow serves `workspace://current/control{?wait}` itself (its ruling 6 already makes
`workspace://current/control` the control value), and its refusal error names that address in
place of `await_control`. A Tasks client either keeps the `await_control` task tool for now, or
selenium-flow converts the refusal into a task on its own `TasksExtension` subclass. `task://`
comes to kubed-mcp when a second caller needs a task as a resource, and option A is the design
it starts from.

- For: honours the 2-user rule as written; nothing to unwind if no second caller comes; no
  listing whose scope SEP-2663 calls undefinable.
- Against: `?wait=` is written twice, by Hotline for `a2a://tasks/{task_id}` and by
  selenium-flow for its control value, with nothing shared between them.

### Recommendation

**B, plus one shared piece.** The caveats leave `task://` with one caller. What does have two
is `?wait=` on a resource read: Hotline's `a2a://tasks/{task_id}?wait=` and selenium-flow's
`workspace://current/control?wait=`, both on Epic 11 libraries (Hotline's #64; selenium-flow is
adopting them). So the shared feature is a long poll for library items (the format, the cap,
clamping and the stop release of decision 4, with the library item saying what counts as a
change), not a task scheme. It would be its own small design against Epic 11, and option A's
decision 4 is its draft.

## Decided (option A's shape)

What option A would build. Each holds if Dr K picks A.

**1. The address is `task://<task_id>`.** The id is FastMCP's, unchanged, so `tasks/get` and a
read name one task. No server namespace: on a direct connection there is one server, and behind
a gateway the target is in the prefix (decision 9). The id sits in the authority, which RFC 3986
calls case-insensitive for a host; kubed-mcp compares it exactly, and no client in the family
folds it (checked: pydantic keeps it). Why: the shortest address that is the task.

**2. A read is a poll.** `resources/read task://<id>` answers one `application/json` text: the
object `tasks/get` returns (`taskId`, `status`, `statusMessage`, `createdAt`, `lastUpdatedAt`,
`ttlMs`, `pollIntervalMs`, and `result`, `error` or `inputRequests`), less `resultType`, plus
`uri` and `related` (decision 6). For a `task=True` tool's task it is FastMCP's own `tasks_get`,
called inside the read, so the status rules, the result's conversion and the TTL slide are
FastMCP's and never copied. Why: one shape for both paths, and a client that moves to the
extension changes method, not parsing. The text is written with the gateway prefix (GW-5), so
`related` and any address in `result` route back; that also answers Epic 11's leftover for the
resource path (`tasks/get` stays plain).

**3. The requester owns it.** A task is read and listed by its requester only, as SEP-2663
scopes `tasks/get`:
- the requester is FastMCP's task scope (the token's `client_id|sub`) and, when the server sets
  `TasksComponent(owner=fn)`, `fn(request)`'s string as well;
- a read by anyone else is the standard miss, the same code, message and `data` as an address
  that never existed;
- an anonymous requester (no token, and no `owner` or one that answers None) reads by URI only,
  as `tasks/get` allows, and never lists: every anonymous caller shares one scope, and SEP-2663's
  reason for dropping `tasks/list` applies in full.

Why `owner=`: selenium-flow shares one task among a session's callers (its open question 3:
"callers in one session are one caller"), which a token sub alone cannot say. It is `carry=`'s
shape (TSK-6), read on the request that creates, reads or lists. `tasks/get` itself is FastMCP's
and checks the scope only (open question 2).

**4. `?wait=<duration>` long-polls.** Format: a whole number with `ms`, `s` or `m`, or a bare
number of seconds: `30s`, `1500ms`, `2m`, `30`. A read with a wait:
- answers at once when the task is not `working`;
- otherwise answers when the status leaves `working` (to `input_required` or a terminal one), or
  when the wait ends, whichever is first, with the state then;
- a `statusMessage` change does not end it, since a heartbeat (TSK-12) would end every wait in
  15 seconds;
- waits on Docket's state events (`Execution.subscribe`), never a polling loop;
- answers at once, with the state then, when the server stops (before the drain, TSK-5).

The cap is `TasksComponent(wait_cap=60)` seconds. A longer wait is cut to the cap and the read
still answers: the reader reads again. `wait=0` is no wait. An invalid value is ignored, the read
answers at once, and it is logged once at warning as DLV-5 logs a bad input. Any other query
parameter is ignored. Why: one rule per caller is the bug Dr K wants gone; clamping beats an
error, because a reader that asked too much still gets an answer it can act on.

**5. Listed per declaration, served always.** `tasks` is a kind of `X-MCP-Listed`. With no
explicit `X-MCP-Listed`, a request lists `tasks` when it does not declare
`io.modelcontextprotocol/tasks`, and not when it does. An explicit `X-MCP-Listed`, from any
source, is the whole set: it lists tasks only if it names `tasks`. `X-MCP-Via` does not move
it: no mode installs tasks locally. The rows are the requester's live tasks, newest first, one
`task://<id>` each, named by the tool or the started function, described by its status and
`statusMessage`, `application/json`; `list_resources` carries the same rows (DLV-6). Hidden is
unlisted, never unserved (DLV-10): every task reads in every mode. Why the declaration and not
the mode, against DLV-9's "never from what one request declares": the declaration is exactly
"this client has `tasks/get`", and every client that sends it sends it on every request
(DLV-15), which was not true of the Skills extension. By caveat 2, these rows are started tasks
in practice.

**6. `related` links.** A task carries the URIs a server relates to it, `related: [...]` in the
read, left out when there are none. `kubed.mcp.tasks.relate(*uris)` adds them from inside a
`task=True` tool's body or a started function (it finds the task through FastMCP's
`get_task_context()`); `start(related=...)` sets them at once. Hotline would relate
`a2a://tasks/{id}`; selenium-flow relates the browser session's URI.

**7. A server starts a task: `mcp.tasks.start(fn, *args, title=None, related=(), **kwargs)`.**
It returns a `TaskRef` with `id` and `uri`, and runs `fn` on Docket as a task the current
requester owns. `fn` must be a `work=` function (TSK-9), so every replica's worker knows it; any
other is a `ValueError`. Called outside a request it raises, since there is no requester. Its
`statusMessage` is the execution's progress, as for a tool task; its `result` is `fn`'s return
converted as a tool's would be. `mcp.tasks.cancel(uri_or_id)` cancels one from the server.

A tool body hands its call over to a started task by raising `kubed.mcp.tasks.Started(ref,
message)`. `_Tasks`'s interceptor catches it: a request that opted in to the extension gets the
task's `CreateTaskResult` (SEP-2663 lets the server decide per request), and any other gets the
tool error `message`, which names `ref.uri`. That is selenium-flow's rulings 2 and 4. So that a
Tasks client can poll it, `_Tasks` answers `tasks/get` and `tasks/cancel` for a started task
itself and passes every other id to FastMCP (FastMCP's `_resolve_tool` refuses a task that is not
a tool's, `handlers.py:189`); `tasks/update` on one is the standard miss, since a started task
takes no input. A `task=True` tool needs nothing new. selenium-flow's refusal:

```python
ref = await mcp.tasks.start(wait_for_hand_back, session, related=[session_uri])
raise Started(ref, f"A person has the browser. Read {ref.uri}?wait=30s for the hand-back.")
```

**8. Storage follows the engine.** kubed-mcp keeps, per requester, an index of task ids in
Docket's Redis (`<prefix>-tasks:kubed:...`), written when `_Tasks` sees a `CreateTaskResult` and
when `start` runs, each entry living as long as the task's metadata. A listing drops an id whose
task is gone, and reads no state that slides a TTL: only a read is a poll. On `memory` it is all
in the process: a restart forgets every task, and a read of an old id misses. On `redis` it
survives a restart: reads and listings answer, and a leg that was running is redelivered as
Docket does. A wait in flight on a replica that stops answers at once (decision 4).

**9. The gateway.** `task://` is not a skill scheme, so behind the prefix `kb+` it is
`kb+task://<id>` (GW-13). GW-4 takes the prefix off an incoming read, GW-5 writes it in served
text (a tool result naming the task, the read's own text), and a row's `uri` stays structured
(GW-8). `gateway.prefixed`, `unprefixed` and `prefix()` treat `task` as a served scheme.

**10. `task://` is reserved.** While a `TasksComponent` is registered, `mcp.resource` refuses a
resource or template under `task://`, compared in lowercase, with a `ValueError`; a server that
already has one cannot register the component; and `task` joins Epic 11's `RESERVED_SCHEMES`, so
no library takes it. Why: the plugins' reservation (PLUG-72), for the same reason.

**11. No folder, no `_index`, no template.** Neither caller needs a folder of its own tasks: the
listing (decision 5) and the URI a tool returns cover both. Adding one later is additive.

### By feature, the 2-user rule

| Feature | Used by |
|---|---|
| `task://<id>` reads, the shape, requester scoping | selenium-flow; Hotline reads `a2a://tasks/{id}` instead |
| `?wait=` on `task://` | selenium-flow; Hotline waits on `a2a://tasks/{id}?wait=` |
| `?wait=` on any resource read | Hotline, selenium-flow (the recommendation) |
| the `tasks` kind, listed per declaration | selenium-flow's started tasks only (caveat 2) |
| `related` and `relate()` | selenium-flow; Hotline only if it reads `task://` |
| `owner=` | selenium-flow |
| `mcp.tasks.start`, `Started`, `cancel` | selenium-flow |

## Open questions for Dr K

1. **A or B?** Recommended: B, with a shared `?wait=` for library reads as its own design.
2. **Under A, `tasks/get` and `owner=`.** With `owner=` set, FastMCP's `tasks/get` for a tool
   task checks the scope alone and sees what a read would not. Wrap it to check the owner too, or
   accept the difference?
3. **Under A, the cap.** 60 seconds by default: under Claude Code's 5-minute idle window (TSK-11)
   and most gateways' read timeouts. selenium-flow's blocking cap is 90 s. Right number?
4. **Under A, other query parameters.** Ignored here. Epic 11 asks whether a query on a library
   address should be a miss; whatever it rules, should `task://` follow?
5. **Under A, a listing cap.** The requester's tasks are bounded only by the TTL. Cap the rows
   (100, newest first), as `X-MCP-Max` caps skills?
