# The start line names each OTLP exporter's endpoint: plan

> **History.** Written 2026-11-26 for Dr K. It is the plan of record for #62, built in #66 on
> `issue-62`, which merges into `main`. It rewords [telemetry](../specs/telemetry.md) TEL-20, and
> leaves TEL-19's "`<host>` is shown as TEL-20 shows it" true as it stands.

> **For agentic workers:** REQUIRED SUB-SKILL: Use skill://superpowers/subagent-driven-development/SKILL.md (recommended) or skill://superpowers/executing-plans/SKILL.md to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** TEL-20's start line shows where each OTLP exporter sends, as host and port only, and
`default` when no endpoint is set:
`telemetry: profiles → pyroscope.example.com:4040; otel → traces otlp (collector.example:4318), metrics otlp (default), logs none`.

**Architecture:** two private helpers in `kubed/mcp/telemetry.py`, beside `_where`. `_endpoint`
resolves a signal's endpoint from `os.environ` as the OTLP exporter does and shows it through
`_where`. `_exporters` puts that endpoint after each OTLP entry of an exporter variable. `_start_line`
calls `_exporters` for each signal. Nothing else changes.

**Tech Stack:** Python 3.11–3.14, `opentelemetry-exporter-otlp-proto-http>=1.45.2,<2` (its resolver
read at the `v1.45.2` tag), `opentelemetry-sdk>=1.45.2,<2`, pytest, ruff.

**Spec:** #62's notes, approved by Dr K on 2026-11-26 at 16:21 UTC ("the endpoint in parentheses
after each OTLP exporter, `default` when unset, an empty variable counting as unset, and `_where`
doing the masking. Logs appear only when they export over OTLP"). The change is small, so it has no
spec file of its own. The design below is that spec, checked against the code, and Task 2 writes it
into TEL-20.

## The design this settles

1. **Precedence, as the exporter resolves it.** At `v1.45.2`, `_common._resolve_endpoint` reads
   `os.environ.get(<per-signal>)` and uses it when it's truthy. Otherwise it uses
   `os.environ.get("OTEL_EXPORTER_OTLP_ENDPOINT") or "http://localhost:4318"`, plus `/v1/<signal>`.
   So the issue's version check holds: an empty variable counts as unset. The per-signal variables are
   `OTEL_EXPORTER_OTLP_TRACES_ENDPOINT`, `OTEL_EXPORTER_OTLP_METRICS_ENDPOINT` and
   `OTEL_EXPORTER_OTLP_LOGS_ENDPOINT`. The gRPC exporter uses the same precedence.
2. **No trimming of the endpoint (settled here).** The exporter doesn't strip a value, so a
   whitespace-only endpoint is set as far as the exporter is concerned. `_where` then shows
   `an address with no host`, not `default`. That's true, and it points at the broken variable.
3. **The shown value** is `_where(value)`: host and port only, never userinfo, path, query or the
   appended `/v1/<signal>`. A value that isn't host-shaped shows `an address with no host`, and a
   scheme-less `collector:4317` shows as written. When neither variable is set, the line shows
   `default`, literally, not the SDK's localhost.
4. **Which entries get one.** The exporter variable is read as today: trimmed, or `otlp`, or `none`
   for logs, when it's unset or empty. Then it's split on `,` and each entry is trimmed, as the SDK's
   `_get_exporter_names` does. An entry starting with `otlp` (`otlp`, `otlp_proto_http`,
   `otlp_proto_grpc`) is followed by ` (<endpoint>)`. Like the SDK, the match is case-sensitive.
   Other entries (`console`, `prometheus`, `none`) are shown as they are. The entries are joined
   with `,`, without a space **(settled here)**, so ", " still only separates signals:
   `traces otlp (collector:4317),console, metrics otlp (default), logs none`. Before, the trimmed
   value was printed whole, inner spaces included.
5. **Logs** get an endpoint only when `OTEL_LOGS_EXPORTER` names an OTLP exporter. With the default
   `none`, the line reads `logs none` even when `OTEL_EXPORTER_OTLP_LOGS_ENDPOINT` is set.
6. **Never raises.** The helpers read `os.environ` and call `_where`, and none of them raises.
   `telemetry.py` imports nothing new.

## Global Constraints

- **No public name changes.** `_endpoint` and `_exporters` are private. `kubed/` gets no
  `__init__.py`.
- `telemetry.py` stays FastMCP-free and OpenTelemetry-free at module level. The line reads
  `os.environ` only, as now.
- **TEL-6.** The line never raises and never shows a credential.
- **Tests:** no network. Every variable is set with `monkeypatch`. The module's autouse `_clean`
  already removes every `OTEL_*` variable before each test.
- **Checks,** as CI runs them (`lint.yml`, and `test.yml` after `pip install .[test,tasks]`):
  `ruff check .` and `pytest`.
- **The wiki.** Edits are left in the `docs/` checkout. The job commits them on the wiki branch
  `issue-62`, cut from the commit `main` pins, and moves the pointer here. No git runs inside
  `docs/`, and the wiki's `master` is never pushed. Spec text is in the present tense, with no issue
  numbers.
- `.github/` isn't touched.

## Review Focus

1. **An empty per-signal variable beside a set shared one.** A deployment that blanks
   `OTEL_EXPORTER_OTLP_METRICS_ENDPOINT` expects the shared host, as the exporter sends there (Task 1,
   `test_a_per_signal_endpoint_beats_the_shared_one`).
2. **A whitespace-only or host-less endpoint.** It must show `an address with no host`, never the
   value and never `default` (Task 1, `test_an_endpoint_with_no_host_says_so`).
3. **A list written with spaces,** `" otlp_proto_grpc , console "`. Each entry is trimmed, and only
   the OTLP one gets the endpoint (Task 1, `test_only_the_otlp_entries_of_a_list_show_an_endpoint`).
4. **An endpoint set for a signal that doesn't export over OTLP.** `logs none` with a logs endpoint
   set shows no endpoint (Task 1, `test_logs_over_otlp_show_their_endpoint`).
5. **A gRPC or Compose endpoint without a scheme,** `collector:4317`. It shows as written (Task 1,
   `test_only_the_otlp_entries_of_a_list_show_an_endpoint`).

---

### Task 1: The endpoints in the start line

**Files:**
- Modify: `kubed/mcp/telemetry.py`:
  - new `_endpoint` and `_exporters` beside `_where` (around line 288);
  - `_where`'s docstring made general;
  - `_start_line` (around line 511) calls `_exporters`.
- Modify: `tests/test_telemetry.py`, section `# -- the start line --` (around line 2290): new tests,
  and `test_the_start_line_names_otels_exporters`' expected line.

**Interfaces:**
- Consumes: `_where(address: str) -> str`, and `_Signals(profiles, otel=None, probe=None)`.
- Produces:
  - `_endpoint(kind: str) -> str`, where `kind` is `"traces"`, `"metrics"` or `"logs"`. It returns
    `_where(value)` for the first truthy one of `OTEL_EXPORTER_OTLP_<KIND>_ENDPOINT` and
    `OTEL_EXPORTER_OTLP_ENDPOINT`, else `"default"`.
  - `_exporters(kind: str, names: str) -> str`, where `names` is the trimmed variable or its default.
    It returns design item 4's text.

- [ ] **Step 1: Write the failing tests**

```python
def otel_line() -> str:
    signals = kubed.mcp.telemetry._Signals(None, otel=object())
    return kubed.mcp.telemetry._start_line(signals, None)


def test_the_start_line_shows_default_with_no_endpoint() -> None:
    assert otel_line() == "telemetry: otel → traces otlp (default), metrics otlp (default), logs none"


def test_the_start_line_names_the_shared_endpoint(monkeypatch) -> None:
    monkeypatch.setenv("OTEL_EXPORTER_OTLP_ENDPOINT", "http://collector.example:4318")
    assert otel_line() == (
        "telemetry: otel → traces otlp (collector.example:4318), "
        "metrics otlp (collector.example:4318), logs none"
    )


def test_a_per_signal_endpoint_beats_the_shared_one(monkeypatch) -> None:
    monkeypatch.setenv("OTEL_EXPORTER_OTLP_ENDPOINT", "http://shared.example:4318")
    monkeypatch.setenv("OTEL_EXPORTER_OTLP_TRACES_ENDPOINT", "https://traces.example:443/v1/traces")
    monkeypatch.setenv("OTEL_EXPORTER_OTLP_METRICS_ENDPOINT", "")  # empty counts as unset
    assert otel_line() == (
        "telemetry: otel → traces otlp (traces.example:443), "
        "metrics otlp (shared.example:4318), logs none"
    )


def test_an_endpoint_never_shows_its_credentials(monkeypatch) -> None:
    monkeypatch.setenv(
        "OTEL_EXPORTER_OTLP_TRACES_ENDPOINT",
        "https://user:s3cret@collector.example:4318/v1/traces?x=s3cret",
    )
    line = otel_line()
    assert line.startswith("telemetry: otel → traces otlp (collector.example:4318), metrics otlp (default)")
    assert "s3cret" not in line and "user" not in line and "/v1" not in line


def test_logs_over_otlp_show_their_endpoint(monkeypatch) -> None:
    monkeypatch.setenv("OTEL_EXPORTER_OTLP_LOGS_ENDPOINT", "http://logs.example:4318")
    assert otel_line().endswith(", logs none")
    monkeypatch.setenv("OTEL_LOGS_EXPORTER", "otlp")
    assert otel_line().endswith(", logs otlp (logs.example:4318)")


def test_only_the_otlp_entries_of_a_list_show_an_endpoint(monkeypatch) -> None:
    monkeypatch.setenv("OTEL_TRACES_EXPORTER", " otlp_proto_grpc , console ")
    monkeypatch.setenv("OTEL_METRICS_EXPORTER", "prometheus")
    monkeypatch.setenv("OTEL_EXPORTER_OTLP_ENDPOINT", "collector:4317")
    assert otel_line() == (
        "telemetry: otel → traces otlp_proto_grpc (collector:4317),console, "
        "metrics prometheus, logs none"
    )


@pytest.mark.parametrize("endpoint", ["s3cret", "   ", "http://"])
def test_an_endpoint_with_no_host_says_so(monkeypatch, endpoint) -> None:
    monkeypatch.setenv("OTEL_EXPORTER_OTLP_ENDPOINT", endpoint)
    assert otel_line() == (
        "telemetry: otel → traces otlp (an address with no host), "
        "metrics otlp (an address with no host), logs none"
    )
```

In `test_the_start_line_names_otels_exporters`, the expected line becomes
`"telemetry: profiles → pyroscope.example.com:4040; otel → traces console, metrics otlp (default), logs none"`.

- [ ] **Step 2: Run the tests to verify they fail**

Run: `pytest tests/test_telemetry.py -v -k "start_line or endpoint"`
Expected:
- the seven new tests and `test_the_start_line_names_otels_exporters` fail on the line, which has no
  `(…)` yet;
- `test_the_start_line_says_off_with_nothing_on`, `test_the_start_line_names_profiles_and_the_host`
  and `test_the_start_line_never_shows_a_credential` pass.

- [ ] **Step 3: Implement design items 1 to 6 in `kubed/mcp/telemetry.py`**

- `_where`'s first docstring line becomes "The host an address names, with its port: never userinfo,
  path or query." It serves profiles and the OTLP endpoints.
- `_endpoint`'s docstring says that an empty variable counts as unset and a blank one doesn't, as at
  `v1.45.2`.
- `_start_line`'s docstring: "profiles and OTLP endpoints are named by host and port alone."

- [ ] **Step 4: Run the tests to verify they pass**

Run: `pytest tests/test_telemetry.py tests/test_components.py -v`
Expected: PASS, `tests/test_components.py`'s line-order test (`telemetry: off`) included.

- [ ] **Step 5: Checks and commit**

Run: `ruff check . && pytest`
Expected: all pass.

```bash
git add kubed/mcp/telemetry.py tests/test_telemetry.py
git commit -m "feat(telemetry): the start line names each OTLP exporter's endpoint, host and port only"
```

### Task 2: TEL-20 and the CHANGELOG

**Files:**
- Modify: `docs/superpowers/specs/telemetry.md` (the wiki), TEL-20 (lines 189–216).
- Modify: `CHANGELOG.md`, `[Unreleased]` → `### Changed`. Dr K's ruling: the change adds detail to
  a log line, not to the API, so it releases as `release:patch`. A minor would make 0.5.0 and push
  both servers past their `<0.5` pins for nothing.

- [ ] **Step 1: TEL-20's example line** becomes:

```
telemetry: profiles → pyroscope.example.com:4040; otel → traces otlp (collector.example:4318), metrics otlp (default), logs none
```

- [ ] **Step 2: TEL-20's last bullet** keeps its text, and this bullet follows it:

"- Each OTLP exporter, a name starting with `otlp` such as `otlp` or `otlp_proto_http`, is followed
  by where it sends, in parentheses. That's `OTEL_EXPORTER_OTLP_<SIGNAL>_ENDPOINT`, else
  `OTEL_EXPORTER_OTLP_ENDPOINT`, as the exporter resolves them, so an empty variable counts as unset.
  It's shown as profiles' host is: host and port only, so a credential, path or query never shows.
  When neither is set it shows `default`, the exporter's own fallback. A list such as
  `otlp,console` is shown entry by entry, each trimmed and joined by `,`, and only its OTLP entries
  show an endpoint. Logs show one only when they export over OTLP."

- [ ] **Step 3: The CHANGELOG.** `[Unreleased]` is empty today, so add the heading and one line:

```markdown
### Changed

- The telemetry start line shows where each OTLP exporter sends, as host and port.
```

- [ ] **Step 4: Checks**

Run: `ruff check . && pytest`
Expected: all pass. The wiki edit is left for the job to commit, as Global Constraints says.

```bash
git add CHANGELOG.md
git commit -m "docs: TEL-20 names each OTLP exporter's endpoint; the changelog"
```
