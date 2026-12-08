# Telemetry: OpenTelemetry, traces and log correlation: plan

> **History.** Shipped in 0.3.0. Plan of record for #14, built in #30 (on #13's base, merged in #25). What it builds is
> in the living spec: [telemetry](../specs/telemetry.md) TEL-11 to TEL-15, with TEL-3, TEL-5, TEL-6,
> TEL-12, TEL-13 and TEL-15 edited. The research and Dr K's rulings are in
> [the design](2026-11-24-telemetry-design.md).
> **Overtaken:** Row 11's handler rule is accepted (Dr K, 2026-11-24), and TEL-15 now states it.
> Since then: `serving` is `server`, `store.url` is `store.engine` beside the `redis` section, and
> the `tasks`, `openapi` and `health` sections are code arguments or `server.openapi` (0.10.0,
> CFG-21). Read the body as history; the spec has the present.
>
> **Do not execute: this plan is history.** Its checkboxes are not kept; the code is the record.

# Telemetry: OpenTelemetry Implementation Plan

**Goal:** With `telemetry.otel` on, a `QuickMCP` server runs OpenTelemetry's standard configuration,
exports FastMCP's spans, links them to its profiles, and puts trace ids on its log records. A server
without `otel` starts, serves and imports exactly as today.

**Architecture:** Everything that touches the OpenTelemetry SDK lives in a new private module,
`kubed/mcp/_otel.py`. `telemetry.py` imports it only when `otel` is on, inside `_start_signals`, so
the import is also the TEL-4 package check. `_Signals` gains an `_Otel` handle beside the profiles
module. It is started after profiles, because the span link needs them, and stopped before them.

**Tech Stack:** Python ≥3.11, FastMCP 4, pydantic 2, `opentelemetry-distro` /
`opentelemetry-instrumentation-logging` 0.66b2, `opentelemetry-sdk` /
`opentelemetry-exporter-otlp-proto-http` 1.45.2, `pyroscope-otel` 1.1.0, `pyroscope-io` ≥1.2.

**Approved** by Dr K on #30 at 06:19, run against FastMCP 4.2.5 with a real `initialize()`, with
changes required. They are folded in below: design rows 11 and 12, and the tasks' tests marked
*(review)*.

**Spec:** [telemetry](../specs/telemetry.md) TEL-11 to TEL-15, and TEL-3 to TEL-6 for the parts this
change edits. This plan is the spec of record for #30: it doesn't add a new spec file. The living spec
is the spec, and Task 6 edits it.

## The design this plan settles

Dr K approved these on #14 (the issue's notes, and his 04:09 comment). Rows marked **new** are mine,
found by reading 0.66b2's source, and Dr K approved them with the plan. Rows 11 and 12 come from his
plan review.

1. **Where it starts.** Inside `_start_signals`, in the same lifespan slot as profiles, before the
   user's lifespan. Profiles start first, then OpenTelemetry. At stop, OpenTelemetry stops first, so
   the root spans' thread tags are gone before `pyroscope.shutdown()`.
2. **Defaults (TEL-12).** `os.environ.setdefault` for the four variables, before anything is
   configured. The distro also uses `setdefault`, so ours win. `tags`, `k8s.namespace.name` and
   `k8s.pod.name` are merged into `OTEL_RESOURCE_ATTRIBUTES`:
   - a key already in the variable wins;
   - `tags` beat the pod's keys;
   - values are percent-encoded.

   A `service.name` inside `OTEL_RESOURCE_ATTRIBUTES` loses to the `OTEL_SERVICE_NAME` default, as
   the spec says.
3. **"Already configured" (TEL-13)** means `opentelemetry.trace.get_tracer_provider()` is not a
   `ProxyTracerProvider`. In that case:
   - `initialize()` isn't called;
   - the span link is still added when the provider is an SDK `TracerProvider`;
   - logging is instrumented when it isn't already.
   - The providers are never shut down by us.
4. **`initialize(swallow_exceptions=False)`**, with the error caught and logged by us.
   **New: that alone does not keep tracebacks out of the log.** At 0.66b2, `_initialize()` calls
   `_logger.exception("Failed to auto initialize OpenTelemetry")` *before* it re-raises. `_load.py`
   does the same for a distro, a configurator or an instrumentor that fails, and for an instrumentor
   it skips on `ImportError`. So for the length of the call, `_otel` puts a filter on the loggers
   `opentelemetry.instrumentation.auto_instrumentation` and
   `opentelemetry.instrumentation.auto_instrumentation._load`. The filter clears `exc_info` and
   `exc_text` and keeps the record. The messages stay, and they name only entry points.
5. **The span link is added only when profiles actually started.** **New: it's wrapped in
   `_ProfileLink`.** That's our own `SpanProcessor`, which delegates to `PyroscopeSpanProcessor`
   until it's closed, and never raises. The SDK's `TracerProvider` can't remove a processor, and it
   doesn't catch an exception from `on_start`. Without the wrapper, a provider that isn't ours would
   keep calling `pyroscope.add_thread_tag` after profiles stopped. If that raised, every tool call
   would fail (TEL-6).
6. **Stop (TEL-5, Dr K's choice (a)).** At stop, `_Otel` does three things:
   - it closes the link;
   - it uninstruments logging, only if it was the one to instrument it;
   - if it ran `initialize()`, it shuts down the tracer, meter and logger providers and sets
     `_otel._stopped = True`.

   After that, a later `QuickMCP` with `otel` on logs one warning, that OpenTelemetry runs once per
   process, and serves without it. Other instrumentors that `initialize()` loaded are left
   instrumented.
7. **Hardening 1.** Every telemetry failure log, the existing ones included, gives the exception's type
   name only: no message, no `exc_info`, no traceback. Tests check the whole record. Credentials are
   not split into `basic_auth_*`.
8. **Hardening 2.** `lint.yml`'s `deps` job installs `.[telemetry]`.
9. **Settings (from selenium-flow#199).**
   - Every `TelemetrySettings` field gets a `Field(description=...)`: one sentence, at most 100
     characters, ending in a full stop.
   - `model_config = ConfigDict(extra="forbid")`.
10. **Packages.** These go into the `telemetry` extra:
    - `opentelemetry-distro`, `opentelemetry-sdk` (`_otel` imports it directly),
      `opentelemetry-exporter-otlp-proto-http`, `opentelemetry-instrumentation-logging` and
      `pyroscope-otel`;
    - not `opentelemetry-distro[otlp]`, which pulls in gRPC.

    PKG-22 keeps *(proposed)* until #15.
11. **Telemetry doesn't change a server's logging (Dr K's 06:19 ruling).** In a process whose root
    logger has no handlers, the logging instrumentor's `basicConfig` adds a stderr `StreamHandler`
    in OpenTelemetry's format and drops root from WARNING to INFO, and uninstrumenting undoes
    neither. So `_otel` records root's handlers and level before `initialize()` (or before
    `instrument()` on the configured path) and restores both after it. Only the correlation fields
    on records stay. **Mine, accepted by Dr K on 2026-11-24:** an OpenTelemetry `LoggingHandler`
    added during the call is kept only while `OTEL_LOGS_EXPORTER` isn't `none`, because TEL-15
    promises records go out over OTLP when it says so, and that handler is how they do. Under `none`
    it's removed like the rest: kept, it drops every record and stops `logging.lastResort` from
    printing a bare root's warnings (found in Task 3's review). At 0.66b2 the handler is the
    instrumentation's own, `opentelemetry.instrumentation.logging.handler.LoggingHandler`, so both
    it and the SDK's count.
12. **A bounded stop.** `stop()` runs synchronously in the lifespan, before `container.aclose()`.
    Against a collector that's down, the batch span processor and the meter's shutdown can block about
    40 s. `MeterProvider.shutdown` takes `timeout_millis`. `TracerProvider.shutdown()` and
    `LoggerProvider.shutdown()` take none at 1.45.2 (the batch processor's own 30 s default isn't
    passed through), so each runs in a daemon thread joined for at most `_SHUTDOWN_SECONDS = 5`. One
    that overruns is logged, `"OpenTelemetry did not stop in time: %s"` with `tracer`, `meter` or
    `logger`, and left behind.

## Global Constraints

- Python floor `>=3.11`. Every module starts with `from __future__ import annotations`.
- `kubed/` has no `__init__.py`. Don't add one.
- With `otel` off, or no `telemetry` at all, nothing from `opentelemetry.sdk`,
  `opentelemetry.instrumentation` or `pyroscope.otel` is imported. Importing `kubed.mcp` imports
  neither `kubed.mcp._otel` nor `pyroscope`.
- Telemetry never stops a server from serving (TEL-6). No code path in `telemetry.py` or `_otel.py`
  raises into the lifespan, a span or a log call.
- A failure log names the exception's type only: `log.error("<what failed>: %s", type(error).__name__)`.
  Never `log.exception`, `exc_info` or `str(error)`. Each such `except Exception` carries
  `# noqa: BLE001  # TEL-6: logged by type only, never its text`, because ruff's BLE001 accepts only
  `log.exception` or `exc_info=True` as "logged".
- The extra's floors are the versions tested: `opentelemetry-distro>=0.66b2,<1`,
  `opentelemetry-sdk>=1.45.2,<2`, `opentelemetry-instrumentation-logging>=0.66b2,<1`,
  `opentelemetry-exporter-otlp-proto-http>=1.45.2,<2`, `pyroscope-otel>=1.1,<2`.
- `tests/` reaches no network. Every subprocess that runs the real `initialize()` sets
  `OTEL_METRICS_EXPORTER=none` and `OTEL_TRACES_EXPORTER=console`.
- **Span assertions filter on `SpanKind.SERVER`** *(review)*. In-process, one `tools/call ping` gives
  a `SERVER` span and a `CLIENT` span, plus `server/discover`, `tools/list` and `MCP send …`. The
  `SERVER` span isn't a root there: the client's local span is its parent. In the console exporter's
  JSON the kind reads `"SpanKind.SERVER"`.
- **No stray real `initialize()` in-process** *(review)*. An autouse fixture patches
  `kubed.mcp._otel.initialize` with a recorder, and fails the test in teardown if it was called,
  unless the test opts in with `@pytest.mark.real_initialize` (registered in `pyproject.toml`). A
  call that raised inside `start` would otherwise be caught and logged, and the test would pass.
- The logging instrumentor wraps `logging.basicConfig`, `dictConfig` and `fileConfig` and never
  restores them. That's harmless: no test asserts on them.
- The checks, as CI runs them: `pip install '.[test,tasks]'`, then `ruff check .`,
  `ruff format --check .` and `pytest`. A workflow change is also checked with `zizmor .github/workflows`.
- No real name, email or homelab hostname anywhere. Test addresses use `example.com`.

## Review Focus

1. **Telemetry doesn't change a server's logging** (design row 11). A server that configured logging
   keeps its handler, its formatter and its level. One that configured none still has no handler and
   WARNING after `initialize()`, though the instrumentor's `basicConfig` ran. Pinned in Task 3: the
   `bare` subprocess, and in Task 4:
   `test_log_records_carry_the_trace_and_the_servers_format_survives`.
2. **A tag value with a comma, an `=` or a space** reaches the span's resource intact, not split into
   other attributes. Pinned in Task 3: `test_resource_attributes_merge_and_encode` and the console
   subprocess.
3. **A provider that isn't ours, still serving after our profiles stopped,** must not call pyroscope,
   and must not fail a span. Pinned in Task 5: `test_the_link_goes_quiet_when_the_signals_stop`.
4. **`initialize()` failing on a secret-bearing error.** No traceback, and no secret, in any record
   from any logger. Pinned in Task 3: `test_a_failed_configure_logs_no_traceback_from_any_logger`.
5. **A second `QuickMCP` in the process after the first has stopped** serves, logs one warning, and
   neither configures nor touches the dead providers. Pinned in Task 3: the console subprocess, and
   `test_otel_after_the_owner_stopped_is_one_warning`.
6. **A stop against a dead collector** returns in seconds, so `container.aclose()` still runs. Pinned
   in Task 3: `test_a_provider_that_hangs_on_shutdown_is_left_behind`.
7. **A renamed root span** leaves no stale `span_name` tag on the thread. Pinned in Task 5:
   `test_a_renamed_span_leaves_no_tag_behind`.

---

### Task 1: `TelemetrySettings` describes its fields and forbids unknown keys

**Files:**
- Modify: `kubed/mcp/telemetry.py` (`TelemetrySettings`, and the module docstring's "OpenTelemetry later")
- Test: `tests/test_telemetry.py`

**Interfaces:**
- Produces: `TelemetrySettings` with `model_config = ConfigDict(extra="forbid")` and these descriptions, verbatim:
  - `profiles`: `"Pyroscope server address; setting it turns profiles on."`
  - `profile_cpu`: `"Sample CPU while profiles are on."`
  - `profile_memory`: `"Sample allocations while profiles are on."`
  - `otel`: `"Run OpenTelemetry, configured by the standard OTEL_* variables."`
  - `tags`: `"Labels on every profile, and resource attributes on every trace and metric."`

- [ ] **Step 1: Write the failing tests**

```python
def test_every_setting_is_described_in_one_short_sentence() -> None:
    for name, field in TelemetrySettings.model_fields.items():
        assert field.description, name
        assert len(field.description) <= 100, name
        assert field.description.endswith("."), name

def test_a_typo_in_the_section_stops_the_boot() -> None:
    with pytest.raises(ValidationError, match="profile_cpus"):
        TelemetrySettings.model_validate({"profile_cpus": False})

def test_a_server_can_subclass_the_section() -> None:
    class Section(TelemetrySettings):
        exporter_port: int = 9464
    assert Section(exporter_port=1).exporter_port == 1
    with pytest.raises(ValidationError):
        Section.model_validate({"tag": {}})
```

- [ ] **Step 2: Run them to see them fail:** `pytest tests/test_telemetry.py -k "described or typo or subclass" -v`. Expected: FAIL (no descriptions; the typo is accepted).
- [ ] **Step 3: Implement.** Add `ConfigDict` to the pydantic import. Rewrite the class docstring
  so it no longer says nothing reads `otel`.
- [ ] **Step 4: Run** `pytest tests/test_telemetry.py -v`, `ruff check .` and `ruff format --check .`. Expected: all pass.
- [ ] **Step 5: Commit.** `feat(telemetry): describe every setting and refuse unknown keys`

### Task 2: Failure logs name the exception's type only

**Files:**
- Modify: `kubed/mcp/telemetry.py`. That's every `log.exception` in `_Signals.stop`, `_start_signals`
  and `_start_profiles`, and the `except` clauses around them.
- Test: `tests/test_telemetry.py`

**Interfaces:**
- Produces: the test helper `assert_safe(records: list[logging.LogRecord], secret: str) -> None` in
  `tests/test_telemetry.py`. Tasks 3 to 5 use it. It asserts, for every record:
  - `record.exc_info is None` and `record.exc_text is None`;
  - `secret not in logging.Formatter("%(message)s").format(record)`.
- The messages, verbatim, each followed by `": %s"` and the type name:
  - `"Telemetry did not start; serving without it"`;
  - `"Profiles did not start; serving without them"`;
  - `"Profiles did not stop cleanly"`.

- [ ] **Step 1: Write the failing tests.**
  - Change these four tests so each raises with the secret in the exception's text and calls
    `assert_safe(records, "s3cret")`:
    - `test_a_profiler_that_fails_to_start_is_logged_and_the_server_serves`
      (`RuntimeError("agent refused at https://user:s3cret@pyroscope.example.com")`);
    - `test_a_profiler_that_fails_to_stop_still_closes_the_container`;
    - `test_a_module_missing_inside_configure_is_a_failed_start_not_a_missing_package`;
    - `test_a_section_missing_an_attribute_is_a_logged_error_and_the_server_serves`. Here the
      secret goes in the `profiles` address.
  - Add `assert "RuntimeError" in records[0].getMessage()` where a `RuntimeError` is raised.
- [ ] **Step 2: Run** `pytest tests/test_telemetry.py -v`. Expected: FAIL on `exc_info is None`.
- [ ] **Step 3: Implement.** Use `log.error(msg + ": %s", type(error).__name__)` with the
  Global Constraints' `noqa`. The missing-package warning and the "already runs" error are unchanged.
- [ ] **Step 4: Run** `pytest tests/test_telemetry.py -v`, `ruff check .` and `ruff format --check .`. Expected: all pass, and no unused `noqa` (RUF100).
- [ ] **Step 5: Commit.** `fix(telemetry): log a failure by its type, never its text or traceback`

### Task 3: OpenTelemetry's standard configuration, its defaults, and its stop

**Files:**
- Modify: `pyproject.toml`. Add the five packages to the `telemetry` extra, with a comment on the
  floors (Global Constraints), and register the `real_initialize` marker.
- Modify: `.github/workflows/lint.yml`:
  - the `deps` job runs `pip install --editable '.[telemetry]'`;
  - its comment says the extra is audited because the servers' images ship it, and the test extra
    still isn't.
- Create: `kubed/mcp/_otel.py`
- Modify: `kubed/mcp/telemetry.py` (`_Signals`, `_start_signals`)
- Create: `tests/otel_child.py`. It's a script, not collected. The test runs it as
  `sys.executable -I tests/otel_child.py <mode>`.
- Test: `tests/test_telemetry.py`

**Interfaces:**
- Produces, in `kubed/mcp/_otel.py`. At module top it imports `opentelemetry.trace`,
  `opentelemetry.sdk.trace`, `opentelemetry.instrumentation.logging.LoggingInstrumentor` and
  `opentelemetry.instrumentation.auto_instrumentation.initialize`. `pyroscope.otel` is imported only
  in Task 5's link.
  - `_stopped: bool = False`. Set once our providers have shut down.
  - `_resource_attributes(existing: str, tags: Mapping[str, str]) -> str`. It parses `existing`
    (`k=v` pairs joined by `,`) and adds `k8s.namespace.name` / `k8s.pod.name` from `POD_NAMESPACE`
    / `POD_NAME` when they're non-empty. Then `tags` override those, and then `existing`'s keys
    override everything. Values are written with `urllib.parse.quote(value, safe="")`, and
    `existing`'s pairs are kept as they were written.
  - `_set_defaults(name: str, tags: Mapping[str, str]) -> None` applies `setdefault` for:
    - `OTEL_SERVICE_NAME=name`;
    - `OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf`;
    - `OTEL_LOGS_EXPORTER=none`;
    - `OTEL_PYTHON_LOG_CORRELATION=true`.

    It then sets `OTEL_RESOURCE_ATTRIBUTES` to `_resource_attributes(...)`, unless the result is empty.
  - `_sdk_configured() -> bool`: the global tracer provider isn't a `ProxyTracerProvider`.
  - `_without_tracebacks() -> ContextManager[None]`. That's the filter from design row 4.
  - `_logging_kept() -> ContextManager[None]` *(review)*. That's design row 11. On entry it records
    `list(root.handlers)` and `root.level`. On exit, even on error, root's level is put back, and
    root's handlers become the recorded ones plus any added meanwhile that are an
    `opentelemetry.sdk._logs.LoggingHandler`. `start` wraps `initialize()` in it.
  - `_SHUTDOWN_SECONDS = 5`, and `_shutdown(kind: str, provider: object) -> None` *(review)*. That's
    design row 12. The meter provider gets `shutdown(timeout_millis=_SHUTDOWN_SECONDS * 1000)`. The
    tracer and logger providers' `shutdown()` runs in a daemon `threading.Thread`, joined for
    `_SHUTDOWN_SECONDS`. A thread still alive is logged as a warning,
    `"OpenTelemetry did not stop in time: %s"` with `kind`. A failure inside the thread is logged by
    type, as below.
  - `class _Otel` with `__init__(self, *, owned: bool, logging_instrumented: bool, link: _ProfileLink | None = None)`
    and `stop(self) -> None`, which never raises. Task 5 defines `_ProfileLink`. Until then, annotate
    `link` as `object | None`, or ruff's F821 fails. The order is: close `link`, uninstrument logging if
    `logging_instrumented`, then, if `owned`, `_shutdown` each global tracer, meter and logger provider
    that has `shutdown`, each in its own `try`, and set `_stopped = True`. A failure is logged as
    `"OpenTelemetry did not stop cleanly: %s"`.
  - `start(name: str, settings: Telemetry, profiles: ModuleType | None) -> _Otel | None`, which
    never raises.
    - If `_stopped`, it logs a warning, `"OpenTelemetry runs once per process, and it has stopped:
      serving without it"`, and returns `None`.
    - Otherwise it calls `_set_defaults`, then takes one of two paths:
      - `_sdk_configured()` → Task 4's path;
      - otherwise it notes whether logging is instrumented, then runs
        `with _logging_kept(), _without_tracebacks(): initialize(swallow_exceptions=False)`. It returns
        `_Otel(owned=True, logging_instrumented=<it is now and wasn't before>)`.
    - If `initialize` raises, it logs `"OpenTelemetry did not start; serving without it: %s"`. If
      `_sdk_configured()` is now true, it shuts those providers down and sets `_stopped`. It then
      returns `None`.
- `telemetry.py`:
  - `_Signals.__init__(self, profiles: ModuleType | None, otel: object | None = None)`. `stop()`
    stops `otel` first, then profiles, then frees `_running`.
  - `_start_signals` starts profiles, then `_start_otel(name, settings, profiles)`, when
    `settings.otel`. It returns a `_Signals` when either one started.
  - `_start_otel(name, settings, profiles) -> object | None` does `from . import _otel` inside a
    `try`:
    - a `ModuleNotFoundError` whose `name` starts with `"opentelemetry"` logs one warning,
      `"OpenTelemetry is on, but its packages are not installed: install kubed-mcp[telemetry]"`;
    - any other failure is a type-only error.

- [ ] **Step 1: Write the failing tests**

```python
def test_resource_attributes_merge_and_encode(monkeypatch) -> None:
    from kubed.mcp._otel import _resource_attributes
    monkeypatch.setenv("POD_NAMESPACE", "tools")
    monkeypatch.setenv("POD_NAME", "sf-0")
    merged = _resource_attributes("team=preset", {"team": "a", "tier": "x y,z", "k8s.pod.name": "pinned"})
    pairs = dict(p.split("=", 1) for p in merged.split(","))
    assert pairs == {"team": "preset", "k8s.namespace.name": "tools", "k8s.pod.name": "pinned", "tier": "x%20y%2Cz"}

def test_defaults_fill_only_what_is_unset(monkeypatch) -> None:  # (review)
    from kubed.mcp._otel import _set_defaults
    defaults = {
        "OTEL_SERVICE_NAME": "named",
        "OTEL_EXPORTER_OTLP_PROTOCOL": "http/protobuf",
        "OTEL_LOGS_EXPORTER": "none",
        "OTEL_PYTHON_LOG_CORRELATION": "true",
    }
    for variable in defaults:
        monkeypatch.delenv(variable, raising=False)
    _set_defaults("named", {})
    assert {v: os.environ[v] for v in defaults} == defaults
    preset = {"OTEL_SERVICE_NAME": "mine", "OTEL_EXPORTER_OTLP_PROTOCOL": "grpc",
              "OTEL_LOGS_EXPORTER": "otlp", "OTEL_PYTHON_LOG_CORRELATION": "false"}
    for variable, value in preset.items():
        monkeypatch.setenv(variable, value)
    _set_defaults("named", {})
    assert {v: os.environ[v] for v in defaults} == preset

def test_the_real_configuration_exports_a_named_tagged_span() -> None:
    # tests/otel_child.py console: two servers in turn, the first with otel on.
    # Child env: OTEL_* cleared, then OTEL_TRACES_EXPORTER=console, OTEL_METRICS_EXPORTER=none,
    # POD_NAMESPACE=tools, POD_NAME=sf-0, OTEL_RESOURCE_ATTRIBUTES=team=preset;
    # settings TelemetrySettings(otel=True, tags={"team": "a", "tier": "x y,z"}), name "traced".
    # Its tools: ping, and log, which writes logging.getLogger("tests.tool").warning("inside")
    # through the child's handler, Formatter("%(message)s trace=%(otelTraceID)s").
    server = [o for o in _json_objects(out.stdout) if o.get("kind") == "SpanKind.SERVER"]  # (review)
    assert sorted(o["name"] for o in server) == ["tools/call log", "tools/call ping"]
    attributes = server[0]["resource"]["attributes"]
    assert attributes["service.name"] == "traced"
    assert (attributes["team"], attributes["tier"]) == ("preset", "x y,z")
    assert (attributes["k8s.namespace.name"], attributes["k8s.pod.name"]) == ("tools", "sf-0")
    # TEL-15 on the initialize() path (review): the record carries the server span's trace
    log_span = next(o for o in server if o["name"] == "tools/call log")
    assert f"inside trace={log_span['context']['trace_id'].removeprefix('0x')}" in out.stderr
    # the second server, otel on after the first stopped: served, and said why not
    assert "second served pong" in out.stderr
    assert out.stderr.count("OpenTelemetry runs once per process") == 1

def test_otel_leaves_a_bare_root_logger_bare() -> None:  # (review: Dr K's logging ruling)
    # tests/otel_child.py bare: no basicConfig. otel on; inside the log tool, and again after the
    # server stopped, the child prints json {"handlers": [type names on root], "level": root.level}
    # to stdout, each on a line starting "root=".
    for line in (l for l in out.stdout.splitlines() if l.startswith("root=")):
        seen = json.loads(line.removeprefix("root="))
        assert [h for h in seen["handlers"] if h != "LoggingHandler"] == []
        assert seen["level"] == logging.WARNING

def test_otel_off_imports_no_sdk() -> None:
    # tests/otel_child.py off: no telemetry, TelemetrySettings(), and TelemetrySettings(otel=False, tags=...),
    # each served and pinged; the child prints the json list of loaded modules starting with
    # opentelemetry.sdk, opentelemetry.instrumentation, pyroscope.otel or kubed.mcp._otel.
    assert json.loads(out.stdout.strip().splitlines()[-1]) == []

async def test_a_failed_configure_logs_no_traceback_from_any_logger(monkeypatch, caplog) -> None:
    # force the initialize() path in-process: _sdk_configured -> False; the distro's configure
    # raises RuntimeError("https://user:s3cret@otlp.example.com"), via auto_instrumentation._load_distro.
    ...  # ping still answers "pong"
    assert_safe(caplog.records, "s3cret")
    assert "s3cret" not in caplog.text
    ours = [r for r in caplog.records if r.name == "kubed.mcp.telemetry" or r.name.startswith("kubed.mcp._otel")]
    assert [r.levelno for r in ours] == [logging.ERROR]
    assert "RuntimeError" in ours[0].getMessage()

async def test_otel_missing_is_one_warning_and_the_server_serves(monkeypatch, caplog) -> None:
    # sys.modules["opentelemetry.sdk.trace"] = None; drop kubed.mcp._otel from sys.modules and
    # delattr(kubed.mcp, "_otel", raising=False), so the import runs again
    ...  # ping answers "pong"
    records = [r for r in caplog.records if r.name == "kubed.mcp.telemetry"]
    assert [r.levelno for r in records] == [logging.WARNING]
    assert "kubed-mcp[telemetry]" in records[0].getMessage()

async def test_otel_after_the_owner_stopped_is_one_warning(monkeypatch, caplog) -> None:
    # kubed.mcp._otel._stopped = True; the autouse guard fails the test if initialize is called
    ...  # ping answers "pong"; one WARNING naming "once per process"

def test_a_provider_that_hangs_on_shutdown_is_left_behind(monkeypatch, caplog) -> None:  # (review)
    # _SHUTDOWN_SECONDS -> 0.1; a tracer provider whose shutdown() waits on a threading.Event the
    # test sets afterwards. _Otel(owned=True, logging_instrumented=False).stop() returns within 2 s,
    # logs one WARNING "OpenTelemetry did not stop in time: tracer", and sets _stopped.
    # A meter provider fake records the timeout_millis it was given: 100.

def test_every_package_the_extra_names_is_installed() -> None:
    # CI installs the extra, so there these must import: initialize takes swallow_exceptions,
    # pyroscope.otel.PyroscopeSpanProcessor subclasses opentelemetry.sdk.trace.SpanProcessor, and
    # pyroscope.add_thread_tag / remove_thread_tag take (key, value). Real imports, as
    # test_every_keyword_passed_is_one_configure_takes does (importorskip off CI).
```

  - `_json_objects(text: str) -> list[dict]` is a test helper. It walks the text with
    `json.JSONDecoder().raw_decode`, because the console exporter writes one pretty-printed object
    per span.
  - In `console` and `off` modes the child configures
    `logging.basicConfig(stream=sys.stderr, format="%(message)s trace=%(otelTraceID)s")`, with a
    record factory default of `otelTraceID="-"` so lines written outside the instrumentation still
    format. `bare` configures nothing. It runs each server with `async with Client(mcp.server)` and
    writes its own lines to stderr.
  - The subprocess tests use `timeout=60`.
  - The autouse `_no_stray_initialize` fixture is the Global Constraints' guard. Its opt-in is
    `@pytest.mark.real_initialize`, which `test_a_failed_configure_logs_no_traceback_from_any_logger`
    carries.
  - The autouse `_clean` fixture now restores `os.environ` whole, as a snapshot it puts back,
    because `_set_defaults` writes to it directly. It also resets
    `kubed.mcp._otel._stopped` when that module is loaded.

- [ ] **Step 2: Run them to see them fail:** `pip install -e '.[test,tasks]'` (it now pulls the new extra), then `pytest tests/test_telemetry.py -v`. Expected: the new tests FAIL (`kubed.mcp._otel` missing).
- [ ] **Step 3: Implement** `pyproject.toml`, `lint.yml`, `_otel.py` and the `telemetry.py` wiring, as the Interfaces say.
- [ ] **Step 4: Run** `pytest -v`, `ruff check .`, `ruff format --check .` and `zizmor .github/workflows`. Expected: all pass, and the subprocess tests make no network call.
- [ ] **Step 5: Commit.** `feat(telemetry): run OpenTelemetry's standard configuration when otel is on`

### Task 4: An SDK that's already configured is kept, and log records carry the trace

**Files:**
- Modify: `kubed/mcp/_otel.py` (`start`'s configured path)
- Test: `tests/test_telemetry.py`

**Interfaces:**
- Consumes: `_Otel`, `_sdk_configured`, `_set_defaults` (Task 3).
- Produces: `start`'s configured path. It doesn't call `initialize`. If
  `LoggingInstrumentor().is_instrumented_by_opentelemetry` is false, it calls
  `LoggingInstrumentor().instrument()` inside `_logging_kept()` *(review)*, which reads the
  `OTEL_PYTHON_LOG_CORRELATION` default. It returns `_Otel(owned=False, logging_instrumented=<we did>)`.
- Test fixture `traced` (session-scoped):
  - an SDK `TracerProvider(resource=Resource.create({"service.name": "preset"}))` with a
    `SimpleSpanProcessor(InMemorySpanExporter())`, set once with `trace.set_tracer_provider`;
  - it then asserts `trace.get_tracer_provider() is provider` *(review)*, because
    `set_tracer_provider` only warns when one was set before;
  - it yields `(provider, exporter)`, and in teardown uninstruments `LoggingInstrumentor` if a test
    left it instrumented *(review)*;
  - a function fixture `spans` clears the exporter and returns it.
- `server_spans(spans)`, a test helper *(review)*: the names of the finished spans whose `kind` is
  `SpanKind.SERVER`.

- [ ] **Step 1: Write the failing tests**

```python
async def test_a_configured_sdk_keeps_its_providers(traced, spans, monkeypatch) -> None:
    provider, _ = traced
    monkeypatch.setattr(kubed.mcp._otel, "initialize", fail_if_called)
    async with Client(served("kept", TelemetrySettings(otel=True)).server) as client:
        assert (await client.call_tool("ping", {})).data == "pong"
    assert trace.get_tracer_provider() is provider
    assert server_spans(spans) == ["tools/call ping"]  # (review)
    with provider.get_tracer("t").start_as_current_span("after"):
        pass
    assert "after" in [s.name for s in spans.get_finished_spans()]  # never shut down
    assert kubed.mcp._otel._stopped is False

async def test_log_records_carry_the_trace_and_the_servers_format_survives(traced, spans) -> None:
    # A Keep(logging.Handler) collecting records, with Formatter("%(levelname)s|%(message)s"),
    # added to root before the server starts; the tool logs logging.getLogger("tests.tool").warning("inside").
    factory = logging.getLogRecordFactory()
    ...  # serve, call the logging tool
    span = next(s for s in spans.get_finished_spans()
                if s.kind is SpanKind.SERVER and s.name == "tools/call log")  # (review)
    record = next(r for r in keep.records if r.getMessage() == "inside")
    assert record.otelTraceID == format(span.context.trace_id, "032x")
    assert record.otelSpanID != "0"
    assert keep in logging.getLogger().handlers
    assert keep.formatter is formatter and formatter._fmt == "%(levelname)s|%(message)s"
    assert logging.getLogger().level == level_before  # (review: design row 11)
    assert logging.getLogRecordFactory() is factory  # uninstrumented at stop
```

  Under pytest root always has capture handlers, so the instrumentor's `basicConfig` is a no-op
  here. The bare root is pinned only by Task 3's `bare` subprocess.

- [ ] **Step 2: Run them to see them fail:** `pytest tests/test_telemetry.py -k "configured_sdk or log_records" -v`. Expected: FAIL (`initialize` called, or no `otelTraceID`).
- [ ] **Step 3: Implement** the configured path.
- [ ] **Step 4: Run** `pytest -v`, `ruff check .` and `ruff format --check .`. Expected: all pass, and the whole suite stays green with the session provider set, whatever the test order.
- [ ] **Step 5: Commit.** `feat(telemetry): keep a configured OpenTelemetry SDK and correlate log records`

### Task 5: Spans link to profiles while the signals run

**Files:**
- Modify: `kubed/mcp/_otel.py` (`_ProfileLink`, and `start` on both paths)
- Test: `tests/test_telemetry.py`

**Interfaces:**
- Consumes: `start`'s `profiles` argument (Task 3), and the `traced` / `spans` fixtures (Task 4).
- Produces:
  - `class _ProfileLink(opentelemetry.sdk.trace.SpanProcessor)`:
    - `__init__(self, inner: SpanProcessor)`;
    - `on_start` / `on_end` delegate while it's open and never raise; the first failure is logged
      once, by type, as `"Span profiles failed: %s"`;
    - *(review)* a renamed span: FastMCP's span starts as `tools/call` and is renamed later, and
      `PyroscopeSpanProcessor.on_end` removes the `span_name` tag by the span's *current* name, so
      the `tools/call` tag it added stays on the thread. `on_start` stores the name it started with,
      by span id. `on_end`, after delegating, calls
      `pyroscope.remove_thread_tag("span_name", <the start name>)` when the two differ, and drops
      the entry. An entry is dropped at `close()` too;
    - `shutdown()` returns `None`, and `force_flush(timeout_millis=30000)` returns `True`;
    - `close()` stops delegating.
  - `_link_profiles(provider: object) -> _ProfileLink | None`. It acts only when `profiles` is not
    `None` and `provider` is an SDK `TracerProvider`. It imports `PyroscopeSpanProcessor` from
    `pyroscope.otel`:
    - a `ModuleNotFoundError` for `pyroscope.otel` or `pyroscope_otel` is one warning,
      `"Span profiles are on, but pyroscope-otel is not installed: install kubed-mcp[telemetry]"`,
      and OpenTelemetry runs without the link.
    - Otherwise it calls `provider.add_span_processor(link)`.

    `start` calls it on both paths: on the `initialize()` path after `initialize()`, with the new
    global provider. It passes the result to `_Otel(link=...)`.

- [ ] **Step 1: Write the failing tests.** The fixture `span_profiles` adds a fake `pyroscope.otel`
  module to `sys.modules` beside the `pyroscope` fake. Its `PyroscopeSpanProcessor` records
  `("start", span.name)` and `("end", span.name)` in `EVENTS`, only for a root span, by the real
  one's test (`span.parent is None or span.parent.is_remote`) *(review)*. A fake that records every
  span hides that in-process the root is the client's span, not the server's.

```python
async def test_profiles_and_otel_link_each_root_span(pyroscope, span_profiles, traced, spans) -> None:
    settings = TelemetrySettings(profiles=ADDRESS, otel=True)
    async with Client(served("linked", settings).server) as client:
        await client.call_tool("ping", {})
    assert ("start", "tools/call ping") in EVENTS and ("end", "tools/call ping") in EVENTS
    assert EVENTS.index("profiles stopped") > max(i for i, e in enumerate(EVENTS) if isinstance(e, tuple))

async def test_the_link_goes_quiet_when_the_signals_stop(pyroscope, span_profiles, traced, spans) -> None:
    ...  # serve and stop as above, EVENTS.clear(), then a root span on the (foreign) provider
    assert not [e for e in EVENTS if isinstance(e, tuple)]

async def test_a_failing_link_never_fails_a_call(pyroscope, span_profiles, traced, spans, caplog) -> None:
    # the fake processor's on_start raises RuntimeError("s3cret"): ping still answers "pong", twice
    assert_safe(caplog.records, "s3cret")
    assert [r.getMessage() for r in caplog.records if "Span profiles failed" in r.getMessage()] == ["Span profiles failed: RuntimeError"]

async def test_otel_without_profiles_adds_no_link(traced, spans, monkeypatch) -> None:
    monkeypatch.delitem(sys.modules, "pyroscope.otel", raising=False)
    ...  # otel on, profiles off: serve and ping
    assert "pyroscope.otel" not in sys.modules

async def test_pyroscope_otel_missing_is_one_warning(pyroscope, traced, spans, monkeypatch, caplog) -> None:  # (review)
    monkeypatch.setitem(sys.modules, "pyroscope.otel", None)
    ...  # profiles and otel on: serve and ping, which answers "pong"
    warnings = [r for r in caplog.records if r.levelno == logging.WARNING]
    assert [r.getMessage() for r in warnings] == [
        "Span profiles are on, but pyroscope-otel is not installed: install kubed-mcp[telemetry]"]
    assert server_spans(spans) == ["tools/call ping"]

def test_a_renamed_span_leaves_no_tag_behind(pyroscope_tags, traced) -> None:  # (review)
    # the real PyroscopeSpanProcessor inside _ProfileLink, on a provider of the test's own;
    # pyroscope.add_thread_tag / remove_thread_tag patched to keep a live dict of the thread's tags.
    # A root span started as "tools/call", span.update_name("tools/call ping"), then ended.
    assert pyroscope_tags == {}
```

- [ ] **Step 2: Run them to see them fail:** `pytest tests/test_telemetry.py -k "link" -v`. Expected: FAIL (no processor events).
- [ ] **Step 3: Implement** `_ProfileLink` and `_link_profiles`, and pass `link` through `_Otel`.
- [ ] **Step 4: Run** `pytest -v`, `ruff check .` and `ruff format --check .`. Expected: all pass.
- [ ] **Step 5: Commit.** `feat(telemetry): link spans to profiles while both signals run`

### Task 6: The spec, the design's history and the changelog

**Files:**
- Modify (wiki submodule `docs/`):
  - `superpowers/specs/telemetry.md`;
  - `superpowers/plans/2026-11-24-telemetry-design.md` (History header);
  - this plan's History header.
- Modify: `CHANGELOG.md` (`[Unreleased]` → `### Added`)

- [ ] **Step 1: Put the wiki back on #13's spec.** This PR's `docs` pin is `dd166623` (the wiki's
  `master`). `issue-12` pins `9e26f8bd`, which carries #25's spec edits: TEL-1 to TEL-10 without
  *(proposed)*. `master` doesn't have them.
  - In `docs/`, on the wiki branch `issue-14`, merge `9e26f8bd`, keeping both sides and this plan
    file.
  - Run `git -C docs merge-base --is-ancestor 9e26f8bd HEAD`. Expected: exit 0.
  - Then `grep -c '(proposed)' docs/superpowers/specs/telemetry.md`. Expected: 7 (TEL-11 to TEL-17)
    before Step 2.
- [ ] **Step 2: Edit the spec,** in Dr K's words where he gave them.
  - TEL-11 to TEL-15 lose *(proposed)*.
  - **TEL-3** reads: "`kubed.mcp` exports `TelemetrySettings`, a pydantic model with those fields
    and defaults, each described in one sentence. It refuses unknown keys, so a typo inside a
    server's `telemetry` section stops the boot. A server's config embeds it as its `telemetry`
    section, or subclasses it as a section of its own. How the section maps to environment variables
    and flags is the server's own config loading."
  - **TEL-5** gains: "OpenTelemetry's providers can be set only once per process. Once the owner's
    have stopped, a later `QuickMCP` with `otel` on logs that OpenTelemetry runs once per process,
    and serves without it."
  - **TEL-6** reads: "A signal that fails to start logs the error's type, never its text or a
    traceback, and the server serves without it. Telemetry never stops a server from serving."
  - **TEL-13** gains: "When the signals stop, a provider that was already configured keeps running,
    and the span processor goes quiet."
  - **TEL-15** gains *(review: Dr K's ruling)*: "Turning `otel` on doesn't change a server's logging:
    root's handlers, their formats and its level stay as the server set them. Records only gain the
    correlation fields."
  - **TEL-12** reads "unset or empty" where it says "unset", and gains: "A tag whose key holds `,` or
    `=` is left off traces, with a warning: the variable can't carry it." (Task 3's rulings.)
  - **TEL-5** gains as well: "Stopping waits a few seconds at most for each provider, so a collector
    that's down delays a shutdown by seconds, not minutes."
  - PKG-22 and TEL-16 / TEL-17 keep *(proposed)*.
- [ ] **Step 3: Update the design's History header.**
  - Profiles shipped in #25 (TEL-1 to TEL-10). OpenTelemetry and traces shipped in #30 (TEL-11 to
    TEL-15).
  - **Overtaken:** "Open for the builder" is answered in this plan's design rows 1 to 6.
  - Update this plan's History in the same way: "Shipped in #30."
- [ ] **Step 4: Add the CHANGELOG line** under `[Unreleased]` → `### Added`, after the existing telemetry line:
  `- **`telemetry.otel`:** export traces through the standard `OTEL_*` variables, linked to profiles and to log lines.`
- [ ] **Step 5: Verify.**
  - `grep -n 'TEL-1[1-5]\.\*\* \*(proposed)' docs/superpowers/specs/telemetry.md`. Expected: no
    output.
  - `grep -c '(proposed)' docs/superpowers/specs/telemetry.md`. Expected: 2.
  - `pytest` and `ruff check .`. Expected: pass.
- [ ] **Step 6: Commit.** Commit the wiki on its `issue-14` branch, never `master`, and push it.
  Then commit the `docs` pointer bump here, with `CHANGELOG.md`:
  `docs(telemetry): TEL-11 to TEL-15 are built; record TEL-3, TEL-5, TEL-6, TEL-13 and TEL-15`
