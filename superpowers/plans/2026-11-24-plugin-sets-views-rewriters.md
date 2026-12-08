# Plugin sets, views and rewriters Implementation Plan

> **History.** Shipped in 0.2.0. Written 2026-11-24 for quick-mcp#27 (closes #18, step 2 of
> [material delivery](2026-11-24-material-delivery-design.md)). What it builds lives in the living
> spec: [plugins](../specs/plugins.md) (PLUG-50 to PLUG-61). Built in #27.
> Since then: the plural `prompts://` and `agents://` are `prompt://` and `agent://` (0.9.0,
> PLUG-77); a `skill://` address behind a gateway prefix is `skill://<target>/...`, not
> `kb+skill://` (0.9.0, GW-13). Read the body as history; the spec has the present.
>
> **Do not execute: this plan is history.** Its checkboxes are not kept; the code is the record.

**Goal:** Serve a whole set of plugins at once, give each request only the plugins its view admits,
and rewrite served text when a build is made, so mcp-kb can move onto `add_plugin`.

**Architecture:** `Plugins` holds one `_State(generation, current)`, replaced in one assignment by
`serve()`. On its first read, a request pins that state and its view's build in a pin slot of its own,
opened by `_PinScope` middleware. The three providers read only the pinned build. A build is made
from the read plugins, never the disk. It is memoised per build key, at most 64, with one build in
flight per key, and the rewriters run while it is made. The build key is (generation, view key) for
now, a tuple that #28 extends with the gateway prefix.

**Tech Stack:** Python ≥ 3.11, FastMCP ≥ 4.2 < 5 (checked against 4.2.5: `fastmcp.skills`,
`Provider`, extensions, middleware), `anyio`, pytest with `asyncio_mode = "auto"`, and
`fastmcp.utilities.tests.asgi_server` for headers.

**Spec:** [plugins](../specs/plugins.md) PLUG-50 to PLUG-61, as Dr K approved them on #18. PLUG-56,
PLUG-57 and PLUG-59 were edited in round 1 for his index ruling and the calls below. The rulings are
in [the material delivery design](2026-11-24-material-delivery-design.md). This plan is the design
record for step 2. No separate design file was written, since the spec rows and the design already
hold the why.

## The design this settles

The spec says what is served. These are the builder's calls, agreed on #18 and #27:

- **One build covers skills, prompts, agents and skill indexes** per build key (`_key`, below).
  - `BUILDS = 64` are kept, least recently used dropped first.
  - The memo is a `_Memo(builds, flights)`. `flights` holds the one build in flight per key, so
    concurrent requests for one key share a build. kb's refresh drops every build at once.
  - `serve()`, `plugin_view()` and `add_rewriter()` each change their own state first and then
    replace `self._memo` with a new, empty one, last. kb calls `serve()` from `asyncio.to_thread`.
  - A build is stored only in the memo it was begun against, and only while that memo is still
    `self._memo`.
- **The read keeps raw text.** `_Served` holds each command's and agent's text as parsed (newlines
  translated as `read_text` translates them), its raw bytes beside it for step 4's PLUG-66, and the
  object parsed from it. Skills already hold their bytes. A build re-parses from memory and never
  touches the disk, so a kept plugin serves the bytes it was read with (mcp-kb's K2).
- **No rewriters means no copies.** A build with an empty chain reuses the read `Skill`,
  `FilePrompt` and `Agent` objects and renders no index (indexes render on read as today), so
  selenium-flow stays byte-identical. With a chain, an item whose text comes back unchanged is also
  reused.
- **The request is pinned in a slot of its own** (Dr K's call 3, replacing round 1's reuse of
  `_CallScope`'s slot, so DI-8's transient sharing is untouched):
  - **The slot.** `_PINS: ContextVar[dict[Plugins, _Slot] | None]` holds the slot, opened by
    `_PinScope`. `_PinScope` sits at `server.middleware[1]`, right inside `_CallScope` and outside
    everything that reads plugins.
  - **Nested calls.** A request made inside another, a tool's `ctx.read_resource` or
    `ctx.fastmcp.render_prompt`, finds its server's slot already open and shares it.
  - **Once per slot.** `pinned()` runs once per slot. The slot holds an `anyio.Event`, set before
    the first await, and concurrent readers in one request wait on it.
  - **Order.** `pinned()` takes `memo = self._memo` first, then reads `_state`, then calls the
    view's `fn()`, then `_key`; `_make` reads the chain. Off a request (no slot) each read pins
    afresh, through the same memo.
- **A failure to pin fails the request** (Review Focus 5):
  - **Why.** FastMCP swallows what a provider raises: `SkillsExtension._gather` and
    `AggregateProvider` (aggregate.py:228, 292) log it and go on.
  - **How.** `pinned()` stores the exception in the slot and raises it, and every later read in the
    request raises it again. After `call_next`, `_PinScope` raises the stored error.
  - **Which failures.** A view `fn()` that raises, an unhashable key, and a bug in `_make` all
    surface as the request's error. Off a request, `pinned()` just raises.
- **`View`** is a frozen dataclass `View(key: Hashable, admits: Callable[[Plugin], bool])` (call 4,
  agreed). A server with no view uses `View(None, admits every plugin)`. `admits` runs only when a
  build is made, so the key must decide what it admits.
- **`Site`** is PLUG-57's table (call 1, agreed):
  - `kind` is `"index"` for an index (Dr K's ruling);
  - `skills` maps the site plugin's skill folders, root-relative, to folder URIs. It is a
    `MappingProxyType`, since one build shares it.
- **Indexes are rendered per build** (Dr K's ruling), when the chain is non-empty:
  - **Rendering.** Every folder of every built skill gets its `_index.md` and `_index.json`. They
    are rendered by a throwaway `EntryOnlySkillProvider` per built skill, since a folder lists its
    own skill alone, and both files of a folder from one listing (the final review: one renderer
    over the whole catalogue made a build quadratic in its skills).
  - **The throwaways.** They are kept on the `_Build` (`_renderers`). FastMCP keys its per-request
    catalogue by `id(provider)` in `_request_state`, which nested Contexts share (skills/provider.py:472,
    context.py:278-280). So no id may be reused while a request can still see its entries.
  - **Rewriting.** The rendered text is rewritten with `kind="index"`, `path` the folder's
    root-relative path, and `uri` the index's URI.
  - **No fallback.** With a non-empty chain, an index URI that the build does not hold reads as
    missing. It is never rendered on read, or #28's prefix would leak out unprefixed.
  - **Not rewritten:** directory rows, `_manifest` and folder reads.
- **A failure fails the item** (PLUG-59, call 2, agreed). These all count:
  - a rewriter that raises or returns anything but a `str`;
  - a rewritten skill that `Skill.from_files` refuses, or whose name changes;
  - a rewritten command that `parse_prompt` refuses;
  - a rewritten agent that `parse_agent` refuses, or whose name changes;
  - a failed index, which is stored as `None` and reads as a missing URI.

  The failure is logged at error naming the plugin, the rewriter's `__qualname__`, the file's
  root-relative path, the view key and the reason.
- **The media type a rewrite decides on** is `mimetypes.guess_type(path)[0]`, exactly as FastMCP's
  `_file_resource` serves it, so a file is rewritten only when it is served as `text/*`.
- **`to_mcp_form`** follows kb's `names.py` and `placeholders.py` boundaries:
  - **Qualified names.** `<plugin>:<skill>` resolves to the first plugin in `site.admitted` whose
    `name` is `<plugin>` and that serves a skill named `<skill>`. A leading `/` makes it a command,
    which stays as written.
  - **`${CLAUDE_PLUGIN_ROOT}/<dir>`.** It matches a key of `site.skills`, longest first, with kb's
    boundary, and becomes that folder's URI. The rest of the path stays as written.
  - **`${CLAUDE_SKILL_DIR}`.** Only in `kind="skill"`, it becomes the URI of the skill that holds
    `site.path`.
  - **Everything else stays as written:** a bare `${CLAUDE_PLUGIN_ROOT}`, a path in no skill, and
    a name that resolves to nothing.
- **Only what a row or kb uses is public** (ruling 14):
  - `kubed.mcp.plugins.__all__` gains `PluginSet`, `View`, `Site` and `to_mcp_form`;
  - `Site` and `to_mcp_form` live in the private `kubed/mcp/_rewrite.py`, beside `run`, `text_of`,
    `RewriteFailed` and the `Kind` literal;
  - `parse_prompt` stays out of `prompts.__all__`.
- **`keep(plugin)`** finds the plugin among `current` by identity. One not served now raises
  `ValueError`, and a clash inside the set raises `PluginError`, as `add` does.
- **PLUG-61:** only the built-in `LocalLoader` is replaceable, and only once.
- **Room for the gateway prefix (#28, GW-1 to GW-10), which this step does not build.** #28 adds
  the prefix to the build key (GW-6) and appends one rewriter that runs last, over index text too
  (GW-5). So each of these is decided in exactly one method:
  - **The build key** is `Plugins._key(state, view) -> tuple[Hashable, ...]`, which returns
    `(state.generation, view.key)` now. `pinned()` computes it once per request and keeps it on the
    `_Pin`. The memo is keyed by it, and `_make` is handed it. #28 appends the prefix to that tuple.
    No other code builds a key or takes the tuple apart.
  - **The run order** is `Plugins._chain(key) -> tuple[Rewriter, ...]`, which returns
    `self._rewriters` now, in the order added. Every rewriting `_make` does, indexes included, runs
    that chain. "No rewriters" means the chain is empty.
  - #28 adds its rewriter at the end of `_chain`'s result when the key carries a prefix. It is
    never in `_rewriters`, so a server rewriter added later still runs before it. A request with no
    prefix keeps an empty chain, and selenium-flow keeps its byte parity.
  - **The prefix on a `Site`:** `Site` is frozen, and every field this step defines has no default.
    #28 can add a defaulted field at the end without touching this step's code.
  - Both seams are pinned by tests (Task 2, `test_the_build_key_is_one_extendable_value`; Task 3,
    `test_the_chain_has_an_end_that_runs_last`), so #28 starts from behaviour that is already
    tested.

## Global Constraints

- `requires-python = ">=3.11"`. Every module starts `from __future__ import annotations`. A glob
  ending in `**` is written `dir/**/*`.
- No new dependency: `fastmcp>=4.2,<5` and `pyyaml>=6,<7` only. `anyio` comes with FastMCP and is
  already imported by `container.py`.
- `kubed/` stays a namespace: never add `kubed/__init__.py`.
- No public name is renamed, retyped or removed. The only added public names:
  - `kubed.mcp.plugins.__all__`: `PluginSet`, `View`, `Site`, `to_mcp_form`;
  - on `QuickMCP`: `plugin_set`, `serve`, `generation`, `plugin_view`, `add_rewriter`.
- `container.py` and DI-8 are unchanged: the pin has its own `ContextVar`.
- Served state is never changed in place, and `serve()` is the single assignment
  `self._state = _State(...)`.
- Rewriting happens when a build is made, never on a read.
- A plugin outside the view fails exactly as a missing one does: same code, message and `data`.
- With no view and no rewriter, every object served is the one read (selenium-flow's parity).
- A build never reads the disk.
- `BUILDS = 64`.
- Every blind `except Exception` carries `# noqa: BLE001` and its reason:
  - in a build: a server's rewriter may raise anything, and PLUG-59 fails only its item;
  - in `pinned()`: any failure to pin must fail the request (PLUG-53), not be swallowed by FastMCP.
- Tests go through `add_plugin` and a FastMCP `Client`, with no network. `asgi_server` is
  in-process.
- The maintainer is Dr K. No personal name anywhere.
- Changelog: one `[Unreleased]` `### Added` line per task, as given in it. No version heading.
- Spec edits are commits in `docs/`, on the wiki branch `issue-18`, with the `docs` pointer
  committed here (CONTRIBUTING, "The wiki"). Never the wiki's `master`.
- Checks, per CI:
  - `ruff check .`;
  - `pytest` (`test.yml` runs `pytest --junit-xml=dist/test-results.xml` on 3.11 and 3.14);
  - in the last task, `pip install ".[build]" && python -m build && twine check --strict dist/*`.

## Review Focus

1. **A tool that reads a skill, swaps the set, then renders a prompt** in one call reads the call's
   set both times, and calls the view's `fn()` once. Today the render fails with `Unknown prompt`
   (Task 2, `test_a_tools_nested_reads_keep_its_calls_set`).
2. **`add_rewriter()` or `plugin_view()` after requests were served,** or during a build, takes
   effect on the next request: no stale build is reused (Task 2,
   `test_a_new_view_is_not_served_an_old_build`; Task 3, `test_a_rewriter_added_later_rebuilds`,
   `test_a_build_begun_before_a_change_is_never_stored`).
3. **A rewrite that renames a skill or an agent, breaks a file, or returns a non-str** fails that
   item for that view and nothing else (Task 3, `test_a_broken_rewrite_fails_only_its_item`).
4. **`keep()` of one plugin twice into a set, or a set changed after it is served:** the first is
   refused as a clash naming the plugin itself; the second leaves what is served alone until the
   next `serve()` (Task 1, `test_keeping_a_plugin_twice_is_a_clash`,
   `test_a_served_set_is_a_snapshot`).
5. **A view whose `fn()` raises, whose key is unhashable, or whose build fails:** the request fails
   with that error. It never quietly serves nothing, though FastMCP swallows provider errors (Task 2,
   `test_a_failure_to_pin_fails_the_request`).

---

## Files

| File | Responsibility |
|---|---|
| `kubed/mcp/plugins.py` | `_State`, `PluginSet`, `View`, `_Build`, `_Pin`, `_Slot`, `_PINS`, `_PinScope`, `_Memo`, the build with rewriting, the providers reading the pin, PLUG-61 |
| `kubed/mcp/_rewrite.py` (new, private) | `Site`, `Rewriter`, `Kind`, `text_of`, `run`, `RewriteFailed`, `to_mcp_form`: pure functions over text |
| `kubed/mcp/prompts.py` | `parse_prompt(text, name)` split out of `load_prompt`, not exported |
| `kubed/mcp/agents.py` | an async `_agents()` hook the handlers await |
| `kubed/mcp/app.py` | inserts `_PinScope` at `middleware[1]`; the five `QuickMCP` methods |
| `tests/plugin_server.py` (new) | helpers moved out of `test_plugins.py` |
| `tests/test_plugin_sets.py`, `tests/test_plugin_views.py`, `tests/test_rewriters.py` (new) | each task's tests |
| `tests/test_plugins.py` | uses `plugin_server`; the two tests that change shape |
| `docs/superpowers/specs/plugins.md`, `docs/superpowers/plans/2026-11-24-material-delivery-design.md` | spec edits |
| `CHANGELOG.md` | `[Unreleased]` lines |

---

### Task 1: Plugin sets and generations (PLUG-50 to PLUG-52)

**Files:**
- Modify: `kubed/mcp/plugins.py` (`_Served` stays as it is; `Plugins.__init__`, `add`, `_claim`,
  `_read`, `_serve` at 500-724)
- Modify: `kubed/mcp/app.py` (beside `add_plugin`, 143-176)
- Create: `tests/plugin_server.py`, `tests/test_plugin_sets.py`
- Modify: `tests/test_plugins.py` (helpers at 27-61 and 649-682; the test at 582-607)

**Interfaces:**
- Produces, in `plugins.py`:
  - `@dataclass(frozen=True) class _State: generation: int; current: tuple[_Served, ...]`
  - `class PluginSet` with:
    - `add(self, address: str | os.PathLike[str], *, namespace: str | None = None, manifest: Mapping[str, object] | None = None) -> Plugin`
    - `keep(self, plugin: Plugin) -> Plugin`
    - `plugins: tuple[Plugin, ...]` (property)
    - private `_carry(self, served: _Served) -> None`
  - `Plugins` gains:
    - `_state: _State`, and `current` / `generation` as read-only properties over it;
    - `plugin_set() -> PluginSet` and `serve(staging: PluginSet) -> None`;
    - `_load(address, namespace, manifest, owners: dict[str, str]) -> _Served` (today's `add` body,
      claiming against `owners`);
    - `_providers(served: tuple[_Served, ...]) -> None` (the lazy provider rule out of `_serve`).
  - `_claim(..., owners)` replaces `self._owners`, which is removed.
- Produces, on `QuickMCP`: `plugin_set() -> PluginSet`, `serve(staging: PluginSet) -> None` and
  `generation: int` (a property).
- Produces, in `tests/plugin_server.py`: `DEMO`, `ENTRY`, `write`, `skill`, `copy`, `served`,
  `agent_md`, `command_md`, `listed` and `Folders`, moved verbatim from `test_plugins.py`, which
  imports them.

- [ ] **Step 1: Move the helpers** to `tests/plugin_server.py` and import them in `test_plugins.py`.
  Run `pytest tests/test_plugins.py -q`. Expected: all pass, same count as before.

- [ ] **Step 2: Write the failing tests** in `tests/test_plugin_sets.py`. `other` is a plugin
  `write`n with `skills/other-guide`, `commands/wave.md` and `agents/scout.md`.

```python
async def test_a_set_is_served_whole(tmp_path):
    mcp = served((DEMO, None))
    assert mcp.generation == 1
    staging = mcp.plugin_set()
    assert staging.keep(mcp.plugins[0]) is mcp.plugins[0]
    added = staging.add(other(tmp_path))
    assert staging.plugins == (mcp.plugins[0], added)
    assert await listed(mcp) == (["greet"], ["helper"], [ENTRY])  # not served yet
    mcp.serve(staging)
    assert mcp.generation == 2
    assert mcp.plugins == staging.plugins
    assert await listed(mcp) == (["greet", "wave"], ["helper", "scout"],
                                 [ENTRY, "skill://t/other-guide/SKILL.md"])

async def test_a_set_without_a_plugin_no_longer_serves_it(tmp_path):
    mcp = served((DEMO, None), (other(tmp_path), None))
    staging = mcp.plugin_set()
    staging.keep(mcp.plugins[1])
    mcp.serve(staging)
    assert await listed(mcp) == (["wave"], ["scout"], ["skill://t/other-guide/SKILL.md"])
    async with Client(mcp.server) as client:
        with pytest.raises(MCPError) as caught:
            await request(client, "agents/get", name="helper")
    assert caught.value.error.message == "Agent not found"

def test_add_plugin_serves_a_new_set_and_a_refusal_moves_nothing(tmp_path):
    mcp = QuickMCP("t")
    assert mcp.generation == 0
    mcp.add_plugin(DEMO)
    with pytest.raises(PluginError, match="already served by plugin demo"):
        mcp.add_plugin(copy(tmp_path))
    assert mcp.generation == 1 and len(mcp.plugins) == 1

def test_a_clash_is_checked_against_the_set_alone(tmp_path):
    mcp = served((DEMO, None))
    fresh = mcp.plugin_set()
    fresh.add(copy(tmp_path))  # the served demo is not in this set
    kept = mcp.plugin_set()
    kept.keep(mcp.plugins[0])
    with pytest.raises(PluginError, match=r"skill://t/demo-guide/SKILL\.md is already served by plugin demo"):
        kept.add(copy(tmp_path, "again"))
    assert kept.plugins == (mcp.plugins[0],)

def test_keep_takes_only_a_plugin_served_now():
    mcp = served((DEMO, None))
    with pytest.raises(ValueError, match="is not served now"):
        mcp.plugin_set().keep(read_plugin(DEMO))
    with pytest.raises(ValueError, match="is not served now"):
        mcp.plugin_set().keep(QuickMCP("u").add_plugin(DEMO))

def test_keeping_a_plugin_twice_is_a_clash():                       # Review Focus 4
    mcp = served((DEMO, None))
    staging = mcp.plugin_set()
    staging.keep(mcp.plugins[0])
    with pytest.raises(PluginError, match="already served by plugin demo"):
        staging.keep(mcp.plugins[0])

async def test_a_served_set_is_a_snapshot(tmp_path):               # Review Focus 4
    mcp = QuickMCP("t")
    staging = mcp.plugin_set()
    staging.add(DEMO)
    mcp.serve(staging)
    staging.add(other(tmp_path))
    assert [p.name for p in mcp.plugins] == ["demo"]
    assert await listed(mcp) == (["greet"], ["helper"], [ENTRY])

def test_a_set_serves_only_on_its_own_server():
    with pytest.raises(ValueError, match="another server"):
        QuickMCP("t").serve(QuickMCP("u").plugin_set())

async def test_a_kept_plugin_is_not_read_again(tmp_path):
    copy(tmp_path)
    loader = Folders(tmp_path)
    mcp = QuickMCP("t")
    mcp.add_loader(loader)
    mcp.add_plugin("fixture://demo")
    shutil.rmtree(tmp_path / "demo")
    staging = mcp.plugin_set()
    staging.keep(mcp.plugins[0])
    mcp.serve(staging)
    assert loader.asked == ["fixture://demo"]
    async with Client(mcp.server) as client:
        text = (await client.read_resource(ENTRY))[0].text
    assert text == (DEMO / "skills/demo-guide/SKILL.md").read_text()
```

- [ ] **Step 3: Run them to make sure they fail.** Run `pytest tests/test_plugin_sets.py -v`.
  Expected: FAIL with `AttributeError: 'QuickMCP' object has no attribute 'generation'` (or
  `plugin_set`).

- [ ] **Step 4: Implement** `_State`, `PluginSet`, `Plugins.plugin_set`, `serve`, `_load`,
  `_providers` and `add`, and the three `QuickMCP` members.
  - **`Plugins.add`** is: a new set; `_carry` each of `current`; `staging.add(...)`; `serve`;
    return the plugin.
  - **`serve`** does three things, in order:
    1. raises `ValueError("this plugin set belongs to another server")` when `staging._plugins is not self`;
    2. snapshots `tuple(staging._served)`, then calls `_providers`;
    3. assigns `self._state` once. Task 2 adds the memo's replacement after it.
  - **`keep`** messages:
    - not found by identity: `ValueError(f"plugin {plugin.name} is not served now: keep() carries a plugin this server serves")`;
    - a clash: `PluginError(f"plugin {plugin.address} is not served: {what} is already served by plugin {owner}")`,
      where `what` is the skill URI, `prompt <name>` or `agent <name>`, as `_claim` words it.
  - **`_providers`** keeps PLUG-20 and PLUG-27: a skills provider once any served plugin has a
    skill, and the prompts provider and agents extension once the set has a plugin.
  - Docstrings say what PLUG-50 to PLUG-52 say.

- [ ] **Step 5: Update `test_one_provider_of_each_kind_serves_the_plugins_as_served`** (lines
  602-607). Replace the `plugins.current = ...` assignment with a set that keeps `mcp.plugins[0]`,
  served. The assertions stay.

- [ ] **Step 6: Run the tests.** Run `pytest -q && ruff check .`. Expected: all pass, ruff clean.

- [ ] **Step 7: Spec and changelog.**
  - In `docs/superpowers/specs/plugins.md`, drop *(proposed)* from PLUG-50, PLUG-51 and PLUG-52.
  - Change PLUG-4 to read: "`mcp.plugins` is the registry: a tuple of the plugins the served set
    holds, in the order they were added to it (PLUG-52)."
  - Add to `CHANGELOG.md` `[Unreleased]` `### Added`: "`mcp.plugin_set()` and `mcp.serve(set)`
    swap a whole set of plugins at once, counted by `mcp.generation`."

- [ ] **Step 8: Commit.** In `docs/`, on wiki branch `issue-18`: `git commit -am "Plugins: plugin
  sets are built (PLUG-50 to PLUG-52)"`. Then here: `git add kubed tests CHANGELOG.md docs &&
  git commit -m "Serve a whole plugin set at once (PLUG-50 to PLUG-52)"`.

---

### Task 2: Views, the per-request pin and the memo (PLUG-53 to PLUG-55)

**Files:**
- Modify: `kubed/mcp/plugins.py` (the providers at 460-497, `Plugins`)
- Modify: `kubed/mcp/agents.py` (`AgentsExtension.list_agents` and `get_agent`, 198-219)
- Modify: `kubed/mcp/app.py` (`QuickMCP.__init__` at 109-125; a new `plugin_view`)
- Create: `tests/test_plugin_views.py`

**Interfaces:**
- Consumes: `_State`, `Plugins.current` / `generation` / `serve`, and `PluginSet` from Task 1.
- Produces, in `plugins.py`:
  - `@dataclass(frozen=True) class View: key: Hashable; admits: Callable[[Plugin], bool]`
  - `BUILDS = 64`
  - `_Key = tuple[Hashable, ...]`, the build key
  - `@dataclass(frozen=True) class _Build`, with fields:
    - `admitted: tuple[Plugin, ...]`
    - `catalogue: Mapping[str, skills.Skill]`
    - `prompts: tuple[FilePrompt, ...]`
    - `agents: tuple[Agent, ...]`
    - `rewritten: bool` (the chain was non-empty; always `False` until Task 3)
    - `indexes: Mapping[str, TextResource | None]` (empty until Task 3)
    - `_renderer: object = None` (Task 3's throwaway provider, kept alive with the build)
  - `@dataclass(frozen=True) class _Pin: state: _State; view: View; key: _Key; build: _Build`
  - `@dataclass class _Slot: done: anyio.Event | None = None; pin: _Pin | None = None; error: Exception | None = None`
  - `_PINS: ContextVar[dict[Plugins, _Slot] | None] = ContextVar("kubed_mcp_pins", default=None)`
  - `class _PinScope(Middleware)`, built with the `Plugins` it opens slots for.
    `on_request(context, call_next)` does three things:
    - shares the slot already in `_PINS` for its `Plugins`, or else sets
      `{**(_PINS.get() or {}), plugins: _Slot()}` and resets it after;
    - awaits `call_next`;
    - raises `slot.error` if one was stored, else returns the result.
  - `@dataclass class _Flight: done: anyio.Event; build: _Build | None = None; error: Exception | None = None`
  - `@dataclass class _Memo: builds: OrderedDict[_Key, _Build]; flights: dict[_Key, _Flight]`
  - `Plugins` gains:
    - `set_view(fn: Callable[[], View]) -> None`: sets `_view`, then replaces `_memo`;
    - `_key(self, state: _State, view: View) -> _Key`, which returns `(state.generation, view.key)`.
      It is the one place a build key is made; #28 extends it;
    - `async pinned() -> _Pin`;
    - `async _pin() -> _Pin`: one pin, made fresh;
    - `async _build_for(memo: _Memo, state: _State, view: View, key: _Key) -> _Build`;
    - `async _make(state: _State, view: View, key: _Key) -> _Build`;
    - `_memo: _Memo`, replaced last in `serve` and `set_view`.
- Produces, in `agents.py`: `AgentsExtension._agents(self) -> Awaitable[Sequence[Agent]]`
  (`async def`, default `return self._served()`), which `list_agents` and `get_agent` await. The
  sync `_served()` stays.
- Produces, in `app.py`:
  - `QuickMCP.__init__` inserts `_PinScope(self._plugins)` at `self.server.middleware[1]`, right
    after building `Plugins`;
  - `QuickMCP.plugin_view(fn: Callable[[], View]) -> Callable[[], View]` returns `fn`, so it works
    as a decorator.

- [ ] **Step 1: Write the failing tests** in `tests/test_plugin_views.py`.
  - The fixture `scopes(tmp_path) -> QuickMCP` serves two plugins written by `plugin_server.write`:
    - `one` under namespace `one`: `skills/one-guide/` (`SKILL.md`, `references/NOTE.md`),
      `commands/wave.md`, `agents/scout.md`;
    - `two` under `two`, the same with `two-`.
  - Its view is `scoped`:

```python
def scoped() -> View:
    found = request_values()
    scope = (found[1].get("x-scope") or [None])[0] if found else None
    return View(scope, lambda plugin: scope is None or plugin.namespace == scope)
```

  - `alone(tmp_path)` is the same server with plugin `one` only and no view.
  - `over_http(mcp, scope)` is an `asynccontextmanager` yielding a `Client` over
    `asgi_server(mcp.server)` with `headers={"x-scope": scope}`, as `test_request.py` does.
  - `counting(mcp) -> list` sets a view that appends to the list it returns, keyed `None` and
    admitting every plugin.
  - `slow_make(monkeypatch, mcp) -> list` wraps `type(mcp._plugins)._make`. The wrapper appends the
    key to the list it returns, then `await anyio.sleep(0.01)`, then calls the plain method.

```python
async def test_each_scope_is_served_its_plugins(tmp_path):
    mcp = scopes(tmp_path)
    async with over_http(mcp, "one") as client:
        assert await listed_by(client) == (["one_wave"], ["one_scout"], ["skill://one/one-guide/SKILL.md"])
    async with over_http(mcp, "two") as client:
        assert await listed_by(client) == (["two_wave"], ["two_scout"], ["skill://two/two-guide/SKILL.md"])

OUTSIDE = [
    ("resources/read", {"uri": "skill://two/two-guide/SKILL.md"}),
    ("resources/read", {"uri": "skill://two/two-guide/_index.md"}),
    ("resources/read", {"uri": "skill://two/two-guide"}),               # a folder read
    ("resources/directory/read", {"uri": "skill://two/two-guide"}),
    ("skills/get", {"uri": "skill://two/two-guide/SKILL.md"}),
    ("prompts/get", {"name": "two_wave"}),
    ("agents/get", {"name": "two_scout"}),
]

@pytest.mark.parametrize(("method", "params"), OUTSIDE)
async def test_outside_the_view_fails_as_a_missing_one_does(tmp_path, method, params):
    failures = []
    for mcp in (scopes(tmp_path / "a"), alone(tmp_path / "b")):
        async with over_http(mcp, "one") as client:
            with pytest.raises(MCPError) as caught:
                await request(client, method, **params)
        error = caught.value.error
        failures.append((error.code, error.message, error.data))
    assert failures[0] == failures[1]

async def test_the_view_runs_once_per_request():
    mcp = served((DEMO, None))
    calls = counting(mcp)
    @mcp.tool
    async def read_all(ctx: Context) -> str:          # skills, an index and a prompt, one request
        await ctx.read_resource(ENTRY)
        await ctx.read_resource("skill://t/demo-guide/_index.md")
        await ctx.fastmcp.render_prompt("greet", {"who": "x"})
        return "done"
    async with Client(mcp.server) as client:
        await client.call_tool("read_all", {})
        await request(client, "agents/list")
    assert len(calls) == 2

async def test_a_tools_nested_reads_keep_its_calls_set():           # Review Focus 1
    mcp = served((DEMO, None))
    calls = counting(mcp)
    @mcp.tool
    async def swap_and_render(ctx: Context) -> str:
        await ctx.read_resource(ENTRY)
        mcp.serve(mcp.plugin_set())                    # today: the render below is "Unknown prompt"
        await ctx.fastmcp.render_prompt("greet", {"who": "x"})
        return "read and rendered"
    async with Client(mcp.server) as client:
        assert (await client.call_tool("swap_and_render", {})).data == "read and rendered"
    assert len(calls) == 1

async def test_concurrent_reads_in_one_request_pin_once(monkeypatch):
    mcp = served((DEMO, None))
    calls, made = counting(mcp), slow_make(monkeypatch, mcp)
    @mcp.tool
    async def both(ctx: Context) -> str:
        await asyncio.gather(ctx.read_resource(ENTRY), ctx.fastmcp.render_prompt("greet", {"who": "x"}))
        return "done"
    async with Client(mcp.server) as client:
        await client.call_tool("both", {})
    assert len(calls) == 1 and len(made) == 1

async def test_concurrent_requests_share_one_build(monkeypatch):
    mcp = served((DEMO, None))
    made = slow_make(monkeypatch, mcp)
    async with Client(mcp.server) as client:
        await asyncio.gather(client.list_prompts(), request(client, "agents/list"),
                             request(client, "skills/list"))
    assert len(made) == 1

async def test_builds_are_kept_per_key_least_recently_used_first():
    key, built = {"now": 0}, []
    mcp = served((DEMO, None))
    mcp.plugin_view(lambda: View(key["now"], lambda plugin: built.append(key["now"]) or True))
    async def ask(k):
        key["now"] = k
        async with Client(mcp.server) as client:
            await client.list_prompts()
    for k in range(65):
        await ask(k)                     # 0 is dropped when 64 is built
    await ask(64); await ask(1)          # kept; 1 is now the most recent
    await ask(0)                         # rebuilt, which drops 2, not 1
    await ask(1); await ask(2)
    assert built == [*range(65), 0, 2]

async def test_a_new_generation_never_reuses_a_build():
    built = []
    mcp = served((DEMO, None))
    mcp.plugin_view(lambda: View("k", lambda plugin: built.append(1) or True))
    async with Client(mcp.server) as client:
        await client.list_prompts()
    staging = mcp.plugin_set(); staging.keep(mcp.plugins[0]); mcp.serve(staging)
    async with Client(mcp.server) as client:
        await client.list_prompts()
    assert len(built) == 2

async def test_a_new_view_is_not_served_an_old_build():            # Review Focus 2
    mcp = served((DEMO, None))
    async with Client(mcp.server) as client:
        assert [p.name for p in await client.list_prompts()] == ["greet"]
    mcp.plugin_view(lambda: View(None, lambda plugin: False))       # same key, None
    async with Client(mcp.server) as client:
        assert await client.list_prompts() == []

async def test_a_swap_during_a_request_does_not_mix_sets():
    mcp = served((DEMO, None))
    swapped = []
    def swap() -> View:
        if not swapped:
            swapped.append(1)
            mcp.serve(mcp.plugin_set())                             # mid-request
        return View(None, lambda plugin: True)
    mcp.plugin_view(swap)
    async with Client(mcp.server) as client:
        index = await client.read_resource("skill://t/demo-guide/_index.md")
        assert "skill://t/demo-guide/SKILL.md" in index[0].text
        with pytest.raises(MCPError):
            await request(client, "resources/read", uri=ENTRY)

async def broken_make(self, state, view, key):
    raise RuntimeError("a bug in _make")

FAILING_VIEWS = {
    "raises": lambda: 1 / 0,
    "unhashable": lambda: View([], lambda plugin: True),
}
READS = [("skills/list", {}), ("skills/get", {"uri": ENTRY}), ("prompts/list", {}),
         ("agents/list", {}), ("resources/read", {"uri": ENTRY})]

@pytest.mark.parametrize("failure", [*FAILING_VIEWS, "make"])
@pytest.mark.parametrize(("method", "params"), READS)
async def test_a_failure_to_pin_fails_the_request(monkeypatch, failure, method, params):  # Review Focus 5
    mcp = served((DEMO, None))
    if failure == "make":
        monkeypatch.setattr(type(mcp._plugins), "_make", broken_make)
    else:
        mcp.plugin_view(FAILING_VIEWS[failure])
    async with Client(mcp.server) as client:
        with pytest.raises(MCPError):
            await request(client, method, **params)
    with pytest.raises((ZeroDivisionError, TypeError, RuntimeError)):  # off a request it just raises
        await mcp._plugins.pinned()

async def test_the_build_key_is_one_extendable_value(monkeypatch):  # #28's seam (GW-6)
    extra, built = {"now": "a"}, []
    mcp = served((DEMO, None))
    mcp.plugin_view(lambda: View("k", lambda plugin: built.append(extra["now"]) or True))
    plain = type(mcp._plugins)._key
    monkeypatch.setattr(type(mcp._plugins), "_key",
                        lambda self, state, view: (*plain(self, state, view), extra["now"]))
    for now in ("a", "b", "a"):
        extra["now"] = now
        async with Client(mcp.server) as client:
            await client.list_prompts()
    assert built == ["a", "b"]           # one view key, two build keys, each built once
    assert plain(mcp._plugins, mcp._plugins._state, View("k", bool)) == (mcp.generation, "k")
```

  `listed_by(client)` is `plugin_server.listed`'s body over a client already open. Add it to
  `plugin_server.py` and have `listed` call it.

- [ ] **Step 2: Run them to make sure they fail.** Run `pytest tests/test_plugin_views.py -v`.
  Expected: FAIL with `ImportError: cannot import name 'View'`.

- [ ] **Step 3: Implement the pin, its scope, the memo and the view.**
  - **`pinned()`:**
    - with no slot for `self` in `_PINS`, `return await self._pin()` (it raises as it fails);
    - when `slot.done` is None:
      - set `slot.done = anyio.Event()` before any await;
      - `slot.pin = await self._pin()`, storing any `Exception` in `slot.error` instead;
      - `slot.done.set()` in a `finally`;
    - else `await slot.done.wait()`;
    - then raise `slot.error` if set, else return `slot.pin`.
  - **`_pin()`**, in exactly this order:
    1. `memo = self._memo`;
    2. `state = self._state`;
    3. `view = self._view() if self._view else _EVERY`;
    4. `key = self._key(state, view)`;
    5. `build = await self._build_for(memo, state, view, key)`.

    It returns `_Pin(state, view, key, build)`.
  - **`_build_for`:**
    - **Hit:** `key in memo.builds` moves it to the end and returns it.
    - **In flight:** `memo.flights[key]` is awaited; its error is re-raised, or its build returned.
    - **Miss:**
      - register a `_Flight` before awaiting;
      - `await self._make(state, view, key)`;
      - set the flight's build or error and its event, in a `finally`, and pop it.
    - **Storing:** the build is stored only when `memo is self._memo`; then `popitem(last=False)`
      while `len(memo.builds) > BUILDS`.
    - Nothing but `_key` builds or unpacks a key. `_make` takes the view's key from `view.key` and
      the generation from `state`, never from the tuple.
  - **`_make`** (this task):
    - `admitted = tuple(s for s in state.current if view.admits(s.plugin))`;
    - the catalogue is every admitted `catalogue` merged in order, and the prompts and agents are
      the read objects;
    - `rewritten=False`, `indexes={}`.
  - **Changing state:** `serve` and `set_view` change their own state first and replace
    `self._memo = _Memo(OrderedDict(), {})` last.
  - **The providers read the pin:**
    - `_Skills.load_skills` returns `dict(pin.build.catalogue)`;
    - `_Prompts._list_prompts` returns `list(pin.build.prompts)`;
    - `_Agents._agents` returns `pin.build.agents`.
  - **Agents:** add `AgentsExtension._agents`, and make `list_agents` and `get_agent` sort and
    search its result.
  - **`_CallScope` and `container.py` are not touched.**

- [ ] **Step 4: Run the tests.** Run `pytest -q && ruff check .`. Expected: all pass, and every
  earlier test is unchanged.

- [ ] **Step 5: Spec and changelog.**
  - Drop *(proposed)* from PLUG-53, PLUG-54 and PLUG-55.
  - Add to PLUG-53: "`View(key, admits)` is a frozen dataclass; `admits` runs only when a build is
    made (PLUG-55), so the key must decide it. A `fn()` that raises, or a build that fails, fails
    the request with its error. A request made inside a request, a tool's `ctx.read_resource`,
    shares its pin."
  - Add to `CHANGELOG.md`: "`mcp.plugin_view(fn)` serves each request only the plugins its view
    admits."

- [ ] **Step 6: Commit.** Wiki: `git commit -am "Plugins: views are built (PLUG-53 to PLUG-55)"`.
  Here: `git commit -am "Serve each request the plugins its view admits (PLUG-53 to PLUG-55)"`.

---

### Task 3: Rewriters (PLUG-56 to PLUG-59)

**Files:**
- Create: `kubed/mcp/_rewrite.py`
- Modify: `kubed/mcp/prompts.py` (`load_prompt`, 80-129)
- Modify: `kubed/mcp/plugins.py` (`_Served`, `_read` commands and agents at 642-687, `_make`,
  `_Skills`)
- Modify: `kubed/mcp/app.py` (a new `add_rewriter`)
- Create: `tests/test_rewriters.py`

**Interfaces:**
- Consumes: `_Build`, `_Memo`, `_make`, `pinned()` and `View` from Task 2.
- Produces, in `_rewrite.py` (private; `plugins.py` re-exports only `Site`):
  - `Kind = Literal["skill", "command", "agent", "index"]`
  - `@dataclass(frozen=True) class Site`, with fields:
    - `plugin: Plugin`
    - `namespace: str`
    - `kind: Kind`
    - `path: str`
    - `uri: str`
    - `view: Hashable`
    - `admitted: tuple[Plugin, ...]`
    - `skills: Mapping[str, str]` (a `MappingProxyType` when a build makes it)

    `Plugin` is imported only under `TYPE_CHECKING`.
  - `Rewriter = Callable[[Site, str], str]`
  - `text_of(path: str, data: bytes) -> str | None`: the text when `mimetypes.guess_type(path)[0]`
    starts with `text/`, exactly the expression FastMCP's `_file_resource` serves with, and `data`
    decodes as UTF-8; else `None`.
  - `class RewriteFailed(ValueError)`, with `rewriter: str` and `reason: str`.
  - `run(rewriters: Sequence[Rewriter], site: Site, text: str) -> str`: applies each in order, and
    raises `RewriteFailed` naming the rewriter's `__qualname__` (else its `repr`) when one raises or
    returns a non-`str`.
- Produces, in `prompts.py`: `parse_prompt(text: str, name: str) -> FilePrompt`, not in `__all__`.
  `load_prompt` becomes `parse_prompt(path.read_text(encoding="utf-8"), name or path.stem)`.
- Produces, in `plugins.py`:
  - `@dataclass(frozen=True) class _File`, with fields:
    - `path: str` (root-relative)
    - `uri: str` (`prompts://` or `agents://` + `quote(f"{namespace}/{below}", safe="/")`, where
      `below` is the path under its commands or agents folder, the file name alone for a listed
      file)
    - `data: bytes` (the file's raw bytes, for step 4's PLUG-66)
    - `text: str` (as `read_text` would give it: UTF-8, newlines translated)
    - `item: FilePrompt | Agent`
    - `stem: str`
    - `folders: tuple[str, ...]`
  - `_Served` becomes:
    - `plugin`
    - `catalogue`
    - `skill_dirs: Mapping[str, str]` (catalogue key → root-relative folder, `""` for the root)
    - `prompts: tuple[_File, ...]`
    - `agents: tuple[_File, ...]`
    - `by_name: Mapping[str, str]`
    - `prefix: str` (the `named` prompt and agent prefix)
  - `Plugins._rewriters: tuple[Rewriter, ...]`, and `Plugins.add_rewriter(fn: Rewriter) -> None`.
    `add_rewriter` assigns `self._rewriters = (*self._rewriters, fn)` first, then replaces `_memo`.
  - `Plugins._chain(self, key: _Key) -> tuple[Rewriter, ...]` returns `self._rewriters`. It is the
    one place the run order is decided, and the end #28 appends its last rewriter to. `_make` calls
    it once per build, and every `run`, indexes included, uses that chain. `not chain` is what "no
    rewriters" means.
  - `plugins.__all__` adds `Site`.
- Produces, on `QuickMCP`: `add_rewriter(fn: Callable[[Site, str], str]) -> None`.

- [ ] **Step 1: Write the failing tests** in `tests/test_rewriters.py`. The strings come from
  `tests/plugins/demo`. A rewriter in these tests must not touch a frontmatter `name`
  (`demo-guide`, `helper`) unless the test means to rename it.

```python
async def test_a_rewritten_skill_agrees_on_digest_and_size(tmp_path):
    mcp = served((DEMO, None))
    mcp.add_rewriter(lambda site, text: text.replace("Everything", "All"))  # GUIDE.md only
    async with Client(mcp.server) as client:
        entry = (await request(client, "skills/list"))["skills"][0]
        manifest = json.loads((await client.read_resource("skill://t/demo-guide/_manifest"))[0].text)
        for resource in entry["resources"]:
            data = (await client.read_resource(resource["uri"]))[0].text.encode()
            assert resource["size"] == len(data)
            assert resource["digest"] == f"sha256:{hashlib.sha256(data).hexdigest()}"
        guide = (await client.read_resource(GUIDE))[0].text
    by_path = {f["path"]: f for f in manifest["files"]}
    assert guide.startswith("# The guide\n\nAll a test needs")
    assert by_path["references/GUIDE.md"]["size"] == len(guide.encode())
```

  Read the FastMCP `_manifest` field names from one actual `_manifest` read, and assert its hash
  against the same sha256.

```python
async def test_rewriters_run_in_the_order_added():
    mcp = served((DEMO, None))
    mcp.add_rewriter(lambda site, text: text.replace("Greet {{", "Hail {{"))
    mcp.add_rewriter(lambda site, text: text.replace("Hail", "Hello"))
    async with Client(mcp.server) as client:
        rendered = await client.get_prompt("greet", {"who": "x"})
    assert rendered.messages[0].content.text.startswith("Hello x warmly.")

async def test_each_file_is_shown_its_site():
    seen = []
    mcp = served((DEMO, None))
    mcp.add_rewriter(lambda site, text: seen.append(site) or text)
    async with Client(mcp.server) as client:
        await client.list_prompts()
    rows = {(s.kind, s.path, s.uri) for s in seen}
    assert {
        ("skill", "skills/demo-guide/SKILL.md", ENTRY),
        ("skill", "skills/demo-guide/references/GUIDE.md", GUIDE),
        ("command", "commands/greet.md", "prompts://t/greet.md"),
        ("agent", "agents/helper.md", "agents://t/helper.md"),
        ("index", "skills/demo-guide", "skill://t/demo-guide/_index.md"),
        ("index", "skills/demo-guide", "skill://t/demo-guide/_index.json"),
        ("index", "skills/demo-guide/references", "skill://t/demo-guide/references/_index.md"),
    } <= rows
    assert {(s.view, s.admitted, s.namespace) for s in seen} == {(None, mcp.plugins, "t")}
    assert seen[0].skills == {"skills/demo-guide": "skill://t/demo-guide"}
    with pytest.raises(TypeError):
        seen[0].skills["x"] = "y"                     # read-only: one build shares it

GREET = ("prompts/get", {"name": "greet", "arguments": {"who": "x"}})
READ_ENTRY = ("resources/read", {"uri": ENTRY})

def at(path, kind=None):
    """True for the site at ``path``; an index site only when ``kind`` is "index"."""
    return lambda site: site.path == path and (site.kind == "index") == (kind == "index") \
        and (kind != "index" or site.uri.endswith("/_index.md"))

def raising(site, text):
    raise ValueError("boom")

BROKEN = [  # (id, which site, the rewrite there, the read that must now fail, one that still works, logged)
    ("skill raises", at("skills/demo-guide/references/GUIDE.md"), raising, READ_ENTRY, GREET, "boom"),
    ("command raises", at("commands/greet.md"), raising, GREET, READ_ENTRY, "boom"),
    ("agent raises", at("agents/helper.md"), raising, ("agents/get", {"name": "helper"}), READ_ENTRY, "boom"),
    ("index raises", at("skills/demo-guide", "index"), raising,
     ("resources/read", {"uri": "skill://t/demo-guide/_index.md"}), READ_ENTRY, "boom"),
    ("skill renamed", at("skills/demo-guide/SKILL.md"),
     lambda site, text: text.replace("name: demo-guide", "name: other-guide"), READ_ENTRY, GREET, "demo-guide"),
    ("skill refused", at("skills/demo-guide/SKILL.md"),
     lambda site, text: text.replace("---\nname: demo-guide", "name: demo-guide", 1), READ_ENTRY, GREET, "SKILL.md"),
    ("command broken", at("commands/greet.md"),
     lambda site, text: text.replace("description: Greet someone by name.", "description: [", 1), GREET, READ_ENTRY, "commands/greet.md"),
    ("agent renamed", at("agents/helper.md"),
     lambda site, text: text.replace("name: helper", "name: other"), ("agents/get", {"name": "helper"}), READ_ENTRY, "helper"),
    ("agent non-str", at("agents/helper.md"),
     lambda site, text: None, ("agents/get", {"name": "helper"}), READ_ENTRY, "str"),
]

@pytest.mark.parametrize(("where", "rewrite", "fails", "works", "logged"),
                         [row[1:] for row in BROKEN], ids=[row[0] for row in BROKEN])
async def test_a_broken_rewrite_fails_only_its_item(where, rewrite, fails, works, logged, caplog):  # Review Focus 3
    def scoped(site, text):
        return rewrite(site, text) if where(site) else text
    mcp = served((DEMO, None))
    mcp.add_rewriter(scoped)
    async with Client(mcp.server) as client:
        with pytest.raises(MCPError):
            await request(client, fails[0], **fails[1])
        await request(client, works[0], **works[1])
    errors = [r.getMessage() for r in caplog.records if r.levelno == logging.ERROR]
    assert any("scoped" in m and logged in m for m in errors)
```

  Two checks before the rows are final:
  - **"skill refused":** confirm that `Skill.from_files` refuses a `SKILL.md` that has lost its
    opening `---`. If it doesn't, use another refusal it makes, and keep the row's meaning: a
    rewrite FastMCP refuses.
  - **"command broken":** `description: [` must make `parse_prompt` raise `yaml.YAMLError`.

```python
async def test_binary_and_non_utf8_files_pass_untouched(tmp_path):
    png = b"\x89PNG\r\n${CLAUDE_PLUGIN_ROOT}"
    latin = "café ${CLAUDE_PLUGIN_ROOT}".encode("latin-1")
    root = copy(tmp_path)
    (root / "skills/demo-guide/logo.png").write_bytes(png)
    (root / "skills/demo-guide/notes.txt").write_bytes(latin)
    seen = []
    mcp = served((root, None))
    mcp.add_rewriter(lambda site, text: seen.append(site.path) or text.replace("${CLAUDE_PLUGIN_ROOT}", "X"))
    async with Client(mcp.server) as client:
        logo = (await client.read_resource("skill://t/demo-guide/logo.png"))[0]
        notes = (await client.read_resource("skill://t/demo-guide/notes.txt"))[0]
    assert not {"skills/demo-guide/logo.png", "skills/demo-guide/notes.txt"} & set(seen)
    assert read_bytes(logo) == png and read_bytes(notes) == latin

async def test_an_index_is_rewritten_once_per_build():
    key, calls = {"now": None}, []
    mcp = served((DEMO, None))
    mcp.plugin_view(lambda: View(key["now"], lambda plugin: True))
    def prefix(site, text):
        if site.kind == "index":
            calls.append(site.uri)
        return text.replace("skill://", f"{site.view}+skill://") if site.view else text
    mcp.add_rewriter(prefix)
    async with Client(mcp.server) as client:
        plain = (await client.read_resource("skill://t/demo-guide/_index.md"))[0].text
        key["now"] = "kb"
        first = (await client.read_resource("skill://t/demo-guide/_index.md"))[0].text
        again = (await client.read_resource("skill://t/demo-guide/_index.md"))[0].text
    assert "kb+skill://t/demo-guide/SKILL.md" in first and first == again
    assert "kb+" not in plain
    assert calls.count("skill://t/demo-guide/_index.md") == 2      # one per build

async def test_a_build_never_reads_the_disk(tmp_path):
    root = copy(tmp_path)
    mcp = served((root, None))
    shutil.rmtree(root)
    mcp.add_rewriter(lambda site, text: text.replace("Greet {{", "Hail {{").replace("Read skill", "See skill"))
    assert await listed(mcp) == (["greet"], ["helper"], [ENTRY])  # re-parsed from memory
    async with Client(mcp.server) as client:
        rendered = await client.get_prompt("greet", {"who": "x"})
    assert rendered.messages[0].content.text.startswith("Hail x")

async def test_no_rewriter_serves_the_objects_as_read():
    mcp = served((DEMO, None))
    # Internal on purpose: no copies is selenium-flow's byte parity.
    read = mcp._plugins.current[0]
    built = (await mcp._plugins.pinned()).build
    assert built.catalogue["t/demo-guide"] is read.catalogue["t/demo-guide"]
    assert built.prompts[0] is read.prompts[0].item and built.agents[0] is read.agents[0].item
    assert read.prompts[0].data == (DEMO / "commands/greet.md").read_bytes()

async def test_a_rewriter_added_later_rebuilds():                     # Review Focus 2
    mcp = served((DEMO, None))
    assert (await listed(mcp))[0] == ["greet"]
    mcp.add_rewriter(lambda site, text: None if site.kind == "command" else text)
    assert (await listed(mcp))[0] == []

async def test_a_build_begun_before_a_change_is_never_stored(monkeypatch):  # Review Focus 2
    mcp = served((DEMO, None))
    plain, changed = type(mcp._plugins)._make, []
    async def changing(self, state, view, key):
        build = await plain(self, state, view, key)
        if not changed:                                   # a rewriter arrives mid-build
            changed.append(1)
            mcp.add_rewriter(lambda site, text: None if site.kind == "command" else text)
        return build
    monkeypatch.setattr(type(mcp._plugins), "_make", changing)
    assert (await listed(mcp))[0] == ["greet"]            # its own request gets it
    assert (await listed(mcp))[0] == []                   # nobody after does

async def test_the_chain_has_an_end_that_runs_last(monkeypatch):      # #28's seam (GW-5)
    mcp = served((DEMO, None))
    def last(site, text):
        return text.replace("skill://", "gw+skill://")
    plain = type(mcp._plugins)._chain
    monkeypatch.setattr(type(mcp._plugins), "_chain",
                        lambda self, key: (*plain(self, key), last))
    async with Client(mcp.server) as client:      # no server rewriter: the end alone rewrites
        index = (await client.read_resource("skill://t/demo-guide/_index.md"))[0].text
    assert "gw+skill://t/demo-guide/SKILL.md" in index
    mcp.add_rewriter(lambda site, text: text.replace("gw+", "early+"))  # added later, runs first
    async with Client(mcp.server) as client:
        entry = (await client.read_resource(ENTRY))[0].text
    assert "gw+skill://demo-guide/references/GUIDE.md" in entry and "early+" not in entry
```

  `read_bytes` is `test_skills.read_bytes`. Move it to `skill_server.py` and import it in both.

- [ ] **Step 2: Run them to make sure they fail.** Run `pytest tests/test_rewriters.py -v`.
  Expected: FAIL with `AttributeError: 'QuickMCP' object has no attribute 'add_rewriter'`.

- [ ] **Step 3: Implement `_rewrite.py`, `parse_prompt`, the raw read and `_make` with a chain.**
  - **The read.** `_read` reads each command and agent file once:
    - `data = path.read_bytes()`, then decodes it as UTF-8, then translates `\r\n` and `\r` to
      `\n`, as `read_text` does;
    - an `OSError` or `UnicodeDecodeError` skips the file with the same reason as today;
    - then `parse_prompt` or `parse_agent`, as today.

    It records `_File`s and `skill_dirs`. `skill_dirs` comes from `_skill_folders`' location,
    relative to the root, with `.` written `""`.
  - **The chain.** `_make` starts with `chain = self._chain(key)`.
  - **`_make` with an empty chain** is Task 2's.
  - **`_make` with a chain** sets `rewritten=True`. For each admitted served plugin, in order, every
    `run` below is `run(chain, site, text)`, and each `Site.skills` is a `MappingProxyType` made
    once per plugin per build:
    - **skills:** `run` over each file `text_of` admits. When no text changed, reuse the skill. Else
      `Skill.from_files` the files, each changed one as UTF-8. A `ValueError` from it, or a `name`
      other than the original's, fails the skill.
    - **commands:** unchanged text reuses `item`. Else `parse_prompt(new, item.name)`. A
      `ValueError` or `yaml.YAMLError` fails it.
    - **agents:** unchanged text reuses `item`. Else
      `parse_agent(new, by_name, prefix, stem=, folders=)`. A `str` result or another name fails it.
    - **indexes:**
      - inside `async with Context(fastmcp=self._server)`, build a throwaway
        `renderer = skills.EntryOnlySkillProvider(catalogue)`, and keep it on the build as
        `_renderer`;
      - for each built skill, each `skills._folders_of(skill.files)` and each of `INDEX_MD` and
        `INDEX_JSON`, get `await skills._index_resource(renderer, uri)` and `run` over its `.text`;
      - store `resource.model_copy(update={"text": new})`, or `None` on failure.
  - **Every failure** logs
    `log.error("plugin %s: %s failed on %s, so %s is not served for view %r: %s", ...)` and leaves
    the item out.
    - The second `%s` is the failing rewriter's `__qualname__`. For a re-parse or rename failure,
      which no one rewriter caused, it is every rewriter in the chain, joined with `", "`.
    - A non-`str` result's reason is `f"returned {type(result).__name__}, not str"`.
  - **`_Skills._get_resource`:**
    - when the pinned build is `rewritten` and `skills._is_index(uri)`, return
      `build.indexes.get(uri)`. `None` reads as missing, and nothing is rendered on read. The
      "index raises" row of `test_a_broken_rewrite_fails_only_its_item` fails if a failed index
      falls back to rendering;
    - else `super()`.

- [ ] **Step 4: Run the tests.** Run `pytest -q && ruff check .`. Expected: all pass, and
  `test_plugins.py`'s PLUG-44 `skipped` test is unchanged.

- [ ] **Step 5: Spec and changelog.**
  - Drop *(proposed)* from PLUG-56 to PLUG-59.
  - PLUG-34 becomes: "An agent's instructions are its body as written, after the server's
    rewriters (PLUG-56); nothing else rewrites them."
  - Add to `CHANGELOG.md`: "`mcp.add_rewriter(fn)` rewrites the text a server serves, with digests
    that match."

- [ ] **Step 6: Commit.** Wiki: `git commit -am "Plugins: rewriters are built (PLUG-56 to
  PLUG-59)"`. Here: `git commit -am "Rewrite served text when a build is made (PLUG-56 to PLUG-59)"`.

---

### Task 4: `to_mcp_form` (PLUG-60)

**Files:**
- Modify: `kubed/mcp/_rewrite.py`, and `kubed/mcp/plugins.py` (`__all__` and the re-export)
- Test: `tests/test_rewriters.py`

**Interfaces:**
- Consumes: `Site` from Task 3, and `Plugin.name` / `Plugin.skills`.
- Produces: `to_mcp_form(site: Site, text: str) -> str` in `_rewrite.py`, re-exported in
  `kubed.mcp.plugins.__all__`.

- [ ] **Step 1: Write the failing tests.**
  - `KIT` is a `Plugin(name="kit", ...)` with `namespace="kit"` and
    `skills=("skill://kit/writing/SKILL.md", "skill://kit/writing-tools/SKILL.md")`.
  - `FOLDERS = {"skills/writing": "skill://kit/writing", "skills/writing-tools": "skill://kit/writing-tools"}`.
  - `site(kind="skill", path="skills/writing/SKILL.md", admitted=(KIT,), skills=FOLDERS)` builds a
    `Site`, imported from `kubed.mcp.plugins`.

```python
@pytest.mark.parametrize(("text", "expected"), [
    ("${CLAUDE_PLUGIN_ROOT}/skills/writing/refs/a.md", "skill://kit/writing/refs/a.md"),
    ("${CLAUDE_PLUGIN_ROOT}/skills/writing-tools/x.md", "skill://kit/writing-tools/x.md"),
    ("${CLAUDE_PLUGIN_ROOT}/skills/writing", "skill://kit/writing"),
    ("${CLAUDE_SKILL_DIR}/refs/a.md", "skill://kit/writing/refs/a.md"),
    ("Use kit:writing.", "Use skill://kit/writing/SKILL.md."),
    ("(kit:writing)", "(skill://kit/writing/SKILL.md)"),
    ("`kit:writing-tools`", "`skill://kit/writing-tools/SKILL.md`"),
])
def test_local_forms_become_addresses(text, expected):
    assert to_mcp_form(site(), text) == expected

@pytest.mark.parametrize("text", [
    "${CLAUDE_PLUGIN_ROOT}", "${CLAUDE_PLUGIN_ROOT}/skills/writing.md",
    "${CLAUDE_PLUGIN_ROOT}/commands/x.md", "/kit:writing", "https://kit:writing",
    "a/kit:writing", "kit:writing.md", "kit:writing/x", "kit:writing:x",
    "${input:topic}", "#tool:x", "kit:missing", "other:writing",
])
def test_what_names_nothing_served_stays_as_written(text):
    assert to_mcp_form(site(), text) == text

def test_the_skill_dir_is_only_a_skills():
    assert to_mcp_form(site(kind="command", path="commands/x.md"), "${CLAUDE_SKILL_DIR}/a") == "${CLAUDE_SKILL_DIR}/a"

def test_a_name_resolves_only_among_the_admitted_the_first_winning():
    other = replace(KIT, namespace="kit2", skills=("skill://kit2/writing/SKILL.md",))
    assert to_mcp_form(site(admitted=()), "kit:writing") == "kit:writing"
    assert to_mcp_form(site(admitted=(other, KIT)), "kit:writing") == "skill://kit2/writing/SKILL.md"

def test_a_skill_at_the_root_takes_every_path():
    solo = site(path="SKILL.md", skills={"": "skill://kit/solo"})
    assert to_mcp_form(solo, "${CLAUDE_PLUGIN_ROOT}/refs/a.md") == "skill://kit/solo/refs/a.md"

async def test_a_server_serves_its_plugin_in_mcp_form(tmp_path):
    root = copy(tmp_path, files={"commands/read.md": "---\ndescription: R.\n---\n"
        "Read ${CLAUDE_PLUGIN_ROOT}/skills/demo-guide/references/GUIDE.md and demo:demo-guide.\n"})
    mcp = served((root, None))
    mcp.add_rewriter(to_mcp_form)
    async with Client(mcp.server) as client:
        rendered = await client.get_prompt("read")
    assert rendered.messages[0].content.text == (
        f"Read {GUIDE} and {ENTRY}.\n")
```

  Check the rendered text's trailing whitespace against `FilePrompt.render` on the plain body,
  and match it.

- [ ] **Step 2: Run them to make sure they fail.** Run
  `pytest tests/test_rewriters.py -v -k "form or written or dir or admitted or root"`. Expected:
  FAIL with `ImportError: cannot import name 'to_mcp_form'`.

- [ ] **Step 3: Implement `to_mcp_form`** in `_rewrite.py`, applying three steps in order.
  1. **Qualified names.** Use this pattern, adapted from kb's `catalogue/names.py`:

     `(?<![\w./:@+~%{$#-])(?P<slash>/)?(?P<plugin>[\w-]+(?:\.[\w-]+)*):(?P<skill>[\w-]+)(?![\w:/~%+@-])(?!\.[\w.~%+@-])`

     - A match with `slash` stays as written.
     - Otherwise it becomes the first `site.admitted` plugin with `name == plugin` that has a URI in
       `skills` whose unquoted segment before `/SKILL.md` is `skill`, as that URI.
     - A match that resolves to nothing stays.
  2. **`${CLAUDE_PLUGIN_ROOT}/<dir>`.** The non-empty keys of `site.skills`, longest first and
     `re.escape`d, each followed by kb's boundary `(?![\w~%+@-])(?!\.[\w.~%+@-])`, become the key's
     URI. When `""` is a key, `${CLAUDE_PLUGIN_ROOT}(?=/)` becomes `site.skills[""]`.
  3. **`${CLAUDE_SKILL_DIR}`**, when `site.kind == "skill"`. It is replaced by plain replacement with
     `site.skills` of the longest key that is `""` or a `/`-prefix of `site.path`.

- [ ] **Step 4: Run the tests.** Run `pytest -q && ruff check .`. Expected: all pass.

- [ ] **Step 5: Spec and changelog.**
  - Drop *(proposed)* from PLUG-60.
  - Add to it: "`${CLAUDE_PLUGIN_ROOT}/<path>` is rewritten when `<path>` is at or below a skill
    folder the plugin serves, the deepest winning, and keeps the rest of the path. A qualified name
    resolves in the first admitted plugin of that manifest name serving the skill, and
    `/<plugin>:<name>`, a command, stays."
  - Add to `CHANGELOG.md`: "`to_mcp_form` rewrites `${CLAUDE_PLUGIN_ROOT}`, `${CLAUDE_SKILL_DIR}`
    and `<plugin>:<skill>` as `skill://` addresses."

- [ ] **Step 6: Commit.** Wiki: `git commit -am "Plugins: to_mcp_form is built (PLUG-60)"`. Here:
  `git commit -am "Rewrite a plugin's local forms as skill:// addresses (PLUG-60)"`.

---

### Task 5: A server's own `file` loader (PLUG-61), and closing the step

**Files:**
- Modify: `kubed/mcp/plugins.py` (`Plugins.__init__` and `add_loader`, 510-532), and
  `kubed/mcp/app.py` (`add_loader`'s docstring)
- Modify: `tests/test_plugins.py` (`test_a_scheme_takes_one_loader`, 315-318)
- Modify: `docs/superpowers/plans/2026-11-24-material-delivery-design.md` (History) and this plan's
  History header

**Interfaces:**
- Consumes: nothing new.
- Produces: `Plugins._replaceable: set[str]`, initially `{"file"}`. `add_loader` replaces a scheme
  in it once, then removes it from the set.

- [ ] **Step 1: Write the failing tests**, replacing `test_a_scheme_takes_one_loader`:

```python
class Recording(LocalLoader):
    def __init__(self): self.asked = []
    def materialise(self, address):
        self.asked.append(address)
        return super().materialise(address)

def test_a_servers_file_loader_replaces_the_local_one():
    mcp, loader = QuickMCP("t"), Recording()
    mcp.add_loader(loader)
    mcp.add_plugin(DEMO)
    assert loader.asked == [str(DEMO)]

def test_a_second_loader_for_a_scheme_is_refused(tmp_path):
    mcp = QuickMCP("t")
    mcp.add_loader(Recording())
    with pytest.raises(ValueError, match=r"a loader for file:// is already registered"):
        mcp.add_loader(LocalLoader())
    mcp.add_loader(Folders(tmp_path))
    with pytest.raises(ValueError, match=r"fixture:// is already registered"):
        mcp.add_loader(Folders(tmp_path))

def test_a_refused_loader_replaces_nothing(tmp_path):
    mcp = QuickMCP("t")
    mcp.add_loader(Folders(tmp_path))
    both = Recording(); both.schemes = ("file", "fixture")
    with pytest.raises(ValueError):
        mcp.add_loader(both)
    mcp.add_plugin(DEMO)
    assert both.asked == []
```

- [ ] **Step 2: Run them to make sure they fail.** Run `pytest tests/test_plugins.py -v -k loader`.
  Expected: `test_a_servers_file_loader_replaces_the_local_one` FAILS with `already registered`.

- [ ] **Step 3: Implement.** A scheme conflicts when it is in `_loaders` and not in
  `_replaceable`. Check every scheme before registering any. After registering, discard each
  registered scheme from `_replaceable`.

- [ ] **Step 4: Run every check.** Run `ruff check .`, then `pytest`, then
  `pip install ".[build]" && python -m build && twine check --strict dist/*`. Expected: ruff
  clean, all pass, and `PASSED` for both dist files.

- [ ] **Step 5: Spec, history and changelog.**
  - Drop *(proposed)* from PLUG-61.
  - PLUG-9's "`LocalLoader` is always registered" becomes "`LocalLoader` is registered for `file`
    until the server adds its own (PLUG-61)".
  - In the design's History header, replace "Nothing else here is built yet." with "Step 2 is
    built (quick-mcp#27): PLUG-50 to PLUG-61."
  - In this plan's History, replace "Nothing in it is built yet." with "Built in #27."
  - Add to `CHANGELOG.md`: "A server's own `file` loader replaces the built-in one."

- [ ] **Step 6: Commit.** Wiki: `git commit -am "Plugins: a server's file loader is built
  (PLUG-61); step 2 built"`. Here: `git commit -am "Let a server replace the file loader
  (PLUG-61)"`.
