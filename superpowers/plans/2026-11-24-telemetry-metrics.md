# Telemetry: call metrics Implementation Plan

> **History.** Written 2026-11-24 for Dr K: the plan of record for the third telemetry piece, TEL-16
> and TEL-17, as the [design](2026-11-24-telemetry-design.md) and its rulings settled them. It also
> edits APP-6 and takes *(proposed)* off TEL-16, TEL-17 and PKG-22. Dr K's review of Task 1 added
> Task 3 (TEL-13: never shut down a provider `QuickMCP` didn't install) and TEL-12's wording. Shipped in
> #32.
> **Overtaken:** nothing yet.

> **For agentic workers:** REQUIRED SUB-SKILL: Use skill://superpowers/subagent-driven-development/SKILL.md (recommended) or skill://superpowers/executing-plans/SKILL.md to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** With `otel` on, every tool call and prompt render is recorded on FastMCP's
`mcp.server.operation.duration`, and metrics leave the server as `OTEL_METRICS_EXPORTER` says.

**Architecture:** `QuickMCP.__init__` asks a new helper, `kubed.mcp.telemetry._call_metrics`, for
FastMCP's `UsageMiddleware(user_id="omit")`. It inserts the middleware at index 0 after `_CallScope`'s
insert, so the call metrics are outermost. There is no export code: `initialize()` from #14 already
builds the global meter provider from `OTEL_METRICS_EXPORTER`. The extra gains the Prometheus
exporter so `prometheus` works, and the wiki records what shipped.

**Tech Stack:** Python 3.11–3.14, FastMCP 4.2 (`fastmcp.server.middleware.usage.UsageMiddleware`),
OpenTelemetry SDK 1.45 / contrib 0.66b2, `opentelemetry-exporter-prometheus`, pytest.

**Spec:** the wiki's [telemetry](../specs/telemetry.md) TEL-16 and TEL-17, [app](../specs/app.md)
APP-6, and [package](../specs/package.md) PKG-22. The rulings are in the
[design](2026-11-24-telemetry-design.md). This plan is the record: no separate spec file.

## The design this settles

- **Where.** `UsageMiddleware` is `mcp.server.middleware[0]` and `_CallScope` is `[1]` when `otel`
  is on. It comes ahead of any `middleware=` option and of later `add_middleware`. It records what
  the client received, including an error from a transient's teardown and the teardown's time (Dr K).
  With `otel` off nothing changes: `_CallScope` stays `[0]`.
- **When.** It is added whenever the section's `otel` is true, even when the extra is missing. In
  that case it records to OpenTelemetry's no-op provider, and #14's TEL-4 warning already covers the
  missing extra. FastMCP builds its meter in `__init__` from the global proxy provider, which rebinds
  once `initialize()` sets the real one in the lifespan. Task 2's child-process test proves that.
- **Never stops a server (TEL-6).** `_call_metrics` never raises. A section without `otel` (an
  `argparse.Namespace` holding only some fields) counts as off and logs nothing, because the
  lifespan's start already logs that section's `AttributeError` once. Any other failure, in the import
  or in the constructor, logs one ERROR naming the error's type only, and the server is built without
  the middleware.
- **Lazy.** `fastmcp.server.middleware.usage` is imported only inside `_call_metrics`, and only
  when `otel` is on.
- **No user label.** `user_id="omit"`, so no salt is needed and no `enduser.*` attribute is ever
  recorded.
- **Export (TEL-17).** No code and no route. `opentelemetry-exporter-prometheus>=0.66b2,<1` goes
  into the extra, which brings in `prometheus_client`, so `OTEL_METRICS_EXPORTER=prometheus` serves
  a scrape port of its own (`localhost:9464` by default). `OTEL_EXPORTER_PROMETHEUS_HOST` belongs to
  the adoption issues (mcp-kb#78, selenium-flow#199), not here.
- **A second `QuickMCP`** in the process adds its own middleware and records its own calls, under
  its own `fastmcp.server.name`.

## Global Constraints

- `from __future__ import annotations` at the top of every module. `kubed/` gets no `__init__.py`.
- Every caught failure logs `type(error).__name__` only, never its text, with the house
  `# noqa: BLE001  # TEL-6: logged by type only, never its text` on a broad `except`.
- The extra's floor for the new package is `opentelemetry-exporter-prometheus>=0.66b2,<1`, the same
  contrib release as `opentelemetry-distro>=0.66b2`.
- No new public name. `_call_metrics` is private, and `kubed.mcp`'s exports don't change.
- `tests/` reach no network. The Prometheus test scrapes `localhost` in a child process.
- Checks, as CI runs them, after `pip install -e .[test,tasks]`: `ruff check .`,
  `ruff format --check .`, and `pytest`.
- Wiki edits are left in the `docs/` checkout. The job commits them on the wiki branch `issue-15`
  and moves the pointer here. No git runs inside `docs/`, and the wiki's `master` is never pushed. Spec text is present tense, with no issue
  numbers and no names but Dr K.
- `.github/` is not touched. The job can't write it (see "Settled by Dr K" in Task 4).

## Review Focus

1. **A section without `otel`**, such as `argparse.Namespace(profiles=...)`, must not raise in
   `__init__`, and must not log a second error beside the lifespan's one `AttributeError`. The
   existing `test_a_section_missing_an_attribute_is_a_logged_error_and_the_server_serves` pins the
   count, and Task 1 adds the order check for it.
2. **`UsageMiddleware` failing to build** (FastMCP changes the constructor, or the import fails) is
   one ERROR by type and a server that serves (Task 1,
   `test_call_metrics_that_fail_to_build_are_one_error_and_the_server_serves`).
3. **`otel` off imports nothing new.** `fastmcp.server.middleware.usage` is added to the child's
   `HEAVY` list (Task 1).
4. **Metrics after the lifespan.** The SDK from the session fixture is someone else's
   (`owned=False`), so a stop never shuts its meter provider down, and a later test's reader still
   collects. Each test reads only its own server's points (Task 1's `duration_points` filters on
   `fastmcp.server.name`).
5. **The meter is built before the provider exists.** The middleware is made in `__init__`, and
   `initialize()` runs later, in the lifespan. Task 2's real-`initialize()` child scrape is the only
   test that covers this.

---

### Task 1: The call metrics on the server (TEL-16, TEL-6)

**Files:**
- Modify: `kubed/mcp/telemetry.py` (add `_call_metrics`)
- Modify: `kubed/mcp/app.py` (`QuickMCP.__init__`, after the `_CallScope` insert)
- Modify: `tests/otel_child.py` (`HEAVY`)
- Test: `tests/test_telemetry.py` (a new `# -- call metrics` section after the span-profile tests)

**Interfaces:**
- Consumes: `_Otel`/`start` from `kubed.mcp._otel` (unchanged). The session fixture `traced`
  (tracer provider set, so `_sdk_configured()` is true and the guard never sees `initialize()`).
  `served(name, telemetry, **options)` and `Config` from the test module.
- Produces: `kubed.mcp.telemetry._call_metrics(settings: Telemetry | None) -> Middleware | None`.
  The test fixture `metered` returns an `InMemoryMetricReader`, set as the global meter provider's
  only reader for the session. The helper
  `duration_points(reader, server: str) -> list[HistogramDataPoint]` collects them. Task 2 relies on
  neither.

- [ ] **Step 1: Write the failing tests**

Fixture and helper:

```python
@pytest.fixture(scope="session")
def metered(traced) -> object:
    """A meter provider set globally, with one in-memory reader: the call metrics' sink.

    It needs ``traced``: _sdk_configured() reads the tracer provider, so the SDK counts as
    configured and initialize() never runs.
    """
    # MeterProvider(metric_readers=[reader]); metrics.set_meter_provider(provider);
    # assert metrics.get_meter_provider() is provider; return reader


def duration_points(reader, server: str) -> list:
    """``mcp.server.operation.duration``'s points recorded by the server named ``server``."""
    # reader.get_metrics_data() (None when nothing was recorded) → every point of that metric
    # whose attributes["fastmcp.server.name"] == server. Cumulative, so each test uses a
    # server name no other test uses.
```

Tests. Each one uses `served(<unique name>, TelemetrySettings(otel=True))` unless it says
otherwise, and an in-memory `Client(mcp.server)`:

```python
async def test_each_tool_call_is_counted_under_the_tools_name(metered) -> None:
    # ping twice
    points = duration_points(metered, "counted")
    assert [(p.attributes["gen_ai.tool.name"], p.count) for p in points] == [("ping", 2)]
    assert points[0].attributes["mcp.method.name"] == "tools/call"
    assert "error.type" not in points[0].attributes
    # user_id="omit": no salt asked for, and no user recorded
    assert not [k for p in points for k in p.attributes if k.startswith("enduser.")]

async def test_a_failed_tool_call_carries_error_type(metered) -> None:
    # a tool `fail` that raises fastmcp.exceptions.ToolError("no"); call_tool(..., raise_on_error=False)
    (point,) = duration_points(metered, "failing-calls")
    assert (point.attributes["gen_ai.tool.name"], point.attributes["error.type"]) == ("fail", "tool_error")

async def test_an_unknown_tool_is_counted_without_its_name(metered) -> None:
    # call_tool("nope", {}, raise_on_error=False)
    (point,) = duration_points(metered, "unknown-calls")
    assert "gen_ai.tool.name" not in point.attributes
    assert point.attributes["error.type"] == "tool_error"

async def test_a_prompt_render_is_counted_under_the_prompts_name(metered) -> None:
    # @mcp.prompt def greet() -> str; client.get_prompt("greet")
    (point,) = duration_points(metered, "prompted")
    assert (point.attributes["mcp.method.name"], point.attributes["gen_ai.prompt.name"]) == ("prompts/get", "greet")

async def test_a_servers_own_counter_lands_beside_the_call_metrics(metered) -> None:
    # a tool that runs opentelemetry.metrics.get_meter("tests").create_counter("tests.own.calls").add(1)
    # → the reader's metric "tests.own.calls" has one point, value 1, beside a duration point for that tool

async def test_a_teardown_error_is_recorded_on_the_call(metered) -> None:
    # mcp.transient(Leaky, leaky) where leaky is an @asynccontextmanager that yields Leaky()
    # and then raises RuntimeError("teardown"); tool `leaks(leaky: Inject[Leaky])` returns "ok"
    result = await client.call_tool("leaks", {}, raise_on_error=False)
    assert result.is_error
    (point,) = duration_points(metered, "torn-down")
    # UsageMiddleware names an error that isn't FastMCP's by its class
    assert (point.attributes["gen_ai.tool.name"], point.attributes["error.type"]) == ("leaks", "RuntimeError")

def test_call_metrics_are_outermost_with_otel_on() -> None:
    from fastmcp.server.middleware.usage import UsageMiddleware
    from kubed.mcp.app import _CallScope
    # Given and Added: two empty Middleware subclasses
    mcp = QuickMCP("ordered", config=Config(telemetry=TelemetrySettings(otel=True)), middleware=[Given()])
    mcp.add_middleware(Added())
    assert [type(m) for m in mcp.server.middleware] == [UsageMiddleware, _CallScope, Given, Added]

@pytest.mark.parametrize("telemetry", [None, TelemetrySettings(), argparse.Namespace(profiles=None)])
def test_otel_off_adds_no_call_metrics(telemetry) -> None:
    mcp = QuickMCP("plain", config=Config(telemetry=telemetry))
    assert [type(m) for m in mcp.server.middleware] == [_CallScope]

async def test_call_metrics_that_fail_to_build_are_one_error_and_the_server_serves(traced, monkeypatch, caplog) -> None:
    # monkeypatch fastmcp.server.middleware.usage.UsageMiddleware with a callable that raises
    # RuntimeError("https://user:s3cret@otlp.example.com"). `traced` is needed: otel is on, and
    # without a configured SDK the lifespan would call initialize(), which the guard fails
    mcp = served("unbuilt", TelemetrySettings(otel=True))
    assert [type(m) for m in mcp.server.middleware] == [_CallScope]
    # ping still returns "pong"
    records = [r for r in caplog.records if r.name == "kubed.mcp.telemetry"]
    assert [(r.levelno, r.getMessage()) for r in records] == [
        (logging.ERROR, "Call metrics did not start; serving without them: RuntimeError")
    ]
    assert_safe(caplog.records, "s3cret")
```

In `tests/otel_child.py`, add `"fastmcp.server.middleware.usage"` to `HEAVY`, so the existing
`test_otel_off_imports_no_sdk` asserts that `otel` off never imports it. First run
`python -I -c "import sys, kubed.mcp; print('fastmcp.server.middleware.usage' in sys.modules)"`. If
it prints `True`, FastMCP imports the module itself: leave `HEAVY` as it is and say so in the PR.

- [ ] **Step 2: Run the tests to verify they fail**

Run: `pytest tests/test_telemetry.py -k "call_metrics or counted or carries_error_type or unknown_tool or prompt_render or own_counter or teardown_error" -v`
Expected: FAIL. The order test sees `[_CallScope, Given, Added]`, the recording tests find no points,
and the build-failure test finds no record.

- [ ] **Step 3: Implement `_call_metrics(settings: Telemetry | None) -> Middleware | None` in `kubed/mcp/telemetry.py`**

- `None` when `settings` is `None` or `getattr(settings, "otel", False)` is falsy. That `getattr`
  is deliberate: a missing `otel` means off, and the lifespan logs the section's error.
- Otherwise import `UsageMiddleware` inside the function and return `UsageMiddleware(user_id="omit")`.
- Catch any `Exception` around the read, the import and the constructor, and log
  `log.error("Call metrics did not start; serving without them: %s", type(error).__name__)` before
  returning `None`.
- `Middleware` is imported for the annotation under `TYPE_CHECKING`, so the module still imports
  nothing of FastMCP's at load.

Then in `QuickMCP.__init__`:

- Read `telemetry = getattr(config, "telemetry", None)` once and pass it to `_with_teardown`.
- After `self.server.middleware.insert(0, _CallScope(self._container))`, insert
  `_call_metrics(telemetry)` at index 0 when it isn't `None`.
- Reword the comment there: `_CallScope` is outermost but for the call metrics, which go first so
  they record what the client received, the slot's teardown included (APP-6, TEL-16).

- [ ] **Step 4: Run the tests to verify they pass**

Run: `pytest tests/test_telemetry.py tests/test_app.py -v`
Expected: PASS, including the existing `test_a_section_missing_an_attribute_is_a_logged_error_and_the_server_serves`
(still exactly one ERROR) and `test_otel_off_imports_no_sdk`.

- [ ] **Step 5: Full checks**

Run: `ruff check . && ruff format --check . && pytest`
Expected: all pass.

- [ ] **Step 6: Commit**

```bash
git add kubed/mcp/telemetry.py kubed/mcp/app.py tests/test_telemetry.py tests/otel_child.py
git commit -m "feat(telemetry): record tool calls and prompt renders with FastMCP's UsageMiddleware"
```

### Task 2: Metrics leave as `OTEL_METRICS_EXPORTER` says (TEL-17, PKG-22)

**Files:**
- Modify: `pyproject.toml` (the `telemetry` extra and its comment)
- Modify: `tests/otel_child.py` (a `prometheus` mode)
- Test: `tests/test_telemetry.py`

**Interfaces:**
- Consumes: Task 1's middleware, through the real `QuickMCP` only. `_child(mode, **env)` from the
  test module.
- Produces: the child mode `prometheus`, which prints each scraped exposition line that starts with
  `mcp_server_operation_duration_seconds_count` or `tests_own_calls_total` to stdout.

- [ ] **Step 1: Write the failing tests**

```python
def test_prometheus_serves_the_call_metrics_on_a_port_of_its_own() -> None:
    port = <a free port: bind ("localhost", 0), read it, close>
    out = _child("prometheus", OTEL_METRICS_EXPORTER="prometheus", OTEL_EXPORTER_PROMETHEUS_PORT=str(port))
    lines = out.stdout.splitlines()
    # real initialize(), after the middleware was built in __init__: the proxy meter rebound
    assert any(
        line.startswith("mcp_server_operation_duration_seconds_count{")
        and 'gen_ai_tool_name="ping"' in line and line.endswith(" 1.0")
        for line in lines
    )
    assert any(line.startswith("tests_own_calls_total") and line.endswith(" 1.0") for line in lines)
```

In `test_every_package_the_extra_names_is_installed`, add
`prometheus = real("opentelemetry.exporter.prometheus")` and
`assert hasattr(prometheus, "PrometheusMetricReader")`, then `real("prometheus_client")`.

Child mode `prometheus`: one server, `TelemetrySettings(otel=True)`, with a tool `ping` that adds 1
to `metrics.get_meter("tests").create_counter("tests.own.calls")` and returns `"pong"`. Inside the
`Client` block, after one `ping`, fetch
`http://localhost:{OTEL_EXPORTER_PROMETHEUS_PORT}/metrics` with `urllib.request` (timeout 10) and
print the matching lines. `OTEL_TRACES_EXPORTER` stays `console`, as `_child` sets it.

- [ ] **Step 2: Run the tests to verify they fail**

Run: `pytest tests/test_telemetry.py -k "prometheus or every_package" -v`
Expected: FAIL. `opentelemetry.exporter.prometheus` isn't installed, and `initialize()` finds no
`prometheus` exporter entry point.

- [ ] **Step 3: Add `"opentelemetry-exporter-prometheus>=0.66b2,<1",` to the `telemetry` extra**

Add it after `opentelemetry-exporter-otlp-proto-http`, and add to the comment above the extra that
it is what `OTEL_METRICS_EXPORTER=prometheus` loads. Reinstall with `pip install -e .[test,tasks]`.

- [ ] **Step 4: Run the tests to verify they pass**

Run: `pytest tests/test_telemetry.py -k "prometheus or every_package" -v`
Expected: PASS.

- [ ] **Step 5: Full checks**

Run: `ruff check . && ruff format --check . && pytest`
Expected: all pass.

- [ ] **Step 6: Commit**

```bash
git add pyproject.toml tests/otel_child.py tests/test_telemetry.py
git commit -m "feat(telemetry): add the Prometheus exporter to the telemetry extra"
```

### Task 3: A provider `QuickMCP` didn't install is never shut down (TEL-13)

Added at Dr K's review of Task 1. Today `_sdk_configured()` reads only the tracer provider. A process
that set its own `MeterProvider` and no tracer provider still gets `initialize()`, and the stop counts
every provider as ours, so it shuts that process's meter provider down. Metrics are this change's, so
the fix is this change's.

**Files:**
- Modify: `kubed/mcp/_otel.py` (`start`, `_Otel`)
- Modify: `tests/otel_child.py` (an `own_meter` mode)
- Test: `tests/test_telemetry.py`
- Modify (wiki): `docs/superpowers/specs/telemetry.md` (TEL-13)

**Interfaces:**
- Consumes: `_Otel`, `start` and `_sdk_configured` from #14. Task 1's call metrics, through the real
  `QuickMCP` only. `_child(mode, **env)`.
- Produces: `_Otel(owned=…)`, where `owned` names the providers this start installed, as a
  frozenset of `"tracer"`, `"meter"` and `"logger"`. It replaces the bool. The existing tests that
  build `_Otel(owned=True, …)` pass every kind.

**The design.**
- Before `initialize()`, record which of the tracer, meter and logger providers are already set:
  the global isn't OpenTelemetry's proxy. After it, the providers `initialize()` installed are the
  kinds that weren't set before and are now. The stop shuts down only those. Dr K's ruling names the
  tracer and the meter. The logger provider is held to the same rule, because `initialize()` sets one
  too.
- A provider that's already set has its exporter variable (`OTEL_TRACES_EXPORTER`,
  `OTEL_METRICS_EXPORTER`, `OTEL_LOGS_EXPORTER`) set to `none` for the call to `initialize()`, then
  put back as it was. Otherwise `initialize()` builds a second pipeline that nothing records to,
  whose set is refused. With `prometheus`, that pipeline would hold the port. Check this against the
  installed SDK first. If `initialize()` doesn't build the exporter when the provider is set, leave
  this out and say so.
- Unchanged: a tracer provider that's already set still skips `initialize()` (`_sdk_configured()`),
  with nothing owned.
- The failure path (`initialize()` raised) still stops what it installed, with the same rule.

- [ ] **Step 1: Write the failing tests**

Child mode `own_meter`: `MeterProvider(metric_readers=[InMemoryMetricReader()])`, set globally, and
no tracer provider. One server, `TelemetrySettings(otel=True)`, with a tool `ping`. Serve, ping once,
and leave the `Client` block, so the lifespan ends and the signals stop. Then print one JSON line:
`kept` (whether `metrics.get_meter_provider()` is still that provider), `points` (the
`mcp.server.operation.duration` points for `gen_ai.tool.name="ping"`, read from the reader *after* the
stop) and `tracer_is_sdk` (whether the tracer provider is the SDK's, so `initialize()` ran).

```python
def test_a_meter_provider_the_process_set_is_kept_and_records_the_calls() -> None:
    out = _child("own_meter")
    result = json.loads(out.stdout.splitlines()[-1])
    assert result == {"kept": True, "points": 1, "tracer_is_sdk": True}
```

In-process, with `monkeypatch` rather than real globals, a unit test of the rule: when only the meter
is set before, `start` returns an `_Otel` whose `owned` is `{"tracer", "logger"}` (or whatever
`initialize()` installed in the monkeypatched run). Its `stop()` calls `shutdown` on the tracer and
the logger providers and never on the meter's. Use stand-in providers that count their `shutdown`
calls, and a stand-in `initialize` that sets them, as the existing failure-path tests do around
line 879.

If the exporter override is kept: a test that `OTEL_METRICS_EXPORTER` reads `none` inside the
stand-in `initialize` and is back to its value after `start`.

- [ ] **Step 2: Run them, verify they fail**

Run: `pytest tests/test_telemetry.py -k "kept or owned or own_meter" -v`
Expected: FAIL. The child prints `kept` false, or its reader collects nothing after the shut-down
provider, and the unit test sees the meter's `shutdown` called.

- [ ] **Step 3: Implement it in `kubed/mcp/_otel.py`**

As the design says, with the house `# noqa: BLE001  # TEL-6: logged by type only, never its text`
on any broad `except`, and every failure logged by type only.

- [ ] **Step 4: TEL-13 in `telemetry.md`, to read exactly:**

```markdown
**TEL-13.** An OpenTelemetry provider that's already set, by `opentelemetry-instrument` or by the
server, is kept. With a tracer provider set, `QuickMCP` doesn't configure OpenTelemetry a second
time. With only some providers set, it configures the rest, and builds no second exporter for the
ones it keeps. It still adds the span processor (TEL-14) to the tracer provider when that provider is the
SDK's, and the call metrics (TEL-16) record to the global meter provider, whoever set it. When the
signals stop, only the providers `QuickMCP` set are shut down: one that was already set keeps
running, and the span processor goes quiet. Logging instrumentation that's already on is kept, and
stopping removes only what `QuickMCP` added.
```

If Step 3 left the exporter override out, drop ", and builds no second exporter for the ones it keeps".

- [ ] **Step 5: Full checks**

Run: `ruff check . && ruff format --check . && pytest`
Expected: all pass.

- [ ] **Step 6: Commit**

`telemetry: shut down only the providers initialize() installed (#15)`

### Task 4: The spec, the history and the changelog

**Files:**
- Modify (wiki, branch `issue-15`): `docs/superpowers/specs/telemetry.md`, `docs/superpowers/specs/package.md`,
  `docs/superpowers/specs/app.md`, `docs/superpowers/plans/2026-11-24-telemetry-design.md`,
  `docs/superpowers/plans/2026-11-24-telemetry-metrics.md` (this file's History)
- Modify: `CHANGELOG.md` (`[Unreleased]` › `Added`), then the `docs` pointer

**Interfaces:**
- Consumes: Tasks 1 to 3, built and green.
- Produces: nothing code reads.

- [ ] **Step 1: Take *(proposed)* off TEL-16 and TEL-17 in `telemetry.md`**

TEL-1 to TEL-15 already carry no tag: #14's wiki commit is folded into this branch's wiki, and TEL-1
to TEL-15 were checked against the code there. TEL-12's wording already matches the code, and Task 3
rewrites TEL-13. Read TEL-16 and TEL-17 against the code on this branch before taking their tags
off. If one isn't true of the code, keep its tag and name it in the PR rather than rewording it.

- [ ] **Step 2: PKG-22 in `package.md`**

Take *(proposed)* off. Add `opentelemetry-sdk` to its list, which the extra names and `_otel`
imports, so that the list is every package the extra holds:
`pyroscope-io`, `pyroscope-otel`, `opentelemetry-distro`, `opentelemetry-sdk`,
`opentelemetry-exporter-otlp-proto-http`, `opentelemetry-exporter-prometheus` and
`opentelemetry-instrumentation-logging`.

- [ ] **Step 3: APP-6 in `app.md`, to read exactly:**

```markdown
**APP-6.** `QuickMCP` puts one middleware of its own on the server, ahead of any passed as an option
or added later. Only the call metrics (TEL-16) come before it, when `otel` is on, so they record
what the client received. It opens the per-call slot transients are kept in (DI-8), so every
middleware and handler inside it sees the same call.
```

- [ ] **Step 4: The History headers**

In `2026-11-24-telemetry-design.md`, replace the header with:

```markdown
> **History.** Shipped in #25, #30 and #32. What it asked for now lives in the living spec:
> [telemetry](../specs/telemetry.md) (TEL-1 to TEL-17), [package](../specs/package.md) (PKG-22) and
> [app](../specs/app.md) (APP-6, where the call metrics sit).
> **Overtaken:** nothing yet.
```

Keep any TEL id that Step 1 left tagged out of the "lives in" list, and name it under
**Overtaken:** as still proposed. In this plan's own header, replace "Not built yet." with
"Shipped in #32."

- [ ] **Step 5: The wiki commit**

Leave the wiki edits in the `docs/` checkout. The job commits them on the wiki branch `issue-15` and
moves the pointer here. No git runs inside `docs/`.

- [ ] **Step 6: The changelog line, under `[Unreleased]` › `### Added`, after the `telemetry.otel` line**

```markdown
- **Call metrics with `telemetry.otel`:** each tool call and prompt render, per name, pushed over OTLP or scraped with `OTEL_METRICS_EXPORTER=prometheus`.
```

- [ ] **Step 7: Checks and commit**

Run: `ruff check . && ruff format --check . && pytest`
Expected: all pass.

```bash
git add CHANGELOG.md docs
git commit -m "docs: the call metrics in the spec and the changelog"
```

**Settled by Dr K:** the deps audit in `.github/workflows/lint.yml` installs `.[telemetry]`
(`ee317bb` on `issue-12`, merged here as `ddd90ee`), so it audits `prometheus_client` once Task 2
adds it.
