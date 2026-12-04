# Health

What a server answers to its orchestrator's probes, built from what each component reports. This
area covers the `health()` and `ready()` members of a component, the three probe routes and the
health built-in, `HealthComponent`.

## Use cases

- Kubernetes starts sending traffic only when every component has started, restarts a pod only
  when it stops answering, and takes a pod out of rotation while a backend it needs is down.
- A person reads `/health` and sees each component's state: the store's engine, the catalogue's
  generation, the backends.
- A backend outage never restarts pods: it only fails readiness.

## Neighbours

**HLT-1.** A component is the [components](components.md) area's (CMP-2), and gains its
`health`, `ready`, `health_model` and `name` members here (HLT-2). The probes are described in the
OpenAPI document as any route is ([openapi](openapi.md)).

## The members

**HLT-2.** A component may define:
- `health(section) -> BaseModel | dict | None`: what it reports. It is cheap and does no I/O.
- `async ready(section) -> Readiness | None`: whether it can serve now. It may do I/O.
- `health_model`, a class attribute: the model `health()` returns, so the OpenAPI document has a
  typed field per component.
- `name`, a class attribute: the key the component reports under (below).

`ready()` returns a `Readiness` or a mapping of its shape; anything else makes that component
`failed` as a raise does. What a component reports is served without auth: it carries no secret,
no URL with credentials and no exception text in `detail`. `ready_timeout` cancels; it can't
interrupt blocking sync work in `ready()`.

`Readiness` is `{"status": "ok" | "degraded" | "failed", "detail": str | None}`. A component is
keyed by its `name` when it sets one, else by its section's key (a root section has none), else by
its class name; a later component of a key already taken gets `-2`, `-3`. A `health()` or `ready()`
that raises makes that component `failed`, and logs its class and the error's type at error, never
its text. A member that returns None leaves the component out of that probe.

## The probes

**HLT-3.** `GET /started` answers `503 {"status": "starting"}` until every component's
`start` has returned (CMP-3), then `200 {"status": "started"}`, and goes back to 503 once the server stops. It is the startup probe.

**HLT-4.** `GET /health` answers 200 for as long as the server serves:
`{"status": "ok", "name", "version", "components": {<key>: <health()>}}`. It never calls `ready()`,
so a backend outage never fails it. It is the liveness probe. A component's `health()` may be
called before its `start` and after its `stop`, so it must not assume a started state.

**HLT-5.** `GET /ready` runs every component's `ready()` at once, each within
`ready_timeout` seconds (HLT-9); a timeout is `failed`. It answers 200 when none is `failed`, and
503 when one is, with `{"status", "components": {<key>: <Readiness>}}`. The status is the worst of
them. Probes that arrive while a run is in progress share it, and an answer is reused for
`ready_ttl` seconds (HLT-9) from the run's end. Before the server has started, and after it has
stopped, it answers `503 {"status": "failed", "components": {}}` without running any `ready()`. It
is the readiness probe.

**HLT-6.** The probes need no auth (OAS-9), leave their access lines out of the log, and
answer the same on every protocol era. A route declared with `mcp.route` on one of the three paths
fails at declaration, and one that another part serves there fails the start, with a `ValueError`
naming it, as the built-in owns them.

## The built-ins' reports

**HLT-8.** The built-ins report through the same members. The telemetry built-in's `health()` is
`{"signals": ["profiles" | "otel", ...]}`, the signals that are on, `[]` with none, typed
`TelemetryHealth` in the OpenAPI document. The store's report is HLT-10's. Server, delivery,
logging, openapi, health and redis report nothing. *(proposed)* `TasksComponent`'s `health()` is
`{"concurrency", "worker": "running" | "stopped"}`.

## The health built-in

**HLT-9.** There is no `health` section, and `HEALTH_READY_TIMEOUT` and `HEALTH_READY_TTL` fail the
load (CFG-21). The health built-in is `kubed.mcp.health.HealthComponent(*, ready_timeout=5,
ready_ttl=2)`, keyed `health`: `ready_timeout` is the seconds HLT-5 gives each `ready()`, a finite
number `> 0`, and `ready_ttl` the seconds an answer is reused, a finite number `>= 0`. A `bool`, a
value that isn't a number, one outside its bound, or one too large to hold is a `ValueError` naming
the argument when it is constructed. A server that wants others passes its own instance in
`components=`, which takes the built-in's place: its key, start order and place in `/health`'s
schema are the built-in's, and each probe is served once. Two `HealthComponent`s in `components=`,
or one instance twice, are a `ValueError` from `load_config` and `QuickMCP` alike. An instance
serves one server: one already registered on another server is a `ValueError` when it registers. The
probes are unchanged (HLT-3 to HLT-6).

## The store's report

**HLT-10.** The store built-in reports at the key `store`, typed `StoreHealth` in the OpenAPI
document: `health()` is `{"engine": <store.engine>, "prefix": <mcp.store_prefix>}` on every server,
the `memory` engine included. On a remote engine, the `redis` engine, `ready()` pings the store as
its start does (STO-18) and answers `ok`; a ping that can't reach the store is `failed` with
`raised StoreUnavailable`, and one that hangs is HLT-5's timeout. On `memory` it reports no
readiness.
