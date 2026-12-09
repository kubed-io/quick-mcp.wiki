# Resource Wait Implementation Plan

> **History.** Plan for kubed-io/quick-mcp#192, written 2026-12-09, the last open sub-issue of
> Epic 11 (#176). It builds RES-16 to RES-21 of [resources](../specs/resources.md) and DLV-20 of
> [delivery](../specs/delivery.md), from the design
> [2026-12-09-resource-wait-design](2026-12-09-resource-wait-design.md) and Dr K's 12-09 answers,
> on the library interface as #177, #194 and #198 left it. **Built in #192; not released yet.**
> The controller took Q1 to Q10 as recommended (see *Controller rulings*), and the spec holds them.
> What changed from it: a bad `wait` value's once-per-session warning is tested over HTTP in the
> handshake era, where a connection outlives a request (the in-memory client is a new session on
> every request); `Short`'s cap is 0.5 s, not 0.2 s; Task 4's failing-hook tests are one
> parametrized `Faulty` library; a fixed waiting member of a folder has its `{?wait}` template
> beside its row in `_index.md`, as the listing does; RES-25 keeps its prefix sentence and only its
> last sentence changed; and `QuickMCP` owns one `_Stop` for its life, not one per `run()`.
>
> **Do not execute: this plan is history.**

> **For agentic workers:** REQUIRED SUB-SKILL: Use
> skill://superpowers/subagent-driven-development/SKILL.md (recommended) or
> skill://superpowers/executing-plans/SKILL.md to implement this plan task-by-task. Steps use
> checkbox (`- [ ]`) syntax for tracking.

**Goal:** A reader adds `?wait=30s` to a waiting item's address and the read answers when the
library says the value changed, at the wait's end (cut to the library's cap) or at the server's
stop, whichever is first; kubed-mcp parses, caps, times, cancels and answers, and the library
says only what a change is.

**Architecture:**
- **The declaration** is `item(..., waits="<method>")` and `Library.wait_cap`, checked by
  `describe()` with the item hook's shape rule (`_check_hook`). `Node` and `Shape` carry them.
- **The wait** is a new module `kubed/mcp/_wait.py` (no FastMCP import): the duration parser,
  the `wait=` query reader, and `until()`, which races the library's awaitable against the
  clock and the server's stop and always cancels what is left. `Libraries.read` calls it
  between the waits hook and the item's read, with one `Caller` for both.
- **The seam** is #194's: `LibraryProvider._get_resource` lets a `wait=`-only query on a waiting
  item through instead of answering `_Queried`; every other query stays RES-25's miss, and
  `Libraries.folder` keeps refusing any query (folders never wait).
- **The stop** is APP-15's `_Stop`, owned by `QuickMCP` from its constructor instead of made
  inside `_stop_hook()`, so the listen-ender and the waits share one.
- **The spelling** `{?wait}` is added by one helper, `_listed_template(scheme, node)`, used by
  the listing, the indexes, completion's match and the docs page; the template FastMCP matches
  a read against stays the path alone, so `wait` never reaches a hook as a variable.

**Tech Stack:** Python >= 3.11 (the dev venv is 3.14), FastMCP 4.2.7 (`Provider._get_resource`,
`ResourceTemplate`, `match_uri_template`), MCP SDK 2.3.0 (`notifications/cancelled` interrupts the
handler by default), asyncio, pytest + pytest-asyncio, `gateway_server.over_http`,
`skill_server.read_json`, `tests/test_shutdown.py`'s real-process harness.

**Spec:** [resources](../specs/resources.md) RES-16 to RES-21 (and RES-25's last sentence, RES-15's
address column), [delivery](../specs/delivery.md) DLV-20, DLV-5 (the one-warning rule), design
[2026-12-09-resource-wait-design](2026-12-09-resource-wait-design.md).

## Found (probed on `issue-192` at 4b62528)

- **Baseline:** `STORE_TEST_REDIS_URL=redis://redis.data:6379/15 .venv/bin/python -m pytest -q -p
  no:cacheprovider` is **3955 passed, 8 skipped**, 3 warnings, in about 228 s. The venv was made
  with `uv venv .venv && uv pip install --python .venv/bin/python -e '.[test,tasks]'` (the pod's
  `python3 -m venv` has no ensurepip); the extras are `test` and `tasks`, there is no `dev`.
- **The query already reaches the library layer.** `Libraries._node(uri)` strips `?…` and `#…`
  before matching a fixed node and `match_uri_template` drops the query before matching a
  template, so `jobs://jobs/a?wait=1s` finds its node today. FastMCP's `_respelled_target` /
  `forward_uri` carry the query byte for byte. What stops it is `LibraryProvider._get_resource`,
  which answers `_Queried` (RES-25) for any query on a library scheme before the node is looked up.
- **`Libraries.queried(uri)`** (`_libraries.py:605`) is used twice: by `_get_resource` and by
  `Libraries.folder()` (directory reads and indexes). Its docstring already names this issue as
  the place a declared query is let through.
- **`read_resource` passes the URI as sent** to `get_context().read_resource(uri)` (`_tools.py`),
  through the server's middleware, so the prefix and the query ride as they do on
  `resources/read`. #198's `?arguments=` uses the same path. DLV-20 is a test, not code.
- **#198 does not collide.** `prompt://` is a reserved scheme no library may own (RES-5), and its
  query is read in `plugins._Files._get_resource`, a different provider. `wait` on a prompt is
  PLUG-83's `a prompt address takes only ?arguments=` miss, unchanged.
- **Completion** finds its target with FastMCP's `_completion_target`, which compares the
  reference's string to each listed `uri_template`; `Libraries.complete` then compares
  `_template(scheme, node.path)` to the reference, which must become the listed spelling.
- **The stop** is a `_Stop` made inside `_shutdown._stop_hook()` and handed only to
  `_listen_ender`; nothing else can see it. stdio has no stop hook at all.
- **Warn once** is `request._warn_once(source, value)` (per session, source and value; bounded).

## Global Constraints

- The duration formats, exactly: a whole number then `ms`, `s` or `m`, or a bare whole number of
  seconds: `30s`, `1500ms`, `2m`, `30`. `0` is no wait. No fraction, sign, space or other unit.
- The cap: `Library.wait_cap`, a number of seconds, **30** unless the library sets another. A cut
  is not an error and is not logged.
- A bad value: ignored, the read answers at once, logged once at WARNING naming
  `query parameter wait` and the value cut to 64 characters (DLV-5).
- A waiting item's template is spelled `<template>{?wait}` (RFC 6570); completion of `wait` gives
  nothing.
- The answer is the item's read after the wait, for the same caller; it never says whether the
  wait ended.
- Folders, indexes, collections, specials and completion never wait.
- No caller concepts in code, tests or docs: neutral examples only (`jobs://`, not tasks of a
  named product). No first names. Public names are contracts: `item(..., waits=)` and
  `Library.wait_cap` are additions only.
- Commits are signed (`git commit -S`), staged by exact path; never `-a`, `git add -A` or `.`; no
  stash. Docs commits go to the wiki branch `issue-192` in `docs/`, then the pointer here.

## Review Focus

- **A fragment after the query** (`jobs://jobs/a?wait=1s#top`): waits as `?wait=1s` does; the
  fragment is no part of the value. Pinned in Task 2 (`wait_value`) and Task 3.
- **Non-ASCII digits** (`٣s`, `３s`): not a duration (Python's `\d` and `int()` take them).
  Pinned in Task 2.
- **A digit string too long to be a number** (`9` x 5000): no `ValueError` from `int()`; it is a
  bad value. Pinned in Task 2.
- **A wait whose library hook raises or returns junk** (`True`, a bound method `event.wait`
  instead of `event.wait()`): a logged `-32603`, never a hang. Pinned in Task 4.
- **A cancelled or stopped wait leaves the library's subscription released** (its `finally` has
  run before the request ends), so a long-lived server does not leak one waiter per abandoned
  read. Pinned in Tasks 5 and 6.

---

## File structure

| File | Change |
| --- | --- |
| `kubed/mcp/resources.py` | `item(waits=)`, `_Spec.waits`, `Node.waits`, `Library.wait_cap`, `Shape.wait_cap`, the checks in `describe()` |
| `kubed/mcp/_wait.py` | new: `duration()`, `wait_value()`, `until()`; imports no FastMCP |
| `kubed/mcp/_libraries.py` | `Libraries(stop=)`, `Libraries.waits_on()`, the wait in `Libraries.read`, `_get_resource`'s seam, `_listed_template`, listing, indexes, completion |
| `kubed/mcp/_shutdown.py` | `_stop_hook(stop=None)` records to a given `_Stop` |
| `kubed/mcp/app.py` | `QuickMCP._stop`, passed to `Libraries` and to `_stop_hook` |
| `kubed/mcp/docs.py` | the address column uses `_listed_template` |
| `tests/test_resource_wait.py` | new: every in-process test of this plan |
| `tests/shutdown_server.py`, `tests/test_shutdown.py` | a `wait` mode and the real-process stop test |
| `tests/test_docs.py` | the `{?wait}` address on the Resources page |
| `docs/superpowers/specs/resources.md`, `delivery.md`, the design, `plans/README.md`, `CHANGELOG.md` | Task 9 |

The test library every task in `tests/test_resource_wait.py` shares (write it in Task 1, grow it
as the tasks need):

```python
class Jobs(Library):
    """Jobs that wait while they are working."""

    scheme = "jobs"

    def __init__(self) -> None:
        self.state = {"a": "working", "b": "done"}
        self.changed: dict[str, asyncio.Event] = {}
        self.subscribed = asyncio.Event()  # set when a wait starts holding
        self.released = asyncio.Event()  # set in the held wait's finally
        self.calls: list[tuple] = []
        self.callers: list[Caller] = []

    @collection("jobs")
    def jobs(self, caller): ...                       # Entry per state key

    @item("jobs/{job_id}", waits="settled")
    def job(self, caller, job_id):                    # "job <id> <state> see jobs://jobs/b"
        ...                                           # None for an unknown id

    async def settled(self, caller, job_id):          # None unless working; else self._held(event)
        ...

    async def _held(self, event):                     # subscribed.set(); await event.wait();
        ...                                           # finally: released.set()

    @item("current", waits="settled_current")         # a fixed waiting item, reads job a
    def current(self, caller): ...

    def settled_current(self, caller): ...            # sync hook returning the coroutine

    @item("jobs/{job_id}/log")                        # an item that never waits
    def log(self, caller, job_id): ...

    @special("jobs/_next")
    def next(self, caller): ...

    def finish(self, job_id: str) -> None:            # state -> "done", then set its event
        ...
```

Each hook appends `(<hook name>, <args>)` to `calls` and its `caller` to `callers`.

---

### Task 1: An item declares that it waits

**Files:**
- Modify: `kubed/mcp/resources.py` (`_Spec`, `Node`, `Shape`, `item`, `Library`, `describe`)
- Test: `tests/test_resource_wait.py` (create)

**Interfaces:**
- Produces: `item(template, *, name=None, description=None, mime_type=None, waits: str | None =
  None)`; `_Spec.waits: str | None = None`; `Node.waits: str | None = None` (last field, default
  None, so every existing positional `Node(...)` still builds); `Library.wait_cap: ClassVar[float]
  = 30`; `Shape.wait_cap: float = 30`, the class's checked cap.

- [ ] **Step 1: Write the failing tests**

```python
def test_a_waiting_item_names_its_hook_and_the_cap_defaults_to_30():
    shape = describe(Jobs)
    by = {n.attr: n for n in shape.nodes}
    assert by["job"].waits == "settled" and by["current"].waits == "settled_current"
    assert by["log"].waits is None and by["jobs"].waits is None
    assert shape.wait_cap == 30 == Library.wait_cap

def test_a_library_sets_its_own_cap():            # class Short(Jobs): wait_cap = 0.5
    assert describe(Short).wait_cap == 0.5

@pytest.mark.parametrize("cap", [0, -1, True, "30", float("nan"), float("inf"), None])
def test_a_cap_that_is_not_seconds_above_0_is_refused(cap):
    # type("Bad", (Jobs,), {"wait_cap": cap})
    with pytest.raises(LibraryError, match=r"is not added: wait_cap is a number of seconds "
                       r"above 0, not "):
        describe(bad)

def test_waits_naming_no_method_is_refused():      # waits="nope"
    # message: "library <who> is not added: 'jobs/{job_id}' waits on 'nope', which is no
    # method of the library"

def test_waits_naming_an_attribute_that_is_not_a_function_is_refused():  # settled = 3

@pytest.mark.parametrize("hook", [
    "def settled(self, job_id): ...",
    "def settled(self, caller): ...",
    "def settled(self, caller, other): ...",
])
def test_a_waits_hook_of_the_wrong_shape_is_refused(hook):
    # _check_hook's message, naming the waits hook's attr:
    # "... 'jobs/{job_id}' on settled has the variables ['job_id'] and the hook takes ..."

def test_collection_and_special_take_no_waits():
    with pytest.raises(TypeError):
        collection("jobs", waits="settled")
    with pytest.raises(TypeError):
        special("jobs/_next", waits="settled")

async def test_a_server_adds_a_waiting_library():
    mcp = QuickMCP("t"); mcp.add_library(Jobs())    # no error
```

- [ ] **Step 2: Run them to verify they fail**

Run: `.venv/bin/python -m pytest tests/test_resource_wait.py -q -p no:cacheprovider`
Expected: FAIL (`item()` got an unexpected keyword argument `waits`).

- [ ] **Step 3: Implement**

`item` passes `waits` into `_decorator` and on to `_Spec`. In `describe()`, after
`_check_hook(cls, attr, spec)`: when `spec.waits` is set, `inspect.getattr_static(cls,
spec.waits, None)` must be a function (`inspect.isfunction`; else the "no method" refusal), then
`_check_hook(cls, spec.waits, spec)`. The cap check reads `cls.wait_cap`: an `int` or `float`,
not a `bool`, finite and above 0; the refusal is `library <who> is not added: wait_cap is a
number of seconds above 0, not <repr>`. `collection` and `special` gain no parameter (see
Questions, Q5).

- [ ] **Step 4: Run them to verify they pass**, and `tests/test_library_interface.py`.

- [ ] **Step 5: Commit**

```bash
git add kubed/mcp/resources.py tests/test_resource_wait.py
git commit -S -m "feat(resources): an item declares that its read waits (#192)"
```

### Task 2: The duration and the query

**Files:**
- Create: `kubed/mcp/_wait.py`
- Test: `tests/test_resource_wait.py`

**Interfaces:**
- Produces: `WAIT_SOURCE = "query parameter wait"`; `duration(value: str) -> float | None`, the
  seconds, `0.0` for no wait, None for anything that is not a duration;
  `wait_value(query: str) -> str | None`, the value of the first `wait=` when every `&`-part of
  `query` (fragment already removed by the caller) is `wait=<value>`, else None;
  `async until(pending: Awaitable[object], seconds: float, stop: asyncio.Event | None) -> None`
  (Task 4 fills it; declare it here raising `NotImplementedError`).

- [ ] **Step 1: Write the failing tests**

```python
@pytest.mark.parametrize("value, seconds", [
    ("30s", 30), ("1500ms", 1.5), ("2m", 120), ("30", 30), ("0", 0), ("0s", 0),
    ("030s", 30), ("9999999999", 9999999999),
])
def test_a_duration_is_its_seconds(value, seconds):
    assert duration(value) == seconds

@pytest.mark.parametrize("value", [
    "", "1.5s", "-1", "+1", " 1", "1 ", "1 s", "1h", "1S", "1MS", "s", "ms", "abc",
    "٣s", "３s", "12345678901", "9" * 5000, "1s1", "0x10",
])
def test_anything_else_is_no_duration(value):
    assert duration(value) is None

@pytest.mark.parametrize("query, value", [
    ("wait=30s", "30s"), ("wait=", ""), ("wait=1s&wait=2m", "1s"), ("wait=bad", "bad"),
])
def test_a_query_of_wait_alone_gives_its_first_value(query, value):
    assert wait_value(query) == value

@pytest.mark.parametrize("query", [
    "", "wait", "x=1", "wait=1s&x=1", "x=1&wait=1s", "wait=1s&", "&wait=1s", "WAIT=1s",
    "w%61it=1s",
])
def test_any_other_query_gives_none(query):
    assert wait_value(query) is None
```

- [ ] **Step 2: Run to verify they fail** (no module `kubed.mcp._wait`).

- [ ] **Step 3: Implement** `duration` with `re.fullmatch(r"([0-9]{1,10})(ms|s|m)?", value)`
(ASCII digits only, at most 10, as DLV-4 bounds `max`; Q7), and `wait_value` in the shape of
`plugins._arguments_in` (every part named exactly `wait` with `=`; the first value; no
percent-decoding, Q6).

- [ ] **Step 4: Run to verify they pass.**

- [ ] **Step 5: Commit**

```bash
git add kubed/mcp/_wait.py tests/test_resource_wait.py
git commit -S -m "feat(resources): the wait query and its durations (#192)"
```

### Task 3: A `wait=` query on a waiting item is read, not missed

Routing, the bad value and the answers that need no wait. The wait itself is Task 4.

**Files:**
- Modify: `kubed/mcp/_libraries.py` (`Libraries.waits_on`, `Libraries.read`,
  `LibraryProvider._get_resource`, `Libraries.queried`'s docstring)
- Test: `tests/test_resource_wait.py`

**Interfaces:**
- Consumes: `Node.waits`, `Shape.wait_cap` (Task 1); `duration`, `wait_value`, `WAIT_SOURCE`
  (Task 2).
- Produces: `Libraries.waits_on(uri: str) -> bool`, True when `uri` is a waiting item's address
  whose query (fragment removed) is `wait=` alone (`wait_value(...) is not None`);
  `Libraries._seconds(cls, node, uri) -> float | None`, the cut wait in seconds, None for no wait
  (no query, `0`, a bad value, which it warns of);
  `Libraries._pending(cls, node, variables, caller) -> Awaitable | None`: the waits hook's
  value; an `async def` hook (`inspect.iscoroutinefunction` on the class's function) is awaited
  once, a sync one's return value is taken as it is; anything but None or an awaitable raises
  `TypeError("the waits hook <attr> of library <who> returned <type>, not None or an
  awaitable")`.

- [ ] **Step 1: Write the failing tests** (in-process, `Client(served(jobs).server)`, with
`missed()` copied from `test_library_gaps.py` so `resources/read` and the `read_resource` tool are
both checked)

```python
async def test_a_wait_on_a_value_that_is_not_waiting_answers_at_once():
    jobs = Jobs()
    async with Client(served(jobs).server) as client:
        got = await client.read_resource("jobs://jobs/b?wait=30s")      # b is done
    assert got[0].text == "job b done see jobs://jobs/b"
    assert jobs.calls == [("settled", "b"), ("job", "b")]

async def test_wait_0_is_no_wait_and_runs_no_waits_hook():
    # "jobs://jobs/a?wait=0" -> "job a working"; calls == [("job", "a")]

@pytest.mark.parametrize("value", ["1.5s", "abc", "", "-1", "x" * 100])
async def test_a_bad_value_is_ignored_once_with_a_warning(value, caplog):
    # read "jobs://jobs/a?wait=<value>" twice on one client: both answer "job a working" at
    # once, calls has no "settled"; exactly one WARNING record from "kubed.mcp.resources"
    # whose message contains "query parameter wait" and repr(value[:64]), and not value[64:]

@pytest.mark.parametrize("uri", [
    "jobs://jobs/a?wait=1s&x=1", "jobs://jobs/a?x=1&wait=1s", "jobs://jobs/a?wait",
    "jobs://jobs/a?", "jobs://jobs/a/log?wait=1s", "jobs://jobs/_next?wait=1s",
    "jobs://jobs?wait=1s", "jobs://jobs/_index.md?wait=1s", "jobs://jobs/_index.json?wait=1s",
])
async def test_any_other_query_is_still_the_no_query_miss(uri):
    # error.message == f"Resource not found: {uri!r}: a library address takes no query";
    # error.data == {"uri": uri}; jobs.calls == []

async def test_a_directory_read_with_wait_is_still_no_directory():
    # read_directory(client, uri="jobs://jobs?wait=1s") and uri="jobs://jobs/a?wait=1s":
    # -32602 "Directory not found: a library address takes no query"; calls == []

async def test_a_fragment_after_the_wait_is_no_part_of_it():
    # "jobs://jobs/b?wait=30s#top" -> "job b done ..."; calls == [("settled","b"),("job","b")]

async def test_a_fixed_waiting_item_takes_wait():
    # jobs.state["a"] = "done"; "jobs://current?wait=30s" -> "job a done ..."
    # calls == [("settled_current",), ("current",)]

async def test_wait_on_a_prompt_is_still_the_prompts_own_miss(tmp_path):
    # a server with Jobs() and a plugin with a prompt, built as tests/test_rendered_prompts.py
    # builds one: reading "prompt://<ns>/<prompt>.md?wait=1s" misses with
    # ": a prompt address takes only ?arguments=" (PLUG-83), as before
```

- [ ] **Step 2: Run to verify they fail** (each wait read is RES-25's miss today).

- [ ] **Step 3: Implement**

- `LibraryProvider._get_resource`: `if self._libraries.queried(uri) and not
  self._libraries.waits_on(uri): return _Queried(...)`. A templated waiting item then falls to
  `_get_resource_template` (unchanged: its `uri_template` stays the path alone), a fixed one to
  `_NodeResource`, whose `uri` keeps the query.
- `Libraries.folder` keeps `self.queried(uri)` (any query): folders never wait.
- `Libraries.read`: build `caller = _caller()` once; `seconds = self._seconds(cls, node, uri)`;
  when it is a number above 0, `pending = await self._pending(cls, node, variables, caller)`
  (Task 4 waits on a non-None one; here it is dropped, closed if it is a coroutine); then
  `self._invoke(cls, node, variables, caller)` as today. `_pending` and the read share the one
  `try` that maps `NotFound` to `_Miss` and anything else to a logged `_internal_error()`.
- `_pending` resolves the library through the container as `_invoke` does, but does **not** use
  `_invoke`'s "await whatever is awaitable": a sync hook that returns a coroutine has returned
  the wait itself, and awaiting it there would spend it.
- `_seconds`: `uri` without its fragment, partitioned on `?`; `wait_value` (None here means
  `waits_on` let it in, so it is not None); `duration`; on None `if _warn_once(WAIT_SOURCE,
  value[:64]): log.warning("%s %r is ignored: the read answers at once", WAIT_SOURCE,
  value[:64])` and return None; else `min(seconds, describe(cls).wait_cap)`, None for 0.
- `queried`'s docstring: a query the item declares, `?wait=` on a waiting item, is let through
  by `waits_on`; `folder` refuses every query.

- [ ] **Step 4: Run to verify they pass**, then `tests/test_library_gaps.py` (its
`notes://shelf/a?wait=5s` is a non-waiting item and stays a miss).

- [ ] **Step 5: Commit**

```bash
git add kubed/mcp/_libraries.py tests/test_resource_wait.py
git commit -S -m "feat(resources): ?wait= on a waiting item is read, not missed (#192)"
```

### Task 4: The wait

**Files:**
- Modify: `kubed/mcp/_wait.py` (`until`), `kubed/mcp/_libraries.py` (`Libraries.read`)
- Test: `tests/test_resource_wait.py`

**Interfaces:**
- Consumes: Task 3's `read` path and `_pending`.
- Produces: `until(pending, seconds, stop)`: returns when `pending` finishes, `seconds` pass or
  `stop` is set, whichever is first; in a `finally` it cancels `pending` if not done and awaits
  it (swallowing its `CancelledError`), so the library's `finally` has run before `until`
  returns or raises; when `pending` finished with an exception, `until` raises it.

- [ ] **Step 1: Write the failing tests**

```python
async def test_a_wait_answers_when_the_library_says_it_changed():
    jobs = Jobs()
    async with Client(served(jobs).server) as client:
        read = asyncio.create_task(client.read_resource("jobs://jobs/a?wait=30s"))
        await asyncio.wait_for(jobs.subscribed.wait(), 5)
        assert not read.done()
        jobs.finish("a")
        got = await asyncio.wait_for(read, 5)
    assert got[0].text == "job a done see jobs://jobs/b"
    assert jobs.released.is_set()
    assert jobs.callers[0] is jobs.callers[1]            # one caller for both hooks

async def test_a_wait_that_ends_answers_the_value_as_it_is():
    # "?wait=100ms" on a that never changes: answers "job a working" in under 2 s;
    # released is set; no WARNING or ERROR record

async def test_a_wait_is_cut_to_the_librarys_cap_without_a_word(caplog):
    # class Short(Jobs): wait_cap = 0.2; "?wait=2m" answers "job a working" in under 1.5 s;
    # no record at WARNING or above

async def test_a_fixed_item_waits_with_a_sync_hook_that_returns_the_coroutine():
    # "jobs://current?wait=30s"; subscribed; finish("a") -> "job a done ..."

async def test_a_notfound_from_the_waits_hook_is_the_miss_with_its_reason():
    # settled raises NotFound("it was removed") for job "gone":
    # "Resource not found: 'jobs://jobs/gone?wait=1s': it was removed"; the read hook not run

async def test_a_notfound_from_the_awaitable_is_the_miss_with_its_reason():      # Q3

@pytest.mark.parametrize("returned", ["raise", "true", "method"])
async def test_a_waits_hook_that_fails_is_an_internal_error_and_logged(returned, caplog):
    # the hook raises RuntimeError("secret"), returns True, or returns event.wait (unbound
    # call): -32603 "Internal server error", "secret" nowhere in the reply, one ERROR record
    # with a traceback from "kubed.mcp.resources"; the read hook not run

async def test_an_awaitable_that_raises_is_an_internal_error_and_logged(caplog):  # Q3

async def test_a_read_that_finds_nothing_after_the_wait_is_the_plain_miss():
    # finish() deletes the job instead: "Resource not found: 'jobs://jobs/a?wait=30s'"
```

- [ ] **Step 2: Run to verify they fail.**

- [ ] **Step 3: Implement** `until` with `asyncio.ensure_future(pending)` and, when `stop` is
given, `asyncio.ensure_future(stop.wait())`, then `asyncio.wait(..., timeout=seconds,
return_when=FIRST_COMPLETED)`; the `finally` cancels both and awaits the pending task's end.
In `Libraries.read`, inside the same `try`: when `pending` is not None,
`await until(pending, seconds, self._stop_event())` (`_stop_event` returns None until Task 6).

- [ ] **Step 4: Run to verify they pass.**

- [ ] **Step 5: Commit**

```bash
git add kubed/mcp/_wait.py kubed/mcp/_libraries.py tests/test_resource_wait.py
git commit -S -m "feat(resources): a waiting read answers when its value changes (#192)"
```

### Task 5: A cancelled read stops waiting

**Files:**
- Test: `tests/test_resource_wait.py` (code only if a test fails: `until`'s `finally`)

**Interfaces:**
- Consumes: `until` (Task 4).

- [ ] **Step 1: Write the tests**

```python
async def test_a_cancelled_read_releases_the_librarys_wait():
    jobs = Jobs()
    async with Client(served(jobs).server) as client:
        read = asyncio.create_task(client.read_resource("jobs://jobs/a?wait=30s"))
        await asyncio.wait_for(jobs.subscribed.wait(), 5)
        read.cancel()
        await asyncio.wait_for(jobs.released.wait(), 5)
        # the session still serves
        assert (await client.read_resource("jobs://jobs/b"))[0].text.startswith("job b")
    assert ("job", "a") not in jobs.calls

async def test_a_cancelled_read_resource_call_releases_it_too():
    # the same through client.call_tool("read_resource", {"uri": "jobs://jobs/a?wait=30s"})

async def test_a_cancelled_read_over_http_releases_it():
    # the same over over_http(served(jobs)): the request's own connection (2026-07-28)
```

- [ ] **Step 2: Run them.** Expected: PASS if the SDK's `notifications/cancelled` reaches the
handler (it interrupts by default in 2.3.0). If the in-memory client does not send it on a
cancelled task, send it explicitly with `client.session.send_notification` and keep the test;
if a test fails because `released` is never set, the bug is in `until`'s `finally`.

- [ ] **Step 3: Commit**

```bash
git add tests/test_resource_wait.py
git commit -S -m "test(resources): a cancelled wait releases the library (#192)"
```

### Task 6: A server that stops answers every wait

**Files:**
- Modify: `kubed/mcp/_shutdown.py` (`_stop_hook`), `kubed/mcp/app.py` (`QuickMCP.__init__`,
  `_serve`), `kubed/mcp/_libraries.py` (`Libraries.__init__`, `_stop_event`)
- Modify: `tests/shutdown_server.py`, `tests/test_shutdown.py`
- Test: `tests/test_resource_wait.py`

**Interfaces:**
- Produces: `_stop_hook(stop: _Stop | None = None)` yields `stop`, a new `_Stop` when None (the
  existing in-process test keeps calling it bare); `QuickMCP._stop: _Stop`, made in `__init__`
  before `Libraries`; `Libraries(server, container, plugins, name, stop: _Stop | None = None)`;
  `Libraries._stop_event() -> asyncio.Event | None`.

- [ ] **Step 1: Write the failing tests**

```python
async def test_a_stop_answers_a_waiting_read_with_the_value_as_it_is():
    jobs = Jobs()
    mcp = served(jobs)
    async with Client(mcp.server) as client:
        read = asyncio.create_task(client.read_resource("jobs://jobs/a?wait=30s"))
        await asyncio.wait_for(jobs.subscribed.wait(), 5)
        mcp._stop.record()
        got = await asyncio.wait_for(read, 5)
    assert got[0].text == "job a working"
    assert jobs.released.is_set()

async def test_a_wait_asked_after_the_stop_answers_at_once():
    # mcp._stop.record() first; "?wait=30s" answers within 2 s; "settled" not in calls
```

In `tests/test_shutdown.py`, beside `Call`, a `Read(port, uri)` thread posting `resources/read`
`{"uri": uri}` with `Mcp-Name: <uri>`, and:

```python
@pytest.mark.integration
def test_a_waiting_read_is_answered_when_the_server_stops() -> None:
    with served("wait") as server:
        read = Read(server.port, "held://it?wait=60s")
        server.started("held: waiting")
        seconds, err = server.stop()
    assert_stopped_cleanly(server, seconds, err)
    result = read.end()
    assert result["result"]["contents"][0]["text"] == "held"
```

`shutdown_server.py wait` adds a library `Held` (scheme `held`, `item("it", waits="hold")`;
`hold` prints `held: waiting` and returns `asyncio.Event().wait()`); `Served.started` takes the
line it waits for, `"slow: started"` by default.

- [ ] **Step 2: Run to verify they fail** (`QuickMCP` has no `_stop`; the real server holds the
read for the graceful timeout).

- [ ] **Step 3: Implement** the interfaces above; `_serve` enters `_stop_hook(self._stop)`;
`Libraries.read` checks `self._stop.stopping` before calling the waits hook (no hook, no wait).
stdio is unchanged: it has no drain, and a session that ends cancels its reads (Task 5) (Q4).

- [ ] **Step 4: Run** `tests/test_resource_wait.py` and `tests/test_shutdown.py`: PASS.

- [ ] **Step 5: Commit**

```bash
git add kubed/mcp/_shutdown.py kubed/mcp/app.py kubed/mcp/_libraries.py \
  tests/shutdown_server.py tests/test_shutdown.py tests/test_resource_wait.py
git commit -S -m "feat(resources): a server that stops answers every wait (#192)"
```

### Task 7: `{?wait}` where a waiting item's template is written

**Files:**
- Modify: `kubed/mcp/_libraries.py` (`_listed_template`, `Libraries.listing`, `_folder`,
  `Libraries.complete`), `kubed/mcp/docs.py` (`_resources_page`)
- Test: `tests/test_resource_wait.py`, `tests/test_docs.py`

**Interfaces:**
- Produces: `_listed_template(scheme: str, node: Node) -> str`, `_template(scheme, node.path)`
  plus `"{?wait}"` when `node.waits`.

- [ ] **Step 1: Write the failing tests**

```python
async def test_a_waiting_items_template_is_listed_with_wait():
    async with Client(served(Jobs()).server) as client:
        templates = [t.uri_template for t in await client.list_resource_templates()]
        rows = [str(r.uri) for r in await client.list_resources()]
    assert templates == ["jobs://jobs/{job_id}{?wait}", "jobs://current{?wait}",
                         "jobs://jobs/{job_id}/log"]
    assert "jobs://current" in rows                       # its row stays (Q1)

async def test_the_index_spells_the_template_as_the_listing_does():
    # read_json(client, "jobs://jobs/_index.json")["templates"] uriTemplates include
    # "jobs://jobs/{job_id}{?wait}" and "jobs://jobs/{job_id}/log"; _index.md names the same

async def test_completion_answers_the_listed_template_and_gives_nothing_for_wait():
    # complete ref "jobs://jobs/{job_id}{?wait}", argument job_id "" -> ["a", "b"];
    # argument "wait" -> []

async def test_the_listing_is_written_with_the_prefix_behind_a_gateway():
    # over_http(served(Jobs()), header="kb+"): templates list "jobs://jobs/{job_id}{?wait}"
    # unprefixed (RES-14); _index.md names "kb+jobs://jobs/{job_id}{?wait}"
```

`tests/test_docs.py`: a server with `Jobs` writes the row
`` | `jobs://jobs/{job_id}{?wait}` | item | `` and `` | `jobs://current{?wait}` | item | ``.

- [ ] **Step 2: Run to verify they fail.**

- [ ] **Step 3: Implement.** `listing()`: a templated waiting item's row uses
`_listed_template`; a fixed waiting item keeps its resource row and also gets a template row
`_listed_template(...)` (Q1). `_folder`'s member templates use `_listed_template` on the
filled path (a fixed waiting member: its row and the template, as the listing). `complete()`
compares `_listed_template(scheme, each)` to `_lowered(uri)`. `docs._resources_page` writes
`_listed_template`. `_RowTemplate`'s parameters regex already skips `{?wait}`; the
`_NodeTemplate` a read matches keeps `_template(...)`.

- [ ] **Step 4: Run to verify they pass**, plus `tests/test_library_serving.py` and
`tests/test_docs.py` whole.

- [ ] **Step 5: Commit**

```bash
git add kubed/mcp/_libraries.py kubed/mcp/docs.py tests/test_resource_wait.py tests/test_docs.py
git commit -S -m "feat(resources): a waiting item's template is spelled with {?wait} (#192)"
```

### Task 8: Behind a gateway and through `read_resource` (RES-21, DLV-20)

**Files:**
- Test: `tests/test_resource_wait.py` (pinning tests; code only if one fails)

- [ ] **Step 1: Write the tests**

```python
@pytest.mark.parametrize("sent", ["kb+jobs://jobs/a?wait=30s", "jobs://jobs/a?wait=30s"])
async def test_a_prefixed_wait_waits_as_the_plain_one_and_its_text_is_prefixed(sent):
    # over_http(served(jobs), header="kb+"): subscribed; finish("a");
    # text == "job a done see kb+jobs://jobs/b"

async def test_read_resource_waits_as_resources_read_does():
    # call_tool("read_resource", {"uri": "jobs://jobs/a?wait=30s"}): subscribed; finish;
    # content[0].text == "job a done see jobs://jobs/b"; a bad value warns once as in Task 3

async def test_a_prefixed_miss_with_another_query_names_the_address_as_sent():
    # "kb+jobs://jobs/a?wait=1s&x=1" -> "Resource not found: 'kb+jobs://jobs/a?wait=1s&x=1':
    # a library address takes no query"
```

- [ ] **Step 2: Run them.** Expected: PASS (the prefix is taken off before the provider, and
`read_resource` reads through the middleware). A failure is a gap in Task 3's seam: fix there.

- [ ] **Step 3: Commit**

```bash
git add tests/test_resource_wait.py
git commit -S -m "test(resources): a wait behind a gateway and through read_resource (#192)"
```

### Task 9: The spec, the design and the changelog

**Files:**
- Modify (in `docs/`, wiki branch `issue-192` cut from `ddb9e8b`):
  `superpowers/specs/resources.md`, `superpowers/specs/delivery.md`,
  `superpowers/plans/2026-12-09-resource-wait-design.md`, this plan,
  `superpowers/plans/README.md`
- Modify: `CHANGELOG.md`, the `docs` pointer

- [ ] **Step 1: Spec.** Take *(proposed)* off RES-16 to RES-21 and DLV-20, and write in the
answers the controller gave to the Questions below (Q1's fixed item row, Q3's awaitable
exceptions, Q4's stop scope, Q5's TypeError, Q6/Q7's value rules). RES-25's last two sentences
become: "A query the item declares, `?wait=` alone on a waiting item, is read as RES-16 to RES-21
say and is no miss; a directory read with any query is still the miss." RES-15: the address
column spells a waiting item with `{?wait}`.

- [ ] **Step 2: History.** The design's header: built in #192, rows RES-16 to RES-21 and DLV-20.
This plan's header: built in #192, with what changed from it. `plans/README.md`: both lines
under 2026-12-09.

- [ ] **Step 3: Changelog**, `[Unreleased]` / `### Added`, one line:

```markdown
- A library item declared with `item(..., waits="<method>")` long-polls on `?wait=30s` (`ms`, `s`, `m`), cut to the library's `wait_cap` (30 s), through `resources/read` and `read_resource`.
```

- [ ] **Step 4: Verify.** The whole suite:
`STORE_TEST_REDIS_URL=redis://redis.data:6379/15 .venv/bin/python -m pytest -q -p
no:cacheprovider` passes, 3955 + this plan's tests, 8 skipped. `.venv/bin/ruff check .` and
`.venv/bin/ruff format --check .` are clean. `grep -n "(proposed)" docs/superpowers/specs/
resources.md docs/superpowers/specs/delivery.md` finds none of RES-16 to RES-21 or DLV-20.

- [ ] **Step 5: Commit**, the wiki first, then the pointer and the changelog:

```bash
cd docs && git switch -c issue-192 && git add superpowers/specs/resources.md \
  superpowers/specs/delivery.md superpowers/plans/2026-12-09-resource-wait-design.md \
  superpowers/plans/2026-12-09-resource-wait-plan.md superpowers/plans/README.md \
  && git commit -S -m "docs: a standard ?wait= on library reads, built (#192)" \
  && git push -u origin issue-192 && cd ..
git add docs CHANGELOG.md
git commit -S -m "docs: a standard ?wait= on library reads, built (#192)"
```

---

## Questions for the controller

Each is a gap or a clash between the design and the code as built; the plan follows the
recommendation until told otherwise.

1. **A fixed waiting item's `{?wait}`.** The design writes `{?wait}` into "the template row of an
   item that has `waits`"; a fixed item (`jobs://current`, selenium-flow's
   `workspace://current/control`) has no template row, only a resource row. #198 put a prompt's
   `{?arguments}` in its row's `_meta` instead of a template. **Recommend:** keep the resource
   row and add a template row `jobs://current{?wait}`, in the listing and in the indexes;
   selenium-flow's issue names that spelling, and it is RES-17 as written.
2. **Design 6 vs RES-25.** The design says every query parameter but `wait` is "dropped"; RES-25
   (#194) since made any undeclared query a miss, and RES-20 already follows it. **Recommend:**
   RES-25 wins: `?wait=1s&x=1` on a waiting item is the no-query miss (Task 3), and the
   design's History records it.
3. **The awaitable raises.** Neither the design nor RES-18 says what happens when the library's
   awaitable ends with an exception. **Recommend:** RES-24's rule, as for any hook: a `NotFound`
   is the miss with its reason, anything else is logged with its traceback and answers `-32603`.
   The other choice, reading the item anyway, would hide a library bug behind a stale value.
4. **What "the server stops" is.** Only HTTP has a stop signal (`_stop_hook`, APP-15); stdio has
   no drain, and the lifespan's exit comes after uvicorn's drain, too late. **Recommend:** the
   one `_Stop`, owned by `QuickMCP` and shared with the listen-ender; on stdio a session that
   ends cancels its reads (RES-21's cancel clause). RES-21's text says "a server that stops over
   HTTP". Tests drive it in-process with `mcp._stop.record()`.
5. **`waits` on a collection or a special** is a `LibraryError` in RES-16 and the design, but
   `collection()` and `special()` have no such parameter, so Python raises `TypeError` at
   decoration. **Recommend:** keep it a `TypeError` (no dead parameter added only to refuse it)
   and say so in RES-16; adding `waits=None` to both just to raise `LibraryError` is the
   alternative.
6. **The query's edges.** Not specified: a repeated `wait`, an empty `wait=`, a name without `=`,
   and percent-encoding. **Recommend,** in `_arguments_in`'s shape (#198): a repeated `wait`
   takes the first; `wait=` (empty) is a bad value (warned, read at once); `?wait` with no `=` or
   any other part is RES-25's miss; nothing is percent-decoded (`30%73` is a bad value, `w%61it`
   is the miss).
7. **A whole number's size.** RES-17 sets no limit, and `int()` raises past 4300 digits.
   **Recommend:** at most 10 digits, as DLV-4 bounds `max`; a longer number is a bad value.
   Anything 10 digits long is far past every cap anyway.
8. **What a waits hook returns.** The design's example returns `job.changed.wait`, a bound
   method, not an awaitable; RES-16 says an awaitable. **Recommend:** RES-16 holds: an `async`
   hook is awaited once for its value, a sync hook's value is taken as is, and that value is
   None or an awaitable, anything else a logged `-32603` (Task 4); the design's example is
   corrected to `job.changed.wait()` in Task 9.
9. **`wait_cap`'s type and checks.** "A number of seconds" is all the design says. **Recommend:**
   an `int` or `float`, not a `bool`, finite and above 0, read from the class and checked when
   the library is added (`LibraryError`); fractions allowed, so a test can cap at 0.2 s. Not
   per instance.
10. **The warning's logger.** DLV-5's warnings are `kubed.mcp.delivery`'s. **Recommend:**
    `kubed.mcp.resources`, the library layer's own logger, with `request._warn_once` for the
    once-per-session rule and the text `query parameter wait '<value>' is ignored: the read
    answers at once`.

## Controller rulings (2026-12-09)

The controller took every recommendation above: Q1 to Q10 as written. Checked against earlier
decisions: Q2 keeps #194's RES-25 miss, Q6 follows #198's `_arguments_in`, Q1's
`{?wait}` spelling is the one selenium-flow #281 uses, and folders still refuse every query
(SKL-18 and RES-25 unchanged). Task 9 records Q2, Q4 (RES-21 "over HTTP"), Q5 (RES-16 says
`TypeError`) and Q8 (the design's example becomes `job.changed.wait()`) in the spec and the
design's History.

Batches: Tasks 1 to 3, then 4 to 6, then 7 to 9, each by one implementer, one commit per task.
