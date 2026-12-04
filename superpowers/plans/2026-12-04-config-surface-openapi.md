# `server.openapi` and the document in code Implementation Plan

> **History.** Written on 2026-12-04 for sub-issue #153, PR #162: Task 6 of [the config-surface
> plan](2026-12-03-config-surface.md). It includes the parent's ruling that CFG-21 is built in
> stages across Tasks 5 to 7, the decisions in #153's notes, and what a check against `issue-147`'s
> code after #156 to #160 found. This file is Task 6's record and overrides that plan's Task 6 text
> where they differ. Built in PR #162. It builds [openapi](../specs/openapi.md) OAS-16, OAS-17 and
> OAS-18, [components](../specs/components.md) CMP-11, [app](../specs/app.md) APP-12's
> `mcp.openapi_servers`, and the `OPENAPI_*` entries of [config](../specs/config.md) CFG-21. It also
> builds the `openapi` parts of CMP-9, CMP-12 and CFG-20, which keep their tags until Task 7. It
> overtakes 0.9's `openapi` section, `OpenAPISettings`, its four env vars and flags, and the hook
> key `openapi`.

> **For agentic workers:** REQUIRED SUB-SKILL: Use skill://superpowers/subagent-driven-development/SKILL.md (recommended) or skill://superpowers/executing-plans/SKILL.md to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** The OpenAPI document has one setting, the boolean `server.openapi` (`OPENAPI`,
`--openapi`). Its title is the server's name and its description the distribution's summary, with
no override. A server mounted under a path gives it `servers` in code, with
`mcp.openapi_servers(...)`. A leftover `OPENAPI_*` variable fails the load.

**Architecture:** `OpenAPISettings` is deleted and leaves `BUILTINS`, so the `openapi` key leaves the
composed config, the schema and the hook keys with no other change. `ServerSettings` gains the
field `openapi`. `_OpenAPIComponent` keeps its routes and its OAS-5 warning but has no section: it
reads the switch from `mcp._provided[ServerSettings]` in `register` and keeps it for `start`.
`QuickMCP.openapi_servers` keeps a copy of the list and bumps the route registry's version, so a
document built earlier is built again. `_REMOVED_ENV` gains the four old names.

**Tech Stack:** Python 3.11+, FastMCP `>=4.2,<5`, pydantic `>=2.12`, Starlette, pytest with
`pytest-asyncio` (`asyncio_mode = "auto"`), `openapi-spec-validator`, and ruff.

**Spec:** [openapi.md](../specs/openapi.md) OAS-5, OAS-6, OAS-8, OAS-10, OAS-11 and OAS-16 to
OAS-18, [components.md](../specs/components.md) CMP-4, CMP-6, CMP-9, CMP-11 and CMP-12,
[config.md](../specs/config.md) CFG-15, CFG-20 and CFG-21, [app.md](../specs/app.md) APP-12,
[facade.md](../specs/facade.md) FAC-2, FAC-11 and FAC-14, and
[the design](2026-12-03-config-surface-design.md) D3. This change needs no spec file of its own:
the design it settles is below.

## The design this settles

- **`server.openapi` (OAS-16, CMP-11).** A fourth field of `ServerSettings`, after
  `graceful_timeout`:

  ```python
  openapi: bool = Field(
      True,
      doc="Whether the server serves its OpenAPI document and config schema.",
      env="OPENAPI",
      arg="--openapi",
  )
  ```

  The flag takes a value, `--openapi false`, as `--redis-ssl true` does. The docstring of
  `ServerSettings` gains: "A server that serves its own OpenAPI document restates
  `openapi = Field(False, env="OPENAPI", arg="--openapi")`." A hooked `server` supplies it, so a
  0.9 server that hooked `openapi` now hooks `server`.
- **No `openapi` section (CMP-9, CMP-12, CFG-20).** `OpenAPISettings` is deleted from
  `_builtins.py`, `BUILTINS`, `kubed/mcp/__init__.py` (docstring, import, `__all__`) and every
  test. `_builtin_keys()` follows `BUILTINS`, so the hook keys become `server`, `telemetry`,
  `delivery`, `logging`, `health`, `redis`, `store`, and `hooks={"openapi": ...}` and
  `config_schema(hooked=["openapi"])` are the existing `ValueError`s. An `openapi:` file key is
  CFG-6's unknown key.
- **`_OpenAPIComponent` has no section.** Its `section` attribute goes (the `Component` default is
  None). `__init__` adds `self._on = False`. `register` sets
  `self._on = cast(ServerSettings, mcp._provided[ServerSettings]).openapi` and returns after the
  singleton when it is false. `start` returns when `self._mcp is None or not self._on`, so OAS-5's
  warning follows the switch. `_provided` holds the loaded `server` under `ServerSettings` and under
  a server's subclass alike, and a hooked one too. The docstring reads: "The `OpenAPI` singleton,
  and with `server.openapi` the public routes that serve the document and the config schema. It
  has no section: `register` keeps the switch for `start`, which warns, once per path, of a route
  served with `custom_route` that the document leaves out (OAS-5). Off, it warns nothing."
  `_declare`, the three handlers and `_unlisted` are unchanged.
- **The document's `info` and `servers` (OAS-17).** `OpenAPI._settings` is deleted. In `_build`:
  - `info["title"] = mcp.server.name`;
  - `info["description"] = about.summary`, set only when it is not empty, as today;
  - `doc["servers"] = copy.deepcopy(mcp._openapi_servers)`, set only when the list is not empty.
- **`QuickMCP.openapi_servers(self, servers: Sequence[Mapping[str, Any]]) -> None` (OAS-18).** In
  `app.py`, beside `route` and `schema`. `__init__` sets `self._openapi_servers: list[dict[str, Any]] = []`
  beside `self._serving = False`. In order:
  1. A `str`, `bytes`, or anything that isn't a `Sequence` is a `TypeError`:
     `openapi_servers takes a list of server objects, such as [{'url': '/api'}], got an instance of str`
     (the tail is `components._what(servers)`).
  2. An item that isn't a `Mapping` is a `TypeError`:
     `openapi_servers takes a list of server objects: item 1 is an instance of int`.
  3. An item without a `str` under `"url"` is a `ValueError`: `openapi_servers: item 0 has no 'url'`.
     This is a decision of this plan (Review Focus 2), and Dr K's to overrule: OpenAPI requires
     `url` on a server object, and without the check the server serves an invalid document.
  4. Once `self._serving` is set, a `RuntimeError` with the module constant
     `_SERVERS_FIXED = "the OpenAPI servers are fixed once serving starts: call mcp.openapi_servers before run() or http_app()"`,
     worded as `_AUTH_FIXED` is.
  5. Otherwise `self._openapi_servers = copy.deepcopy([dict(s) for s in servers])`, which replaces
     an earlier call's list (`[]` leaves `servers` out again), and `self._routes.version += 1`.
  - **The cache.** `OpenAPI.document()` builds again when `_routes.version` has moved, so bumping
    it makes a document built before the call stale. `_Routes.version`'s comment becomes "Counts
    every change to what the document is built from, the servers included, so a built document
    knows when it is stale." OAS-8 says so.
  - The docstring says what the spec row says: a list of OpenAPI server objects, each with a
    `url`, for a server mounted under a path; copied; a second call replaces the first; before
    serving starts, or `RuntimeError`; and the `TypeError` and `ValueError` cases.
- **CFG-21: four more removed variables.** `_REMOVED_ENV` gains, after the `TASKS_*` rows:

  ```python
  "OPENAPI_ENABLED": "set server.openapi (OPENAPI)",
  "OPENAPI_TITLE": "the document's title is the server's name",
  "OPENAPI_DESCRIPTION": "the document's description is the distribution's summary",
  "OPENAPI_SERVERS": "call mcp.openapi_servers(...) in code",
  ```

  `OPENAPI` is the new item's own variable, so it is read, never refused. The conftest scrub
  already deletes every key of `_REMOVED_ENV`.
- **Docstrings that list the sections or the hook keys** drop `openapi`:
  - the module docstring of `_builtins.py`: "The sections every server has, `server`,
    `telemetry`, `delivery`, `logging`, `health`, `redis` and `store`, and the components that take
    them, with the `openapi` component, which has none.";
  - `QuickMCP`'s docstring, both lists (`app.py:309-310` and `:330-331`);
  - `_load`'s hook-key list (`_config.py:1799-1800`).
- **CHANGELOG**, `[Unreleased]`:
  - `### Changed`, after the five existing lines: "**BREAKING:** the `openapi` section is
    `server.openapi` (`OPENAPI`, `--openapi`), a boolean; `OPENAPI_ENABLED`, `OPENAPI_TITLE`,
    `OPENAPI_DESCRIPTION` and `OPENAPI_SERVERS` are gone and fail the boot." Task 1 writes it
    without " and fail the boot", and Task 2 adds that.
  - `### Added`, after the two existing lines: "`mcp.openapi_servers(...)` gives a server mounted
    under a path its OpenAPI `servers`."

### Checked against the code (`issue-147` after #160; the wiki at `4fd2ff9`)

1. **`OpenAPISettings` is read in two places only**: `_OpenAPIComponent` (`_builtins.py:317`,
   `:328`, `:380`) and `OpenAPI._settings` (`openapi.py:334-337`, used at `:427-440`).
2. **`mcp._provided` is set at `app.py:411`, before `register` runs (`:490-491`).** `_load` maps
   every class a key's winner replaced to the loaded value (`_config.py:1893-1897`), so
   `_provided[ServerSettings]` is a server's subclass instance or a hook's result alike. `run()`
   already reads it this way (`app.py:967`).
3. **The `_serving` guard** is set by `_serving_starts` from `run()`, the wrapped `http_app`
   (`app.py:495-502`) and the lifespan's `on_enter` (`:445`). `auth`'s setter and `add_group` use
   it.
4. **`OpenAPI.document()` caches on `_routes.version`** (`openapi.py:303-310`). Tests build a fresh
   `OpenAPI(mcp)` often, so the cache test uses one instance.
5. **Booleans take a valued flag**: `test_redis.py:24, 50` passes `["--redis-ssl", "true"]`.
6. **Beyond the epic plan's file list:** `test_components.py` (the built-in key sets `:59-88`, the
   items `:93-114`, `test_server_has_host_port_and_graceful_timeout_with_the_old_names` `:219-231`,
   the 0.9 keys `:234`, the hook-key texts `:1061`, `:1190`, `:1300`), `test_config.py:921-932`,
   `test_load_config.py:360`, `test_generate.py:122-132` (its `--config` file sets
   `openapi.title`), and `_config.py:1800`'s docstring.
7. **OAS-8** says the document is kept "until the server's routes change". After this change a
   call to `mcp.openapi_servers` makes it stale too, so OAS-8 changes with OAS-18.
8. **The wiki branch is `issue-153`**, as Tasks 2 to 5 used their own. `issue-147` takes it when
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
- **No secret in an error, a log line or a repr.** No real hostnames or names.
- **Names.** `HOST`, `PORT`, `GRACEFUL_TIMEOUT` and their flags keep their names. The new item is
  exactly `OPENAPI` and `--openapi`. `kubed/` stays a PEP 420 namespace, with no `__init__.py`.
- **Tests** carry `pytestmark = pytest.mark.unit` (each file already does), go through
  `QuickMCP(...)`, `load_config(...)`, `OpenAPI(mcp)`, `Client` or `asgi_server` as their
  neighbours do, and set a source with `environ=`, `argv=` or `config=`.
- **The spec goes in the same PR.** In `docs/`, commit on the wiki branch `issue-153`, push with
  `git push git@github.com:kubed-io/quick-mcp.wiki.git HEAD:refs/heads/issue-153`, then commit the
  `docs` pointer here. Never push the wiki's `issue-147` or `master`. Spec text is present tense,
  with no issue numbers and no names but Dr K.

## Review Focus

1. **A 0.9 server that hooked `openapi`** to set its title. The person expects the load to tell
   them the key is gone, and to find that hooking `server` sets the switch. Task 1,
   `test_the_old_openapi_section_is_gone` and `test_a_hooked_server_supplies_openapi`.
2. **A server object without a `url`** (`[{"description": "behind the gateway"}]`). The person
   expects the call to fail, not an invalid document served to every client generator. Task 3,
   `test_openapi_servers_refuses_what_is_not_a_list_of_server_objects`.
3. **The caller's list changed after the call**, a dict reused for two servers or a list appended
   to later. The person expects the document to show what was passed. Task 3,
   `test_the_servers_are_copied_and_a_second_call_replaces_them`.
4. **A deployment that still sets `OPENAPI_SERVERS` with a real host in it.** The person expects
   the load to name the variable and its replacement, never the URL. Task 2,
   `test_a_removed_openapi_variable_never_shows_its_value`.
5. **A downstream server that restates `openapi` as `False` and deploys with `OPENAPI=true`.** The
   person expects the variable to turn the built-in document back on, since the subclass kept its
   names. Task 1, `test_a_server_serving_its_own_document_restates_openapi_false`.

---

### Task 1: `server.openapi`, no `openapi` section, the document's `info`

**Delivers:** OAS-16, OAS-17, CMP-11, and the `openapi` parts of CMP-9, CMP-12 and CFG-20.

**Files:**
- Modify:
  - `kubed/mcp/_builtins.py`: `ServerSettings.openapi` and its docstring, `OpenAPISettings`
    deleted (`:114-145`), `BUILTINS` (`:214`), `_OpenAPIComponent` (`:309-393`), the module
    docstring.
  - `kubed/mcp/openapi.py`: `_settings` deleted (`:334-337`), `_build`'s `info` (`:425-434`).
    `servers` stays as it is until Task 3, reading nothing: delete `:438-440` here, and Task 3
    writes the new lines.
  - `kubed/mcp/__init__.py` (`:11`, `:27`, `:99`), `kubed/mcp/app.py` (docstring `:309-310`,
    `:330-331`), `kubed/mcp/_config.py` (docstring `:1799-1800`).
  - `CHANGELOG.md`.
- Test: `tests/test_openapi_builtin.py`, `tests/test_openapi.py`, `tests/test_routes.py`,
  `tests/test_components.py`, `tests/test_config.py`, `tests/test_generate.py`,
  `tests/test_facade.py`.

**Interfaces:**
- Consumes: `ServerSettings` (Task 5), `mcp._provided`, `_about(distribution).summary`,
  `flows_server` and `_answer` in the tests.
- Produces: `ServerSettings.openapi: bool`; `_OpenAPIComponent` with `section = None` and
  `self._on`; the hook keys `server`, `telemetry`, `delivery`, `logging`, `health`, `redis`,
  `store`. Task 3 adds `doc["servers"]` to `_build`.

- [ ] **Step 1: Write the new tests in `tests/test_openapi_builtin.py`.** The import list drops
  `OpenAPISettings` and adds `ConfigError`, `Field`, `ServerSettings` and `Source`.
  - `test_server_openapi_defaults_true_with_its_names` (OAS-16, CMP-11):
    - `QuickMCP("t", environ={}).config.server.openapi is True`, and
      `config_sources["server.openapi"] == Source("default")`.
    - `QuickMCP("t", environ={"OPENAPI": "false"})` gives `False` and
      `Source("env", "OPENAPI")`.
    - `QuickMCP("t", environ={}, argv=["--openapi", "false"])` gives `False` and
      `Source("arg", "--openapi")`.
    - `prop = config_schema()["$defs"]["ServerSettings"]["properties"]["openapi"]` has
      `(prop["env"], prop["arg"], prop["default"]) == ("OPENAPI", "--openapi", True)`.
  - `test_with_openapi_false_the_document_is_not_served_and_the_routes_are`: the existing
    `test_off_serves_neither_and_the_routes_still_answer` (`:84`), renamed, on
    `environ={"OPENAPI": "false"}`, with every assertion kept (`gone == [404, 404, 404]`,
    `kept.status_code == 200`, `"/openapi.json" not in` the document's paths). It absorbs
    `test_off_warns_nothing` (`:164`): a second server on `environ={"OPENAPI": "false"}` with
    `mcp.custom_route("/plain", methods=["GET"])(_answer)`, entered with `async with Client(mcp.server)`
    under `caplog.at_level(logging.WARNING, logger="kubed.mcp.openapi")`, logs no record on
    `kubed.mcp.openapi`.
  - `test_the_title_and_description_are_the_servers` (OAS-17):
    `doc = await OpenAPI(QuickMCP("t", environ={}, distribution="kubed-mcp")).document()`. Then
    `doc["info"]["title"] == "t"` and
    `doc["info"]["description"] == importlib.metadata.metadata("kubed-mcp")["Summary"]`.
  - `test_servers_is_left_out_by_default` (OAS-17): for `flows_server()`, `"servers" not in doc`
    and `validate(doc)` passes.
  - `test_a_server_serving_its_own_document_restates_openapi_false` (OAS-16, Review Focus 5). A
    module-level `@config("server") class OwnDocument(ServerSettings)` with
    `openapi: bool = Field(False, env="OPENAPI", arg="--openapi")`.
    - `mcp = QuickMCP("t", sections=[OwnDocument], environ={})`, then
      `mcp.custom_route("/openapi.yaml", methods=["GET"])` serving
      `Response("mine", media_type="application/yaml")`.
    - Under `caplog` on `kubed.mcp.openapi`, through `asgi_server`: `/openapi.yaml` answers 200
      with the text `"mine"`, `/openapi.json` and `/config.schema.json` answer 404, and no record is
      logged on `kubed.mcp.openapi`.
    - `QuickMCP("t", sections=[OwnDocument], environ={"OPENAPI": "true"})` has
      `config.server.openapi is True` from `Source("env", "OPENAPI")`, and its document's paths hold
      `/openapi.json`.
  - `test_a_hooked_server_supplies_openapi` (Review Focus 1). It replaces `test_openapi_can_be_hooked`
    (`:185`): `hooks={"server": lambda c: ServerSettings(openapi=False)}` gives
    `config.server.openapi is False`, `config_sources["server.openapi"] == Source("hook")`, and
    `"/openapi.json" not in` the document's paths.
  - `test_the_old_openapi_section_is_gone` (CMP-9, CMP-12):
    - A file `openapi: {title: x}\n` through `CONFIG_FILE` raises `ConfigError` holding
      `f"openapi (file {path})"` and `"Extra inputs are not permitted"`.
    - `"openapi" not in config_schema()["properties"]` and
      `"OpenAPISettings" not in config_schema()["$defs"]`.
    - `QuickMCP("t", environ={}, hooks={"openapi": lambda c: c})` raises `ValueError` holding
      `"one of 'server', 'telemetry', 'delivery', 'logging', 'health', 'redis', 'store'; got 'openapi'"`.
    - `config_schema(hooked=["openapi"])` raises `ValueError` holding the same list and
      `"got 'openapi'"`.
- [ ] **Step 2: Port the tests that name the section.** Each asserts the new shape, as strictly:
  - **`test_openapi_builtin.py`:**
    - `:70`: `{"backend", "server"} <= props` and `"openapi" not in props`.
    - `:200`: `"server" in schema["properties"]` and `"openapi" not in schema["properties"]`.
    - The module docstring: "The `openapi` built-in: `server.openapi`, the routes that serve the
      document, its warning."
  - **`test_openapi.py` `:288`, `:393`** and **`test_routes.py:18`**: `{"OPENAPI": "false"}`.
  - **`test_components.py`:**
    - `:59-69` and `:77-88`: the key sets lose `"openapi"`.
    - `:93-114`: add `("server.openapi", "OPENAPI", "--openapi")` after the `graceful_timeout`
      row.
    - `:219-231`: rename to `test_server_has_host_port_graceful_timeout_and_openapi`;
      `set(ServerSettings.model_fields) == {"host", "port", "graceful_timeout", "openapi"}` and
      `(s.host, s.port, s.graceful_timeout, s.openapi) == ("127.0.0.1", 8000, 15, True)`.
    - `:234`: parametrize over `"serving"`, `"tasks"` and `"openapi"`.
    - `:1061`, `:1190`, `:1300`: the lists lose `'openapi'`, so they read
      `'server', 'telemetry', 'delivery', 'logging', 'health', 'redis', 'store'`.
  - **`test_config.py:921-932`:** the set loses `"openapi"`.
  - **`test_generate.py:122-132`**, `test_config_names_the_file_the_server_loads`: first run
    `generate_app:make --write` with no `--config` and assert `"/openapi.json"` is in the written
    `paths`. Then the file is `yaml.safe_dump({"server": {"openapi": False}})`, and with
    `--config` the written `paths` hold no `"/openapi.json"` and still hold `"/started"`.
    `CONFIG_FILE` is still unset afterwards. (The written document is built with the switch off,
    so it leaves the three routes out.)
  - **`test_facade.py:119`:** `OWN["kubed.mcp"]` loses `"OpenAPISettings"`.
- [ ] **Step 3: Run them and see them fail.**
  Run: `.venv/bin/python -m pytest -q -p no:cacheprovider tests/test_openapi_builtin.py tests/test_components.py`
  Expected: the import list no longer names `OpenAPISettings`, so the module loads, and the new
  tests fail on `server.openapi` (no such field), on `"openapi"` still in the key sets, the
  schema and the hook lists. `test_the_title_and_description_are_the_servers` and
  `test_servers_is_left_out_by_default` pass already: they pin today's defaults, which become the
  only behaviour.
- [ ] **Step 4: Implement the design** in `_builtins.py`, `openapi.py`, `__init__.py`, `app.py`
  and `_config.py`, as "The design this settles" says, the docstrings included.
- [ ] **Step 5: Add the BREAKING line** under `[Unreleased]` → `### Changed`, after the existing
  five, ending at "are gone." (Task 2 adds " and fail the boot").
- [ ] **Step 6: Run the touched files, then the suite.**
  Run: `.venv/bin/python -m pytest -q -p no:cacheprovider tests/test_openapi_builtin.py tests/test_openapi.py tests/test_routes.py tests/test_components.py tests/test_config.py tests/test_generate.py tests/test_facade.py`,
  then `.venv/bin/python -m pytest -q -p no:cacheprovider` and `.venv/bin/ruff check .`
  Expected:
  - Everything passes; the redis legs skip.
  - `grep -rn "OpenAPISettings\|config\.openapi\|OPENAPI_ENABLED\|_settings()" kubed/ tests/`
    prints nothing.
  - ruff prints `All checks passed!`.
- [ ] **Step 7: Commit.**

```bash
git add kubed/mcp/_builtins.py kubed/mcp/openapi.py kubed/mcp/__init__.py kubed/mcp/app.py kubed/mcp/_config.py CHANGELOG.md tests/test_openapi_builtin.py tests/test_openapi.py tests/test_routes.py tests/test_components.py tests/test_config.py tests/test_generate.py tests/test_facade.py
git commit -m "feat(config)!: the openapi section is server.openapi"
```

**Breaks on purpose:**
- `test_the_section_has_its_names` (`test_openapi_builtin.py:102`): the section, its four env vars
  and its flags are gone. `test_server_openapi_defaults_true_with_its_names` pins the one item that
  replaces them.
- `test_title_description_and_servers_come_from_the_section` (`:125`): the three overrides are gone
  (OAS-17). `test_the_title_and_description_are_the_servers`, `test_servers_is_left_out_by_default`
  and Task 3's tests pin what replaces them.
- `test_openapi_can_be_hooked` (`:185`): `openapi` is no hook key.
  `test_the_old_openapi_section_is_gone` pins the refusal, and `test_a_hooked_server_supplies_openapi`
  the hook that replaces it.
- `test_off_warns_nothing` (`:164`) is folded into
  `test_with_openapi_false_the_document_is_not_served_and_the_routes_are`, assertion for assertion.

---

### Task 2: CFG-21, the load refuses the `OPENAPI_*` variables

**Delivers:** CFG-21 for `OPENAPI_ENABLED`, `OPENAPI_TITLE`, `OPENAPI_DESCRIPTION` and
`OPENAPI_SERVERS`.

**Files:**
- Modify: `kubed/mcp/_config.py` (`_REMOVED_ENV`, `:1256-1264`), `CHANGELOG.md`
- Test: `tests/test_load_config.py`

**Interfaces:**
- Consumes: `_REMOVED_ENV` and `_removed_env` (Task 5), and the `CACHE_HOST` constant in
  `test_load_config.py`.
- Produces: the four rows. Task 7 adds the `HEALTH_*` rows.

- [ ] **Step 1: Write the tests in `tests/test_load_config.py`.**
  - `test_a_removed_variable_fails_the_load_naming_its_replacement` (`:310-328`) gains four
    parametrized rows, written as literals: the design's four names and texts.
  - `test_a_removed_openapi_variable_never_shows_its_value` (Review Focus 4). With
    `environ={"OPENAPI_SERVERS": f'[{{"url": "https://{CACHE_HOST}/api"}}]', "OPENAPI_TITLE": "Secret title"}`,
    `load_config` raises `ConfigError` whose text holds `"(env OPENAPI_SERVERS)"` and
    `"(env OPENAPI_TITLE)"`, and holds neither `CACHE_HOST` nor `"Secret title"`.
  - `test_the_openapi_switch_is_read_not_refused`: `load_config(environ={"OPENAPI": "false"}).config.server.openapi is False`.
  - `test_a_blank_or_unrelated_variable_is_ignored` (`:355-364`): the third row becomes
    `{"TASKS_OTHER": "1", "OPENAPI_OTHER": "t"}`, since `OPENAPI_TITLE` is now refused.
- [ ] **Step 2: Run them and see them fail.**
  Run: `.venv/bin/python -m pytest -q -p no:cacheprovider tests/test_load_config.py`
  Expected: the four new rows and the never-shows test fail with `DID NOT RAISE`; the switch and
  unrelated tests pass already.
- [ ] **Step 3: Implement** the four `_REMOVED_ENV` rows as the design says.
- [ ] **Step 4: Finish the BREAKING line**: "… are gone and fail the boot."
- [ ] **Step 5: Run the file, then the suite.**
  Run: `.venv/bin/python -m pytest -q -p no:cacheprovider tests/test_load_config.py`, then
  `.venv/bin/python -m pytest -q -p no:cacheprovider` and `.venv/bin/ruff check .`
  Expected: all pass, the redis legs skip, ruff prints `All checks passed!`.
- [ ] **Step 6: Commit.**

```bash
git add kubed/mcp/_config.py CHANGELOG.md tests/test_load_config.py
git commit -m "feat(config)!: a removed OPENAPI_* variable fails the load"
```

**Rewritten, not loosened:** the `OPENAPI_TITLE` row of `test_a_blank_or_unrelated_variable_is_ignored`
asserted that a then-live name was ignored. The name is now refused, and the row keeps its point,
an unlisted name under a removed prefix, with `OPENAPI_OTHER`.

---

### Task 3: `mcp.openapi_servers`

**Delivers:** OAS-18 and APP-12's `mcp.openapi_servers`.

**Files:**
- Modify: `kubed/mcp/app.py` (`_SERVERS_FIXED`, `self._openapi_servers`, `openapi_servers`),
  `kubed/mcp/openapi.py` (`_build` writes `servers`; `_Routes.version`'s comment), `CHANGELOG.md`
- Test: `tests/test_openapi_builtin.py`

**Interfaces:**
- Consumes: `self._serving`, `self._routes.version`, `components._what`, and Task 1's `_build`.
- Produces: `QuickMCP.openapi_servers(self, servers: Sequence[Mapping[str, Any]]) -> None` and
  `QuickMCP._openapi_servers: list[dict[str, Any]]`.

- [ ] **Step 1: Write the tests in `tests/test_openapi_builtin.py`.**
  - `test_a_server_mounted_under_a_path_gives_servers_in_code` (OAS-18):
    - `mcp = flows_server()`, `mcp.openapi_servers([{"url": "/api"}])`, then
      `doc = await OpenAPI(mcp).document()` has `doc["servers"] == [{"url": "/api"}]`, and
      `validate(doc)` passes.
    - The cache: `api = OpenAPI(mcp2)` on a fresh `flows_server()`; `await api.document()` has no
      `servers`; then `mcp2.openapi_servers([{"url": "/kb"}])`, and `(await api.document())["servers"] == [{"url": "/kb"}]`.
    - After `mcp.server.http_app()`, `mcp.openapi_servers([{"url": "/x"}])` raises `RuntimeError`
      whose `str` is `_SERVERS_FIXED`'s text, and the document still says `/api`.
    - After `async with Client(other.server): pass` on a fresh server, the call raises the same
      `RuntimeError`.
  - `test_openapi_servers_refuses_what_is_not_a_list_of_server_objects(servers, error, text)`
    (Review Focus 2), parametrized. Each raises `error` with `str` equal to `text`, and leaves
    `"servers"` out of the document:

    | `servers` | `error` | `text` |
    |---|---|---|
    | `"/api"` | `TypeError` | `openapi_servers takes a list of server objects, such as [{'url': '/api'}], got an instance of str` |
    | `{"url": "/api"}` | `TypeError` | `… got an instance of dict` |
    | `[{"url": "/a"}, 1]` | `TypeError` | `openapi_servers takes a list of server objects: item 1 is an instance of int` |
    | `[{"description": "behind the gateway"}]` | `ValueError` | `openapi_servers: item 0 has no 'url'` |
    | `[{"url": 1}]` | `ValueError` | `openapi_servers: item 0 has no 'url'` |

    The `…` row is the first row's text with `dict` in place of `str`; write it out in full.
  - `test_the_servers_are_copied_and_a_second_call_replaces_them` (Review Focus 3):
    - `given = [{"url": "/a", "variables": {"v": {"default": "x"}}}]`,
      `mcp.openapi_servers(given)`, then `given[0]["url"] = "/changed"`,
      `given[0]["variables"]["v"]["default"] = "y"` and `given.append({"url": "/b"})`. The document's
      `servers` is `[{"url": "/a", "variables": {"v": {"default": "x"}}}]`.
    - `mcp.openapi_servers([{"url": "/c"}])` makes it `[{"url": "/c"}]`.
    - `mcp.openapi_servers([])` leaves `"servers"` out again.
    - A tuple works: `mcp.openapi_servers(({"url": "/t"},))` gives `[{"url": "/t"}]`.
- [ ] **Step 2: Run them and see them fail.**
  Run: `.venv/bin/python -m pytest -q -p no:cacheprovider tests/test_openapi_builtin.py -k "servers"`
  Expected: `AttributeError: 'QuickMCP' object has no attribute 'openapi_servers'`.
- [ ] **Step 3: Implement** `_SERVERS_FIXED`, `self._openapi_servers`, `openapi_servers` and the
  `servers` lines of `_build`, as the design says, with the docstring.
- [ ] **Step 4: Add the `### Added` line** after the existing two.
- [ ] **Step 5: Run the file, then the suite.**
  Run: `.venv/bin/python -m pytest -q -p no:cacheprovider tests/test_openapi_builtin.py tests/test_openapi.py`,
  then `.venv/bin/python -m pytest -q -p no:cacheprovider` and `.venv/bin/ruff check .`
  Expected: all pass, including `test_the_document_is_kept_until_the_routes_change` unchanged; the
  redis legs skip; ruff prints `All checks passed!`.
- [ ] **Step 6: Commit.**

```bash
git add kubed/mcp/app.py kubed/mcp/openapi.py CHANGELOG.md tests/test_openapi_builtin.py
git commit -m "feat(openapi): mcp.openapi_servers gives the document its servers"
```

---

### Task 4: The spec

**Delivers:** OAS-16, OAS-17, OAS-18 and CMP-11 lose *(proposed)*, APP-12's `openapi_servers`
does too, CFG-21 lists the `OPENAPI_*` names, and the text they overtake goes. CMP-9, CMP-12 and
CFG-20 keep their tags until Task 7, and FAC-14 until Task 8. Every built row is true of Tasks 1
to 3.

**Files:**
- Modify (wiki, `docs/superpowers/specs/`): `openapi.md`, `components.md`, `config.md`, `app.md`,
  `facade.md` and `Specification.md`.

**Interfaces:**
- Consumes: the behaviour of Tasks 1 to 3, as built, and their exact texts. Produces nothing that
  code reads.

- [ ] **Step 1: `openapi.md`.**
  - **Intro (`:6`):** "the `openapi` section" becomes "`server.openapi`, `mcp.openapi_servers`".
  - **OAS-5:** "with `openapi.enabled` false" becomes "with `server.openapi` false (OAS-16)", and
    "*(proposed)* OAS-16 overtakes `openapi.enabled`." goes.
  - **OAS-6:** the first bullet reads "`info.title` is the server's name and `info.description`
    the distribution's summary (OAS-17). `info.version` is …" (the rest unchanged). The second
    reads "`servers` is the list `mcp.openapi_servers` gave, else none (OAS-17, OAS-18)." Its
    *(proposed)* sentence goes.
  - **OAS-8:** "kept until the server's routes change" becomes "kept until the server's routes
    change or `mcp.openapi_servers` is called (OAS-18)".
  - **OAS-10 and its heading "The section"** are deleted whole.
  - **OAS-16:** drop *(proposed)*. "It overtakes the `openapi` section (OAS-10) and
    `OPENAPI_ENABLED`." becomes "A hooked `server` supplies it (CMP-6), and `OPENAPI_ENABLED`
    fails the load (CFG-21)." "restates it with the default `False` (CMP-11)" becomes "restates it
    with the default `False`, keeping `env='OPENAPI'` and `arg='--openapi'` (CMP-11, CFG-3)".
  - **OAS-17:** drop *(proposed)*. "`OPENAPI_TITLE`, `OPENAPI_DESCRIPTION` and `OPENAPI_SERVERS`
    don't exist. It overtakes …" becomes "`OPENAPI_TITLE`, `OPENAPI_DESCRIPTION` and
    `OPENAPI_SERVERS` fail the load (CFG-21)."
  - **OAS-18** becomes, whole: "A server mounted under a path gives the document its `servers` in
    code: `mcp.openapi_servers(servers)`, a list of OpenAPI server objects, each a mapping with a
    string `url`. It is `QuickMCP`'s own, as `mcp.route` is (APP-12). The list is copied, a second
    call replaces the first, and `[]` leaves `servers` out again. The next document has it, one
    built before the call included (OAS-8). A `str`, anything else that isn't a sequence, or an
    item that isn't a mapping is a `TypeError`, and an item without a string `url` is a
    `ValueError`: `openapi_servers: item 0 has no 'url'`. Once serving has started (`run()`,
    `mcp.server.http_app()` or the lifespan entered), it is a `RuntimeError`:
    `the OpenAPI servers are fixed once serving starts: call mcp.openapi_servers before run() or http_app()`.
    With it, `servers` is the list, else none (OAS-17)."
  - **OAS-11:** "With `openapi.enabled` *(proposed: `server.openapi`, OAS-16)*," becomes "With
    `server.openapi` (OAS-16),".
- [ ] **Step 2: `components.md`.**
  - **CMP-4:**
    - The opening becomes "Every server has eight built-ins, registered and started before any
      component of the server's, seven of them with a section in the config and the schema (their
      fields are in …), and the config's own item `transport` (CMP-10):".
    - The `openapi` bullet becomes "**openapi**, with no section: the `OpenAPI` singleton, and with
      `server.openapi` the routes that serve the document and the config schema
      ([openapi](openapi.md), OAS-11, OAS-16);".
    - The taken keys lose `openapi`: `server`, `telemetry`, `delivery`, `logging`, `health`,
      `redis` or `store`.
    - The *(proposed)* line at `:90` stays for Task 7.
  - **CMP-6:** the keys and the hook order lose `openapi`.
  - **CMP-9:** unchanged; it keeps its tag.
  - **CMP-11:** drop *(proposed)*.
  - **CMP-12:** keeps its tag. "It overtakes CMP-6's eight keys" becomes "It overtakes CMP-6's
    keys", since CMP-6 now lists seven.
  - **"The built-ins' settings":** the `server` table gains the row
    `` | `openapi` | `bool` | `True` | `OPENAPI` | `--openapi` | ``, and "`openapi` is the
    document's switch (OAS-16)." follows the table. The `openapi` table (`:237-244`) is deleted.
- [ ] **Step 3: `config.md`, `app.md`, `facade.md` and `Specification.md`.**
  - **`config.md`:**
    - **CFG-15:** the example loses `'openapi', `: `… one of 'server', 'telemetry', 'delivery', 'logging', 'health', 'redis', 'store'; got 'recording'`.
      Its *(proposed)* sentence stays.
    - **"Setting the config":** the file paragraph's list loses `openapi`. The env names become
      `HOST`, `PORT`, `GRACEFUL_TIMEOUT`, `OPENAPI`, `TELEMETRY_*`, `DELIVERY_*`, `LOG_*`,
      `HEALTH_*`, `REDIS_*` and `STORE_*`.
    - **CFG-20:** unchanged; it keeps its tag.
    - **CFG-21:** the list of vars ends "…, and `OPENAPI_ENABLED` (`server.openapi`, `OPENAPI`),
      `OPENAPI_TITLE`, `OPENAPI_DESCRIPTION` and `OPENAPI_SERVERS` (the server's name, the
      distribution's summary and `mcp.openapi_servers`, OAS-17 and OAS-18)." The *(proposed)*
      paragraph under it becomes "*(proposed)* `HEALTH_READY_TIMEOUT` and `HEALTH_READY_TTL` (set
      in code, HLT-9) join the list when their section goes."
  - **`app.md` APP-12:** "*(proposed)* " goes before `mcp.openapi_servers(servers)`.
  - **`facade.md`:** FAC-2's `kubed.mcp` row and FAC-11's list lose `OpenAPISettings`. FAC-14
    keeps its tag; `ServingSettings` in FAC-2 and FAC-12's list are Task 8's.
  - **`Specification.md`:** the Components row becomes "The component interface, start and stop,
    the built-ins (server, telemetry, delivery, openapi, redis, store), the config's own
    `transport`, `server.openapi`, and the hook that supplies a built-in's section in code;
    *(proposed)* no health section".
- [ ] **Step 4: Check the text.** Run, in `docs/`:
  - `grep -n "OpenAPISettings\|openapi\.enabled\|OPENAPI_ENABLED\|OPENAPI_TITLE" superpowers/specs/*.md`
  - `grep -n "^\*\*\(OAS-16\|OAS-17\|OAS-18\|CMP-11\)\.\*\* \*(proposed)" superpowers/specs/*.md`

  Expected:
  - The first grep hits only CFG-21's list, OAS-16's and OAS-17's "fail the load" sentences, and
    FAC-14 (Task 8's).
  - The second prints nothing.
  - Then run the suite and `ruff check .` again. No code changed.
- [ ] **Step 5: Commit.** In `docs/`, on the wiki branch `issue-153`:

```bash
git add superpowers/specs/openapi.md superpowers/specs/components.md superpowers/specs/config.md superpowers/specs/app.md superpowers/specs/facade.md superpowers/specs/Specification.md superpowers/plans/2026-12-04-config-surface-openapi.md
git commit -m "spec: server.openapi, the document's info and servers in code"
git push git@github.com:kubed-io/quick-mcp.wiki.git HEAD:refs/heads/issue-153
```

  Then, here: `git add docs` and `git commit -m "docs: server.openapi in the spec"`.

**Verify:**
- The greps above, `.venv/bin/python -m pytest -q -p no:cacheprovider` and `.venv/bin/ruff check .`.
- The PR description says:
  - CFG-21 now lists the four `OPENAPI_*` names; Task 7 adds `HEALTH_*`.
  - The `url` check in `openapi_servers` is this plan's decision.
  - CMP-9, CMP-12 and CFG-20 keep their tags for Task 7, and FAC-14 for Task 8.
  - Downstream: a server that hooked `openapi` hooks `server`, which supplies `openapi` too;
    mcp-kb and selenium-flow restate `server.openapi` with the default `False` and drop any
    `OPENAPI_*` variable.
