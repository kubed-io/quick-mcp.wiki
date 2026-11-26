# A set a view serves lands in its own request Implementation Plan

> **History.** Written 2026-11-26 for #45 (quick-mcp#55). What it changes is in the living spec:
> [plugins](../specs/plugins.md) PLUG-53, which gains one sentence in Task 2. PLUG-51 ("a request
> reads the served set once and keeps it to its end") is unchanged and still holds.

> **For agentic workers:** REQUIRED SUB-SKILL: Use skill://superpowers/subagent-driven-development/SKILL.md (recommended) or skill://superpowers/executing-plans/SKILL.md to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** When a server's view (PLUG-53) calls `mcp.serve()`, the request that ran the view reads
the new set, not the next request. A change made while a build is in flight is still never stored.

**Architecture:** One reorder in `Plugins._pin` (`kubed/mcp/plugins.py`): call the view first, then
take the memo, the state and the key, then build. There is no new hook and no new public name.

**Tech Stack:** Python 3.11+, FastMCP, anyio, pytest, ruff.

**Spec:** No separate design file. This plan is the record. #45's notes are the brief, and Dr K
approved the reorder on #45 on 2026-11-26 ("Yes: the reorder, no hook"). The contract is PLUG-53 in
[`../specs/plugins.md`](../specs/plugins.md).

## The design this settles

1. **Call the view first.** `_pin` today takes `memo`, then `state`, then calls `self._view()`. A
   `serve()` inside the view replaces `_state` and `_memo`, but the request has already taken the
   old ones, so an edit shows one request late (mcp-kb K3, mcp-kb PR #89 Task 6). After the
   reorder, `_pin` calls the view, then takes `memo = self._memo`, `state = self._state`, then the
   key, then awaits `_build_for`.
2. **The race stays closed, and the order of the reads was never what closed it.** Everything in
   `_pin` before its first `await` runs synchronously, so only the view can run between those reads.
   The race the docstring guards is a change made while `_make` awaits. `_build_for` closes it when
   it stores the build (`if memo is self._memo`), whichever order the memo and the view were read
   in. `test_rewriters.py::test_a_build_begun_before_a_change_is_never_stored` pins that, and it
   stays exactly as it is.
3. **A view may serve, and nothing else.** `add_rewriter` inside a view also lands after the
   reorder, because `_make` reads `_chain` at its start, before its first await. That is a side
   effect, not a promise. A view that calls `set_view` would store the old view's build in the new
   memo. That use makes no sense, so it is left unguarded. The `_pin` docstring says "a view may
   serve; nothing else", and the spec promises serving only.
4. **Nothing else moves.** `pinned()` is `_pin`'s only caller. Nested requests share the slot, so
   the view still runs once per request.

## Global Constraints

- No public name added, renamed or retyped. This is a `release:patch` behaviour fix.
- `kubed/` has no `__init__.py`. Do not add one.
- Tests are pytest with no network. Every new test sits in a module with
  `pytestmark = pytest.mark.unit` (`tests/test_plugin_views.py` already has it).
- Checks, as CI runs them: `pytest` (test.yml, on 3.11 and 3.14 for a pull request) and
  `ruff check .` (lint.yml).
- The wiki (`docs/`) is its own repository. Commit there on the wiki branch `issue-45`, then commit
  the `docs` pointer here. Never push the wiki's `master`.
- CHANGELOG: edit only `[Unreleased]`, with one short line and no version heading.

## Review Focus

1. **A view that serves, followed by more reads in the same request** (a tool's
   `ctx.read_resource`): every read in the request answers from the new set, and the view runs once.
   Pinned by Task 1's `test_a_set_the_view_serves_is_what_its_request_reads`. Its read runs inside a
   tool, so it is a nested request.
2. **A `serve()` landing while another request's build is in flight:** that request gets the build
   it began, the build is not stored, and the next request reads the new set. Pinned by Task 1's
   `test_a_serve_during_a_build_is_never_stored`.
3. **The pin and the served set agree:** after a view serves, the request's
   `pin.state.generation` equals `mcp.generation`. Without that, a build is keyed to a generation
   that is no longer served. Pinned in test 1.
4. **The rewriter race:** `test_a_build_begun_before_a_change_is_never_stored` passes unchanged.
   Task 1, Step 4.

---

### Task 1: The view runs before the pin is taken

**Files:**
- Modify: `kubed/mcp/plugins.py`: `Plugins._pin` (~L1830), the `Plugins` class docstring
  (~L1627–1636), and the `_Pin` docstring (~L1020)
- Modify: `kubed/mcp/app.py`: the `QuickMCP.plugin_view` docstring (~L310)
- Test: `tests/test_plugin_views.py`: replace `test_a_swap_during_a_request_does_not_mix_sets`
  (L319–334) with the two tests below

**Interfaces:**
- Consumes: `served`, `DEMO`, `ENTRY` (`tests/plugin_server.py`); `plugin(tmp_path, name)` and
  `MCPError`, already in `tests/test_plugin_views.py`; `request` (`tests/skill_server.py`);
  `Plugins.pinned() -> _Pin`, with `_Pin.state.generation: int` and `_Pin.build.admitted:
  tuple[Plugin, ...]`.
- Produces: no new names. `_pin(self) -> _Pin` keeps its signature.

- [ ] **Step 1: Run the full suite first**

Run: `pytest`
Expected: all pass. The issue's turn had no shell, so this is the first run on this branch. Record
any failure that exists before this change, and do not fix it here.

- [ ] **Step 2: Replace the swap test with the two tests**

Delete `test_a_swap_during_a_request_does_not_mix_sets`. In its place:

```python
async def test_a_set_the_view_serves_is_what_its_request_reads(tmp_path):
    mcp = served((DEMO, None))
    calls = []

    def revalidate() -> View:
        calls.append(1)
        if len(calls) == 1:  # the first request finds its plugin moved
            staging = mcp.plugin_set()
            staging.add(plugin(tmp_path, "two"), namespace="two")
            mcp.serve(staging)
        return View(None, lambda plugin: True)

    mcp.plugin_view(revalidate)

    @mcp.tool
    async def read_now(ctx: Context) -> str:
        await ctx.read_resource("skill://two/two-guide/SKILL.md")  # the new set
        pin = await mcp._plugins.pinned()
        names = " ".join(p.namespace for p in pin.build.admitted)
        return f"{pin.state.generation} {names}"

    async with Client(mcp.server) as client:
        result = await client.call_tool("read_now", {})
        assert result.data == f"{mcp.generation} two"  # one set, and the served one
        with pytest.raises(MCPError):  # the old set is gone for good
            await request(client, "resources/read", uri="skill://t/demo-guide/_index.md")
    assert len(calls) == 2  # once per request, nested reads included
```

```python
async def test_a_serve_during_a_build_is_never_stored(monkeypatch):
    mcp = served((DEMO, None))
    plain, changed = type(mcp._plugins)._make, []

    async def changing(self, state, view, key):
        build = await plain(self, state, view, key)
        if not changed:  # a new set is served mid-build
            changed.append(1)
            mcp.serve(mcp.plugin_set())
        return build

    monkeypatch.setattr(type(mcp._plugins), "_make", changing)
    begun = mcp._plugins._memo  # the memo the first build begins against
    assert (await listed(mcp))[0] == ["greet"]  # its own request gets it
    assert not begun.builds  # not stored, not even in the memo it began against
    assert (await listed(mcp))[0] == []  # the next request reads the new set
```

Add `listed` to the `plugin_server` import.

- [ ] **Step 3: Run the two tests and confirm only the first fails**

Run: `pytest tests/test_plugin_views.py -k "the_view_serves_is_what or serve_during_a_build" -v`
Expected: `test_a_set_the_view_serves_is_what_its_request_reads` FAILS. Its tool's read of
`skill://two/two-guide/SKILL.md` misses, because today the pin holds the old set, so `call_tool`
raises. `test_a_serve_during_a_build_is_never_stored` PASSES, because the race is already closed.

- [ ] **Step 4: Reorder `Plugins._pin` and reword its docstring**

In `_pin`, call the view first (`view = self._view() if self._view else _EVERY`), then take
`memo = self._memo` and `state = self._state`, then the key, then `await self._build_for(...)`.
`_build_for` does not change. The new docstring says:
- the view runs first, so a set it serves (PLUG-51) is what the request reads;
- the memo and the state are taken after it and before any await;
- a build is stored only while its memo is still the server's, so a change made during a build is
  never stored where a later request finds it;
- a view may serve, and nothing else.

- [ ] **Step 5: Reword the other docstrings**

- `Plugins` class docstring: "the state the request began with" becomes "the state served once the
  request's view has run".
- `_Pin` docstring: "the state, view and key it began with" becomes "the state, view and key it was
  pinned with".
- `QuickMCP.plugin_view` (`app.py`): add a sentence saying that a set `fn()` serves with
  `serve()` is the one that request reads.

- [ ] **Step 6: Run the tests and the checks**

Run: `pytest tests/test_plugin_views.py tests/test_rewriters.py -v`
Expected: all PASS, including `test_a_build_begun_before_a_change_is_never_stored`, which this task
does not edit.

Run: `pytest`, then `ruff check .`
Expected: all pass, and ruff reports no errors.

- [ ] **Step 7: Commit**

```bash
git add kubed/mcp/plugins.py kubed/mcp/app.py tests/test_plugin_views.py
git commit -m "fix(plugins): a set a view serves is what its own request reads"
```

### Task 2: PLUG-53 and the changelog

**Files:**
- Modify: `docs/superpowers/specs/plugins.md`: PLUG-53 (L402–409), in the wiki submodule
- Modify: `CHANGELOG.md`: `[Unreleased]`

**Interfaces:**
- Consumes: Task 1's behaviour.
- Produces: no names.

- [ ] **Step 1: Add PLUG-53's sentence**

After "A `fn()` that raises, or a build that fails, fails the request with its error.", add exactly:
"A set `fn()` serves (PLUG-51) is the one the request reads: the set is read after `fn()` returns."
Leave PLUG-51 as it is.

- [ ] **Step 2: Add the changelog line**

Under `## [Unreleased]`, add a `### Fixed` heading with exactly:
`- A plugin set a view serves is what that same request reads, not the next one.`

- [ ] **Step 3: Check**

Run: `git -C docs diff` and `git diff CHANGELOG.md`
Expected: PLUG-53 gains one sentence and no other line of the spec changes. `[Unreleased]` holds
one `### Fixed` entry, and no version heading was added.

- [ ] **Step 4: Commit the wiki, then the pointer and the changelog**

```bash
git -C docs switch -c issue-45 2>/dev/null || git -C docs switch issue-45
git -C docs add superpowers/specs/plugins.md superpowers/plans/2026-11-26-a-view-serve-lands-now.md
git -C docs commit -m "PLUG-53: a set the view serves is what its request reads"
git -C docs push -u origin issue-45
git add docs CHANGELOG.md
git commit -m "docs: PLUG-53 and the changelog for a view's serve"
```
