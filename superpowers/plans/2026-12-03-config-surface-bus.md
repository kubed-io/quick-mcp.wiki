# The bus follows the store Implementation Plan

> **History.** Written on 2026-12-03 for sub-issue #150, PR #158: Task 3 of [the config-surface
> plan](2026-12-03-config-surface.md). It includes the parent's two rulings (no ping on entering the
> bus, and no CHANGELOG line), its acceptance of a shared engine check, and what checking against
> `issue-147`'s code after #157 found. This file is Task 3's record and overrides that plan's Task 3
> text where they differ. Built in PR #158. It builds [bus](../specs/bus.md) BUS-8 and BUS-9, and
> the bus clause of [store](../specs/store.md) STO-21. STO-21 stays *(proposed)* for Docket (Task
> 4), and [queue](../specs/queue.md) QUE-11 stays *(proposed)* because there is no `Inbox`. It
> overtakes BUS-2's subscriber client for the bus's commands, BUS-6's cap sentence, and the bus's
> ping on entry.

> **For agentic workers:** REQUIRED SUB-SKILL: Use skill://superpowers/subagent-driven-development/SKILL.md (recommended) or skill://superpowers/executing-plans/SKILL.md to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** `Bus` holds the store's engine itself, not a `Store`. Its commands use the client the store
uses, and its waits use the subscriber's own pool, so open waits can't starve the store.

**Architecture:** `Bus(engine, *, prefix)` keeps `_engine` and `_prefix`. `publish` asks
`engine.client()`, and `listen` (so `wait` and `wait_for`) asks `engine.subscriber()`. Every error
goes through `_guarded(engine, "bus")`. The `kubed-mcp[store]` import check moves out of
`Store.__init__` into one helper in `store.py`, which both constructors call.

**Tech Stack:** Python 3.11+, redis-py 8.2 (an async `ConnectionPool` defaults to 100 connections and
raises `MaxConnectionsError` past it), burner-redis 0.1.7, pytest with `pytest-asyncio`
(`asyncio_mode = "auto"`), and ruff.

**Spec:** [bus.md](../specs/bus.md) BUS-8 and BUS-9 (already in the spec as *(proposed)*),
[store.md](../specs/store.md) STO-21, [queue.md](../specs/queue.md) QUE-4 and QUE-11, and
[the design](2026-12-03-config-surface-design.md). This change needs no spec file of its own: the
design it settles is below.

## The design this settles

- **The constructor.** `Bus.__init__(self, engine: Engine, *, prefix: str)` raises
  `TypeError(f"Bus takes an Engine, got {type(engine).__name__}")` for anything else, as today. It
  then calls `_check_engine(engine)` and keeps `self._engine` and `self._prefix`. It builds no
  `Store`.
- **The shared check (accepted by the parent).** `_check_engine(engine: Engine) -> None` is a
  module-level helper in `store.py`, holding what `Store.__init__` does today after its `isinstance`:
  it runs `type(engine).check()`. An `ImportError` becomes `ImportError("the store needs
  kubed-mcp[store]")` for an engine defined in `kubed.mcp.store`, and `ImportError(f"the store engine
  {kind.__qualname__} ({_dist_of(kind)}) can't import {error.name or 'a dependency'}")` otherwise,
  both `from None`. The text stays byte-identical: the noun is "store" even from `Bus`, because the
  extra is the store's. `Store.__init__` and `Bus.__init__` both call it after their own `isinstance`
  check.
- **Commands and waits (BUS-8, BUS-9).** `publish` runs on `await self._engine.client()`, the client
  the store's commands use. `listen` takes `pubsub()` from `await self._engine.subscriber()`. On
  `redis` that is the `Redis` resource's second client, with a pool of its own. On `memory` both are
  the loop's one burner-redis, so `Store.put(..., notify=True)` still reaches a `Bus`. `wait` and
  `wait_for` go through `listen`. `Bus._subscriber()` is deleted.
- **The guard.** Every `_guarded(...)` in `bus.py` is `_guarded(self._engine, "bus")`, and
  `_Listener._next`'s is `_guarded(self._bus._engine, "bus")`. The hand-built subscribe-timeout
  message is `f"the bus at {self._engine.where} can't be reached: TimeoutError"`. A full subscriber
  pool reads `the bus at <where> has no free connection: the pool is full`.
- **No ping on entry (ruling).** `__aenter__` only sets `_closed = False` and returns `self`.
  The boot ping is the store's (STO-18): with the `redis` engine, `_StoreComponent.start` resolves
  `Store`, which pings. The bus shares that engine and that `Redis` resource, so a second ping
  proves nothing new. As a result, a `Bus` that a server's own code builds and enters on an
  unreachable Redis fails at its first `publish` or `listen`, not when it is entered (Review
  Focus 1). `__aexit__` is unchanged: it ends every listener and closes no client.
- **One engine.** `_make_bus(engines, *, engine, prefix)` is unchanged. `Implementations.load`
  registers each engine class as a container singleton, so the server's `Store` and `Bus` get one
  engine instance.
- **No CHANGELOG line (ruling).** In 0.9 the bus already had a client and pool of its own, so
  nothing a user can do changes. The `Bus(engine)` interface change is already in #157's BREAKING
  line. `pr.yml` requires a CHANGELOG entry or the `no changelog` label, so this PR takes the label.

### Checked against the code (`issue-150` = `issue-147` after #157; wiki `0feac54`)

1. **`store.py` needs no noun change.** The epic plan lists "`_guarded`'s noun" under `store.py`, but
   Task 2 already made `noun` a parameter. The `store.py` change is `_check_engine`.
2. **`Specification.md` needs no edit.** Its Bus row already reads "… at most once, on the store's
   engine". Task 2 fixed it.
3. **The epic plan's test-line references are stale.** The "`?max_connections`" and
   "`unknown scheme`" tests are gone (Task 2). The tests to change are named below with their
   current lines.
4. **Two server-level tests the epic plan lists already exist in `tests/test_store_builtin.py`.**
   `test_the_buses_channels_follow_the_sections_prefix` (`:449`) becomes the new end-to-end
   channel test. `test_a_listener_and_a_wait_for_end_when_their_server_stops` (`:513`) is already
   on `store_environ` and stays as it is.
5. **The `Bus.__aenter__` patches still hold.** `test_a_server_that_never_asks_for_a_bus_builds_none`
   (`:460`) and `test_a_redis_start_builds_the_store_not_the_bus` (`:474`) record calls to
   `__aenter__`. The container still enters the `Bus` singleton, and the new `__aenter__` calls
   nothing that records. Both stay unchanged and must pass.
6. **No `bus.md` row promises a ping.** At `0feac54`, none of BUS-1 to BUS-9 says "ping", and "enter"
   appears only for `listen` blocks (BUS-2, BUS-4). FAC-11's "`kubed.mcp.bus` imports the standard
   library, `kubed.mcp.store` and `kubed.mcp.entrypoints` only" stays true.
7. **The wiki branch is `issue-150`, not `issue-147`.** The issue's notes say to commit and push the
   wiki on `issue-147`. CONTRIBUTING.md and `wiki.yml` put a branch's wiki commits on the wiki branch
   named after it, as Task 2 did with `issue-149`, and `issue-147` takes them when this PR merges.

## Global Constraints

- **Git.** Every commit is signed (never `--no-gpg-sign`). Stage exact paths with `git add <path>`:
  never `git add -A`, `git add .` or `git commit -a`. Never force-push and never `git stash`.
- **Every task ends green:** `.venv/bin/python -m pytest -q -p no:cacheprovider` and
  `.venv/bin/ruff check .` from the repository root (CI runs `pytest` in `test.yml` and
  `ruff check .` in `lint.yml`). No `pyproject.toml` change, so no reinstall.
- **The redis legs are CI-only.** Each leg that needs a Redis server skips unless
  `STORE_TEST_REDIS_URL` is set. CI sets `redis://localhost:6379/0`. A test that can run without a
  server must: a spy engine, or the unreachable `127.0.0.1:1`. Never report a CI-only leg as
  verified here.
- **Never loosen an assertion.** A test that must change asserts at least as much of the new
  behaviour. A test of something removed is deleted and named under "Breaks on purpose".
- **Hosts go in module constants** (`HOST = "127.0.0.1"`), and asserts compare whole strings, for
  CodeQL.
- **No secret in an error, a log line or a repr.** Test secrets are made-up strings (`s3cret`). No
  real hostnames or names.
- **`kubed/` stays a PEP 420 namespace**, with no `__init__.py`. `kubed.mcp.bus` imports no engine
  module at import time (`test_importing_the_bus_imports_no_engine`).
- **Tests** carry `pytestmark = pytest.mark.unit`, use the conftest's `engine`, `store`, `bus`,
  `store_environ` and `bounded` fixtures, and build servers with `QuickMCP(..., environ=...)` and
  `Client(mcp.server)`.
- **The spec goes in the same PR.** In `docs/`, commit on the wiki branch `issue-150` and push with
  `git push git@github.com:kubed-io/quick-mcp.wiki.git HEAD:refs/heads/issue-150`. Then commit the
  `docs` pointer here. Never push the wiki's `issue-147` or `master`. Spec text is present tense, with
  no issue numbers and no names but Dr K.
- **No `CHANGELOG.md` edit.** The PR takes the `no changelog` label.

## Review Focus

1. **A server's own code enters a `Bus` while Redis is down.** Entering no longer pings, so a person
   expects the first `publish` or `listen` to fail with `the bus at <host>:<port> can't be reached:
   ConnectionError`, carrying no password. They should not get a hang or a raw redis-py error.
   Task 1, `test_an_unreachable_redis_fails_the_bus_at_its_first_call_not_its_entry`.
2. **More open waits than the subscriber pool holds.** A person expects the extra `listen` to fail
   saying the *bus* has no free connection, and the store's `put` and `get` and the bus's `publish`
   to keep working. Task 1, `test_a_full_subscriber_pool_says_the_bus_has_no_free_connection` here,
   and `test_open_waits_cannot_starve_the_store` in CI.
3. **Redis lost in the middle of a listen.** A person expects `StoreUnavailable` naming the bus and
   the type of error, never its text. Task 1, `test_a_lost_connection_is_store_unavailable`, which
   now also asserts the `the bus at ` start.
4. **A `Store(..., notify=True)` write heard by a `Bus` on the `memory` engine.** Moving `publish` to
   `client()` must keep the one burner-redis per loop, so notifications still arrive. The tests in
   `tests/test_store_notify.py` stay unchanged and must pass, and the rewritten
   `test_the_waits_never_use_the_stores_pool` asserts the shared client on `memory`.
5. **A bus built without the `store` extra.** A person expects the same `the store needs
   kubed-mcp[store]` as from `Store`. `test_without_the_extra_building_a_bus_names_it` stays as it is,
   now through `_check_engine`.

---

### Task 1: The bus on the store's engine

**Delivers:** BUS-8, BUS-9, and STO-21's bus clause.

**Files:**
- Modify: `kubed/mcp/store.py` (`_check_engine` added; `Store.__init__` calls it)
- Modify: `kubed/mcp/bus.py` (the module and `Bus` docstrings, the imports, `Bus.__init__`,
  `__aenter__`, `_subscriber` deleted, `_channel`, `publish`, `listen`, `_Listener._next`).
  `_make_bus` is unchanged.
- Test: `tests/test_bus.py`, `tests/test_store_builtin.py`

**Interfaces:**
- Consumes (Task 2 of the epic, in `kubed/mcp/store.py`): `Engine.remote`, `async client()`,
  `async subscriber()` and `where`; `MemoryEngine`, `RedisEngine(redis)`, `STORES`;
  `_guarded(engine, noun)`, `_channel(prefix, topic)`, `_dump`, `_dist_of`; `Store._engine`,
  `Store._prefix`, `Store._conn()`.
- Produces:

```python
# store.py
def _check_engine(engine: Engine) -> None: ...   # ImportError text as Store's today
# bus.py
class Bus:
    _engine: Engine
    _prefix: str
    def __init__(self, engine: Engine, *, prefix: str) -> None: ...
    async def __aenter__(self) -> Bus: ...        # clears _closed; asks no client
```

- [ ] **Step 1: Rewrite the tests that break on purpose in `tests/test_bus.py`.**
  - `:120` asserts `bus._channel("changed:k") == f"{bus._prefix}:bus:changed:k"`.
  - `:174`'s raw publish is `(await bus._engine.client()).publish`.
  - `test_the_bus_never_uses_the_stores_client` (`:212`) becomes
    `test_the_waits_never_use_the_stores_pool(engine, store, bounded, monkeypatch)`. Patch
    `engine.client` and `engine.subscriber` on the instance with recorders that append
    `(name, result)` and return the original's result. In a `Bus(engine, prefix=...)`, inside
    `listen("t")`, `publish("t", 1) == 1` and the listener reads `1`. Then the names asked are
    exactly `["subscriber", "client"]`, and the `client` result `is await store._conn()`. On a
    non-remote engine the `subscriber` result `is` that same client too. On a remote one it
    `is not`, and its `connection_pool is not` the store client's `connection_pool`.
  - `:251` and `:285` patch `bus._engine`'s `subscriber`. `:251`'s match is
    `^the bus at .* can't be reached: TimeoutError$`. `:289` additionally asserts
    `str(raised.value).startswith("the bus at ")`.
  - `test_the_bus_takes_every_client_from_the_subscriber` (`:338`) is deleted, with `_Pinged` and
    `_OnlySubscriber`. Its replacement follows.
- [ ] **Step 2: Write the new tests in `tests/test_bus.py`.** Module constant `HOST = "127.0.0.1"`.
  A module-level spy, `_Asked(MemoryEngine)`, has `remote = True`, `where == "h:1"`, and
  `asked: list[str]` set in `__init__`. Its `client()` and `subscriber()` each append their name and
  return `await MemoryEngine.client(self)`.
  - `test_a_bus_on_the_redis_engine_asks_the_resources_clients(bounded)` (BUS-8, BUS-9): with
    `engine = _Asked()` and `Bus(engine, prefix=f"t{uuid4().hex[:12]}")`:
    - Right after entering, `engine.asked == []`.
    - `await bus.publish("t", 1) == 0` leaves `["client"]`.
    - After clearing, entering `listen("t")` leaves `["subscriber"]`, and a `publish` inside it adds
      `"client"`. The listener reads the message.
    - After clearing, `await bus.wait("t", timeout=0.1) is None` leaves `["subscriber"]`.
    - After clearing, `await bus.wait_for("t", lambda: None, timeout=0.1) is None` leaves
      `["subscriber"]`.
  - `test_a_full_subscriber_pool_says_the_bus_has_no_free_connection(monkeypatch)` (BUS-9, Review
    Focus 2): `_Full(_Mute)` has a `subscribe` that raises redis-py's
    `MaxConnectionsError("Too many connections")`. Patch a `_Remote()` engine's `subscriber` to
    return `_Fake(full)`. `async with Bus(engine, prefix="p") as bus, bus.listen("t")` raises
    `StoreUnavailable` with `str == "the bus at h:1 has no free connection: the pool is full"` and
    `__cause__ is None`. After it, `full.closed` and `not bus._listeners`.
  - `test_an_unreachable_redis_fails_the_bus_at_its_first_call_not_its_entry` (Review Focus 1), with
    no server: `redis = Redis(RedisSettings(host=HOST, port=1, username="u", password="s3cret"))`.
    `async with Bus(RedisEngine(redis), prefix="p") as bus` enters without error. Inside it, both
    `await bus.publish("t", 1)` and entering `bus.listen("t")` raise `StoreUnavailable` with
    `str == f"the bus at {HOST}:1 can't be reached: ConnectionError"`, `__cause__ is None`, and no
    `s3cret` in the text or in `caplog.text`. `await redis.aclose()` runs in a `finally`.
  - CI-only `test_open_waits_cannot_starve_the_store(engine, store)` (BUS-9, Review Focus 2): skip
    unless `engine.remote`. Set `(await engine.subscriber()).connection_pool.max_connections = 2`.
    In `Bus(engine, prefix=store._prefix)`, with `listen("a")` and `listen("b")` open:
    - A third `listen("c")` raises `StoreUnavailable` matching
      `^the bus at .* has no free connection: the pool is full$`.
    - `await store.put("k", 1)` succeeds, and `await store.get("k") == 1`.
    - `await bus.publish("a", 1) == 1`.
- [ ] **Step 3: Write the new tests in `tests/test_store_builtin.py`.**
  - `test_the_bus_and_the_store_share_one_engine` (BUS-8): a tool takes `Inject[Store]` and
    `Inject[Bus]` and returns `[bus._engine is store._engine, type(bus._engine).__name__]`.
    - On `QuickMCP("t", environ={})` it returns `[True, "MemoryEngine"]`.
    - Inside `with STORES.add("spy", _Spy):`, where the module-level `_Spy(MemoryEngine)` has no
      other members, `environ={"STORE_ENGINE": "spy"}` returns `[True, "_Spy"]`.
  - `test_the_buses_channels_follow_the_sections_prefix` (`:449`) becomes
    `test_the_buses_channels_follow_the_base_prefix(store_environ, bounded)` (BUS-8, STO-21). Use
    `prefix = f"base{uuid4().hex[:8]}"` and `environ=store_environ | {"STORE_PREFIX": prefix}`.
    The tool takes `Inject[Bus]`:
    - It subscribes a raw `(await bus._engine.client()).pubsub()` to `f"{prefix}:bus:t"`.
    - It reads until the `subscribe` confirmation (bounded to 5 s).
    - It publishes `bus.publish("t", {"n": 1})` and reads the next `message`.
    - It closes the raw pubsub in a `finally`.
    - It returns `{"heard": n, "channel": <decoded channel>, "data": json.loads(<data>),
      "named": bus._channel("x")}`.

    The result equals `{"heard": 1, "channel": f"{prefix}:bus:t", "data": {"n": 1},
    "named": f"{prefix}:bus:x"}`.
- [ ] **Step 4: Run them and see them fail.**
  Run: `.venv/bin/python -m pytest -q -p no:cacheprovider tests/test_bus.py tests/test_store_builtin.py`
  Expected: the new and rewritten tests fail on `Bus` having no `_engine` or `_prefix`, on the noun
  `store`, on `asked` holding no `"client"` for `publish`, and on the unreachable bus raising when it
  is entered. The redis legs skip.
- [ ] **Step 5: Implement `_check_engine` in `store.py`.** Move the `kind.check()` block out of
  `Store.__init__` into `_check_engine(engine: Engine) -> None`, as the design says. Use
  `kind.__module__ == __name__` exactly as now. `Store.__init__` keeps its `isinstance` check, then
  calls `_check_engine(engine)`.
- [ ] **Step 6: Implement `Bus` in `bus.py`.**
  - Import `_check_engine` and drop `Store` from the `.store` import.
  - Make `__init__`, `__aenter__`, `publish`, `listen`, `_channel` (`_channel(self._prefix, topic)`)
    and `_Listener._next` match the design, and delete `_subscriber`.
  - Keep `_topic`, `_seconds`, `_SUBSCRIBE_TIMEOUT`, `_POLL`, the subscribe handshake and
    `_make_bus` as they are.
  - Rewrite the module docstring's last sentence to say the engine's `check()` runs when a `Bus` is
    built, and needs `kubed-mcp[store]`.
  - Rewrite the `Bus` docstring to say what BUS-8 and BUS-9 say. Commands such as `publish` use the
    engine's `client()`, the store's. Each open `listen` or `wait_for` holds one connection of the
    engine's `subscriber()` (a pool of its own on `redis`, 100 per process), so open waits can't
    starve the store. On `memory` both are the loop's one burner-redis. Entering the bus opens
    nothing. Leaving it ends every listener still open.
- [ ] **Step 7: Run the new tests, then the suite.**
  Run: `.venv/bin/python -m pytest -q -p no:cacheprovider tests/test_bus.py tests/test_store_builtin.py tests/test_store_notify.py tests/test_store.py`, then `.venv/bin/python -m pytest -q -p no:cacheprovider` and `.venv/bin/ruff check .`
  Expected:
  - Everything passes. That includes, unchanged, `test_without_the_extra_building_a_bus_names_it`,
    `test_without_the_extra_building_a_store_names_it`, `test_a_url_is_no_engine`,
    `test_a_missing_dependency_names_a_third_party_engine`, the `Bus.__aenter__`-patching tests at
    `test_store_builtin.py:460` and `:474`, and every `test_store_notify.py` test.
  - The redis legs skip (`STORE_TEST_REDIS_URL is not set`). Report
    `test_open_waits_cannot_starve_the_store` and the other redis legs as unverified here.
  - ruff prints `All checks passed!`.
- [ ] **Step 8: Commit.**

```bash
git add kubed/mcp/store.py kubed/mcp/bus.py tests/test_bus.py tests/test_store_builtin.py
git commit -m "feat(bus): commands on the store's client, waits on the subscriber's pool"
```

**Breaks on purpose** (each is rewritten as above or deleted, never loosened):
- **Rewritten:** in `tests/test_bus.py`, `:120`, `:174`, `test_the_bus_never_uses_the_stores_client`
  (`:212`, now `test_the_waits_never_use_the_stores_pool`), and the seams and matches at `:251`,
  `:259`, `:285` and `:289`. In `tests/test_store_builtin.py`,
  `test_the_buses_channels_follow_the_sections_prefix` (`:449`, now
  `test_the_buses_channels_follow_the_base_prefix`, which asserts strictly more).
- **Deleted, because the behaviour is gone:** `test_the_bus_takes_every_client_from_the_subscriber`
  (`:338`). Its `engine.pings == [1]` asserted the ping on entry, which the ruling removes; the boot
  ping is the store's (STO-18). Its claim that the bus takes every client from the subscriber is
  replaced by `test_a_bus_on_the_redis_engine_asks_the_resources_clients`, which asserts the
  opposite for `publish` and asserts that entering asks for no client. `_Pinged` and
  `_OnlySubscriber` go with it.
- **Kept as is:** `test_a_full_pool_says_no_free_connection` (`:347`), which tests `_guarded` under
  "store" directly. The bus's noun is covered through `Bus` by the new test.

**Verify:** `.venv/bin/python -m pytest -q -p no:cacheprovider` and `.venv/bin/ruff check .`. In CI,
`Test results` runs the redis legs.

---

### Task 2: The spec

**Delivers:** BUS-8 and BUS-9 lose *(proposed)*, and the text they overtake goes, so `bus.md` and
`queue.md` are true of Task 1's code. STO-21, QUE-4 and QUE-11 keep their tags.

**Files:**
- Modify (wiki, `docs/superpowers/specs/`): `bus.md`, `queue.md`
- Check only: `store.md` (STO-21), `Specification.md` (the Bus row), `redis.md` (RDS-5), `facade.md`
  (FAC-11)

**Interfaces:**
- Consumes: Task 1's behaviour, as built. Produces nothing that code reads.

- [ ] **Step 1: `bus.md`.**
  - BUS-2: delete "On the `redis` engine it uses the `Redis` resource's subscriber client and pool
    ([redis](redis.md), RDS-5), apart from the store's; on the `memory` engine both use the process's
    one engine." Also delete "*(proposed)* BUS-8 overtakes the client it uses."
  - BUS-6: delete "The default pool is 100 per process (redis-py's default), so the 101st at once
    fails with `StoreUnavailable` saying the store has no free connection." and "*(proposed)* BUS-9
    overtakes the cap."
  - BUS-8: drop *(proposed)*, and delete "It overtakes BUS-2's own subscriber client and pool: the
    bus's commands use the store's async client."
  - BUS-9: drop *(proposed)*, and delete "It overtakes BUS-6's cap."
  - Add no ping clause: none exists to delete (see "Checked", item 6).
- [ ] **Step 2: `queue.md`.** In QUE-4, replace "built from the `store` section's URL on first use,
  with its own client. QUE-11 overtakes the URL and the client." with "built on first use (QUE-11)."
  QUE-4 and QUE-11 keep *(proposed)*.
- [ ] **Step 3: Check the rest.** STO-21 still names the bus under `<prefix>:bus:` (BUS-2) and keeps
  its tag for Docket. The `Specification.md` Bus row reads "on the store's engine". RDS-5's
  `subscriber()` row says "the bus's waits (BUS-9)". FAC-11's `kubed.mcp.bus` import sentence holds.
  None of them changes.
- [ ] **Step 4: Check the text.**
  Run: `grep -n "proposed\|overtakes\|store has no free\|ping" docs/superpowers/specs/bus.md` and
  `grep -n "section's URL" docs/superpowers/specs/queue.md`
  Expected:
  - The first grep has no hit.
  - The second grep hits QUE-7 only, which is *(proposed)* and overtaken by QUE-11, and stays.
  - Then run the suite and `ruff check .` again. No code changed.
- [ ] **Step 5: Commit.** In `docs/`, on the wiki branch `issue-150`:

```bash
git add superpowers/specs/bus.md superpowers/specs/queue.md
git commit -m "spec: the bus follows the store's engine"
git push git@github.com:kubed-io/quick-mcp.wiki.git HEAD:refs/heads/issue-150
```

  Then, here: `git add docs` and `git commit -m "docs: the bus follows the store in the spec"`.

**Verify:**
- The greps above, `.venv/bin/python -m pytest -q -p no:cacheprovider` and `.venv/bin/ruff check .`.
- The PR description says:
  - QUE-11 stays *(proposed)* because there is no `Inbox`.
  - STO-21 stays *(proposed)* for Docket (Task 4).
  - The PR takes the `no changelog` label.
