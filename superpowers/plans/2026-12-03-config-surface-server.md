# Transport at the top, `serving` becomes `server` Implementation Plan

> **History.** Written on 2026-12-03 for sub-issue #152, PR #160: Task 5 of [the config-surface
> plan](2026-12-03-config-surface.md). It includes the parent's ruling that CFG-21 is built in
> stages across Tasks 5 to 7, the decisions in #152's notes, and what a check against `issue-147`'s
> code after #156 to #159 found. This file is Task 5's record and overrides that plan's Task 5 text
> where they differ. Built in PR #160. It builds [components](../specs/components.md) CMP-10,
> [app](../specs/app.md) APP-17 and APP-18, [cli](../specs/cli.md) CLI-9 and
> [config](../specs/config.md) CFG-21 (for `STORE_URL` and `TASKS_*`; the `OPENAPI_*` and `HEALTH_*`
> entries are added by Tasks 6 and 7). It also builds the `transport` and `server` parts of CMP-9,
> CMP-11, CMP-12, CFG-20 and FAC-14. It overtakes 0.9's `serving` section, `ServingSettings` and the
> hook key `serving`.

> **For agentic workers:** REQUIRED SUB-SKILL: Use skill://superpowers/subagent-driven-development/SKILL.md (recommended) or skill://superpowers/executing-plans/SKILL.md to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** `transport` is an item at the top of every config, `stdio` by default. The HTTP settings
are the `server` section (`ServerSettings`). `run()` reads `server` only off stdio. A leftover
`STORE_URL` or `TASKS_*` variable fails the load, and the error names what replaced it.

**Architecture:** `_Top`, the frozen base of the composed config in `_config.py`, gains the field
`transport`, so it is an item like a root field and needs no section. `_compose` refuses any
section that would shadow it. `ServingSettings` loses `transport` and is renamed `ServerSettings`
at the key `server`. `run()` reads `self._config.transport`. A table in `_config.py` maps each
removed env var to its replacement, and `_load`'s environ branch reports the ones that are set,
alongside the load's other errors.

**Tech Stack:** Python 3.11+, FastMCP `>=4.2,<5`, pydantic `>=2.12`, pytest with
`pytest-asyncio` (`asyncio_mode = "auto"`), and ruff.

**Spec:** [components.md](../specs/components.md) CMP-4, CMP-6 and CMP-9 to CMP-12,
[config.md](../specs/config.md) CFG-3, CFG-4, CFG-15, CFG-20 and CFG-21,
[app.md](../specs/app.md) APP-7, APP-8, APP-17 and APP-18, [cli.md](../specs/cli.md) CLI-9,
[facade.md](../specs/facade.md) FAC-11 and FAC-14, and [the design](2026-12-03-config-surface-design.md)
D1 and D2. This change needs no spec file of its own: the design it settles is below.

## The design this settles

- **`transport` (CMP-10).** `_Top` moves below `Field` in `_config.py`, and gains this field.
  The doc text is the one `ServingSettings.transport` has today, so the schema's description
  doesn't change:

  ```python
  class _Top(Config):
      model_config = ConfigDict(frozen=True)
      transport: Literal["stdio", "http", "sse", "streamable-http"] = Field(
          "stdio", doc="The transport FastMCP serves on.", env="TRANSPORT", arg="--transport"
      )
  ```

  `_walk_items` walks the composed model's fields, and those include `_Top`'s. So `transport` is
  an item: it is a leaf with the path `transport`, it appears in `config_sources`, the boot line and
  the schema, and the conftest env scrub covers it. `_Top` is the deepest base, so `transport` is
  the **first** item of every composition.
- **Nothing may shadow it (CMP-9, CFG-3).** The root comes first in `create_model`'s bases, so a
  root field named `transport` would silently replace `_Top`'s, and so would a section at that key.
  In `_compose`, after `root = held.get(None)` and before the loop over `held`, for each `name` in
  `_Top.model_fields`, raise a `ValueError` with these exact texts:

  | Case | Text |
  |---|---|
  | `name in root.model_fields` | `The key 'transport' is a field of the root section Mine, and the config's own item transport` |
  | `hasattr(root, name)` (a property, a method, a computed field) | `The key 'transport' is an attribute of the root section Mine, and the config's own item transport` |
  | `name in held` (a `@config("transport")` section) | `The key 'transport' is the config's own item transport, and the key of Mine` |

- **A clash on `TRANSPORT` gives no hook hint.** Today `_check_names` tells the clash's built-in
  side to `hook the built-in`. For a 0.9 server that keeps
  `transport = Field("http", env="TRANSPORT", arg="--transport")` in its `@config("server")`
  subclass, that hint is wrong: hooking `server` would make the load pass with `server.transport`
  never read, and the server would serve stdio. So when either item is a `_Top` field
  (`len(i.loc) == 1 and i.loc[0] in _Top.model_fields`), the hint is
  `f"; the top-level item {top.path} takes no hook: drop {other.path}'s {kind}={name!r}"`, where
  `kind` is the loop's `"env"` or `"arg"`. In full:
  `The env var 'TRANSPORT' is declared by both transport and server.transport; the top-level item transport takes no hook: drop server.transport's env='TRANSPORT'`.
  This is a decision of this plan (Review Focus 1), and Dr K's to overrule. *Amended by the final
  review:* a hooked section's names are skipped by every other check, but not by this one, so a
  `server` subclass that keeps `env='TRANSPORT'` gets this error even when `server` is hooked.
- **`no_builtins` removes `transport` too.** The fixture (`tests/conftest.py`) stands for "no
  built-in sections", and five tests in `test_config.py` and all of `test_config_sources.py` assert
  a composition's exact keys, items or sources under it. With `transport` on `_Top` they would all
  change. So the fixture also patches `kubed.mcp._config._Top` with a module-level
  `class _NoTop(Config)` that has `model_config = ConfigDict(frozen=True)` and no fields. `_compose`,
  the root checks and the `_check_names` hint all read the module global `_Top` at call time, so
  the patch reaches all of them. Those tests stay unchanged.
- **`server` (CMP-11, all but `openapi`).** `@config("server") class ServerSettings(Config)` has
  `host`, `port` and `graceful_timeout`, exactly as `ServingSettings` had them (the same types,
  defaults, `ge=0`, env, arg and doc), and no `transport`. Its docstring is "What an HTTP transport
  serves with: `QuickMCP.run()` reads it off stdio", followed by the subclassing paragraph with
  `@config("server")`. `_ServingComponent` becomes `_ServerComponent`, with the docstring "Takes
  `server`, which `QuickMCP.run()` reads off stdio: it does nothing else." `BUILTINS` and
  `_builtin_components` keep their order, with `ServerSettings` and `_ServerComponent` first.
  `_builtin_keys()`, and so the hook keys and the hook order, follow by themselves:
  `server, telemetry, delivery, logging, openapi, health, redis, store`.
  `hooks={"transport": ...}` is already `_check_hooks`'s `ValueError`.
- **`run()` (APP-17, APP-18).**
  - `run` reads `server = self._provided[ServerSettings]`, `logs` as today, and
    `_refuse_serving_options(self._config, server, logs, http_options)`. Then it calls
    `self._serve(self._config.transport, server, http_options)`.
  - `_serve(transport: str, server: ServerSettings, http_options: dict[str, Any]) -> None` makes the
    stdio call, `transport="stdio", show_banner=False`, with nothing of `server`. Otherwise it makes
    today's HTTP call, with `transport=transport` and `server.host`, `server.port` and
    `server.graceful_timeout`.
  - `_refuse_serving_options(config: BaseModel, server: ServerSettings, logging_: LoggingSettings, http_options: Mapping[str, Any]) -> None`:
    - `host` and `port` go through `_set_it(server, "server", key)`, and so does the
      `uvicorn_config['timeout_graceful_shutdown']` case, with `"graceful_timeout"`.
    - `transport` goes through a new `_set_top(config: BaseModel, field: str) -> str`. It reads the
      field's `env` and `arg` from `type(config).model_fields[field]`, as `_set_it` does, and returns
      `set transport in the config (TRANSPORT, --transport, a transport: file key)`. It has no hook
      clause.
    - The texts are APP-18's:
      - `run() takes no 'port': set server.port in the config (PORT, --port, a server: file key) or through hooks={'server': ...}`
      - `run() takes no 'transport': set transport in the config (TRANSPORT, --transport, a transport: file key)`
- **CFG-21: removed variables.** Beside the root checks in `_config.py`:

  ```python
  # The env vars a config no longer reads, each with what replaced it (CFG-21).
  _REMOVED_ENV: dict[str, str] = {
      "STORE_URL": "set store.engine (STORE_ENGINE) and the redis section (REDIS_*)",
      "TASKS_URL": "the tasks run on the store's engine (STORE_ENGINE, REDIS_*)",
      "TASKS_NAME": "Docket is named <store prefix>-tasks (STORE_PREFIX)",
      "TASKS_CONCURRENCY": "pass TasksComponent(concurrency=...) in code",
      "TASKS_CHECK_INTERVAL": "pass TasksComponent(check_interval=...) in code",
      "TASKS_EXECUTION_TTL": "pass TasksComponent(execution_ttl=...) in code",
      "TASKS_ENCRYPTION_KEY": "pass TasksComponent(encryption_key=...) in code",
  }
  ```

  `_removed_env(items: Sequence[_Item], environ: Mapping[str, str]) -> list[str]` returns, in the
  table's order, one line for each name that:
  - is set in `environ` and not blank (CFG-10), and
  - no item that is read declares as its `env`. A server's own section that still reads
    `TASKS_URL` keeps it. *Amended by the final review:* the plan first ran the check over every
    item, hooked ones included, but only a built-in's key can be hooked and a hooked item's env is
    never read, so `_load` passes `read`, and a hooked section's `STORE_URL` is still refused.

  Each line is `f"  the environment ({Source('env', name)}): no item reads it any more; {replacement}"`,
  for example
  `  the environment (env STORE_URL): no item reads it any more; set store.engine (STORE_ENGINE) and the redis section (REDIS_*)`.
  It never holds the value. `_load` calls it only in the environ branch, right after `_read_env`:
  `lines += env_errors + _removed_env(items, environ) + arg_errors`. So a config given in code
  (`values=`) checks nothing, and the lines join the one `ConfigError`.
  - **Env vars only.** A removed flag (`--store-url`, `--tasks-*`) is already `_read_argv`'s unknown
    flag, and the CFG-21 row speaks of variables.
  - **Exact names, not a `TASKS_` prefix.** 0.9 read exactly these six, and a prefix would refuse
    an unrelated `TASKS_*` that something else in the container sets. The row is rewritten to say
    so.
  - Tasks 6 and 7 add their rows to the table. The conftest scrub deletes every key of
    `_REMOVED_ENV` from `os.environ` too, so a runner that sets one never fails a test built
    without `environ=`.
- **Docstrings and texts that still say `serving`.**
  - `_config.py`: `_load`'s hook-key list becomes `server`, `telemetry`, `delivery`, `logging`,
    `openapi`, `health`, `redis` or `store`, and gains two sentences: "`transport` is the config's
    own item, which no hook supplies." and "An env var the config no longer reads, which no item
    declares, is a load error naming what replaced it." `_BAD_HOOKED` becomes
    `hooked= takes an iterable of built-in keys, such as ['server']`.
  - `_builtins.py`: the module docstring's list becomes `server`, `telemetry`, `delivery`,
    `logging`, `openapi`, `health`, `redis` and `store`.
  - `components.py`: the module docstring says "Server, telemetry, … and store" in place of
    "Serving".
  - `app.py`: `QuickMCP`'s docstring lists the sections and the hook keys as above, and says that
    `transport` is the config's own item. `run`'s docstring says it serves "on the config's
    `transport`, with the `server` section off stdio", and refers to `server.graceful_timeout`.
  - `__init__.py`: the eager import, `__all__` and the docstring list have `ServerSettings` in
    place of `ServingSettings`, in alphabetical order.
- **CHANGELOG**, `[Unreleased]` → `### Changed`, after the three existing lines:
  - "**BREAKING:** `serving:` is `server:`, and `serving.transport` is the top-level `transport`
    (still `stdio` by default): a server that restated it as `http` drops that, and its image sets
    `TRANSPORT=http`. `ServingSettings` is `ServerSettings`, and the hook key `serving` is `server`."
  - "**BREAKING:** a leftover `STORE_URL` or `TASKS_*` variable fails the boot, naming what
    replaced it."

### Checked against the code (`issue-147` after #159; the wiki as checked out)

1. **`_Top` is at `_config.py:107`, above `Field` (`:175`).** It has to move below `Field`. Nothing
   else refers to it but `_compose` (`:829`).
2. **`create_model("Config", __base__=(root, _Top))`** (`:829-830`) puts the root's fields ahead of
   `_Top`'s. That is why the shadow checks are needed. `_check_key` lets `@config("transport")`
   through, as it should: the refusal belongs to composition.
3. **`_check_hooks` (`:88-104`) reads `_builtin_keys()`.** `redis` has been a hook key since Task 1.
   CMP-6, CFG-15 and `_load`'s docstring never listed it. This plan fixes all three.
4. **`_load`'s environ branch** (`:1770-1794`) is the one place env vars are read, and `items` there
   is the whole composition, hooked items included.
5. **`self._config` is set at `app.py:388`**, before anything can call `run()`.
6. **`no_builtins` users**: `test_config.py:239, 302, 337, 580, 837` and the whole of
   `test_config_sources.py`. Without the `_NoTop` patch, `:305`, `:340`, `:583` and `:841` would
   gain `transport`.
7. **The tests that name `serving` beyond the epic plan's list**: `test_docs.py:73`,
   `test_openapi_builtin.py:75` and `test_health.py:320`. The last one asserts that no component
   reports under `serving`. That would pass vacuously after the rename, so it is retargeted to
   `server`. The other hits for the word (`test_state_warm.py`, `test_entrypoints.py`,
   `test_tasks.py`, `test_telemetry.py`, `test_skills.py`, `test_shutdown.py`, `test_plugins.py`,
   `gateway_server.py`) are the verb "serving" and stay. The `TRANSPORT`, `HOST` and `PORT` env vars
   in `tests/gateway_server.py`, `shutdown_server.py`, `log_server.py` and `test_profile_cost.py` are
   unchanged.
8. **`facade.md` FAC-11** is a built row that lists `ServingSettings` among the eager names, and
   FAC-14 overtakes only FAC-2 and FAC-12. So FAC-11's one name changes here. FAC-2 and FAC-12 are
   left to Task 8, as Task 4 left `TasksSettings`.
9. **`HTTP-Surface-Guide.md:75`'s `serving:` example** is Task 8's (that plan names it).
10. **The wiki branch is `issue-152`**, as Tasks 2 to 4 used their own. `issue-147` takes it when
    this PR merges.

## Global Constraints

- **Git.** Every commit is signed (never `--no-gpg-sign`). Stage exact paths with `git add <path>`:
  never `git add -A`, `git add .` or `git commit -a`. Never force-push and never `git stash`.
- **Every task ends green:** `.venv/bin/python -m pytest -q -p no:cacheprovider` and
  `.venv/bin/ruff check .` from the repository root (CI runs `pytest` in `test.yml` and
  `ruff check .` in `lint.yml`). No `pyproject.toml` change, so no reinstall.
- **The redis legs are CI-only.** They skip unless `STORE_TEST_REDIS_URL` is set. Never report one
  as verified here. Nothing in this plan needs a Redis server.
- **Never loosen an assertion.** A test that must change asserts at least as much of the new
  behaviour. A test of something removed is deleted and named under "Breaks on purpose".
- **Hosts go in module constants**, and asserts compare whole strings, for CodeQL.
- **No secret in an error, a log line or a repr.** Test secrets are made-up strings (`s3cret`). No
  real hostnames or names.
- **Names.** `TRANSPORT`, `--transport`, `HOST`, `PORT`, `GRACEFUL_TIMEOUT` and their flags keep
  their names. `kubed/` stays a PEP 420 namespace, with no `__init__.py`.
- **Tests** carry `pytestmark = pytest.mark.unit` (each file already does), go through
  `QuickMCP(...)`, `load_config(...)`, `Cli` or `_compose`/`_load` as their neighbours do, and set a
  source with `environ=`, `argv=` or `config=`.
- **The spec goes in the same PR.** In `docs/`, commit on the wiki branch `issue-152`, push with
  `git push git@github.com:kubed-io/quick-mcp.wiki.git HEAD:refs/heads/issue-152`, then commit the
  `docs` pointer here. Never push the wiki's `issue-147` or `master`. Spec text is present tense,
  with no issue numbers and no names but Dr K.

## Review Focus

1. **A 0.9 server that renames its subclass to `@config("server")` and keeps
   `transport = Field("http", env="TRANSPORT", arg="--transport")`.** The person expects to be told
   to drop it, not advised to hook `server`, which would quietly serve stdio. Task 1,
   `test_a_server_section_keeping_transport_is_told_to_drop_it`.
2. **`TRANSPORT=stdio` in an image beside a file that says `transport: http`** (D1). The env var
   wins. Task 1, `test_an_env_transport_beats_the_files`.
3. **A 0.9 file's `serving:` or `tasks:` key.** The load fails, naming the key and the file. Task 1,
   `test_a_0_9_files_serving_key_fails_the_load`.
4. **A manifest that leaves `STORE_URL=` empty.** Blank means unset (CFG-10), so it loads. Task 2,
   `test_a_blank_or_unrelated_variable_is_ignored`.
5. **A removed variable holding a secret** (`TASKS_ENCRYPTION_KEY`, or a `STORE_URL` with a
   password). The error names the variable and never the value. Task 2,
   `test_a_removed_variable_never_shows_its_value`.

---

### Task 1: `transport` at the top, the `server` section, and `run()`

**Delivers:** CMP-10, APP-17, APP-18, CLI-9, and the `transport` and `server` parts of CMP-9,
CMP-11, CMP-12, CFG-20 and FAC-14.

**Files:**
- Modify:
  - `kubed/mcp/_config.py`: `_Top` moved and given `transport`, the shadow checks in `_compose`,
    the `_check_names` hint, `_load`'s docstring and `_BAD_HOOKED`.
  - `kubed/mcp/_builtins.py`, `kubed/mcp/app.py`, `kubed/mcp/__init__.py` and
    `kubed/mcp/components.py` (docstring).
  - `CHANGELOG.md`.
- Test:
  - `tests/conftest.py` (`_NoTop`).
  - `tests/test_components.py`, `test_load_config.py`, `test_cli.py`, `test_logging.py`,
    `test_app.py`, `test_generate.py`, `test_facade.py`, `test_config.py`, `test_docs.py`,
    `test_openapi_builtin.py` and `test_health.py`.

**Interfaces:**
- Consumes: `_builtin_keys()`, `_check_hooks`, `_set_it`, and the `ran` fixture (it records
  `FastMCP.run`'s kwargs).
- Produces:
  - `loaded.config.transport`.
  - `kubed.mcp.ServerSettings` (`@config("server")`: `host`, `port`, `graceful_timeout`).
  - `_ServerComponent`.
  - The hook key `server`.
  - `_serve(transport, server, http_options)` and `_set_top(config, field)`.

  Tasks 6 and 7 add `openapi` to `ServerSettings` and remove two sections from `BUILTINS`.

- [ ] **Step 1: Write the new tests in `tests/test_components.py`.** Rename `Pod` to a
  `@config("server")` subclass of `ServerSettings` that restates only
  `host: str = Field("0.0.0.0", env="HOST", arg="--host")`.
  - `test_transport_is_a_top_level_item_defaulting_to_stdio` (CMP-10):
    - `QuickMCP("t", environ={}).config.transport == "stdio"`.
    - `items = {i.path: i for i in _compose([]).items}`. Then
      `(items["transport"].env, items["transport"].arg) == ("TRANSPORT", "--transport")`,
      `"server.transport" not in items`, and `_compose([]).items[0].path == "transport"`.
    - `prop = config_schema()["properties"]["transport"]`. Then
      `set(prop["enum"]) == {"stdio", "http", "sse", "streamable-http"}`,
      `prop["default"] == "stdio"`, and `(prop["env"], prop["arg"]) == ("TRANSPORT", "--transport")`.
  - `test_transport_is_read_from_every_source(tmp_path, how)`, parametrized over `file`, `env`,
    `arg` and `code`. Each source gives `mcp.config.transport == "http"`, and
    `mcp.config_sources["transport"]` is the source that set it:
    - `file`: a file `transport: http\n` through `CONFIG_FILE` gives `Source("file", str(path))`.
    - `env`: `environ={"TRANSPORT": "http"}` gives `Source("env", "TRANSPORT")`.
    - `arg`: `argv=["--transport", "http"], environ={}` gives `Source("arg", "--transport")`.
    - `code`: `config={"transport": "http"}` gives `Source("code")`.
  - `test_an_env_transport_beats_the_files(tmp_path)` (Review Focus 2):
    - A file `transport: http\n` with `environ={"CONFIG_FILE": str(path), "TRANSPORT": "stdio"}`
      loads `"stdio"`, and `config_sources["transport"] == Source("env", "TRANSPORT")`.
    - Adding `argv=["--transport", "sse"]` loads `"sse"` from `Source("arg", "--transport")`.
  - `test_a_bad_transport_is_a_load_error`: `environ={"TRANSPORT": "ftp"}` raises `ConfigError`
    whose text holds `"  transport (env TRANSPORT): "` and not `"ftp"`.
  - `test_the_boot_line_lists_transport_only_when_set`:
    - `_load([[]], None, environ={}).boot_line == "config: all defaults"`.
    - With `environ={"TRANSPORT": "http"}`, the boot line is
      `'config: transport="http" (env TRANSPORT)'`.
  - `test_server_has_host_port_and_graceful_timeout_with_the_old_names(tmp_path)` (CMP-11):
    - `ServerSettings.model_fields` has exactly `{"host", "port", "graceful_timeout"}`.
    - The defaults are `("127.0.0.1", 8000, 15)`.
    - `QuickMCP("t", environ={"GRACEFUL_TIMEOUT": "-1"})` raises `ConfigError`.
    - A file `server: {port: 9000}\n` gives `mcp.config.server.port == 9000` and
      `config_sources["server.port"] == Source("file", str(path))`.
  - `test_a_0_9_files_serving_key_fails_the_load(tmp_path, key)` (Review Focus 3, CMP-9),
    parametrized over `"serving"` and `"tasks"`. A file `f"{key}: {{port: 9000}}\n"` raises
    `ConfigError`, and its text holds `f"{key} (file {path})"` and
    `"Extra inputs are not permitted"`. Tasks 6 and 7 add `openapi` and `health`.
  - `test_run_reads_transport_and_server(ran)` (APP-17):
    - `QuickMCP("t", environ={"TRANSPORT": "http", "HOST": "0.0.0.0", "PORT": "9", "GRACEFUL_TIMEOUT": "3"}).run()`
      gives `ran[0]["transport"] == "http"`, `ran[0]["host"] == "0.0.0.0"`,
      `ran[0]["port"] == 9` and `ran[0]["uvicorn_config"]["timeout_graceful_shutdown"] == 3`.
    - Then `QuickMCP("t", environ={"PORT": "9"}).run()` gives
      `ran[1] == {"transport": "stdio", "show_banner": False}`.
  - `test_run_refuses_a_serving_setting_naming_the_new_key(kwargs, message)` (APP-18),
    parametrized with `ran`. Each case is `with pytest.raises(TypeError) as raised:
    QuickMCP("t", environ={}).run(**kwargs)`, then `str(raised.value) == message` and `ran == []`:

    | `kwargs` | `message` |
    |---|---|
    | `port=1` | `run() takes no 'port': set server.port in the config (PORT, --port, a server: file key) or through hooks={'server': ...}` |
    | `host="h"` | `run() takes no 'host': set server.host in the config (HOST, --host, a server: file key) or through hooks={'server': ...}` |
    | `uvicorn_config={"timeout_graceful_shutdown": 1}` | `run() takes no uvicorn_config['timeout_graceful_shutdown']: set server.graceful_timeout in the config (GRACEFUL_TIMEOUT, --graceful-timeout, a server: file key) or through hooks={'server': ...}` |
    | `transport="http"` | `run() takes no 'transport': set transport in the config (TRANSPORT, --transport, a transport: file key)` |

    It replaces the `serving` cases of today's parametrized refusal test (`:438` and around).
  - `test_a_hooked_server_leaves_transport_to_the_sources(ran)` (CMP-12). It rewrites the hook at
    `:818` to `ServerSettings(host=config.bind, port=config.port)`.
    - With `hooks={"server": that}` and `environ={"TRANSPORT": "http"}`, `mcp.config.transport == "http"`
      and `config_sources["transport"] == Source("env", "TRANSPORT")`. Every
      `config_sources[f"server.{n}"]` for `host` and `port` is `Source("hook")`.
    - `run()` passes `transport="http"` and the hook's host and port.
    - `QuickMCP("t", hooks={"transport": lambda c: c}, environ={})` raises `ValueError`. Its text
      holds `"one of 'server', 'telemetry', 'delivery', 'logging', 'openapi', 'health', 'redis', 'store'; got 'transport'"`.
  - `test_a_section_shadowing_transport_is_refused` (CMP-9). Each of these raises `ValueError`
    with the design's exact text, through `_compose([[cls]])`:
    - a `@config()` root `Mine(Config)` with a field `transport: str = "x"`;
    - a root `Mine(Config)` with a `@property def transport(self) -> str`;
    - a `@config("transport") class Mine(Config)` with a field `x: int = 1`.
  - `test_a_server_section_keeping_transport_is_told_to_drop_it` (Review Focus 1). A
    `@config("server") class Old(ServerSettings)` with
    `transport: Literal["stdio", "http", "sse", "streamable-http"] = Field("http", env="TRANSPORT", arg="--transport")`.
    `_compose([[Old]])` raises `ValueError` whose `str` is exactly
    `The env var 'TRANSPORT' is declared by both transport and server.transport; the top-level item transport takes no hook: drop server.transport's env='TRANSPORT'`.
  - `test_restating_server_host_keeps_its_names` (CFG-20). This is the existing
    `test_a_subclass_field_that_drops_its_names_is_refused`, ported. A `@config("server")`
    `Bare(ServerSettings)` with `host: str = "0.0.0.0"` raises the `TypeError`
    `server.host: redefines ServerSettings.host without its env='HOST' and arg='--host': restate Field(..., env='HOST', arg='--host') to keep them`.
    `QuickMCP("t", sections=[Pod], environ={"HOST": "10.0.0.1"}).config.server.host == "10.0.0.1"`.
  - `test_the_transports_are_fastmcps` reads the annotation from
    `_compose([]).model.model_fields["transport"]`, and makes the same assertion.
- [ ] **Step 2: Port the tests that name `serving`.** Each asserts the new key, with the same values:
  - **`test_components.py`:**
    - `config.serving` becomes `config.server`.
    - `ServingSettings` becomes `ServerSettings`.
    - The hook key `"serving"` becomes `"server"`.
    - The expected key sets lose `serving` and gain `server`.
    - In the schema's property set, and in `set(type(mcp.config).model_fields)`, `transport` is
      added.
    - In `test_each_built_in_item_has_its_names`, `("serving.transport", ...)` becomes
      `("transport", ...)`, and the other `serving.` rows become `server.` rows.
    - Every error text says `server` (`the section 'server' is claimed by both ServerSettings and …`,
      `serving.port` → `server.port`, and `hooks={'server': ...}`).
    - The `transport` values in `environ` (`TRANSPORT=http`) are unchanged.
  - **`test_load_config.py` `:60`, `:77`, `:81`, `:82`, `:141` and `:280`:** the key `server`,
    `ServerSettings` and `"server.port"`.
  - **`test_cli.py`:**
    - `:72` → `config: server.port=9000 (arg --port)`.
    - `:102` → `server.port (env PORT)`.
    - `:241` → `config: server.port=9001 (env PORT)`.
    - `:252` → `config.server.port`.
    - `:446` → `hooks={"server": lambda config: config.server}`.
    - `:449` → `"  server.port  default 8000\n"`.
  - **`test_logging.py`:**
    - `:104-127`: `@config("server")`, `hooks={"server": ..., "logging": ...}`, and
      `calls == ["server", "logging"]`.
    - `:367`: `config={"transport": "http", "server": {"port": 0}}`.
  - **`test_app.py`:**
    - `:618`: `config={"server": {"port": 9000}}`.
    - `:706`: `config={"transport": "http"}`.
    - `:728`: `"transport": "http"` at the top and `"server": {...}` for the rest.
    - `:849`: `ServerSettings` and `mcp.config.server`.
  - **`test_generate.py:169-172`:** `{"$schema": URL, "server": {"port": 9000}}` and
    `config.server.port`.
  - **`test_config.py:921-931`:** the set has `"transport"` and `"server"`, and no `"serving"`.
  - **`test_docs.py:73`:** `` "| `server.port` | `PORT` | `--port` | integer | `8000` |" ``, plus
    `` "| `transport` | `TRANSPORT` | `--transport` |" in text ``.
  - **`test_openapi_builtin.py:75`:** `hooks={"server": lambda c: c.server.__class__(port=9)}`.
  - **`test_health.py:317-320`:** rename the test `test_server_and_delivery_report_nothing`, and
    assert `"server" not in components`.
  - **`test_facade.py`:** `ServerSettings` replaces `ServingSettings` in the expected eager names
    and `__all__`.
  - **`tests/conftest.py`:** add `_NoTop`, patch it in `no_builtins`, and say so in the fixture's
    docstring. In `no_config_from_the_runner`'s docstring, "`TRANSPORT`" now heads the list as the
    config's own item.
- [ ] **Step 3: Run them and see them fail.**
  Run: `.venv/bin/python -m pytest -q -p no:cacheprovider tests/test_components.py tests/test_cli.py tests/test_app.py`
  Expected: `ImportError` on `ServerSettings` in each file that imports it. With the import stubbed,
  the new tests fail on `config.transport` and on the `server` key.
- [ ] **Step 4: Implement the design** in `_config.py`, `_builtins.py`, `app.py`, `__init__.py`
  and `components.py`, as "The design this settles" says, the docstrings included.
- [ ] **Step 5: Add the first CHANGELOG line** (`serving:` is `server:`), under `[Unreleased]` →
  `### Changed`, after the existing three.
- [ ] **Step 6: Run the touched files, then the suite.**
  Run: `.venv/bin/python -m pytest -q -p no:cacheprovider tests/test_components.py tests/test_config.py tests/test_config_sources.py tests/test_load_config.py tests/test_cli.py tests/test_logging.py tests/test_app.py tests/test_generate.py tests/test_docs.py tests/test_openapi_builtin.py tests/test_health.py tests/test_facade.py`,
  then `.venv/bin/python -m pytest -q -p no:cacheprovider` and `.venv/bin/ruff check .`
  Expected:
  - Everything passes, including `test_config_sources.py` and the five `no_builtins` tests in
    `test_config.py`, unchanged.
  - `test_no_command_serves_with_every_token` (`test_cli.py:58`) passes unchanged: `--port` alone
    serves stdio (CLI-9).
  - The redis legs skip.
  - `grep -rn "ServingSettings\|'serving'\|\"serving\"\|serving\.[a-z]" kubed/ tests/` prints
    nothing.
  - ruff prints `All checks passed!`.
- [ ] **Step 7: Commit.**

```bash
git add kubed/mcp/_config.py kubed/mcp/_builtins.py kubed/mcp/app.py kubed/mcp/__init__.py kubed/mcp/components.py CHANGELOG.md tests/conftest.py tests/test_components.py tests/test_load_config.py tests/test_cli.py tests/test_logging.py tests/test_app.py tests/test_generate.py tests/test_facade.py tests/test_config.py tests/test_docs.py tests/test_openapi_builtin.py tests/test_health.py
git commit -m "feat(config)!: transport at the top, serving becomes server"
```

**Breaks on purpose:**
- `Pod`'s `transport` default of `http`, and the `transport` half of
  `test_a_serving_subclass_changes_the_defaults_and_keeps_the_names` (`:154`). A server can no
  longer default `transport` in a section (CMP-10: an image sets `TRANSPORT`). Its `host` half
  stays, ported. `test_a_server_section_keeping_transport_is_told_to_drop_it` pins what replaces it.
- The `("transport", "set serving.transport in the config (TRANSPORT, --transport")` case
  (`:438`), which becomes the `transport` row above.
- Every other `serving` reference listed in Step 2 is rewritten, not deleted.

---

### Task 2: CFG-21, the load refuses removed variables

**Delivers:** CFG-21 for `STORE_URL` and the six `TASKS_*` names.

**Files:**
- Modify: `kubed/mcp/_config.py` (`_REMOVED_ENV`, `_removed_env`, `_load`), `CHANGELOG.md`
- Test: `tests/test_load_config.py`, `tests/conftest.py`, `tests/test_store_builtin.py`,
  `tests/test_tasks.py`

**Interfaces:**
- Consumes: `_Item.env`, `_blank`, `Source`, and the `lines` list in `_load`.
- Produces: `_REMOVED_ENV: dict[str, str]`. Tasks 6 and 7 add the `OPENAPI_*` and `HEALTH_*` rows to
  it. Nothing else reads it but the conftest scrub.

- [ ] **Step 1: Write the tests in `tests/test_load_config.py`.**
  - `test_a_removed_variable_fails_the_load_naming_its_replacement(name, replacement)`,
    parametrized over the seven rows of `_REMOVED_ENV`, written out as literals in the test (not
    read from the table). `load_config(environ={name: "1"})` raises `ConfigError`. Its text holds
    the whole line `f"  the environment (env {name}): no item reads it any more; {replacement}"`.
  - `test_every_removed_variable_is_reported_together`. One `environ` holds `STORE_URL`,
    `TASKS_NAME` and `PORT=x`. The one `ConfigError` holds, in this order, the `STORE_URL` line,
    then the `TASKS_NAME` line, then the `server.port (env PORT)` line. The order is fixed:
    `_removed_env` runs as the env vars are read, and validation errors come after.
  - `test_a_removed_variable_never_shows_its_value` (Review Focus 5). With
    `environ={"TASKS_ENCRYPTION_KEY": "s3cret", "STORE_URL": "redis://u:s3cret@cache.example.com:6379/0"}`,
    `"s3cret"` is not in the error text, and neither is `"cache.example.com"`. Put that host in a
    module constant.
  - `test_a_blank_or_unrelated_variable_is_ignored` (Review Focus 4). Each of these loads with no
    error: `environ={"STORE_URL": ""}`, `environ={"STORE_URL": "  "}`, and
    `environ={"TASKS_OTHER": "1", "OPENAPI_TITLE": "t"}`. `OPENAPI_TITLE` is still a live item until
    Task 6, and `TASKS_OTHER` is not in the table.
  - `test_a_removed_name_a_server_still_declares_is_read`. A server's own
    `@config("legacy") class Legacy(Config)` with `url: str | None = Field(None, env="TASKS_URL")`.
    `load_config(sections=[Legacy], environ={"TASKS_URL": "x"}).config.legacy.url == "x"`.
  - `test_a_config_in_code_checks_no_variable`. With `monkeypatch.setenv("STORE_URL", "x")`,
    `load_config(config={})` loads.
- [ ] **Step 2: Rewrite the two legs that asserted the variable was ignored.**
  - `test_store_builtin.py::test_the_store_url_is_gone`. The `environ={"STORE_URL": "redis://x"}`
    leg becomes `with pytest.raises(ConfigError) as raised:` around the same call. Then
    `"  the environment (env STORE_URL): no item reads it any more; set store.engine (STORE_ENGINE) and the redis section (REDIS_*)" in str(raised.value)`
    and `"redis://x" not in str(raised.value)`. `QuickMCP("t", environ={}).config.store.engine == "memory"`,
    and no key of its `config_sources` starts with `store.url`. Its other legs are unchanged.
  - `test_tasks.py::test_there_is_no_tasks_section_and_no_tasks_env`. The first `QuickMCP` call,
    with the three `TASKS_*` variables, raises `ConfigError`. Its text holds the `TASKS_URL`,
    `TASKS_NAME` and `TASKS_CONCURRENCY` lines in that order, and not `REDIS_HOST_NAME`, the module's
    constant (use it in the URL). The asserts that followed it (`settings_of` gives
    `("memory://", "t-tasks", 10)`, no `tasks` attribute, no `tasks` source, no `tasks` property)
    now run on `QuickMCP("t", components=[TasksComponent()], environ={})`. The file and code legs
    are unchanged.
- [ ] **Step 3: Run them and see them fail.**
  Run: `.venv/bin/python -m pytest -q -p no:cacheprovider tests/test_load_config.py tests/test_store_builtin.py tests/test_tasks.py`
  Expected: the refusal tests fail with `DID NOT RAISE`. The blank, unrelated, live-name and code
  tests pass already.
- [ ] **Step 4: Implement** `_REMOVED_ENV`, `_removed_env` and the call in `_load`, as the design
  says. Extend `no_config_from_the_runner` in `tests/conftest.py` to delete each key of
  `_REMOVED_ENV`, imported from `kubed.mcp._config`, and say so in its docstring.
- [ ] **Step 5: Add the second CHANGELOG line** (a leftover `STORE_URL` or `TASKS_*`) after Task 1's.
- [ ] **Step 6: Run the files, then the suite.**
  Run: `.venv/bin/python -m pytest -q -p no:cacheprovider tests/test_load_config.py tests/test_store_builtin.py tests/test_tasks.py`,
  then `.venv/bin/python -m pytest -q -p no:cacheprovider` and `.venv/bin/ruff check .`
  Expected: all pass, the redis legs skip, and ruff prints `All checks passed!`.
- [ ] **Step 7: Commit.**

```bash
git add kubed/mcp/_config.py CHANGELOG.md tests/conftest.py tests/test_load_config.py tests/test_store_builtin.py tests/test_tasks.py
git commit -m "feat(config)!: a removed STORE_URL or TASKS_* variable fails the load"
```

**Rewritten, not loosened:** the `STORE_URL` leg of `test_the_store_url_is_gone` and the `TASKS_*`
leg of `test_there_is_no_tasks_section_and_no_tasks_env`. Each asserted that a removed variable
changed nothing. Each now asserts the refusal, and keeps every assertion about the defaults on a
clean environment.

---

### Task 3: The spec

**Delivers:** CMP-10, APP-17, APP-18, CLI-9 and CFG-21 lose *(proposed)*, and the text they
overtake goes. CMP-9, CMP-11, CMP-12, CFG-20 and FAC-14 keep their tags: CMP-11 until Task 6 (its
`openapi` row), and the rest until Task 7. Every built row is true of Tasks 1 and 2.

**Files:**
- Modify (wiki, `docs/superpowers/specs/`): `components.md`, `config.md`, `app.md`, `cli.md`,
  `facade.md` and `Specification.md`.

**Interfaces:**
- Consumes: the behaviour of Tasks 1 and 2, as built, and their exact texts. Produces nothing that
  code reads.

- [ ] **Step 1: `components.md`.**
  - **Opening paragraph and use cases:** "serving" becomes "server" in each list of built-ins.
  - **CMP-4:**
    - "seven built-ins" becomes "eight built-ins, each with its section …, and the config's own item
      `transport` (CMP-10)".
    - The `serving` bullet becomes "**server** at the key `server`, `ServerSettings`: the host, port
      and graceful timeout, which `run()` reads off stdio (APP-17)".
    - A bullet "**redis** at the key `redis`, `RedisSettings`: the one Redis ([redis](redis.md),
      RDS-2)" goes before `store`.
    - The *(proposed)* sentence becomes "*(proposed)* CMP-9 overtakes the list: `openapi` and
      `health` are no sections."
    - The taken keys are `server`, `telemetry`, `delivery`, `logging`, `openapi`, `health`, `redis`
      or `store`.
    - The examples become `the section 'server' is claimed by both ServerSettings and Mine; one must subclass the other`
      and `The env var 'PORT' is declared by both port and server.port; to keep your own, hook the built-in: hooks={'server': ...}`.
  - **CMP-6:**
    - The examples use `hooks={"server": fn}`, `  server.port (hook): Field required`, "a hooked
      `server`" and `config_schema(hooked=["server"])`.
    - The keys are `server`, `telemetry`, `delivery`, `logging`, `openapi`, `health`, `redis` or
      `store`, and the hook order is the same.
  - **CMP-9:** unchanged; it keeps its tag.
  - **CMP-10:**
    - Drop *(proposed)*.
    - Delete "It overtakes the `transport` row of `serving` above, which has the same type, default,
      env and flag."
    - Append: "A root field or attribute named `transport`, or a section at that key, is CFG-3's
      `ValueError`. `TRANSPORT` and `--transport` are taken, and no hook frees them. A server's own
      item that declares one is CFG-7's `ValueError`, and the error says so:
      `The env var 'TRANSPORT' is declared by both transport and server.transport; the top-level item transport takes no hook: drop server.transport's env='TRANSPORT'`."
  - **CMP-11:** it keeps its tag.
    - Delete "It overtakes `serving`: … only the file key."
    - "as the `serving` text above says" becomes "as the `server` text below says".
  - **"The built-ins' settings":**
    - The `serving` table becomes **`server`**, `ServerSettings`, with the `host`, `port` and
      `graceful_timeout` rows.
    - "The transports are the ones FastMCP's `run` takes." goes (CMP-10 says it).
    - "stdio doesn't read it" becomes "stdio reads nothing of `server` (APP-17)".
    - The refusal example is CFG-20's `server.host` text.
- [ ] **Step 2: `config.md`.**
  - **CFG-3:**
    - The example becomes `server.host: redefines ServerSettings.host without its env='HOST' and arg='--host': restate Field(..., env='HOST', arg='--host') to keep them`.
    - After "A key that's also a root field or a root attribute is a `ValueError`.", add: "So is a
      root field or attribute named `transport`, or a section at that key, since `transport` is
      the config's own item (CMP-10)."
  - **CFG-4:** "only the built-ins' sections (CMP-4)" becomes "only the built-ins' sections and
    `transport` (CMP-4)".
  - **CFG-15:** the example becomes
    `hooked= takes a built-in's key, one of 'server', 'telemetry', 'delivery', 'logging', 'openapi', 'health', 'redis', 'store'; got 'recording'`.
    The *(proposed)* sentence stays.
  - **"Setting the config":**
    - The file paragraph lists `server`, `telemetry`, `delivery`, `logging`, `openapi`, `health`,
      `redis` and `store`, "and `transport` at the top".
    - The example has `transport: http` and `server:` in place of `serving:`.
    - The *(proposed)* paragraph under it is deleted, since CFG-20 holds what is left.
    - The env names add `REDIS_*`.
    - The boot line example says `server.port=9000 (arg --port)`.
  - **CFG-20:** unchanged; it keeps its tag.
  - **CFG-21** becomes, whole:
    - "**CFG-21.** An env var that names a setting the config no longer has fails the load,
      naming the var and what replaced it, as an unknown file key does (CFG-6), and never its
      value. The vars are `STORE_URL` (`store.engine` and the `redis` section), and `TASKS_URL`,
      `TASKS_NAME`, `TASKS_CONCURRENCY`, `TASKS_CHECK_INTERVAL`, `TASKS_EXECUTION_TTL` and
      `TASKS_ENCRYPTION_KEY` (the store's engine and prefix, and `TasksComponent`'s arguments,
      TSK-13 to TSK-15). For example:
      `  the environment (env STORE_URL): no item reads it any more; set store.engine (STORE_ENGINE) and the redis section (REDIS_*)`.
      Each is reported with the load's other errors (CFG-14), so a deployment that still sets one
      finds out at boot, not by its server quietly running on another backend. A blank one is
      unset (CFG-10). A name an item of the server's own declares is that item's, and is read. A
      var the list doesn't name is ignored, as any other unread var is, and a config given in code
      (CFG-17) reads none. A removed flag is already an unknown flag (CFG-14). The list grows as a
      section goes."
    - Then, on its own line: "*(proposed)* `OPENAPI_ENABLED` (`server.openapi`, `OPENAPI`),
      `OPENAPI_TITLE`, `OPENAPI_DESCRIPTION` and `OPENAPI_SERVERS` (set in code, OAS-17), and
      `HEALTH_READY_TIMEOUT` and `HEALTH_READY_TTL` (set in code, HLT-9), join the list when
      their sections go."
- [ ] **Step 3: `app.md`, `cli.md`, `facade.md` and `Specification.md`.**
  - **`app.md`:**
    - The use case says "as the config's `transport` and `server` section say".
    - APP-7's first paragraph becomes "`run()` reads the config's `transport`, the `server`
      section off stdio (APP-17), and the `logging` section (LOG-2), as the config loaded them at
      construction." Its *(proposed)* sentence goes.
    - APP-8's examples are APP-18's `server` texts, and its *(proposed)* sentence goes.
    - APP-17 drops *(proposed)*. "It overtakes APP-7's reading of `serving`, and" goes. What is left
      reads "APP-10 and APP-15's `graceful_timeout` is `server.graceful_timeout`."
    - APP-18 drops *(proposed)* and reads: "The `TypeError` of APP-8 names the `server` section for
      `host`, `port` and `graceful_timeout`, and for `transport` says
      `run() takes no 'transport': set transport in the config (TRANSPORT, --transport, a transport: file key)`,
      with no hook, since none reaches it (CMP-12)."
  - **`cli.md` CLI-9:** drop *(proposed)*.
  - **`facade.md` FAC-11:** `ServingSettings` becomes `ServerSettings`. FAC-2, FAC-12 and FAC-14 are
    Task 8's.
  - **`Specification.md`:**
    - The Components row becomes "The component interface, start and stop, the built-ins (server,
      telemetry, delivery, redis, store), the config's own `transport`, and the hook that supplies a
      built-in's section in code; *(proposed)* `server.openapi`, and no openapi or health section".
    - The Config row adds ", and the removed env vars it refuses".
- [ ] **Step 4: Check the text.** Run, in `docs/`:
  - `grep -n "serving" superpowers/specs/components.md superpowers/specs/config.md superpowers/specs/app.md superpowers/specs/cli.md`
  - `grep -n "^\*\*\(CMP-10\|APP-17\|APP-18\|CLI-9\|CFG-21\)\.\*\* \*(proposed)" superpowers/specs/*.md`

  Expected:
  - The first grep hits only the verb ("serving starts", "serving goes on"), CMP-9's list of 0.9
    keys, CMP-12's "`serving` is `server`", CFG-20's "where they name `serving`", and APP-16's
    `serving.log_level`, which is history.
  - The second prints nothing.
  - Then run the suite and `ruff check .` again. No code changed.
- [ ] **Step 5: Commit.** In `docs/`, on the wiki branch `issue-152`:

```bash
git add superpowers/specs/components.md superpowers/specs/config.md superpowers/specs/app.md superpowers/specs/cli.md superpowers/specs/facade.md superpowers/specs/Specification.md superpowers/plans/2026-12-03-config-surface-server.md
git commit -m "spec: transport at the top, the server section, removed env vars refused"
git push git@github.com:kubed-io/quick-mcp.wiki.git HEAD:refs/heads/issue-152
```

  Then, here: `git add docs` and `git commit -m "docs: transport and server in the spec"`.

**Verify:**
- The greps above, `.venv/bin/python -m pytest -q -p no:cacheprovider` and `.venv/bin/ruff check .`.
- The PR description says:
  - CFG-21 lists only `STORE_URL` and the six `TASKS_*` names; Tasks 6 and 7 add theirs.
  - The `TRANSPORT` clash hint is new.
  - `no_builtins` now removes `transport` as well.
  - FAC-2, FAC-12 and `HTTP-Surface-Guide.md` are Task 8's.
  - Downstream, a `@config("server")` that keeps `transport` fails the load: mcp-kb and
    selenium-flow drop it and set `ENV TRANSPORT=http`.
