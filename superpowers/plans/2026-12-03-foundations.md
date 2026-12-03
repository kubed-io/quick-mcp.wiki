# Foundations: logging and the CLI Implementation Plan

> **History.** Written for Epic 10: parts 1 and 2 of [the design](2026-12-03-foundations-design.md),
> one quick-mcp sub-issue each, run in that order. What it builds is in the living spec as
> *(proposed)* rows until the task that builds each drops the tag: [logging](../specs/logging.md)
> (LOG-1 to LOG-7), [cli](../specs/cli.md) (CLI-1 to CLI-8), [app](../specs/app.md) (APP-16),
> [config](../specs/config.md) (CFG-19), and the logging and `commands` parts of
> [components](../specs/components.md) (CMP-8) and [facade](../specs/facade.md) (FAC-13). CMP-8 and
> FAC-13 also name Epic 9's openapi and health, so both keep their tag until Epic 9 builds them. CLI-4's
> `generate` is OAS-12's and is built with it (design call 9).

> **For agentic workers:** REQUIRED SUB-SKILL: Use skill://superpowers/subagent-driven-development/SKILL.md (recommended) or skill://superpowers/executing-plans/SKILL.md to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Every server logs through one stderr handler, one format and one level set by a
built-in `logging` section, with traffic and held loggers, and runs through `kubed.mcp.Cli`: the
command word, `schema`, `check` and `serve`, commands from components, help from the config,
`--version` and fixed exit codes.

**Architecture:** `kubed/mcp/logs.py` holds `LoggingSettings`, `Logs` and the one-per-process
`LOGS`, whose `_setup` installs the handler and whose `_apply` computes every level it owns from
the settings, the traffic set and the holds. `Cli` (`kubed/mcp/cli.py`) composes, loads and builds
only as far as the command's stage needs, calling `LOGS._setup` between the load and `build`.
`run()` calls the same setup in its embedded form and gives uvicorn `log_config=None`.

**Tech Stack:** Python 3.11+, FastMCP `>=4.2,<5` (4.2.6 today), uvicorn 0.55, pydantic, stdlib
`argparse`, `logging` and `importlib.metadata`, pytest, ruff.

**Spec:** [`logging.md`](../specs/logging.md), [`cli.md`](../specs/cli.md), CMP-8 in
[`components.md`](../specs/components.md), APP-16 in [`app.md`](../specs/app.md), CFG-19 in
[`config.md`](../specs/config.md), FAC-13 in [`facade.md`](../specs/facade.md), and
[the design](2026-12-03-foundations-design.md).

## The design this settles

1. **Where things live.** `kubed/mcp/logs.py` holds `Level`, `ClientLevel`, `LoggingSettings`,
   `Logs`, `LOGS` and the setup; it imports no FastMCP at module level, so `_builtins` imports
   `LoggingSettings` from it as it imports `TelemetrySettings`. `ConfigError(ValueError)` is
   defined in `_config.py`, which raises it for a load error; `kubed.mcp.cli` re-exports it.
   `kubed/mcp/cli.py` holds `Cli`, `Command`, `Invocation`, `Refused` and the built-in commands,
   and imports `.app` only inside the build stage.
2. **Logging is one per process.** `LOGS = Logs()` is the process's. `_LoggingComponent.register`
   provides it to the container (`mcp.singleton(Logs, instance=LOGS)`), and `QuickMCP.logs` returns
   it, so two servers in one process share it.
3. **`Logs` calls are live.** CLI-8 sets logging up before `build`, so a component's `register`
   runs after the setup, not before it as LOG-6 says. `hold` and `traffic` record the name and,
   once a setup has run, re-apply the levels at once; before one, the next setup applies them. So
   the order never matters. `filter(name, f)` is `logging.getLogger(name).addFilter(f)`, which
   already skips a filter object it holds.
4. **The levels, in order of precedence**, recomputed whole by `_apply()`; every logger it set last
   time is put back to `NOTSET` first, so a second setup at another level leaves nothing behind:
   - the libraries' loggers (`fastmcp`, `mcp`, `uvicorn`, `uvicorn.error`, `uvicorn.access`):
     no handlers, `propagate = True`, `NOTSET`;
   - traffic loggers (`uvicorn.access`, `httpx`, `httpx2`, and each `traffic(name)`): `NOTSET`
     at `DEBUG`, else `max(WARNING, level)`, so `LOG_LEVEL=ERROR` never opens a traffic warning;
   - each `levels` entry: its level, over both of the above;
   - each held logger (`fastmcp.server.mixins.mcp_operations` at `INFO`, and each `hold`):
     `max(at, its effective level after the above)`, and every `levels` key equal to it or below it
     (`name + "."`) is raised to at least `at` too, so a child never escapes the hold. Two holds of
     one name keep the higher `at`.
5. **The handler has no level.** Root is at `level`; the handler is `NOTSET`, so a logger that
   `levels` opens below `level` still writes (LOG-4's "wins over every default").
6. **The setup, full and embedded.** `LOGS._setup(settings, replace_root=True)` is `Cli`'s: the
   first call in a process replaces root's handlers with the stderr handler; a later one only
   updates that handler's format and puts it back on root if it is gone, so an OpenTelemetry
   handler TEL-15 kept stays. `replace_root=False` is `run()`'s: the handler is added only to a bare
   root. Both then set root's level, import `fastmcp` (so its import-time Rich handler exists before
   it is taken off), and `_apply()`. Telemetry starts later, at serving, so TEL-15's snapshot
   records the setup's handler and TEL-18's record factory feeds `%(message)s` unchanged.
7. **The format.** `_Formatter(fmt)` writes `asctime` in UTC as `%Y-%m-%dT%H:%M:%SZ` (mcp-kb's and
   hotline's form). A `%(name)s` the record lacks is written `-`, never logging's
   `--- Logging error ---`, so `%(otelTraceID)s` works with `otel` on and is harmless with it off.
   `format` is checked at load by `logging.PercentStyle(fmt).validate()`.
8. **`client_level`** goes to `FastMCP(client_log_level=...)` in `QuickMCP.__init__`, None
   included (FastMCP's own default then). A `client_log_level` in `QuickMCP(**fastmcp_options)` is
   a `TypeError` naming `logging.client_level`, as APP-8 refuses `run(port=)`. `run()` likewise
   refuses `log_level` (now pointing at `logging.level`) and a `uvicorn_config` holding
   `log_config` or `log_level`. `_set_it(section, key, field)` writes every such hint.
9. **`generate` is not built here.** OAS-12's command takes `--write`, `--check`, `--out` and
   `--config`, which CLI-3 forbids, and needs Epic 9 part 2. The `commands` member is built here,
   and Epic 9 adds `generate` through it once the builder check's row B5 is decided.
10. **The CLI's silences, settled:**
    - `Cli.__call__(argv=None, environ=None) -> int`: None is `sys.argv[1:]` and `os.environ`.
    - `-h`/`--help` and then `--version`, anywhere before a `--`, win over everything, an unknown
      command included.
    - A first token that names a command is it. A first token not starting with `-` that names
      none is `<prog>: unknown command 'x'; the commands are check, schema and serve`, exit 2:
      `serve` takes no positional, so it could only fail later with a less useful line.
    - A `compose` command given any token after it is `<prog>: schema takes no arguments`, exit 2.
    - A load error prints its whole message after `<prog>: `, every line of it (CFG-14 reports
      every error at once), with no traceback and nothing on stdout.
    - `Refused(message, *, code=1)`: `code` is 1 or 3 and up, else `ValueError`. An error is
      looked for through `BaseExceptionGroup`s, since a stdio lifespan failure arrives in one.
    - `KeyboardInterrupt` returns 130, with no traceback. Anything else not mapped prints its
      traceback to stderr and returns 1.
    - `build`'s result must be a `QuickMCP` whose `config is loaded.config`, else `TypeError`
      (exit 1): CLI-2's "built from that config".
    - A command's `fn(inv: Invocation) -> int | None`; None is 0. `Invocation` is public in
      `kubed.mcp.cli` only.
    - `--version` prints `<prog> <version>`: the distribution of the `console_scripts` entry point
      named `prog`, else the distribution named `prog`, else `unknown`.
    - Command names match `[a-z][a-z0-9-]*`. Precedence: the built-ins, then each component's in
      order (two components naming one is `ValueError` at `Cli(...)`), then `commands=`.
    - `__main__.py` is `raise SystemExit(cli())`, so the code survives `python -m`.

## Global Constraints

- `fastmcp>=4.2,<5`, Python 3.11 floor. `kubed/` has no `__init__.py` (PEP 420). Both new modules
  are in `kubed.mcp`: `packages` in `pyproject.toml` is unchanged.
- New public names, and no others: `kubed.mcp.logs.__all__ = ["Logs", "LoggingSettings"]`,
  `kubed.mcp.cli.__all__ = ["Cli", "Command", "ConfigError", "Invocation", "Refused"]`,
  `Component.commands`, `QuickMCP.logs`. `kubed.mcp.__all__` gains `Cli`, `Command`,
  `ConfigError`, `Logs`, `LoggingSettings` and `Refused`; `ConfigError`, `Logs` and
  `LoggingSettings` are eager (FAC-11's list), `Cli`, `Command` and `Refused` resolve through
  `_LAZY` from `.cli`.
- Importing `kubed.mcp`, `kubed.mcp.logs` or `kubed.mcp.cli`, and running `schema` or `check`,
  imports no FastMCP or MCP SDK module (FAC-11, FAC-13, CLI-4).
- No log line, error or help text carries a sensitive value or a URL's userinfo (CFG-13, CFG-19).
- Every new test module has `pytestmark = pytest.mark.unit` and uses no network but loopback. A
  test that runs a full setup takes the `logs_kept` fixture (Task 2); tests read lines from
  `capsys`/`capfd`, since the full setup takes pytest's capture handler off root.
- Every task ends with `pytest` and `ruff check .` passing from the repository root, after
  `pip install -e .[test,tasks]`.
- `docs/` is the wiki: commit there on the wiki branch named after the pull request's branch, push
  it, then commit the `docs` pointer here. Never push the wiki's `master`.
- CHANGELOG: only `[Unreleased]`, no version heading. Part 1 carries the **BREAKING:** line for
  `serving.log_level`; mcp-kb and selenium-flow drop their restated `log_level`, their
  `configure_logging` and their `main` in their upgrade issues. The epic cuts an rc after part 2,
  so no part's pull request sets a release label.
- Spec wording: present tense, no issue numbers, no names but Dr K, `example.com` in examples. A
  row loses *(proposed)* only when every clause of it is true of the code.

## Review Focus

1. **A `LOG_FORMAT` naming an attribute a record lacks** (`%(otelTraceID)s` with `otel` off, or a
   typo). A person expects every line still written, the attribute as `-`, never a
   `--- Logging error ---` block per record. Pinned in Task 2 by
   `test_a_missing_attribute_is_written_as_a_dash`.
2. **`LOG_LEVEL=DEBUG` with `LOG_LEVELS={"fastmcp": "DEBUG",
   "fastmcp.server.mixins.mcp_operations.x": "DEBUG"}`.** A person expects a tool's arguments
   never written. Pinned in Task 2 by `test_levels_never_open_a_held_logger_or_its_children`.
3. **`LOG_LEVEL=ERROR`.** A person expects no uvicorn access warning and no httpx line, as for
   everything else below `ERROR`. Pinned in Task 2 by `test_traffic_never_opens_below_the_level`.
4. **A config with three errors.** A person expects exit 2, stderr opening
   `<prog>: the config did not load:` with every error's line, no traceback and nothing on stdout.
   Pinned in Task 5 by `test_a_load_error_prints_every_line_and_exits_2`.
5. **A component whose `start` raises `Refused(code=3)` on HTTP.** uvicorn swallows a lifespan
   failure and returns, so a person expects exit 3, not 0. Pinned in Task 8 by
   `test_a_refused_start_on_http_exits_with_its_code`.

---

## Part 1: logging (LOG-1 to LOG-7, APP-16, CFG-19, CMP-8's logging built-in)

Logging first: the CLI sets it up before the build. Four tasks: the section, the setup, `run()`,
and the boot line.

### Task 1: The `logging` section (LOG-2, CMP-8's logging built-in)

**Files:**
- Create: `kubed/mcp/logs.py` (the section only; Task 2 adds the rest)
- Modify: `kubed/mcp/_builtins.py`: `ServingSettings` loses `log_level` and `_upper`; `BUILTINS`
  is `(ServingSettings, TelemetrySettings, DeliverySettings, LoggingSettings)`;
  `_LoggingComponent(section = LoggingSettings)`; `_builtin_components` returns four
- Modify: `kubed/mcp/app.py`: `__init__` passes `client_log_level`; `_set_it`;
  `_refuse_serving_options`; the class and `run()` docstrings
- Modify: `kubed/mcp/__init__.py` (`LoggingSettings` eager), `kubed/mcp/_config.py` docstrings
  naming "serving, telemetry and delivery"
- Test: `tests/test_logging.py` (new); `tests/test_components.py` (the built-ins' fields and keys,
  `test_the_log_level_is_read_case_insensitively` moves to `test_logging.py`, the
  `log_level` hint), `tests/test_app.py` (the `log_level` in `config=`), `tests/test_facade.py`
  (the eager list, `kubed.mcp.logs` in the loaded modules and in the import-rules table with
  `{"_config"}`; `_builtins` gains `"logs"`)

**Interfaces:**
- Produces, in `kubed/mcp/logs.py`:
  - `Level = Literal["CRITICAL", "ERROR", "WARNING", "INFO", "DEBUG"]`;
    `ClientLevel = Literal["debug", "info", "notice", "warning", "error", "critical", "alert",
    "emergency"]`; `DEFAULT_FORMAT = "%(asctime)s %(levelname)s %(name)s: %(message)s"`.
  - `@config("logging") class LoggingSettings(Config)`: `level: Level` (`"INFO"`, `LOG_LEVEL`,
    `--log-level`), `format: str` (`DEFAULT_FORMAT`, `LOG_FORMAT`, `--log-format`),
    `levels: dict[str, Level]` (`default_factory=dict`, `LOG_LEVELS`, `--log-levels`),
    `client_level: ClientLevel | None` (None, `LOG_CLIENT_LEVEL`, `--log-client-level`).
    `mode="before"` validators: `level` and `levels`' values upper-cased, `client_level`
    lower-cased, `levels`' keys stripped. After: a blank key is
    `ValueError("a logger name in levels is blank")`; `format` that
    `logging.PercentStyle(fmt).validate()` refuses is `ValueError("is not a %-style log format")`.
  - `_set_it(section: BaseModel, key: str, field: str) -> str` in `app.py`, the hint for
    `<key>.<field>`, reading the env and flag from `type(section)`.

- [ ] **Step 1: Write the failing tests** in `tests/test_logging.py`:

```python
def test_every_server_has_the_logging_section_at_its_defaults():
    s = QuickMCP("t", environ={}).config.logging
    assert (s.level, s.format, s.levels, s.client_level) == ("INFO", DEFAULT_FORMAT, {}, None)
    assert "log_level" not in ServingSettings.model_fields

@pytest.mark.parametrize(("path", "env", "arg"), [
    ("logging.level", "LOG_LEVEL", "--log-level"), ("logging.format", "LOG_FORMAT", "--log-format"),
    ("logging.levels", "LOG_LEVELS", "--log-levels"),
    ("logging.client_level", "LOG_CLIENT_LEVEL", "--log-client-level")])
def test_each_item_has_its_env_and_flag(path, env, arg): ...  # as test_components does

@pytest.mark.parametrize("given", ["info", "Debug", "WARNING"])
def test_the_level_is_read_case_insensitively(given):  # moved; env and --log-level both
    assert QuickMCP("t", environ={"LOG_LEVEL": given}).config.logging.level == given.upper()

def test_levels_read_a_json_object_case_insensitively():
    cfg = load_config(environ={"LOG_LEVELS": '{" httpx ": "debug"}'}).config
    assert cfg.logging.levels == {"httpx": "DEBUG"}

@pytest.mark.parametrize(("environ", "line"), [
    ({"LOG_LEVEL": "loud"}, "logging.level (env LOG_LEVEL)"),
    ({"LOG_LEVELS": '{"": "INFO"}'}, "a logger name in levels is blank"),
    ({"LOG_LEVELS": '{"x": "LOUD"}'}, "logging.levels"),
    ({"LOG_FORMAT": "%(message"}, "is not a %-style log format"),
    ({"LOG_CLIENT_LEVEL": "loud"}, "logging.client_level")])
def test_what_the_section_refuses(environ, line):
    with pytest.raises(ValueError, match=re.escape(line)): load_config(environ=environ)

def test_the_client_level_reaches_fastmcp():
    assert QuickMCP("t", environ={"LOG_CLIENT_LEVEL": "Warning"}).server.client_log_level == "warning"

def test_a_client_log_level_option_is_refused():
    with pytest.raises(TypeError, match=r"set logging\.client_level in the config \(LOG_CLIENT_LEVEL"):
        QuickMCP("t", environ={}, client_log_level="info")

def test_a_serving_subclass_restating_log_level_clashes():
    # @config("serving") class S(ServingSettings): log_level = Field("INFO", env="LOG_LEVEL", arg="--log-level")
    with pytest.raises(ValueError, match="'LOG_LEVEL' is declared by both"): load_config(sections=[S], environ={})

def test_logging_is_hookable_last():
    # hooks={"serving": f, "logging": g}: both called, serving first; sources of logging.* are hook
```

  In `test_components.py`, the hint row becomes `("log_level", "set logging.level in the config
  (LOG_LEVEL, --log-level")`, and the built-ins' key sets gain `"logging"`.

- [ ] **Step 2: Run them to see them fail**

Run: `pytest tests/test_logging.py tests/test_components.py -v`
Expected: FAIL with `ModuleNotFoundError: No module named 'kubed.mcp.logs'`.

- [ ] **Step 3: Implement** the section, the built-in and design call 8. The hint for a `run()`
  key reads `logging` for `log_level` and `serving` for the rest; the hooked-sections order in
  `_run_hooks`'s docstring and `QuickMCP`'s gains `logging`.

- [ ] **Step 4: Run** `pytest` and `ruff check .`. Expected: all pass.

- [ ] **Step 5: Commit:** `feat(logging)!: a built-in logging section replaces serving.log_level`

---

### Task 2: The setup and `Logs` (LOG-3's root and libraries, LOG-4, LOG-5, LOG-6, LOG-1's composition)

**Files:**
- Modify: `kubed/mcp/logs.py`
- Modify: `kubed/mcp/_builtins.py` (`_LoggingComponent.register`), `kubed/mcp/app.py`
  (`QuickMCP.logs`), `kubed/mcp/__init__.py` (`Logs` eager)
- Modify: `tests/conftest.py`: the `logs_kept` fixture
- Test: `tests/test_logging.py`

**Interfaces:**
- Consumes: Task 1's `LoggingSettings`, `Level`.
- Produces, in `kubed/mcp/logs.py`:
  - `LIBRARY_LOGGERS = ("fastmcp", "mcp", "uvicorn", "uvicorn.error", "uvicorn.access")`,
    `TRAFFIC_LOGGERS = ("uvicorn.access", "httpx", "httpx2")`,
    `HELD_LOGGERS = {"fastmcp.server.mixins.mcp_operations": logging.INFO}`.
  - `class _Formatter(logging.Formatter)`: `__init__(self, fmt: str)`; design call 7.
  - `class Logs`: `hold(name: str, at: Level = "INFO") -> None`, `traffic(name: str) -> None`,
    `filter(name: str, f: logging.Filter | Callable[[logging.LogRecord], bool]) -> None`,
    `level -> str` (property: the name of root's effective level). Private:
    `_setup(settings: LoggingSettings, *, replace_root: bool) -> None`, `_apply() -> None`,
    `_reset() -> None` (forgets the settings, holds, traffic, touched set and handler; for tests).
    `hold`'s `at` is read case-insensitively; anything else, or a blank name, is `ValueError`.
  - `LOGS: Logs`, the process's.
  - `QuickMCP.logs -> Logs` (property, `LOGS`); `Inject[Logs]` resolves to it.
  - `logs_kept` fixture: snapshots root's handlers and level and, for every name in
    `LIBRARY_LOGGERS`, `TRAFFIC_LOGGERS`, `HELD_LOGGERS` and the test's own, its handlers, level,
    filters and `propagate`; calls `LOGS._reset()` before and after.

- [ ] **Step 1: Write the failing tests**, each taking `logs_kept` and `capsys`, the settings
  built as `LoggingSettings(...)`:

```python
def test_the_full_setup_leaves_one_stderr_handler_on_root():
    logging.getLogger().addHandler(logging.StreamHandler(sys.stdout))
    LOGS._setup(LoggingSettings(), replace_root=True)
    logging.getLogger("kubed.x").info("hello")
    out, err = capsys.readouterr()
    assert out == "" and re.fullmatch(r"\d{4}-\d\d-\d\dT\d\d:\d\d:\d\dZ INFO kubed.x: hello\n", err)

def test_the_embedded_setup_adds_a_handler_only_to_a_bare_root(): ...  # kept handler stays alone
def test_a_second_full_setup_keeps_a_handler_it_did_not_install():
    # setup; root.addHandler(h); setup again at WARNING -> h still on root, ours updated, root WARNING
def test_the_libraries_loggers_lose_their_handlers_and_level():
    import fastmcp  # its Rich handler and level are on "fastmcp"
    LOGS._setup(LoggingSettings(level="DEBUG"), replace_root=True)
    for name in LIBRARY_LOGGERS:
        lg = logging.getLogger(name)
        assert (lg.handlers, lg.propagate, lg.level) == ([], True, logging.NOTSET)

@pytest.mark.parametrize(("level", "traffic"), [("DEBUG", logging.NOTSET), ("INFO", logging.WARNING),
                                                ("ERROR", logging.ERROR)])
def test_traffic_never_opens_below_the_level(level, traffic):  # Review Focus 3
    LOGS._setup(LoggingSettings(level=level), replace_root=True)
    assert {logging.getLogger(n).level for n in TRAFFIC_LOGGERS} == {traffic}

def test_levels_win_over_the_defaults():  # {"httpx": "DEBUG", "kubed.x": "DEBUG"} at INFO
    # httpx at DEBUG; a kubed.x debug line is written though root is INFO (the handler has no level)

def test_levels_never_open_a_held_logger_or_its_children():  # Review Focus 2
    LOGS._setup(LoggingSettings(level="DEBUG", levels={
        "fastmcp": "DEBUG", "fastmcp.server.mixins.mcp_operations.x": "DEBUG"}), replace_root=True)
    for name in ("fastmcp.server.mixins.mcp_operations", "fastmcp.server.mixins.mcp_operations.x"):
        logging.getLogger(name).debug("call_tool x with {'password': 'pw'}")
    assert "pw" not in capsys.readouterr().err

def test_a_hold_follows_a_higher_level():  # level WARNING: the held logger is WARNING, not INFO
def test_a_hold_after_the_setup_applies_at_once():
    LOGS._setup(LoggingSettings(level="DEBUG"), replace_root=True)
    LOGS.hold("selenium.webdriver.remote.remote_connection")
    assert logging.getLogger("selenium.webdriver.remote.remote_connection").level == logging.INFO
def test_a_hold_before_the_setup_applies_with_it(): ...
def test_a_second_setup_leaves_no_level_behind():  # levels={"x": "DEBUG"} then {} -> x NOTSET
def test_traffic_marks_a_servers_own_logger():     # traffic("kb.webdav") at INFO -> WARNING
def test_filter_is_added_once():                   # filter twice -> one filter on the logger
def test_level_is_roots_effective_level():         # "WARNING" after a WARNING setup
def test_a_missing_attribute_is_written_as_a_dash():  # Review Focus 1
    LOGS._setup(LoggingSettings(format="%(otelTraceID)s %(message)s"), replace_root=True)
    logging.getLogger("x").warning("hi")
    assert capsys.readouterr().err == "- hi\n"
def test_the_otel_snapshot_keeps_the_setups_handler():  # LOG-1 with TEL-15
    LOGS._setup(LoggingSettings(), replace_root=True)
    ours = list(logging.getLogger().handlers)
    with _otel._logging_kept():  # what the instrumentor's basicConfig may do to root
        logging.getLogger().addHandler(logging.StreamHandler()); logging.getLogger().setLevel(logging.DEBUG)
    assert logging.getLogger().handlers == ours and logging.getLogger().level == logging.INFO
def test_a_record_factorys_message_reaches_the_line():  # LOG-1 with TEL-18
    # a factory whose records' getMessage() appends " trace_id=abc": the line ends with it
def test_every_server_shares_the_process_logs():
    a, b = QuickMCP("a", environ={}), QuickMCP("b", environ={})
    assert a.logs is b.logs is LOGS
    # and a tool's Inject[Logs] is LOGS
```

- [ ] **Step 2: Run them to see them fail**

Run: `pytest tests/test_logging.py -v`
Expected: Task 1's pass; these FAIL with `ImportError: cannot import name 'LOGS'`.

- [ ] **Step 3: Implement** design calls 2 to 7. `_apply` keeps `_touched: set[str]`, every name
  it set, and sets each back to `NOTSET` before recomputing; it does nothing until `_setup` has
  stored settings.

- [ ] **Step 4: Run** `pytest` and `ruff check .`. Expected: all pass.

- [ ] **Step 5: Commit:** `feat(logging): one handler and format, traffic and held loggers, and Logs`

---

### Task 3: `run()` and uvicorn (APP-16, LOG-3's uvicorn, FastMCP and embedded clauses, LOG-7)

**Files:**
- Modify: `kubed/mcp/app.py`: `run()` calls `LOGS._setup(logging_settings, replace_root=False)` in
  place of `basicConfig`, `setLevel` and `quiet_fastmcp_logging`, which goes; on HTTP,
  `uvicorn_config` gains `"log_config": None`
- Modify: `tests/test_shutdown.py`: `served(*args, script=SERVER, **env)`
- Create: `tests/log_server.py`: a `QuickMCP("logs")` with one tool `echo(secret: str)` that calls
  `await ctx.info("told")` and `logging.getLogger("kubed.logs").info("wrote")`, run by `run()`
- Test: `tests/test_logging.py`, `tests/test_components.py` (the two run-level tests),
  `tests/test_app.py` (the `run(uvicorn_config={"log_config": None})` test drops its argument)

**Interfaces:**
- Consumes: Task 2's `LOGS._setup`.
- Produces: `run()` refuses `uvicorn_config['log_config']` and `['log_level']` (design call 8).

- [ ] **Step 1: Write the failing tests:**

```python
def test_run_gives_uvicorn_no_log_config(monkeypatch, logs_kept):
    seen = []
    async def serve(self, sockets=None): seen.append((self.config.log_config, self.config.log_level))
    monkeypatch.setattr("uvicorn.Server.serve", serve)
    QuickMCP("t", config={"serving": {"transport": "http", "port": 0}}).run()
    assert seen == [(None, None)]

@pytest.mark.parametrize("key", ["log_config", "log_level"])
def test_run_refuses_uvicorns_logging(ran, key):
    with pytest.raises(TypeError, match=rf"run\(\) takes no uvicorn_config\['{key}'\]: set logging\.level"):
        QuickMCP("t", environ={"TRANSPORT": "http"}).run(uvicorn_config={key: None})

def test_run_adds_a_handler_only_to_a_bare_root(ran, logs_kept):  # replaces the basicConfig test
def test_run_applies_the_policy(ran, logs_kept):  # LOG_LEVEL=DEBUG: httpx NOTSET, the held one INFO

def test_uvicorns_lines_take_the_format_on_stderr():  # a real server, LOG_LEVEL=DEBUG
    with served(script=LOG_SERVER, LOG_LEVEL="DEBUG") as server:
        # call echo(secret="pw") over HTTP, then stop
        seconds, err = server.stop()
    assert re.search(r"Z INFO uvicorn.error: Uvicorn running on", err)
    assert re.search(r'Z INFO uvicorn.access: .*"POST /mcp', err)
    assert "kubed.logs: wrote" in err and "pw" not in err
    assert all(re.match(r"\d{4}-\d\d-\d\dT", line) for line in err.splitlines())  # no Rich line

def test_a_servers_records_never_reach_the_client():  # LOG-7, in-process with a Client
    # log_handler collects messages: exactly ["told"], never "wrote"
```

- [ ] **Step 2: Run them to see them fail**

Run: `pytest tests/test_logging.py -k "run_ or uvicorn or client" -v`
Expected: FAIL: `log_config` is uvicorn's `LOGGING_CONFIG`, the access line has uvicorn's format.

- [ ] **Step 3: Implement** in `run()`; `quiet_fastmcp_logging` and its import go (the setup takes
  the `fastmcp` handlers off).

- [ ] **Step 4: Run** `pytest` and `ruff check .`. Expected: all pass.

- [ ] **Step 5: Commit:** `feat(app): run() sets logging up and gives uvicorn no log config`

---

### Task 4: The boot line's userinfo (CFG-19), and part 1's spec

**Files:**
- Modify: `kubed/mcp/_config.py`: new `_userinfo_masked`; `_mask` takes `str` and pydantic URL
  values through it
- Test: `tests/test_config_sources.py`
- Spec: `logging.md` (LOG-1 to LOG-7), `app.md` (APP-7 and APP-9 read `logging`; APP-9 becomes a
  pointer to LOG-3's embedded clause; APP-8's `log_level` hint and the refused `uvicorn_config`
  keys; APP-16), `components.md` (CMP-4's list, the built-ins' table loses `log_level` and points
  at LOG-2, CMP-6's key list gains `logging`), `config.md` (CFG-14 names `ConfigError`, CFG-19),
  `facade.md` (FAC-11's eager names gain `ConfigError`, `Logs`, `LoggingSettings`). Drop
  *(proposed)* from LOG-1 to LOG-7, APP-16 and CFG-19. `CHANGELOG.md`.

**Interfaces:**
- Produces: `_userinfo_masked(text: str) -> str`. When `urlsplit(text)` has a scheme and its
  netloc holds `@`, the netloc's part up to its last `@` becomes `***`, by slicing the netloc out
  of `text` verbatim, so nothing else is normalised. A `ValueError` from `urlsplit` leaves `text`.
  `pydantic_core.Url` and `MultiHostUrl` values are masked as `str(value)`.

- [ ] **Step 1: Write the failing tests** (`_load([[Urls]], {...}).boot_line`):

```python
@pytest.mark.parametrize(("value", "shown"), [
    ("redis://user:pw@cache.example.com:6379/2", "redis://***@cache.example.com:6379/2"),
    ("https://token@example.com/a?b=c#d", "https://***@example.com/a?b=c#d"),
    ("REDIS://u:p@h1:1,h2:2/0", "REDIS://***@h1:1,h2:2/0"),
    ("redis://:pw@/0", "redis://***@/0"),          # no host: still masked (row B7)
    ("https://example.com/a@b", "https://example.com/a@b"),  # an @ in the path is not userinfo
    ("user:pw@host", "user:pw@host"), ("http://[::1", "http://[::1"), ("plain", "plain"),
])
def test_the_boot_line_masks_a_urls_userinfo(value, shown): ...
def test_a_url_at_any_depth_is_masked():  # {"a": ["https://t@example.com"]} and a list[str] item
def test_a_pydantic_url_is_masked():      # AnyUrl field "https://u:p@example.com/" -> "https://***@example.com/"
def test_a_load_error_is_a_config_error():  # isinstance(caught.value, ConfigError) and ValueError
```

- [ ] **Step 2: Run them to see them fail**

Run: `pytest tests/test_config_sources.py -k "url or config_error" -v`
Expected: FAIL: the line shows `user:pw@`; `ConfigError` is not importable.

- [ ] **Step 3: Implement** `_userinfo_masked` and `class ConfigError(ValueError)` (a config that
  did not load: the message names each path and its source); both `raise ValueError("the config
  did not load:...")` in `_load` raise it.

- [ ] **Step 4: Run** `pytest` and `ruff check .`. Expected: all pass.

- [ ] **Step 5: Spec and changelog.** The spec edits under Files. Under `[Unreleased]`:
  - `### Added`: `- **One log format and level for every server**: the logging section (LOG_LEVEL, LOG_FORMAT, LOG_LEVELS, LOG_CLIENT_LEVEL), uvicorn's lines included, with mcp.logs to hold or quiet a logger.`
  - `### Changed`: `- **BREAKING:** serving.log_level is logging.level (LOG_LEVEL and --log-level are unchanged); a ServingSettings subclass restating log_level drops it, and run() takes no uvicorn log_config.`
  - `### Fixed`: `- The boot line writes a URL's credentials as ***.`

- [ ] **Step 6: Commit** (wiki first, then here):
  `feat(config): the boot line masks a URL's userinfo; part 1's spec`

---

## Part 2: the CLI (CLI-1 to CLI-8 but `generate`, CMP-8's `commands`, FAC-13's CLI names)

Four tasks: the entrypoint and its stages, commands from components, help and version, and the
refused boot with the exports.

### Task 5: `Cli`: the command word, the stages, the built-ins and the exit codes (CLI-2 to CLI-4, CLI-7, CLI-8)

**Files:**
- Create: `kubed/mcp/cli.py`
- Modify: `kubed/mcp/__init__.py` (`ConfigError` eager; `Cli`, `Command`, `Refused` in `_LAZY`)
- Test: `tests/test_cli.py` (new), `tests/test_facade.py` (the new names; `kubed.mcp.cli` in the
  import-rules table with `{"_config", "logs", "components", "_builtins"}`)

**Interfaces:**
- Consumes: `load_config`, `config_schema`, `LoadedConfig`, `ConfigError` (Task 4),
  `_components`, `_check_hook_mapping`, `LOGS._setup` (Task 2).
- Produces, in `kubed/mcp/cli.py`:
  - `Stage = Literal["compose", "load", "build"]`.
  - `class Refused(Exception)`: `__init__(self, message: str, *, code: int = 1)`; `.code`.
  - `@dataclass(frozen=True) class Command`: `fn: Callable[[Invocation], int | None]`,
    `stage: Stage`, `help: str`; `__post_init__` refuses another stage (`ValueError`), an `fn`
    not callable or a `help` not a `str` (`TypeError`).
  - `@dataclass(frozen=True) class Invocation`: `cli: Cli`, `command: str`, `argv: tuple[str, ...]`
    (the tokens after the command word), `environ: Mapping[str, str]`,
    `loaded: LoadedConfig | None` (from `load` on), `mcp: QuickMCP | None` (at `build`).
  - `class Cli`: `__init__(self, prog: str, *, build: Callable[[LoadedConfig], QuickMCP],
    sections: Iterable[type[BaseModel]] = (), components: Iterable[Component] = (),
    hooks: Mapping[str, Callable[[Config], BaseModel]] | None = None,
    commands: Mapping[str, Command] | None = None)`; `__call__(self, argv: Sequence[str] | None =
    None, environ: Mapping[str, str] | None = None) -> int`; read-only `prog`, `sections`
    (the components' sections, then `sections`, as `load_config` composes them), `hooked:
    frozenset[str]`, `commands: Mapping[str, Command]`.
  - `BUILTIN_COMMANDS`: `schema` (compose, `"print the config's JSON Schema"`), `check` (load,
    `"load the config, print its boot line and exit"`), `serve` (build, `"run the server (the
    default)"`).

- [ ] **Step 1: Write the failing tests** in `tests/test_cli.py`. `cli(argv, environ={})` runs a
  `Cli("t", build=lambda loaded: QuickMCP("t", loaded=loaded))`, with `FastMCP.run` recorded by
  the `ran` fixture:

```python
def test_no_command_serves_with_every_token():
    assert cli(["--port", "9000"]) == 0 and ran == [{"transport": "stdio", "show_banner": False}]
def test_schema_prints_the_composed_schema(capsys):
    assert cli(["schema"]) == 0
    assert json.loads(capsys.readouterr().out) == config_schema(*sections)  # a component's section included
def test_check_prints_the_boot_line(capsys):
    assert cli(["check", "--port", "9000"]) == 0
    assert capsys.readouterr().out == 'config: serving.port=9000 (arg --port)\n'
def test_an_unknown_command_exits_2(capsys):
    assert cli(["shcema"]) == 2
    assert capsys.readouterr().err == "t: unknown command 'shcema'; the commands are check, schema and serve\n"
def test_a_compose_command_takes_no_arguments(capsys):  # ["schema", "--port", "1"] -> 2, "t: schema takes no arguments"
def test_a_load_error_prints_every_line_and_exits_2(capsys):  # Review Focus 4
    code = cli([], environ={"PORT": "x", "LOG_LEVEL": "loud", "TRANSPORT": "?"})
    out, err = capsys.readouterr()
    assert code == 2 and out == "" and err.startswith("t: the config did not load:\n")
    assert "serving.port (env PORT)" in err and "logging.level (env LOG_LEVEL)" in err
    assert "Traceback" not in err
def test_a_config_error_from_build_exits_2():      # build raises ConfigError("grid.url is required")
def test_refused_exits_with_its_code(capsys):     # Refused("no access", code=3) -> 3, "t: no access\n"
@pytest.mark.parametrize("code", [0, 2, -1])
def test_refused_takes_1_or_3_and_up(code):       # ValueError
def test_anything_else_exits_1_with_its_traceback(capsys):  # RuntimeError("x") -> 1, "Traceback" in err
def test_a_refused_inside_an_exception_group_keeps_its_code():  # BaseExceptionGroup("g", [Refused("r", code=4)]) -> 4
def test_an_interrupt_exits_130():
def test_build_must_return_the_server_built_from_its_config():  # QuickMCP("t", environ={}) -> 1, TypeError
def test_logging_is_set_up_before_the_build(capsys, logs_kept):
    # build logs at debug on "kubed.build" with LOG_LEVEL=DEBUG: the line is on stderr in the format
def test_schema_and_check_import_no_fastmcp():    # _fresh() from test_facade: a server module, then
    # Cli("t", build=...)(["schema"]) and (["check"], environ={}): "fastmcp" not loaded
def test_a_cli_reads_sys_argv_and_os_environ_when_called_bare(monkeypatch):
```

- [ ] **Step 2: Run them to see them fail**

Run: `pytest tests/test_cli.py -v`
Expected: FAIL with `ModuleNotFoundError: No module named 'kubed.mcp.cli'`.

- [ ] **Step 3: Implement** `Cli.__call__` in CLI-8's order with design call 10: the tokens up to
  `--`; help and version (until Task 7, `_help` returns the usage line alone and `_version`
  returns `unknown`); the command word; then each stage up to the command's, `LOGS._setup(provided
  LoggingSettings, replace_root=True)` just before `build`. One `try` around the stages maps
  errors by `_exit_for(error: BaseException) -> tuple[int, str | None]`, which searches
  exception groups depth first. Messages go to `sys.stderr`, output to `sys.stdout`.

- [ ] **Step 4: Run** `pytest` and `ruff check .`. Expected: all pass.

- [ ] **Step 5: Commit:** `feat(cli): Cli runs schema, check and serve at their stages, with fixed exit codes`

---

### Task 6: Commands from components and `commands=` (CLI-5, CMP-8's `commands`)

**Files:**
- Modify: `kubed/mcp/components.py`: `Component.commands: Mapping[str, Command] =
  MappingProxyType({})`, typed under `TYPE_CHECKING`; the docstring's fifth member
- Modify: `kubed/mcp/cli.py`: `_commands(components, commands) -> Mapping[str, Command]`
- Test: `tests/test_cli.py`

**Interfaces:**
- Consumes: Task 5's `Command`, `Invocation`, `BUILTIN_COMMANDS`.
- Produces: `Cli.commands`, the merged mapping, read-only, by design call 10's precedence.

- [ ] **Step 1: Write the failing tests:**

```python
def test_a_component_adds_a_command(capsys):
    class Dump(Component):
        commands = {"dump": Command(lambda inv: print(inv.loaded.config.serving.port), "load", "print the port")}
    assert Cli("t", build=build, components=[Dump()])(["dump", "--port", "7"], environ={}) == 0
    assert capsys.readouterr().out == "7\n"
def test_a_commands_return_is_its_exit_code():          # fn returns 5 -> 5; None -> 0
def test_a_component_replaces_a_built_in():             # "check" from a component wins
def test_commands_replace_a_components_and_a_built_in():
    # commands={"serve": Command(own, "build", "...")}: own(inv) gets inv.mcp, FastMCP.run not called
def test_two_components_naming_one_command_is_a_value_error():
    with pytest.raises(ValueError, match="the command 'dump' is contributed by both A and B"): Cli(...)
@pytest.mark.parametrize("name", ["", "Dump", "-x", "a b", "1x"])
def test_a_command_name_is_a_word(name):                 # ValueError at Cli(...)
def test_a_command_at_compose_gets_no_config():          # inv.loaded is None and inv.mcp is None
def test_commands_and_its_values_are_checked():          # a non-mapping, a non-Command value: TypeError
```

- [ ] **Step 2: Run them to see them fail**

Run: `pytest tests/test_cli.py -k command -v`
Expected: FAIL: `dump` is an unknown command.

- [ ] **Step 3: Implement** `_commands` and read it in `Cli.__init__`. A component's
  `commands` that isn't a mapping of names to `Command` is a `TypeError` naming its class.

- [ ] **Step 4: Run** `pytest` and `ruff check .`. Expected: all pass.

- [ ] **Step 5: Commit:** `feat(cli): components and servers add or replace commands`

---

### Task 7: Help and version (CLI-6)

**Files:**
- Modify: `kubed/mcp/_config.py`: `_Item` gains `info: FieldInfo`, last; `_walk_items` sets it
- Modify: `kubed/mcp/cli.py`: `_help(cli: Cli) -> str`, `_version(prog: str) -> str`
- Test: `tests/test_cli.py`

**Interfaces:**
- Consumes: `_compose(sources, hooked=)` and its items; `_json`, `_masked` (Task 4).
- Produces: the help text, exactly:

```
usage: <prog> [<command>] [--<flag> <value> ...]

commands:
  <name>  <help>                       (one per command, sorted by name)

config, from a YAML file, then env vars, then flags:
  --config-file  CONFIG_FILE
      The YAML file the config is read from; none is read unless named.
  <path>  [<flag>]  [<env>]  default <json> | required | sensitive
      <description, when the field has one>
```

  One entry per leaf item, and per non-leaf item that declares a name, in item order (depth first,
  declaration order). An item under a hooked key shows no flag and no env, which aren't read. The
  default is the field's own (`info.default`, or `a factory` for a `default_factory`), written by
  `_json(_masked(...))`; a sensitive item shows `sensitive` and never its default.

- [ ] **Step 1: Write the failing tests:**

```python
@pytest.mark.parametrize("argv", [["-h"], ["--help"], ["check", "--port", "1", "-h"], ["bogus", "--help"]])
def test_help_anywhere_before_a_double_dash_prints_and_exits_0(argv, capsys): ...
def test_a_help_after_a_double_dash_is_not_help():   # ["--", "-h"] -> 2, a load error
def test_help_names_every_item_at_any_depth(capsys):
    # a section with a nested model two levels down, each leaf with doc, env and arg
    assert "  outer.inner.deep  --deep  DEEP  default 3\n      How deep.\n" in out
def test_help_never_shows_a_sensitive_default(capsys):  # telemetry.profiles ... sensitive, no default
def test_help_shows_no_names_for_a_hooked_section(capsys):  # hooks={"serving": f}: "serving.port  default 8000"
def test_help_lists_a_components_command(capsys):
def test_version_prints_the_distribution(capsys):
    assert Cli("kubed-mcp", build=build)(["--version"]) == 0
    assert capsys.readouterr().out == f"kubed-mcp {kubed.mcp.__version__}\n"
def test_version_reads_the_console_scripts_distribution(monkeypatch, capsys):
    # entry_points(group="console_scripts", name="mcp-kb") -> an EntryPoint whose dist.version is "1.2.3"
def test_an_unknown_distribution_is_unknown(capsys):     # "nope unknown\n"
```

- [ ] **Step 2: Run them to see them fail**

Run: `pytest tests/test_cli.py -k "help or version" -v`
Expected: FAIL: Task 5's stubs print nothing.

- [ ] **Step 3: Implement** `_help` and `_version` (design call 10).

- [ ] **Step 4: Run** `pytest` and `ruff check .`. Expected: all pass.

- [ ] **Step 5: Commit:** `feat(cli): --help from the config's items at any depth, and --version`

---

### Task 8: A refused boot keeps its code, the real entrypoint, and part 2's spec

**Files:**
- Modify: `kubed/mcp/app.py`: `_with_teardown` gains `on_fail: Callable[[BaseException], None]`,
  called with what `_start_all` or the server's lifespan entry raised before it yielded;
  `QuickMCP._boot_error: BaseException | None`
- Modify: `kubed/mcp/cli.py`: `serve` raises `mcp._boot_error` again once `run()` returns
- Create: `tests/cli_server.py`: `cli = Cli("cli-server", build=..., components=[Gate()])`, where
  `Gate.start` raises `Refused("gate closed", code=3)` when `GATE=closed`; ends
  `raise SystemExit(cli())`
- Test: `tests/test_cli.py`
- Spec: `cli.md` (CLI-1 to CLI-8 but CLI-4's `generate` row, which stays *(proposed)* as its own
  sentence; CLI-7's one-line rule as design call 10 settles it), `components.md` (CMP-8's
  `commands` member), `facade.md` (FAC-13's CLI and logging names; the row keeps its tag for
  Epic 9's). `CHANGELOG.md`.

**Interfaces:**
- Consumes: Tasks 5 to 7.
- Produces: `QuickMCP._boot_error`, read by `serve` alone.

- [ ] **Step 1: Write the failing tests:**

```python
def test_a_refused_start_on_http_exits_with_its_code():  # Review Focus 5
    process = subprocess.run([sys.executable, str(CLI_SERVER), "--transport", "http", "--port", str(free)],
                             env={**os.environ, "GATE": "closed"}, capture_output=True, text=True, timeout=30)
    assert process.returncode == 3 and "cli-server: gate closed" in process.stderr
def test_a_refused_start_on_stdio_exits_with_its_code():  # stdin closed at once; returncode 3
def test_the_entrypoint_serves_and_stops_cleanly():       # served(script=CLI_SERVER): SIGTERM -> 0
def test_the_entrypoint_exits_2_on_a_config_error():      # PORT=x -> 2, one "cli-server: " prefix
def test_kubed_mcp_exports_the_cli_names():
    from kubed.mcp import Cli, Command, ConfigError, Logs, LoggingSettings, Refused
    assert Cli is kubed.mcp.cli.Cli and ConfigError is kubed.mcp._config.ConfigError
```

- [ ] **Step 2: Run them to see them fail**

Run: `pytest tests/test_cli.py -k "refused_start or entrypoint or exports" -v`
Expected: FAIL: the HTTP run exits 0, as uvicorn returns from a failed startup.

- [ ] **Step 3: Implement** `on_fail` and the re-raise.

- [ ] **Step 4: Run** `pytest` and `ruff check .`. Expected: all pass.

- [ ] **Step 5: Spec and changelog.** The spec edits under Files. Under `[Unreleased]` `### Added`:
  `- **kubed.mcp.Cli, a server's whole entrypoint**: serve, schema and check, --help from the config, --version, fixed exit codes, and commands from components.`

- [ ] **Step 6: Commit** (wiki first, then here):
  `feat(cli): a refused boot exits with its code; part 2's spec`

---

## Self-review

- **Coverage.** LOG-2, CMP-8's logging built-in: Task 1. LOG-1's composition, LOG-3's root and
  libraries, LOG-4, LOG-5, LOG-6: Task 2. APP-16, LOG-3's uvicorn, FastMCP and embedded clauses,
  LOG-7: Task 3. CFG-19, `ConfigError`, part 1's tags: Task 4. CLI-1 to CLI-4 (but `generate`),
  CLI-7, CLI-8: Task 5. CLI-5, CMP-8's `commands`: Task 6. CLI-6: Task 7. CLI-7 for a boot that
  fails while serving, FAC-13's CLI and logging names, part 2's tags: Task 8. Not here: CLI-4's
  `generate` (OAS-12), CMP-8's openapi and health, FAC-13's Epic 9 names.
- **Names.** `LoggingSettings`, `Level` (Task 1) are read in Tasks 2, 3 and 5; `LOGS._setup` (Task 2)
  in Tasks 3 and 5; `logs_kept` (Task 2) in Tasks 3 and 5; `ConfigError` (Task 4) in Task 5;
  `_masked`, `_json` and `_Item.info` in Task 7; `served(script=)` (Task 3) in Task 8.
- **Review Focus.** Each line names its task's test.
