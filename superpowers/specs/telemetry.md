# Telemetry

What a server reports about itself while it runs: continuous profiles to Pyroscope, and traces and
metrics through OpenTelemetry, configured by OpenTelemetry's standard `OTEL_*` variables. Each is
off until the server's config switches it on, and none of it is importable until the `telemetry` extra
is installed. A server built on `QuickMCP` gets all of it without code of its own, and an install that
never asks for it carries nothing.

## Use cases

- An operator profiles a server in production, CPU and memory, by setting one Pyroscope address in
  its config. The server's code does not change.
- An operator follows a tool call through its trace in any OTLP backend, and opens the profile of a
  slow call from its span.
- An operator charts calls, durations and failures per tool in any metrics backend, pushed over
  OTLP, and the server adds counters of its own beside them.
- A log line written during a traced call carries that call's trace id, so the backend joins the two.
- Someone installs a server from PyPI without the extra: no telemetry package is installed or imported,
  and the server runs as before. Their image builds can opt in with `kubed-mcp[telemetry]`.

## Neighbours

**TEL-1.** The `telemetry` extra and what it holds are the [package](package.md)'s
(PKG-22). The server's lifespan and its shutdown are the [app](app.md)'s (APP-5). Which deployment sets
which address, and what sits between the server and its backends, belong to that deployment.

## Settings

**TEL-2.** The built-in `telemetry` section (CMP-4), `TelemetrySettings`, is registered in every
server, and `QuickMCP` reads no attribute of a server's object for it. With its defaults every
signal is off:

| Field | Type | Default | env | arg | Meaning |
|---|---|---|---|---|---|
| `profiles` | `SecretStr \| None` | `None` | `TELEMETRY_PROFILES` | `--telemetry-profiles` | Pyroscope server address. Profiles are on when it is set |
| `profile_cpu` | `bool` | `True` | `TELEMETRY_PROFILE_CPU` | `--telemetry-profile-cpu` | Sample CPU while profiles are on |
| `profile_memory` | `bool` | `True` | `TELEMETRY_PROFILE_MEMORY` | `--telemetry-profile-memory` | Sample allocations while profiles are on |
| `otel` | `bool` | `False` | `TELEMETRY_OTEL` | `--telemetry-otel` | Run OpenTelemetry: traces and metrics, as the `OTEL_*` variables configure them (TEL-11) |
| `tags` | `dict[str, str]` | `{}` | `TELEMETRY_TAGS` | `--telemetry-tags` | Labels on every profile, and resource attributes on every trace and metric (TEL-12) |

`profiles` is a secret, so it's shown as `***` and read with `get_secret_value()` (CFG-13). A
server's subclass of `TelemetrySettings` under `telemetry` replaces it (CFG-3), and code reads it as
`Inject[TelemetrySettings]` (CFG-16).

**TEL-3.** `kubed.mcp` exports `TelemetrySettings`, a `Config` with those fields and defaults, each
described in one sentence. It refuses unknown keys, so a typo inside a server's `telemetry` section
stops the boot. Importing it imports no FastMCP ([facade](facade.md), FAC-11).

**TEL-4.** A signal switched on whose package is missing logs one warning naming the
`telemetry` extra, and the server serves without that signal. A signal switched off imports nothing.

## Lifetime

**TEL-5.** Every signal that is on starts once per process, when the telemetry component starts
(CMP-3), before the server serves, and stops after the server's lifespan ends, before the
container's shutdown (APP-5). It stops also when the lifespan fails. The signals belong to the
process, so the first `QuickMCP` to start them owns them: its settings apply, and they stop when its
lifespan ends. When its lifespan is entered again before an earlier entry has exited, each entry
runs the start, and the signals stop when the last of those entries exits. A later `QuickMCP` in
the same process starts nothing that's already running. OpenTelemetry's providers can be set only
once per process. Once the owner's have stopped, a later `QuickMCP` with `otel` on logs that
OpenTelemetry runs once per process, and serves without it. Stopping waits a few seconds at most
for each provider, so a collector that's down delays a shutdown by seconds, not minutes.

**TEL-6.** A signal that fails to start logs the error's type, never its text or a traceback,
and the server serves without it. Telemetry never stops a server from serving.

## Profiles

**TEL-7.** Profiles use `pyroscope-io`. They push to the `profiles` address under the
server's service name: `OTEL_SERVICE_NAME` when it's set, otherwise the name `QuickMCP` was built
with. Profiles and traces therefore share one name, which is what a trace backend matches to open a
span's profile.

**TEL-8.** `profile_cpu` turns on CPU sampling (the SDK's `cpu_enabled`), and
`profile_memory` turns on allocation sampling (`mem_enabled`), which yields allocated and in-use
objects and bytes. Either runs without the other. With both off, profiles start nothing.

**TEL-9.** Each profile is labelled with `tags`. It also gets `namespace` and `pod` when
the `POD_NAMESPACE` and `POD_NAME` environment variables are set, as the Kubernetes downward API sets
them. A key in `tags` overrides the one from the environment.

**TEL-10.** Profiles carry no per-call labels. The profiler's labels belong to an OS
thread, and an async server runs many calls on one, so a tool's name would land on other tools' samples.

## OpenTelemetry

**TEL-11.** With `otel` on, `QuickMCP` runs OpenTelemetry's standard configuration
before serving, the one `opentelemetry-instrument` runs
(`opentelemetry.instrumentation.auto_instrumentation.initialize()` with `opentelemetry-distro`).
Which signals export, where to and how all come from the standard `OTEL_*` variables:
`OTEL_TRACES_EXPORTER`, `OTEL_METRICS_EXPORTER`, `OTEL_LOGS_EXPORTER`, `OTEL_EXPORTER_OTLP_*`,
`OTEL_SERVICE_NAME` and `OTEL_RESOURCE_ATTRIBUTES`. FastMCP's own spans for tools, prompts,
resources and tasks are exported through it.

**TEL-12.** Before it configures, `QuickMCP` sets these defaults, each only when the
variable is unset or empty:

| Variable | Default | Why |
|---|---|---|
| `OTEL_SERVICE_NAME` | the name `QuickMCP` was built with | traces and metrics are named after the server |
| `OTEL_EXPORTER_OTLP_PROTOCOL` | `http/protobuf` | the extra carries the HTTP exporter, not gRPC |
| `OTEL_LOGS_EXPORTER` | `none` | logs go where the server already sends them |
| `OTEL_PYTHON_LOG_CORRELATION` | `true` | log records carry the trace they were written in (TEL-15) |

`tags` are added to `OTEL_RESOURCE_ATTRIBUTES`, and so are `k8s.namespace.name` and `k8s.pod.name`
from `POD_NAMESPACE` and `POD_NAME` when they're set (TEL-9). A key already there wins. Profiles and
traces from one pod can then be joined. A tag's key is stripped of surrounding spaces, and a tag whose
key is blank or holds `,` or `=` is left off traces, with a warning: the variable can't carry it. A
value arrives as given, spaces and commas included.

**TEL-13.** An OpenTelemetry provider that's already set, by `opentelemetry-instrument` or by the
server, is kept. With a tracer provider set, `QuickMCP` doesn't configure OpenTelemetry a second
time: a meter provider nobody set stays unset, and the call metrics (TEL-16) record nowhere until
the server sets one. With a meter or logger provider set and no tracer provider, it configures the
rest, and builds no second exporter for the ones it keeps. It still adds the span processor (TEL-14)
to the tracer provider when that provider is the SDK's, and the call metrics record to the global
meter provider, whoever set it. When the signals stop, only the providers `QuickMCP` set are shut
down: one that was already set keeps running, and the span processor goes quiet. Logging
instrumentation that's already on is kept, and stopping removes only what `QuickMCP` added.

**TEL-14.** With profiles on as well, `pyroscope-otel`'s span processor is added to the
tracer provider, so a profile carries the id of the request span it was sampled in, and a trace backend
opens a span's profile. The link is exact while calls don't overlap. The processor labels the thread,
and an async server runs overlapping calls on one, so samples taken during an overlap can carry another
call's span. Work in a worker thread carries none. If the processor can't be added, or fails later, it
logs once, by the error's type, and the server serves without it.

**TEL-15.** Log records written inside a span carry `otelTraceID` and `otelSpanID`,
through OpenTelemetry's logging instrumentation. Records are exported over OTLP only when
`OTEL_LOGS_EXPORTER` says so. Turning `otel` on doesn't change a server's logging: `QuickMCP` records
root's handlers and level before it configures OpenTelemetry or instruments logging, and restores
both after, so root's handlers, their formats and its level stay as the server set them, and records
only gain the correlation fields. The one exception is an `OTEL_LOGS_EXPORTER` that exports records:
OpenTelemetry's handler then stays on root. On a root the server left bare it is the only handler,
so warnings reach only the collector, and Python's `lastResort` no longer prints them.

**TEL-16.** With `otel` on, `QuickMCP` adds FastMCP's `UsageMiddleware` first in the
server's middleware, ahead of everything that can answer a request, with `user_id="omit"`. Every tool
call and prompt render is then recorded on `mcp.server.operation.duration`, named and labelled by the
OpenTelemetry MCP conventions. Unknown component names are left off, so the series stay bounded.
Because it runs first, it records each request as the client sent it. That includes requests a
server's own middleware rewrites further in, such as an address it strips a prefix from, and requests
that middleware refuses.

**TEL-17.** Metrics leave the server as `OTEL_METRICS_EXPORTER` says when `QuickMCP` configures the
meter provider (TEL-13): pushed over OTLP by default, or served for scraping on a port of their own
with `prometheus`. `QuickMCP` adds no route to the server. A server's own instruments, from
OpenTelemetry's global meter provider, leave the same way.

**TEL-18.** *(proposed)* A log line the server writes inside a span shows the trace id and span id in
its own text, whatever format the server's handlers use, so a backend that reads only the line (Loki
from stdout) joins it to its trace. Outside a span, a line is unchanged. It builds on TEL-15's record
fields, which stay.

**TEL-19.** *(proposed)* A failed push to Pyroscope is logged once, as a warning naming the kind of
error, until a push succeeds again. The recovery is logged once at info. Neither line shows the
address's credentials. A server whose Pyroscope is down at boot says so within the first push, not
only at exit.

**TEL-20.** At start, the telemetry component logs one info line on `kubed.mcp.telemetry` naming
the signals this start began and where each one goes, after the config's boot line and before the
server's components start (CMP-3):

```
telemetry: profiles → pyroscope.example.com:4040; otel → traces otlp, metrics otlp, logs none
```

- Each signal that started is one part, and a signal that didn't start, or is off, has none.
- Profiles go to the host of the `profiles` address, with its port, and never its userinfo, path or
  query. An address without `://` is read as `//<address>`, so `user:pw@pyroscope:4040` shows
  `pyroscope:4040`, and an IPv6 host is in brackets.
- Userinfo ends at the address's last `@`, so a password holding an unencoded `/` never shows:
  `http://admin:4321/x@host:4040` shows `host:4040`. An `@` after a `?` or `#` shows
  `an address with no host`: the text before it may be a password holding an unencoded `?`, and
  the text after it is the query's.
- A host shows only when it is an IP address, or is shaped as a hostname (letters, digits, dots,
  hyphens and underscores, starting and ending with a letter, digit or underscore) and the address
  has a scheme, a valid port or a dot in the host, so a Compose service's `pyro_scope:4040` shows.
  A port that doesn't parse is left off. Any other address shows `an address with no host`, so a
  bare token never prints.
- OpenTelemetry's exporters are `OTEL_TRACES_EXPORTER`, `OTEL_METRICS_EXPORTER` and
  `OTEL_LOGS_EXPORTER` as set once TEL-12's defaults apply, trimmed, and one that's unset or empty
  shows `otlp`, or `none` for logs.

If this start began none, because none is on, none could start or another start already owns the
process's signals (TEL-5), it logs `telemetry: off`. The line never shows a credential. Every server
built on `QuickMCP` gets it, with no line of its own.

**TEL-21.** *(proposed)* Call metrics (TEL-16) also record `resources/read`, labelled by the resource
template the read matched, or by the static resource's URI, never by a templated URI's values, so the
series stay bounded.

## Not now

- **eBPF profiling.** It needs a privileged agent on every node, and Dr K ruled that out.
- **Per-call profile labels.** See TEL-10.
- **A collector in front of the backends.** The addresses are config, so a deployment can put one in
  without a change here.
- **MCP instrumentation libraries and observability bootstrap libraries.** FastMCP traces itself
  natively and records its own call metrics, and starting and stopping the signals is this area's own
  job.
- **A metrics route on the server's port.** Metrics are pushed, or scraped from the exporter's own
  port (TEL-17).
- **A user label on metrics.** It adds a series per user and needs a secret salt to hash safely
  (TEL-16). Spans still carry `enduser.id` when the server has auth.
