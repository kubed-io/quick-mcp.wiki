# Tasks without config Implementation Plan

> **History.** Written on 2026-12-03 for sub-issue #151, PR #159: Task 4 of [the config-surface
> plan](2026-12-03-config-surface.md). It includes the parent's acceptance of the decisions in
> #151's notes: the second worker test moves to arguments, the number checks refuse non-finite
> values, and the section-defaults test is replaced under its current name. It also holds what a
> check against `issue-147`'s code after #157 and #158 found. This file is Task 4's record and
> overrides that plan's Task 4 text where they differ. Built in PR #159. It builds
> [tasks](../specs/tasks.md) TSK-13, TSK-14 and TSK-15, [redis](../specs/redis.md) RDS-1, RDS-6 and
> RDS-7, and the Docket clause of [store](../specs/store.md) STO-21, the last of it. It overtakes
> TSK-3's `tasks` section, its env vars and flags, and its refusal of a name equal to the prefix.

> **For agentic workers:** REQUIRED SUB-SKILL: Use skill://superpowers/subagent-driven-development/SKILL.md (recommended) or skill://superpowers/executing-plans/SKILL.md to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Tasks have no config. A server sets `concurrency`, `check_interval`, `execution_ttl` and
`encryption_key` as arguments to `TasksComponent`. Docket runs on the store's engine and is named
`<store_prefix>-tasks`.

**Architecture:** `TasksComponent` loses its `section`. `__init__` validates the four new arguments
with one private helper per kind and keeps them. `register` derives the URL from `store.engine`
(`memory://`, or `redis.url`), and the name from `mcp.store_prefix`. It passes them to the
extension as today. `TasksSettings`, its scheme check and Task 2's bridge are deleted. Everything
downstream of `docket_settings` (the lifespan, `_set_resolution`, `_own_docket`) is untouched.

**Tech Stack:** Python 3.11+, FastMCP 4.2.6 with fastmcp-tasks 4.2.6, pydocket 0.33.2, pydantic
`SecretStr`, pytest with `pytest-asyncio` (`asyncio_mode = "auto"`), and ruff.

**Spec:** [tasks.md](../specs/tasks.md) TSK-2, TSK-3 and TSK-13 to TSK-15,
[redis.md](../specs/redis.md) RDS-1, RDS-6 and RDS-7, [store.md](../specs/store.md) STO-21,
[queue.md](../specs/queue.md) QUE-8 and QUE-10, and [the design](2026-12-03-config-surface-design.md)
D7. This change needs no spec file of its own. The design it settles is below.

## The design this settles

- **The constructor (TSK-13).**

  ```python
  class TasksComponent(Component):          # no `section`: Component's default None
      def __init__(self, *, concurrency: int = 10, check_interval: float = 0.05,
                   execution_ttl: float = 900, encryption_key: SecretStr | str | None = None,
                   before_drain=(), carry=None, work=()) -> None: ...
  ```

  `_extension_class()` runs first, as today, so TSK-8's `ImportError` still comes before any
  argument check. Then three private module-level helpers run, each returning the value to keep:
  - `_count(name: str, value: object) -> int`: an `int` that is not a `bool`, `>= 1`.
  - `_seconds(name: str, value: object) -> float`: an `int` or `float` that is not a `bool`,
    finite and `> 0`. It returns `float(value)`. NaN fails `> 0`, and `inf` fails `math.isfinite`
    (it would otherwise crash in `timedelta`).
  - `_key(value: object) -> SecretStr | None`: `None` stays `None`, a `str` is wrapped, a
    `SecretStr` is kept, and an empty one of either is refused.

  The values are kept as `self._concurrency`, `self._check_interval`, `self._execution_ttl` and
  `self._encryption_key`. Every failure is a `ValueError`, with exactly these texts (`{v!r}` is the
  value, `{t}` is `type(value).__name__`):

  | Case | Text |
  |---|---|
  | `concurrency` not an `int`, or a `bool` | `concurrency= takes an int, got {t}` |
  | `concurrency < 1` | `concurrency= must be 1 or more, got {v!r}` |
  | a number of seconds that isn't an `int` or `float`, or is a `bool` | `{name}= takes a number of seconds, got {t}` |
  | a number of seconds `<= 0`, NaN or infinite | `{name}= must be a finite number of seconds above 0, got {v!r}` |
  | `encryption_key` not `None`, `str` or `SecretStr` | `encryption_key= takes a str or a SecretStr, got {t}` |
  | `encryption_key` empty (`""` or `SecretStr("")`) | `encryption_key= is empty: pass None to leave the snapshots unencrypted` |

  The empty-key row is a decision this plan makes for Review Focus 1, and is Dr K's to overrule. A
  key's value never appears in any of these texts.
- **`register(mcp, section)` (TSK-14, TSK-15)** ignores `section`, which is `None`. It reads
  `store = mcp._provided[StoreSettings]`, then:
  - `store.engine == "memory"`: `url = "memory://"`.
  - `store.engine == "redis"`: `url = mcp._provided[RedisSettings].url.get_secret_value()`.
  - Anything else: `ValueError(f"TasksComponent runs Docket on the memory or redis store engine,
    not {store.engine!r}")`. It is raised before anything is registered, so `QuickMCP(...)` raises
    it. An engine name is no secret.
  - `name = f"{mcp.store_prefix}-tasks"`.

  The extension's keyword arguments are as today, from the kept values:
  `concurrency=self._concurrency`, `minimum_check_interval=timedelta(seconds=self._check_interval)`,
  `execution_ttl=timedelta(seconds=self._execution_ttl)` and `encryption_key=self._encryption_key`.
  The engine is matched by **name**. `STORES.add("redis", X, replace=True)` still gets `redis.url`,
  as STO-16 makes `redis` a name.
- **Deleted:** `TasksSettings` with `_known_scheme`, `_docket_scheme`, the url fallback (`settings.url`
  first), `settings.name or ...`, and the `TASKS_NAME`/`STORE_PREFIX` clash check (TSK-15 makes the two
  unequal by construction). `"TasksSettings"` leaves `__all__`. The imports `Config`, `Field`, `config`
  and `field_validator` go. `BaseModel` stays for `register`'s annotation, `SecretStr` for `_key`,
  `StoreSettings` and `RedisSettings` for `register`, and `math` already is imported.
- **Docstrings.** The module docstring says the module gives the extension "its arguments from the
  component and the store's engine", not "from the `tasks` section". `TasksComponent`'s docstring
  says it runs FastMCP's `TasksExtension` on the store's engine, with Docket named
  `<store_prefix>-tasks`. In the `_FASTMCP_CHECKED` comment block, nothing names the section, so it
  stays.
- **CHANGELOG**, `[Unreleased]` → `### Changed`, after the two existing BREAKING lines:
  "**BREAKING:** the `tasks` section and every `TASKS_*` variable are gone: `TasksComponent(concurrency=,
  check_interval=, execution_ttl=, encryption_key=)` sets them in code, the tasks always run on the
  store's engine (`redis.*` with the `redis` engine), and Docket is named `<prefix>-tasks`."

### Checked against the code (`issue-151` = `issue-147` after #157 and #158; wiki as checked out)

1. **`TasksSettings` is read only in `register`** (`tasks.py:402-438`). The lifespan, `_own_docket`
   and `_set_resolution` read FastMCP's `docket_settings`, which is built from the extension's keyword
   arguments, so they don't change. `encryption_key` is already a `_Tasks` argument, set process-wide
   in the lifespan and restored afterwards.
2. **The epic plan's "drop `_checked`" is stale.** Task 2 already replaced it with the local
   `_docket_scheme`, which goes now.
3. **`Component.section` defaults to `None`** (`components.py:70`), so deleting the class attribute
   is the whole of "no section". `mcp._provided[RedisSettings]` always exists, because `redis` is a
   built-in (Task 1).
4. **QUE-10 needs no edit.** It already says "`concurrency`, an argument of `TasksComponent` …
   (TSK-13)". QUE-8 says "The two are the `memory` and `redis` engines now (TSK-14)", which is
   rewritten to present tense. Neither names `tasks.concurrency` or TSK-3.
5. **RDS-1 still names the inbox** ("the inbox's ([queue](queue.md), QUE-11)"). It loses that
   clause, which QUE-11 already holds, so the row is true of the code. STO-21 has no inbox clause.
   `redis.md`'s opening paragraph mentions the inbox too. It is not a requirement, so it stays.
6. **RDS-6's "quick-mcp reaches into nothing of Docket's"** is false read literally. `_set_resolution`
   and `_own_docket` set Docket's `Worker.scheduling_resolution`, which TSK-4 documents. The row's
   subject is connections, so it is narrowed to "reaches into none of Docket's connections, nor its
   pub/sub, which is private API".
7. **FAC-2's table and FAC-12 still list `TasksSettings`.** FAC-14 *(proposed)* overtakes both, and
   Task 8 drops its tag and those lists. Nothing in `facade.md` changes here.
8. **CFG-21 (Task 5) will make a `TASKS_*` variable fail the load.** Until then a leftover one is
   ignored, and this task's test asserts that (it can't move a value). Task 5 rewrites that leg
   into a load error. It is named under Task 5's "breaks on purpose", not here.
9. **The wiki branch is `issue-151`**, as Tasks 2 and 3 used theirs. `issue-147` takes it when
   this PR merges.

## Global Constraints

- **Git.** Every commit is signed (never `--no-gpg-sign`). Stage exact paths with `git add <path>`:
  never `git add -A`, `git add .` or `git commit -a`. Never force-push and never `git stash`.
- **Every task ends green:** `.venv/bin/python -m pytest -q -p no:cacheprovider` and
  `.venv/bin/ruff check .` from the repository root (CI runs `pytest` in `test.yml` and
  `ruff check .` in `lint.yml`). No `pyproject.toml` change, so no reinstall.
- **The redis legs are CI-only.** A leg that needs a Redis server skips unless
  `STORE_TEST_REDIS_URL` is set, and CI sets it (`redis:8`). Never report one as verified here. A
  test that can run without a server must: a server built and never served, or a settings read.
- **Never loosen an assertion.** A test that must change asserts at least as much of the new
  behaviour. A test of something removed is deleted and named under "Breaks on purpose".
- **Hosts go in module constants** (`REDIS_HOST_NAME = "localhost"` is already in
  `tests/test_tasks.py`), and asserts compare whole strings, for CodeQL.
- **No secret in an error, a log line or a repr.** Test secrets are made-up strings (`s3cret-key`).
  No real hostnames or names.
- **`kubed/` stays a PEP 420 namespace**, with no `__init__.py`.
- **Tests** carry `pytestmark = pytest.mark.unit` (the file already does), build servers with
  `QuickMCP(..., environ=...)` and `Client(mcp.server)`, and read Docket's values through the file's
  `settings_of(mcp)`.
- **The spec goes in the same PR.** In `docs/`, commit on the wiki branch `issue-151`, push with
  `git push git@github.com:kubed-io/quick-mcp.wiki.git HEAD:refs/heads/issue-151`, then commit the
  `docs` pointer here. Never push the wiki's `issue-147` or `master`. Spec text is present tense, with
  no issue numbers and no names but Dr K.

## Review Focus

1. **An empty encryption key** (`encryption_key=os.environ.get("KEY", "")`, with the secret unset).
   A person expects to be told, not to run with a key that protects nothing or to fail later
   inside fastmcp-tasks. The component refuses it at construction, with the text above. Task 1,
   `test_a_bad_argument_is_a_value_error`.
2. **An infinite or NaN interval** (`check_interval=float("inf")`, a parsed `"nan"`). A person
   expects a `ValueError` naming the argument, not an `OverflowError` from `timedelta` at build.
   Task 1, `test_a_bad_argument_is_a_value_error`.
3. **An `int` interval, as selenium-flow passes** (`check_interval=1`). A person expects it to work,
   and the worker to turn every second. Task 1, `test_the_arguments_have_their_defaults_and_set_in_code`.
4. **A Redis password with `@`, `/`, `:` or `%`, with `ssl`.** A person expects Docket to get the
   same escaped `rediss://` URL the store's resource is built from, never a second, raw one. Task 1,
   `test_the_backend_follows_the_stores_engine`.
5. **A 0.9 deployment that still sets `TASKS_*` or has a `tasks:` key.** A person expects the file
   key to fail the load, naming `tasks` and the file, and the variable to move nothing until CFG-21
   refuses it. Task 1, `test_there_is_no_tasks_section_and_no_tasks_env`.

---

### Task 1: The component takes arguments, and Docket follows the store

**Delivers:** TSK-13, TSK-14, TSK-15, the code half of RDS-1, RDS-6 and RDS-7, and STO-21's Docket
clause.

**Files:**
- Modify: `kubed/mcp/tasks.py` (module docstring, imports, `__all__`, `_docket_scheme` and
  `TasksSettings` deleted, `_count`, `_seconds` and `_key` added, `TasksComponent`)
- Modify: `CHANGELOG.md` (`[Unreleased]` → `### Changed`)
- Test: `tests/test_tasks.py`, `tests/test_facade.py`

**Interfaces:**
- Consumes: `StoreSettings.engine` (`kubed/mcp/_builtins.py`), `RedisSettings.url` (`SecretStr`,
  `kubed/mcp/redis.py`), `mcp.store_prefix`, `mcp._provided`, and `STORES.add(name, cls)` as a
  context manager (`kubed/mcp/store.py`).
- Produces: the `TasksComponent.__init__` signature above, and `self._encryption_key: SecretStr | None`.
  No other module reads them.

- [ ] **Step 1: Write the new and rewritten tests in `tests/test_tasks.py`.** The module docstring
  reads "on the store's engine". Import `inspect`, `ConfigError` and `config_schema` from
  `kubed.mcp`, and `STORES` and `MemoryEngine` from `kubed.mcp.store`. Add a module-level
  `class _Other(MemoryEngine)` with no members.
  - `test_the_arguments_have_their_defaults_and_set_in_code` (TSK-13, Review Focus 3):
    - `inspect.signature(TasksComponent).parameters` gives defaults `concurrency == 10`,
      `check_interval == 0.05`, `execution_ttl == 900` and `encryption_key is None`.
    - On `QuickMCP("t", components=[TasksComponent(concurrency=3, check_interval=1,
      execution_ttl=60)], environ={})`, `settings_of` gives `(concurrency, minimum_check_interval,
      execution_ttl) == (3, timedelta(seconds=1), timedelta(seconds=60))`.
  - `test_a_bad_argument_is_a_value_error(kwargs, message)` (TSK-13, Review Focus 1 and 2),
    parametrized. `with pytest.raises(ValueError) as raised: TasksComponent(**kwargs)`, then
    `str(raised.value) == message`, with the texts from the design:

    | `kwargs` | `message` |
    |---|---|
    | `concurrency=0` | `concurrency= must be 1 or more, got 0` |
    | `concurrency=True` | `concurrency= takes an int, got bool` |
    | `concurrency=2.0` | `concurrency= takes an int, got float` |
    | `check_interval=0` | `check_interval= must be a finite number of seconds above 0, got 0` |
    | `check_interval=-1` | `… got -1` |
    | `check_interval=float("inf")` | `… got inf` |
    | `check_interval=float("nan")` | `… got nan` |
    | `check_interval="1"` | `check_interval= takes a number of seconds, got str` |
    | `check_interval=False` | `check_interval= takes a number of seconds, got bool` |
    | `execution_ttl=0` | `execution_ttl= must be a finite number of seconds above 0, got 0` |
    | `execution_ttl=None` | `execution_ttl= takes a number of seconds, got NoneType` |
    | `encryption_key=3` | `encryption_key= takes a str or a SecretStr, got int` |
    | `encryption_key=""` | `encryption_key= is empty: pass None to leave the snapshots unencrypted` |
    | `encryption_key=SecretStr("")` | the same |

    (`…` is the text of the row above it, written out in full in the test.)
  - `test_there_is_no_tasks_section_and_no_tasks_env(tmp_path)` (TSK-13, Review Focus 5):
    - `mcp = QuickMCP("t", components=[TasksComponent()], environ={"TASKS_CONCURRENCY": "1",
      "TASKS_URL": "redis://example.com:6379/0", "TASKS_NAME": "n"})`. Then `settings_of(mcp)`
      gives `(url, name, concurrency) == ("memory://", "t-tasks", 10)`,
      `not hasattr(mcp.config, "tasks")`, and no key of `mcp.config_sources` starts with `tasks`.
    - `"tasks" not in config_schema()["properties"]`.
    - A file `c.yaml` holding `tasks: {concurrency: 3}\n`, given as
      `environ={"CONFIG_FILE": str(path)}` with the component, raises `ConfigError`. Its text holds
      `f"tasks (file {path})"` and `"Extra inputs are not permitted"`.
    - `config={"tasks": {"concurrency": 3}}` raises `ConfigError`, and its text holds
      `"tasks (code): Extra inputs are not permitted"`.
  - `test_the_backend_follows_the_stores_engine` (TSK-14, TSK-15, Review Focus 4). It replaces
    `test_the_section_defaults_by_store_engine_and_prefix` (`:52`) and keeps every assertion it had.
    Nothing connects.
    - `environ={"STORE_PREFIX": "base"}` gives `(url, name, concurrency, minimum_check_interval,
      execution_ttl) == ("memory://", "base-tasks", 10, timedelta(seconds=0.05),
      timedelta(seconds=900))`.
    - `environ={}` gives `name == "t-tasks"`.
    - `{"STORE_ENGINE": "redis", "REDIS_HOST": REDIS_HOST_NAME, "REDIS_PORT": "6380",
      "REDIS_DB": "3"}` gives `url == f"redis://{REDIS_HOST_NAME}:6380/3"` and `name == "t-tasks"`.
    - The same plus `"REDIS_USERNAME": "u"`, `"REDIS_PASSWORD": "p@ss/w:rd%"` and
      `"REDIS_SSL": "true"` gives `url == f"rediss://u:p%40ss%2Fw%3Ard%25@{REDIS_HOST_NAME}:6380/3"`,
      which equals `mcp.config.redis.url.get_secret_value()`.
  - `test_an_engine_that_is_not_memory_or_redis_is_refused` (TSK-14): inside
    `with STORES.add("mc", _Other):`, `QuickMCP("t", components=[TasksComponent()],
    environ={"STORE_ENGINE": "mc"})` raises `ValueError` with `str == "TasksComponent runs Docket on
    the memory or redis store engine, not 'mc'"`. In the same block, `QuickMCP("t",
    environ={"STORE_ENGINE": "mc"})` without the component builds.
  - `test_the_encryption_key_is_the_arguments(monkeypatch)` replaces
    `test_the_encryption_key_is_the_sections` (`:162`), with the same body and these changes:
    - The keyed server is `TasksComponent(encryption_key=key)` with `environ={}`.
    - A second keyed server, `TasksComponent(encryption_key=SecretStr(key))`, repeats the
      `asgi_server` block's two key assertions and the restore assertion.
    - The plain leg is unchanged.
  - `test_the_key_never_reaches_the_boot_line_or_a_repr(caplog)` replaces
    `test_the_boot_line_masks_the_encryption_key` (`:188`):
    - At `logging.INFO`, `component = TasksComponent(encryption_key="s3cret-key")` is served through
      `Client(QuickMCP("t", components=[component], environ={}).server)`.
    - Then `"config: all defaults" in caplog.text`, `"encryption_key" not in caplog.text`, and
      `"s3cret-key"` is in none of `caplog.text`, `repr(component)` and `repr(vars(component))`.
    - `component._encryption_key.get_secret_value() == "s3cret-key"`.
  - **Moved to arguments:** `test_the_worker_turns_at_the_check_interval` (`:224`) builds
    `TasksComponent(check_interval=0.2)` with `environ={}`.
    `test_the_own_worker_turns_at_the_check_interval` (`:592`) builds
    `TasksComponent(work=[once], check_interval=0.2)` with `environ={}`. Their assertions are
    unchanged.
- [ ] **Step 2: Delete the tests that break on purpose** (listed below) from `tests/test_tasks.py`.
  In `tests/test_facade.py:158`, the `kubed.mcp.tasks` names become `{"TasksComponent", "heartbeat"}`.
- [ ] **Step 3: Run them and see them fail.**
  Run: `.venv/bin/python -m pytest -q -p no:cacheprovider tests/test_tasks.py tests/test_facade.py`
  Expected:
  - The new tests fail with `TypeError: ... unexpected keyword argument 'concurrency'` (and the
    other three), or because `TASKS_*` still moves a value.
  - `test_an_engine_that_is_not_memory_or_redis_is_refused` raises no error (today `mc` falls back to
    `memory://`).
  - `test_facade` fails on `TasksSettings` in `__all__`.
  - The redis leg of `test_the_store_never_sees_dockets_keys` skips.
- [ ] **Step 4: Implement the design in `kubed/mcp/tasks.py`.** Add `_count`, `_seconds` and `_key`
  beside `_callables`. Write `TasksComponent.__init__` and `register` as the design says, and delete
  what it lists. Rewrite the two docstrings.
- [ ] **Step 5: Add the CHANGELOG line** from the design under `[Unreleased]` → `### Changed`, after
  the existing two.
- [ ] **Step 6: Run the file, then the suite.**
  Run: `.venv/bin/python -m pytest -q -p no:cacheprovider tests/test_tasks.py tests/test_facade.py`,
  then `.venv/bin/python -m pytest -q -p no:cacheprovider` and `.venv/bin/ruff check .`
  Expected:
  - Everything passes, including these, unchanged: `test_fastmcp_docket_variables_are_never_read`
    (`("memory://", "t-tasks", 10)`), `test_without_the_extra_the_component_names_it`,
    `test_a_non_callable_is_refused`, the memory leg of `test_the_store_never_sees_dockets_keys`, and
    every `before_drain`, `work`, `carry` and Docket-resolution test.
  - Its redis leg skips. Report it as unverified here.
  - ruff prints `All checks passed!` (an unused import is F401, so ruff settles `BaseModel`).
- [ ] **Step 7: Commit.**

```bash
git add kubed/mcp/tasks.py tests/test_tasks.py tests/test_facade.py CHANGELOG.md
git commit -m "feat(tasks)!: tasks take code arguments and follow the store's engine"
```

**Breaks on purpose.** Each of these is deleted, because the section, its env vars and its flags
are gone (TSK-13). Each is replaced by a test above that asserts at least as much of what still
exists:
- `test_the_section_defaults_by_store_engine_and_prefix` (`:52`), by
  `test_the_backend_follows_the_stores_engine`.
- `test_each_tasks_item_has_its_names` (`:104`) and `test_each_tasks_item_has_its_flag` (`:119`), by
  `test_the_arguments_have_their_defaults_and_set_in_code` and
  `test_there_is_no_tasks_section_and_no_tasks_env`.
- `test_a_bad_tasks_value_is_a_load_error` (`:133`), by `test_a_bad_argument_is_a_value_error`. Its
  URL-scheme case goes with the URL.
- `test_the_encryption_key_has_its_flag` (`:304`). The key's only way in is now the argument, which
  `test_the_encryption_key_is_the_arguments` covers.
- `test_a_tasks_name_equal_to_the_store_prefix_is_refused` (`:916`). TSK-15 makes the two names
  unequal by construction, which `test_the_backend_follows_the_stores_engine`'s `base-tasks` pins.

**Rewritten** (same strength or more): `test_the_encryption_key_is_the_sections` (`:162`),
`test_the_boot_line_masks_the_encryption_key` (`:188`), and the two worker tests (`:224`, `:592`).

**Verify:** `.venv/bin/python -m pytest -q -p no:cacheprovider` and `.venv/bin/ruff check .`. In CI,
`Test results` runs the redis legs.

---

### Task 2: The spec

**Delivers:** TSK-13, TSK-14, TSK-15, RDS-1, RDS-6, RDS-7 and STO-21 lose *(proposed)*. The text they
overtake goes, so `tasks.md`, `redis.md` and `store.md` are true of Task 1's code. QUE-8, QUE-10 and
QUE-11 keep their tags.

**Files:**
- Modify (wiki, `docs/superpowers/specs/`): `tasks.md`, `redis.md`, `store.md`, `queue.md`,
  `Specification.md`
- Check only: `facade.md` (FAC-2, FAC-12, FAC-14), `components.md` (CMP-9), `config.md` (CFG-21)

**Interfaces:**
- Consumes: Task 1's behaviour, as built. Produces nothing that code reads.

- [ ] **Step 1: `tasks.md`.**
  - Opening paragraph: "settings in the config" becomes "settings in code".
  - TSK-2: "with the arguments its section gives (TSK-3)" becomes "with its arguments (TSK-13), on
    the store's engine (TSK-14)".
  - TSK-3 becomes, whole: "**TSK-3.** The component has no section (CMP-2): its settings are its
    arguments (TSK-13), its backend is the store's engine (TSK-14), and its Docket's name comes from
    the store's prefix (TSK-15). Each value is passed to `TasksExtension` explicitly, the URL always,
    so `FASTMCP_DOCKET_*` variables and `.env` files are never read for them. The settings it doesn't
    take, the worker's name and its redelivery and reconnection timings, are still FastMCP's own."
    The table goes, and so do the name, clash, `encryption_key` and `url` paragraphs.
  - TSK-13: drop *(proposed)*. "The values TSK-3 holds are arguments of the component" becomes "A
    server sets the tasks' values as arguments of the component". The paragraph after the table
    becomes: "`TasksComponent(check_interval=1)` sets one. An argument outside its type or bound, a
    `bool`, a number that isn't finite, or an empty `encryption_key`, is a `ValueError` when the
    component is constructed. `check_interval` is TSK-4's. `encryption_key` encrypts the request
    snapshot a task keeps, which holds the caller's token and the carried values (TSK-6), and
    appears in no log line and no repr."
  - TSK-14: drop *(proposed)*, and delete "It overtakes TSK-3's `url`."
  - TSK-15 becomes: "**TSK-15.** Docket's name is the store's base prefix and `-tasks`
    (`<prefix>-tasks`, STO-21), and it has no setting. Docket writes `<name>:stream`,
    `<name>:queue` and `<name>:runs:*`, so its keys stay apart from the store's `<prefix>:` on a
    shared Redis, and the two names can't be equal."
- [ ] **Step 2: `redis.md`.**
  - RDS-1: drop *(proposed)*, and delete "the inbox's ([queue](queue.md), QUE-11)", so the list
    reads "the [store](store.md)'s `redis` engine (STO-17), the [bus](bus.md)'s (BUS-8) and the
    [tasks](tasks.md)' Docket (TSK-14)".
  - RDS-6: drop *(proposed)*. "quick-mcp reaches into nothing of Docket's: its pub/sub is private
    API" becomes "quick-mcp reaches into none of Docket's connections, nor its pub/sub, which is
    private API".
  - RDS-7: drop *(proposed)*.
- [ ] **Step 3: `store.md`, `queue.md`, `Specification.md`.**
  - STO-21: drop *(proposed)*.
  - QUE-8 becomes: "**QUE-8.** *(proposed)* Docket runs only on the `memory` and `redis` engines
    (TSK-14), so MCP tasks and server work stay there whatever broker the inbox uses." QUE-10 is
    unchanged (see "Checked", item 4).
  - The Tasks row's description becomes "`TasksComponent`: MCP tasks through FastMCP's
    `TasksExtension` on the store's engine, its settings as code arguments, work before the drain,
    and values carried into the worker".
- [ ] **Step 4: Check the text.**
  Run, in `docs/`:
  - `grep -n "proposed\|overtake\|TASKS_\|TasksSettings\|--tasks-" superpowers/specs/tasks.md`
  - `grep -n "proposed\|inbox" superpowers/specs/redis.md`
  - `grep -n "^\*\*STO-21\.\*\* \*(proposed)" superpowers/specs/store.md`

  Expected:
  - The first grep hits only TSK-13's "no `TASKS_*` variable".
  - The second hits only the opening paragraph's "the inbox".
  - The third hits nothing.
  - FAC-2 and FAC-12 still name `TasksSettings` under FAC-14 *(proposed)*, which is Task 8's.
  - Then run the suite and `ruff check .` again. No code changed.
- [ ] **Step 5: Commit.** In `docs/`, on the wiki branch `issue-151`:

```bash
git add superpowers/specs/tasks.md superpowers/specs/redis.md superpowers/specs/store.md superpowers/specs/queue.md superpowers/specs/Specification.md
git commit -m "spec: tasks without config, on the store's engine"
git push git@github.com:kubed-io/quick-mcp.wiki.git HEAD:refs/heads/issue-151
```

  Then, here: `git add docs` and `git commit -m "docs: tasks without config in the spec"`.

**Verify:**
- The greps above, `.venv/bin/python -m pytest -q -p no:cacheprovider` and `.venv/bin/ruff check .`.
- The PR description says:
  - QUE-11 stays *(proposed)*, because there is no `Inbox`.
  - RDS-1 lost its inbox clause to QUE-11.
  - RDS-6 is narrowed to connections.
  - FAC-14 drops `TasksSettings` from FAC-2 and FAC-12 in Task 8.
  - The empty-key refusal is new.
