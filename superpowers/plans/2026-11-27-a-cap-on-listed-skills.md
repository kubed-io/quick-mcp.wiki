# A cap on listed skills, 100 by default, set per request Implementation Plan

> **History.** Written 2026-11-27 for #81 (quick-mcp#88, part of epic #83). What it changes is in
> the living spec: [delivery](../specs/delivery.md) DLV-2, DLV-4, DLV-8, DLV-11, DLV-12 and DLV-16
> change and DLV-17 is new; [skills](../specs/skills.md) SKL-23 and
> [components](../specs/components.md) CMP-4 gain a line each. All of this is in Task 5.

> **For agentic workers:** REQUIRED SUB-SKILL: Use skill://superpowers/subagent-driven-development/SKILL.md (recommended) or skill://superpowers/executing-plans/SKILL.md to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** A fourth delivery input, `X-MCP-Max`, caps how many skills `skills/list` and
`resources/list` show: 100 by default, `all` for no cap. Which skills survive is a stated rule.
An instructions fn learns how many skills were listed and how many were cut.

**Architecture:** The input is one more `_Input` on the existing walk, so the levels, warnings and
header names come for free. The cut sits where FastMCP 4.2.6 merges every skill source, before it
pages, in kubed's `SkillsExtension`, which already subclasses FastMCP's. One pure function,
`skills._capped`, decides what is kept and the counts. `skills/list`, `resources/list` and the
handshake all read its answer, so the three never drift.

**Tech Stack:** Python 3.11+, FastMCP 4.2.x (`fastmcp>=4.2,<5`, 4.2.6 today), pytest, ruff.

**Spec:** There is no separate design file: this plan is the record. #81's notes are the brief, with
the parent's answers (05:04 UTC) and Dr K's two asks relayed from mcp-kb#114 (05:30 UTC). The
parent approved them on 2026-11-27 (`spec approved`). No draft spec was on the branch. The
contract is the DLV text Task 5 writes.

## The design this settles

1. **The input.**
   - **Names:** header `X-MCP-Max`, and `<Prefix>-Max` under a `header_prefix` (DLV-16). Query
     `max`. Config `delivery.max`, from `DELIVERY_MAX` or `--delivery-max`.
   - **Values:** a whole number of 1 or more, or `all` (any case) for no cap. Spaces around the
     value are ignored. `0`, negatives, `+5`, `1.5`, non-ASCII digits and words are not taken. They
     fall through with one warning (DLV-5), whose rule reads `it is a whole number of 1 or more, or
     all for no cap`. An empty value is no value. The default is `100`.
   - **Where it is read:** at every DLV-3 level, `delivery_default` and the config included. It
     adds no known-client row (that is #80's).
2. **What it carries.**
   - `Resolved.max: int | None = 100`, where None means no cap.
   - `Resolved.skills: SkillCount | None = None`.
   - `SkillCount` is a new public frozen dataclass in `kubed.mcp.delivery.__all__`, with
     `listed: int` and `cut: int`.
   - The DLV-12 echo gains `"max"`: the number, or `"all"`, never null. The counts are not echoed.
   - The `Delivery` Protocol and `_Partial` gain `max`. `Delivery.max` is `int | str | None`.
   - `DeliverySettings.max` is `str | int | None`, so YAML `max: 150` and `DELIVERY_MAX=150` both
     load.
   - `_raw` turns an `int` that is not a `bool` into its string, for `Max` alone. A `bool` is of
     no type `max` takes: it is warned once as such and falls through.
3. **Where the cut goes (FastMCP 4.2.6, read at the tag).** `skills/list` is
   `fastmcp.skills.extension.SkillsExtension._handle_list`. It calls `self._list_entries(context)`
   and then `paginate_request(entries, cursor, server._list_page_size)`. `_list_entries` gathers
   every source's `_list_skill_entries(context)`, drops any URI that two sources claim, and sorts
   the rest by URI.
   - kubed's `SkillsExtension` overrides `_list_entries` to return FastMCP's list with the cap
     applied. The cut therefore sees every source, the plugin layer's `_Skills`, each
     `skills.serve` catalogue and anything mounted, and it runs before paging.
   - The handler, the sorting and the paging stay FastMCP's. SKL-23 and SKL-28 hold.
   - `context` is unused by every 4.2.6 source body. Visibility is `_is_served`, read through
     `get_context()`.
   - The handshake and `resources/list` reach the server's extension through
     `FastMCP._extensions`, which in 4.2.6 is a `dict[str, ServerExtension]` keyed by identifier.
     It is read in one helper, `skills._listing_of`, as `_answered_elsewhere` reads
     `_extension_methods`. If either private moves in an upgrade, Tasks 2 to 4's tests fail.
4. **Which skills survive (DLV-17, the order rule).**
   - A provider says its skills may be cut by answering `_cut_order()` with its `SKILL.md` URIs,
     in the order the cap keeps them. Only the plugin layer's `_Skills` answers it. Every other
     source, so every `skills.serve` catalogue, answers None and is never cut.
   - `_Skills`' order is its build's `entries`: plugins in the order added (PLUG-4), each
     plugin's skills in the order read. That is each skills folder in turn, and in each folder
     its skills in name order (`_skill_folders`' `sorted(found)`, PLUG-19), kept by `_make`'s
     `catalogue` and `_rows`.
   - `room = max − own`, never below 0, where `own` is the number of the server's own skills in
     the request's merged `skills/list`.
   - A listing keeps the first `room` plugin skills it would show, by that order, and shows what
     it keeps in its own order: `skills/list` sorted by URI.
   - So when the server's own skills alone reach the cap, all of them are listed and no plugin
     skill is.
5. **`resources/list`.** `_Skills._list_resources` keeps `build.entries[:room]`. Under `mcp`
   that is the same set `skills/list` keeps.
   - Prompt and agent rows are never counted or cut. Nor are `prompts/list` and `agents/list`.
   - `list_resources` (DLV-6) returns `resources/list`'s rows, so it is cut too.
   - Under `extension`, `resources/list` lists no skill by preset.
   - Under `local`, `skills/list` lists no plugin skill, so nothing is cut there and `cut` is 0.
     With `X-MCP-Listed: skills`, `resources/list` still keeps `room` plugin rows, so it can show
     skills that `skills/list` does not. DLV-17 says so.
   - With no cap, or a build with no skill, there is nothing to count.
6. **The count (`Resolved.skills`).** `_Describe` fills it on `initialize` and `server/discover`,
   only when the server has an instructions fn, the one reader.
   - It runs `skills._listing_of(server)` for the request and passes
     `dataclasses.replace(resolved, skills=listing.count)` to `fn`.
   - Off the handshake it is None, and so it is on a server with no kubed Skills extension.
   - A count that raises is logged at error and leaves it None.
   - It is not an input: it needs the request's build, which does not exist while the inputs
     are resolved. DLV-13 is unchanged.
   - Counting pins the handshake, so a view that raises now fails a server's handshake when that
     server has an instructions fn, as PLUG-53 fails any request. A server without one never pins
     there.
   - `listed` is what the request's `skills/list` shows, own skills included. `cut` is the
     plugin skills the cap left out of it.
   - mcp-kb's use is `if delivery.skills and delivery.skills.cut:`, then its own sentence.
7. **Still served past the cap (DLV-10):** `skills/get`, `resources/read`, a skill's
   `_index.md` / `_index.json`, its `_manifest`, and `resources/directory/read`.

## Global Constraints

- Replace no FastMCP handler. Override `_list_entries` on kubed's `SkillsExtension` alone, and read
  `FastMCP._extensions` only in `skills._listing_of`. If a step seems to need more of FastMCP's
  privates, stop and raise it with Dr K on the PR.
- Public names added: `kubed.mcp.delivery.SkillCount`, `Resolved.max`, `Resolved.skills`,
  `Delivery.max` and `DeliverySettings.max`. Nothing is renamed or removed. Everything else is
  private (`_`).
- `kubed/` has no `__init__.py`. Do not add one.
- Tests are pytest with no network, in the new `tests/test_skill_cap.py` with
  `pytestmark = pytest.mark.unit`. Every handshake and listing test runs in both eras,
  `MODES = ["legacy", "auto"]`.
- `tests/test_sep_2640.py` keeps passing unchanged. Its servers hold fewer than 100 skills.
- Checks, as CI runs them: `pytest` (test.yml, on 3.11 and 3.14 for a pull request) and
  `ruff check .` (lint.yml). Every task ends with both passing.
- The wiki (`docs/`) is its own repository. Commit there on the wiki branch `issue-81`, then commit
  the `docs` pointer here. Never push the wiki's `master`.
- CHANGELOG: edit only `[Unreleased]`, with no version heading, and add one `### Added` line. The
  epic sets the release (minor); this PR sets no release label.

## Review Focus

1. **A page boundary across the cap.** With `list_page_size=7` and a cap of 100, the last page of
   both `skills/list` and `resources/list` is short and has no `nextCursor`, and the pages join to
   exactly the kept 100. Pinned in Tasks 2 and 3 by `test_the_order_holds_on_every_call_and_page`
   and `test_resources_list_cuts_at_the_same_places`.
2. **Behind a gateway prefix (`kb+`).** The cut keeps the same skills, and `resources/list`'s rows
   still match `skills/list`'s. Pinned in Task 3 by `test_a_prefixed_listing_is_cut_alike`.
3. **The config as YAML and as env.** `max: 150` loads as an int, `DELIVERY_MAX=150` as a string,
   and both cap at 150. A `delivery_default` answering `max=True` falls through with one warning.
   Pinned in Task 1 by `test_the_config_cap_loads_from_yaml_and_env` and
   `test_a_bool_cap_falls_through`.
4. **A view that raises, on a server with an instructions fn.** The handshake now pins, so it
   fails with the view's error (PLUG-53). Without an fn it still succeeds. Pinned in Task 4 by
   `test_a_failing_view_fails_only_a_counted_handshake`.
5. **`X-MCP-Listed: none` under `mcp`.** `resources/list` shows no skill row, while `skills/list`
   is still capped and `Resolved.skills` still counts it. Pinned in Task 4 by
   `test_the_count_follows_skills_list_not_resources_list`.

---

### Task 1: The `Max` input

**Files:**
- Modify: `kubed/mcp/delivery.py`: `__all__` (L40), `Delivery` (L82–91), `_Partial` (L98–104),
  `_INPUTS` (L177–225), `_raw` (L291–298), `Resolved` (L232–246), `_echo` (L253–260) and
  `_Resolver.resolve` (L504–510).
- Modify: `kubed/mcp/_builtins.py`: `DeliverySettings` (L74–99).
- Create: `tests/test_skill_cap.py`
- Modify: `tests/test_handshake.py` (`test_the_echo`, `test_the_echo_with_nothing_sent_is_the_built_ins`:
  each dict gains `"max": 100`) and `tests/test_components.py` (the item table at L86–88 gains
  `("delivery.max", "DELIVERY_MAX", "--delivery-max")`).

**Interfaces:**
- Produces, in `kubed/mcp/delivery.py`:
  - `@dataclass(frozen=True) class SkillCount: listed: int; cut: int`, in `__all__`.
  - `Resolved.max: int | None = 100` and `Resolved.skills: SkillCount | None = None`, after
    `extensions`.
  - `_take_max(raw: str) -> int | None`.
  - `Delivery.max` (property, `int | str | None`) and `_Partial.max: str | None = None`.
- Produces, in `kubed/mcp/_builtins.py`: `DeliverySettings.max: str | int | None`.
- Produces, in `tests/test_skill_cap.py`, for later tasks: `MODES`, `META = "io.kubed/delivery"`,
  `result(client)` (the handshake result, as `test_handshake.result`), and
  `server(delivery=None, header_prefix=None) -> QuickMCP`, a server `t` with a tool `cap` that
  returns `{"max": _resolved().max}` (passing `delivery` as `config={"delivery": delivery}`, as
  `test_delivery_inputs.server` does), plus `async def cap(client) -> int | None`.

- [ ] **Step 1: Run the full suite first**

Run: `pytest`
Expected: all pass. Record any failure that predates this change, and don't fix it here.

- [ ] **Step 2: Write the failing tests**

```python
@pytest.mark.parametrize(
    ("options", "sent", "expected"),
    [
        ({}, {}, 100),
        ({}, {"headers": {"X-MCP-Max": "150"}}, 150),
        ({"header_prefix": "Kb"}, {"headers": {"Kb-Max": "5", "X-MCP-Max": "150"}}, 5),
        ({}, {"params": {"max": "150"}}, 150),
        ({"delivery": DeliverySettings(max=150)}, {}, 150),
        ({"delivery": DeliverySettings(max="150")}, {"params": {"max": "5"}}, 5),
        ({}, {"headers": {"X-MCP-Max": " ALL "}}, None),
        ({}, {"headers": {"X-MCP-Max": "007"}}, 7),
    ],
)
async def test_the_cap_resolves_at_every_level(options, sent, expected):
    async with over_http(server(**options), **sent) as client:
        assert await cap(client) == expected


@pytest.mark.parametrize("answer", [_Partial(max="5"), SimpleNamespace(max=5)])
async def test_delivery_default_sets_the_cap(answer):
    mcp = server()
    mcp.delivery_default(lambda client: answer)
    async with over_http(mcp) as client:
        assert await cap(client) == 5


@pytest.mark.parametrize("raw", ["0", "-1", "+5", "1.5", "ten", "１２", "all of them"])
async def test_an_untaken_cap_falls_through(raw, caplog):
    with caplog.at_level(logging.WARNING, logger="kubed.mcp.delivery"):
        async with over_http(
            server(), headers={"X-MCP-Max": raw}, params={"max": "7"}
        ) as client:
            assert await cap(client) == 7
    (record,) = warnings(caplog)
    assert record.getMessage() == (
        f"header X-MCP-Max {raw!r} is ignored, and the next source answers: "
        "it is a whole number of 1 or more, or all for no cap"
    )


async def test_an_untaken_config_cap_warns_once_at_build(caplog):
    with caplog.at_level(logging.WARNING, logger="kubed.mcp.delivery"):
        mcp = server(DeliverySettings(max="0"))
        async with Client(mcp.server) as client:
            assert await cap(client) == 100
    (record,) = warnings(caplog)
    assert record.getMessage().startswith("config delivery.max '0' is ignored")


async def test_a_bool_cap_falls_through(caplog):  # Review Focus 3
    mcp = server()
    mcp.delivery_default(lambda client: SimpleNamespace(max=True))
    with caplog.at_level(logging.WARNING, logger="kubed.mcp.delivery"):
        async with over_http(mcp) as client:
            assert await cap(client) == 100
    (record,) = warnings(caplog)
    assert record.getMessage().startswith("delivery_default max 'True' is ignored")


async def test_the_config_cap_loads_from_yaml_and_env(tmp_path):  # Review Focus 3
    (tmp_path / "c.yaml").write_text("delivery:\n  max: 150\n")
    from_yaml = QuickMCP("t", environ={"CONFIG_FILE": str(tmp_path / "c.yaml")})
    from_env = QuickMCP("t", environ={"DELIVERY_MAX": "150"})
    assert from_yaml.config.delivery.max == 150
    assert from_env.config.delivery.max == "150"
    for mcp in (from_yaml, from_env):
        assert mcp._resolver.resolve(None).max == 150


@pytest.mark.parametrize("mode", MODES)
@pytest.mark.parametrize(("sent", "echoed"), [({}, 100), ({"X-MCP-Max": "all"}, "all"), ({"X-MCP-Max": "150"}, 150)])
async def test_the_echo_carries_the_cap(mode, sent, echoed):  # DLV-12
    async with over_http(QuickMCP("t"), mode=mode, headers=sent) as client:
        assert result(client).meta[META] == {
            "resources": "on", "listed": ["skills"], "via": "mcp", "prefix": None, "max": echoed,
        }
```

`warnings` is `test_delivery_inputs.warnings`. Import `_Partial` and `_resolved` from
`kubed.mcp.delivery`, and `DeliverySettings` and `QuickMCP` from `kubed.mcp`. The file is named by
`CONFIG_FILE`, which the loader reserves (`_config._RESERVED`).

- [ ] **Step 3: Run them to see them fail**

Run: `pytest tests/test_skill_cap.py tests/test_handshake.py tests/test_components.py -v`
Expected: FAIL. `DeliverySettings` has no `max`, `_Partial` takes no `max`, and the echo has no
`"max"`.

- [ ] **Step 4: Implement**

- `_take_max`: strip. `all` in any case gives None. ASCII decimal digits whose `int` is 1 or more
  give that int. Anything else raises `ValueError(raw)`. An `int()` past Python's digit limit
  raises `ValueError` too, which is right.
- Append the input after `Via`:
  `_Input("Max", "max", "max", _take_max, "it is a whole number of 1 or more, or all for no cap", 100, blank=False, plus=False)`.
- `_raw`: for `entry.name == "Max"`, an `int` that is not a `bool` gives `str(value)`.
- `resolve()` passes `max=walk("Max")`.
- `_echo` adds `"max": "all" if r.max is None else r.max`, after `prefix`.
- `Resolved`'s docstring names both new fields: `max`, the cap, None for none (DLV-17); and
  `skills`, filled on the handshake for an instructions fn (DLV-11).
- `DeliverySettings.max`:
  `Field(None, doc="How many skills a listing shows, a whole number or all for no cap; it counts skills only.", env="DELIVERY_MAX", arg="--delivery-max")`.
  The class docstring becomes "Each is a lax string, and `max` may be a whole number too, …".

- [ ] **Step 5: Run the tests and the checks**

Run: `pytest tests/test_skill_cap.py tests/test_handshake.py tests/test_components.py tests/test_delivery_inputs.py tests/test_client_defaults.py -v`
Expected: all PASS.

Run: `pytest`, then `ruff check .`
Expected: all pass, and ruff reports no errors.

- [ ] **Step 6: Commit**

```bash
git add kubed/mcp/delivery.py kubed/mcp/_builtins.py tests/test_skill_cap.py tests/test_handshake.py tests/test_components.py
git commit -m "feat(delivery): X-MCP-Max, a cap on listed skills, 100 by default"
```

### Task 2: `skills/list` is cut by the rule

**Files:**
- Modify: `kubed/mcp/skills.py`: import `SkillCount` and `_resolved` from `.delivery`. Add
  `_Listing` and `_capped` after `_entries` (~L570). Add `EntryOnlySkillProvider._cut_order`
  (~L606), and `SkillsExtension.listing` and `_list_entries` (~L702).
- Modify: `kubed/mcp/plugins.py`: `_Skills._cut_order` (~L637).
- Modify: `tests/test_skill_cap.py`

**Interfaces:**
- Consumes: Task 1's `SkillCount`, `Resolved.max`, `server`, `MODES`.
- Produces, in `kubed/mcp/skills.py`:
  - `@dataclass(frozen=True) class _Listing: entries: tuple[Any, ...]; room: int | None; count: SkillCount`.
    `entries` is what `skills/list` shows, in FastMCP's order. `room` is how many plugin skills a
    listing keeps, None for all.
  - `_capped(listing: Sequence[Any], ranked: Sequence[str], cap: int | None) -> _Listing`.
  - `async def EntryOnlySkillProvider._cut_order(self) -> Sequence[str] | None`, which answers
    None.
  - `async def SkillsExtension.listing(self, context: Any) -> _Listing`.
- Produces, in `kubed/mcp/plugins.py`: `async def _Skills._cut_order(self) -> tuple[str, ...]`.
- Produces, in `tests/test_skill_cap.py`:
  - `plugin(tmp_path, name: str, count: int) -> Path`, a plugin folder `name` holding skills
    `f"{name}-{i:03}"` for `i` in `range(count)`, each `plugin_server.skill(...)`;
  - `capped(tmp_path, *plugins: tuple[str, int], own: int = 0, **options) -> QuickMCP`, a server
    `t` passing `options` to `QuickMCP`. If `own` is set, it first serves its own catalogue of
    `own-{i:03}` (`serve(mcp.server, [Skill.from_files(...)])`), then adds each plugin in the order
    given, under the namespace `name`;
  - `async def listing(client) -> list[str]`, every `skills/list` entry URI, following
    `nextCursor`;
  - `def uris(name: str, numbers: Iterable[int]) -> list[str]`, the
    `skill://{name}/{name}-{i:03}/SKILL.md` URIs, and `own(numbers)`, the
    `skill://own-{i:03}/SKILL.md` ones.

- [ ] **Step 1: Write the failing tests**

```python
@pytest.mark.parametrize(
    ("own", "theirs", "ranked", "cap", "kept", "room", "count"),
    [
        (0, 3, ["p1", "p0", "p2"], 1, ["p1"], 1, (1, 2)),   # the rank, not the URI, decides
        (2, 3, ["p0", "p1", "p2"], 3, ["o0", "o1", "p0"], 1, (3, 2)),
        (3, 3, ["p0", "p1", "p2"], 2, ["o0", "o1", "o2"], 0, (3, 3)),
        (1, 3, ["p0", "p1", "p2"], None, ["o0", "p0", "p1", "p2"], None, (4, 0)),
        (0, 2, ["p0", "p1"], 150, ["p0", "p1"], 150, (2, 0)),
    ],
)
def test_capped(own, theirs, ranked, cap, kept, room, count):
    entries = [SimpleNamespace(uri=f"o{i}") for i in range(own)]
    entries += [SimpleNamespace(uri=f"p{i}") for i in range(theirs)]
    got = skills._capped(sorted(entries, key=lambda e: e.uri), ranked, cap)
    assert [e.uri for e in got.entries] == sorted(kept)
    assert (got.room, (got.count.listed, got.count.cut)) == (room, count)


@pytest.mark.parametrize("mode", MODES)
async def test_the_default_lists_100_of_101(tmp_path, mode):
    async with Client(capped(tmp_path, ("a", 101)).server, mode=mode) as client:
        assert await listing(client) == uris("a", range(100))


@pytest.mark.parametrize(
    ("options", "sent", "count"),
    [
        ({}, {"headers": {"X-MCP-Max": "150"}}, 150),
        ({}, {"params": {"max": "5"}}, 5),
        ({"header_prefix": "Kb"}, {"headers": {"Kb-Max": "5"}}, 5),
        ({"config": {"delivery": {"max": 150}}}, {}, 150),
        ({}, {"headers": {"X-MCP-Max": "all"}}, 160),
    ],
)
async def test_the_cap_is_set_per_request(tmp_path, options, sent, count):
    async with over_http(capped(tmp_path, ("a", 160), **options), **sent) as client:
        assert await listing(client) == uris("a", range(count))


async def test_delivery_default_caps_the_listing(tmp_path):
    mcp = capped(tmp_path, ("a", 160))
    mcp.delivery_default(lambda client: _Partial(max="5"))
    async with over_http(mcp) as client:
        assert await listing(client) == uris("a", range(5))


@pytest.mark.parametrize("mode", MODES)
async def test_the_order_holds_on_every_call_and_page(tmp_path, mode):  # Review Focus 1
    mcp = capped(tmp_path, ("a", 60), ("b", 60), list_page_size=7)
    async with Client(mcp.server, mode=mode) as client:
        seen = [await listing(client) for _ in range(3)]
        pages = await page_sizes(client, "skills/list", "skills")
    assert seen == [uris("a", range(60)) + uris("b", range(40))] * 3
    assert pages == [7] * 14 + [2]


async def test_the_order_plugins_are_added_in_chooses_who_survives(tmp_path):
    mcp = capped(tmp_path, ("b", 60), ("a", 60))
    async with Client(mcp.server) as client:
        assert await listing(client) == uris("a", range(40)) + uris("b", range(60))


@pytest.mark.parametrize(
    ("mine", "kept_theirs"), [(3, 97), (100, 0), (105, 0)]
)
async def test_the_servers_own_skills_are_never_cut(tmp_path, mine, kept_theirs):
    async with Client(capped(tmp_path, ("a", 101), own=mine).server) as client:
        assert await listing(client) == uris("a", range(kept_theirs)) + own(range(mine))


@pytest.mark.parametrize("via", ["mcp", "extension"])
async def test_extension_mode_is_cut_alike(tmp_path, via):
    async with over_http(capped(tmp_path, ("a", 101)), headers={"X-MCP-Via": via}) as client:
        assert await listing(client) == uris("a", range(100))


async def test_a_cut_skill_is_still_served(tmp_path):  # DLV-10
    root = "skill://a/a-100"
    async with Client(capped(tmp_path, ("a", 101)).server) as client:
        assert f"{root}/SKILL.md" not in await listing(client)
        got = await request(client, "skills/get", uri=f"{root}/SKILL.md")
        assert got["skill"]["uri"] == f"{root}/SKILL.md"
        for tail in ("SKILL.md", "_manifest", "_index.md", "_index.json"):
            assert await client.read_resource(f"{root}/{tail}")
        assert (await read_directory(client, uri=root))["resources"]
```

`page_sizes(client, method, key) -> list[int]` is a helper in the module: the length of each
page's `key` list, following `nextCursor`. It serves `resources/list` (`"resources"`) in Task 3,
counting only `skill://` rows there. Import `skills` from `kubed.mcp`, `Skill` and `serve` from
`kubed.mcp.skills`, `request` and `read_directory` from `skill_server`, `skill` and `write` from
`plugin_server`, and `over_http` from `gateway_server`.

- [ ] **Step 2: Run them to see them fail**

Run: `pytest tests/test_skill_cap.py -v`
Expected: `test_capped` FAILS with `AttributeError: _capped`, and the listing tests FAIL on 101 or
more entries listed.

- [ ] **Step 3: Implement**

`_capped` is the rule (DLV-17), as an algorithm:

```python
def _capped(listing, ranked, cap):
    rank = {uri: i for i, uri in enumerate(ranked)}
    own = sum(1 for e in listing if e.uri not in rank)
    room = None if cap is None else max(0, cap - own)
    theirs = sorted((e for e in listing if e.uri in rank), key=lambda e: rank[e.uri])
    kept = {e.uri for e in theirs[:room]}
    entries = tuple(e for e in listing if e.uri not in rank or e.uri in kept)
    return _Listing(entries, room, SkillCount(len(entries), len(listing) - len(entries)))
```

- `EntryOnlySkillProvider._cut_order` returns None. Its docstring says: "A server's own catalogue
  is never cut (DLV-17); the plugin layer's provider answers its order."
- `SkillsExtension.listing(context)` takes FastMCP's merged list, `await super()._list_entries(context)`.
  It concatenates `await p._cut_order()` over `self.server.providers` that are
  `EntryOnlySkillProvider` and answer a sequence, and returns
  `_capped(merged, ranked, _resolved().max)`.
- `SkillsExtension._list_entries(context)` returns `list((await self.listing(context)).entries)`.
  Its docstring names FastMCP 4.2.6's `_handle_list`, which calls this before it pages, and says
  that is why the cap is across the whole listing.
- `_Skills._cut_order()` returns
  `tuple(str(row.uri) for row in (await self._plugins.pinned()).build.entries)`. It is not gated
  by `via` or `listed`, so `resources/list` gets the same order under `local` (Task 3).

- [ ] **Step 4: Run the tests and the checks**

Run: `pytest tests/test_skill_cap.py tests/test_sep_2640.py tests/test_skills.py tests/test_via.py tests/test_plugin_views.py -v`
Expected: all PASS.

Run: `pytest`, then `ruff check .`
Expected: all pass, and ruff reports no errors.

- [ ] **Step 5: Commit**

```bash
git add kubed/mcp/skills.py kubed/mcp/plugins.py tests/test_skill_cap.py
git commit -m "feat(skills): skills/list keeps the first skills the cap allows, by a stated order"
```

### Task 3: `resources/list` is cut at the same places

**Files:**
- Modify: `kubed/mcp/skills.py`: add `_listing_of` after `_served_children` (~L716).
- Modify: `kubed/mcp/plugins.py`: `_Skills._list_resources` (L629–635).
- Modify: `tests/test_skill_cap.py`

**Interfaces:**
- Consumes: Task 2's `_Listing`, `SkillsExtension.listing`, `_Skills._cut_order`, `capped`,
  `listing`, `uris`, `own` and `page_sizes`.
- Produces, in `kubed/mcp/skills.py`:
  `async def _listing_of(server: FastMCP) -> _Listing | None`. It finds the server's registered
  kubed `SkillsExtension` and returns its `listing(None)`. If FastMCP has no context open, it runs
  inside `Context(fastmcp=server)`, as `_served_children` does. It gives None when the server's
  extension under `SkillsExtension.identifier` is not kubed's, or there is none.
- Produces, in `tests/test_skill_cap.py`: `async def rows(client) -> list[str]`, every
  `resources/list` row URI holding `skill://` (so a prefixed one too), in the order sent,
  following `nextCursor`. `page_sizes(client, "resources/list", "resources")` counts the same rows.

- [ ] **Step 1: Write the failing tests**

```python
@pytest.mark.parametrize("mode", MODES)
async def test_resources_list_cuts_at_the_same_places(tmp_path, mode):  # Review Focus 1
    mcp = capped(tmp_path, ("a", 60), ("b", 60), own=3, list_page_size=7)
    async with Client(mcp.server, mode=mode) as client:
        listed = await listing(client)
        shown = await rows(client)
        pages = await page_sizes(client, "resources/list", "resources")
    assert listed == uris("a", range(60)) + uris("b", range(37)) + own(range(3))
    assert sorted(shown) == listed
    assert pages == [7] * 14 + [2]


async def test_a_prefixed_listing_is_cut_alike(tmp_path):  # Review Focus 2
    async with over_http(capped(tmp_path, ("a", 101)), header="kb+") as client:
        listed = await listing(client)
        shown = await rows(client)
    assert listed == uris("a", range(100))
    assert sorted(u.removeprefix("kb+") for u in shown) == listed


async def test_prompt_and_agent_rows_are_never_cut(tmp_path):
    root = plugin(tmp_path, "a", 101)
    write(root, {f"commands/c{i}.md": command_md() for i in range(3)})
    write(root, {f"agents/g{i}.md": agent_md(f"g{i}") for i in range(3)})
    mcp = QuickMCP("t")
    mcp.add_plugin(root, namespace="a")
    headers = {"X-MCP-Max": "5", "X-MCP-Listed": "skills,prompts,agents"}
    async with over_http(mcp, headers=headers) as client:
        everything = [str(r.uri) for r in await client.list_resources()]
        prompts = await client.list_prompts()
        agents = (await request(client, "agents/list"))["agents"]
    assert len([u for u in everything if u.startswith("skill://")]) == 5
    assert len([u for u in everything if u.startswith("prompts://")]) == 3
    assert len([u for u in everything if u.startswith("agents://")]) == 3
    assert (len(prompts), len(agents)) == (3, 3)


async def test_list_resources_is_cut(tmp_path):  # DLV-6
    async with over_http(capped(tmp_path, ("a", 101)), headers={"X-MCP-Resources": "off"}) as client:
        found = json.loads((await client.call_tool("list_resources", {})).content[0].text)
    assert len([r for r in found["resources"] if r["uri"].startswith("skill://")]) == 100


async def test_local_listing_skills_keeps_the_same_room(tmp_path):
    headers = {"X-MCP-Via": "local", "X-MCP-Listed": "skills"}
    async with over_http(capped(tmp_path, ("a", 101), own=3), headers=headers) as client:
        assert await listing(client) == own(range(3))
        assert sorted(await rows(client)) == uris("a", range(97)) + own(range(3))


async def test_no_cap_lists_every_row(tmp_path):
    async with over_http(capped(tmp_path, ("a", 101)), headers={"X-MCP-Max": "all"}) as client:
        assert sorted(await rows(client)) == uris("a", range(101))
```

Import `json`, and `agent_md` and `command_md` from `plugin_server`.

- [ ] **Step 2: Run them to see them fail**

Run: `pytest tests/test_skill_cap.py -k "rows or resources or prompt or local or cap_lists" -v`
Expected: FAIL. `resources/list` shows all 101 or more skill rows.

- [ ] **Step 3: Implement**

- `_listing_of(server)`: take `server._extensions.get(SkillsExtension.identifier)`, which is
  FastMCP 4.2.6's `dict[str, ServerExtension]`. Its docstring says it is read here alone, as
  `_answered_elsewhere` reads `_extension_methods`. If what it finds is not kubed's
  `SkillsExtension`, return None. Otherwise return `await extension.listing(None)`, inside
  `Context(fastmcp=server)` when `fastmcp.server.dependencies.get_context()` raises
  `RuntimeError`. FastMCP's 4.2.6 sources ignore the `context` argument (their visibility check
  reads `get_context()`).
- `_Skills._list_resources`: after the `listed` gate, take `rows = build.entries`. If
  `_resolved().max` is None or `rows` is empty, return them all. Otherwise
  `listing = await skills._listing_of(self._plugins._server)` and return
  `list(rows[: None if listing is None else listing.room])`. Update the comment: the rows are the
  build's, and the cap keeps the first `room` of them in the build's order (DLV-17).

- [ ] **Step 4: Run the tests and the checks**

Run: `pytest tests/test_skill_cap.py tests/test_listing_once.py tests/test_listed.py tests/test_resource_tools.py tests/test_gateway_addresses.py -v`
Expected: all PASS. `test_listing_builds_no_row` still counts one row made per build: the
listing does not call `skills._file_resource`.

Run: `pytest`, then `ruff check .`
Expected: all pass, and ruff reports no errors.

- [ ] **Step 5: Commit**

```bash
git add kubed/mcp/skills.py kubed/mcp/plugins.py tests/test_skill_cap.py
git commit -m "feat(plugins): resources/list keeps the same skills the cap keeps"
```

### Task 4: The handshake counts the listing for `instructions`

**Files:**
- Modify: `kubed/mcp/_handshake.py`: `_Describe` (L26–44) and `_describe` (L70–86); add
  `_counted`.
- Modify: `kubed/mcp/app.py`: L332, `_Describe(lambda: self._instructions, self.server)`.
- Modify: `tests/test_skill_cap.py`

**Interfaces:**
- Consumes: Task 1's `SkillCount` and `Resolved.skills`, Task 3's `skills._listing_of`, and the
  tests' `capped`, `server`, `cap` and `result`.
- Produces, in `kubed/mcp/_handshake.py`:
  - `_Describe.__init__(self, instructions: Callable[[], Instructions | None], server: FastMCP)`;
  - `async def _counted(server: FastMCP, fn: Instructions | None) -> Resolved`;
  - `_describe(result: Any, fn: Instructions | None, resolved: Resolved) -> None`.

- [ ] **Step 1: Write the failing tests**

```python
def seen_by(mcp: QuickMCP) -> list[Resolved]:
    got: list[Resolved] = []
    mcp.instructions(lambda d: got.append(d) or ("cut" if d.skills and d.skills.cut else "whole"))
    return got


@pytest.mark.parametrize("mode", MODES)
@pytest.mark.parametrize(
    ("mine", "headers", "max_", "count"),
    [
        (0, {}, 100, (100, 1)),
        (3, {}, 100, (100, 4)),
        (0, {"X-MCP-Max": "all"}, None, (101, 0)),
        (3, {"X-MCP-Via": "local"}, 100, (3, 0)),
        (5, {"X-MCP-Max": "3"}, 3, (5, 101)),
    ],
)
async def test_instructions_see_the_cap_and_the_count(tmp_path, mode, mine, headers, max_, count):
    mcp = capped(tmp_path, ("a", 101), own=mine)
    got = seen_by(mcp)
    async with over_http(mcp, mode=mode, headers=headers) as client:
        text = result(client).instructions
        listed = await listing(client)
    (delivery,) = got
    assert delivery.max == max_
    assert delivery.skills == SkillCount(*count)
    assert delivery.skills.listed == len(listed)
    assert text == ("cut" if count[1] else "whole")


@pytest.mark.parametrize("mode", MODES)
async def test_the_count_follows_skills_list_not_resources_list(tmp_path, mode):  # Review Focus 5
    mcp = capped(tmp_path, ("a", 101))
    got = seen_by(mcp)
    async with over_http(mcp, mode=mode, headers={"X-MCP-Listed": "none"}) as client:
        assert await rows(client) == []
        assert len(await listing(client)) == 100
    assert got[0].skills == SkillCount(100, 1)


async def test_skills_is_none_off_the_handshake(tmp_path):
    mcp = capped(tmp_path, ("a", 101))
    seen_by(mcp)
    mcp.tool(lambda: {"skills": _resolved().skills}, name="count")
    async with over_http(mcp) as client:
        assert (await client.call_tool("count", {})).data == {"skills": None}


@pytest.mark.parametrize("mode", MODES)
async def test_a_server_with_no_skill_counts_none(mode):
    mcp = QuickMCP("t")
    got = seen_by(mcp)
    async with over_http(mcp, mode=mode):
        pass
    assert got[0].skills is None


@pytest.mark.parametrize("mode", MODES)
async def test_the_count_is_not_echoed(tmp_path, mode):
    mcp = capped(tmp_path, ("a", 101))
    seen_by(mcp)
    async with over_http(mcp, mode=mode) as client:
        assert set(result(client).meta[META]) == {"resources", "listed", "via", "prefix", "max"}


async def test_no_instructions_fn_counts_nothing(tmp_path, monkeypatch):
    monkeypatch.setattr(skills, "_listing_of", _never)  # raises AssertionError if awaited
    async with over_http(capped(tmp_path, ("a", 101))) as client:
        assert result(client) is not None


async def test_a_failing_count_leaves_skills_none(tmp_path, monkeypatch, caplog):
    monkeypatch.setattr(skills, "_listing_of", _boom)  # raises RuntimeError("boom")
    mcp = capped(tmp_path, ("a", 101))
    got = seen_by(mcp)
    with caplog.at_level(logging.ERROR, logger="kubed.mcp.delivery"):
        async with over_http(mcp):
            pass
    assert got[0].skills is None
    assert [r.getMessage() for r in errors(caplog)] == [
        "skill count failed: the instructions get no count"
    ]


async def test_a_failing_view_fails_only_a_counted_handshake(tmp_path):  # Review Focus 4
    def broken() -> View:
        raise RuntimeError("view down")

    quiet = capped(tmp_path / "quiet", ("a", 3))
    quiet.plugin_view(broken)
    async with over_http(quiet, mode="legacy") as client:
        assert result(client) is not None
    counted = capped(tmp_path / "counted", ("a", 3))
    counted.plugin_view(broken)
    seen_by(counted)
    with pytest.raises(Exception, match="view down"):
        async with over_http(counted, mode="legacy"):
            pass
```

`_never` and `_boom` are module-level `async def`s taking `server`. `errors` is
`test_handshake.errors`. Import `Resolved`, `SkillCount` from `kubed.mcp.delivery`, `View` from
`kubed.mcp.plugins`. `mcp.plugin_view` is PLUG-53's setter. If a failed legacy `initialize`
surfaces as a client error of another type, match on that type and the message.

- [ ] **Step 2: Run them to see them fail**

Run: `pytest tests/test_skill_cap.py -k "instructions or count or handshake or echoed" -v`
Expected: FAIL. `delivery.skills` is None on every handshake.

- [ ] **Step 3: Implement**

- `_counted(server, fn)`: start from `resolved = _resolved()`. With no `fn`, return it unchanged.
  Otherwise call `await skills._listing_of(server)` inside a `try`. If it raises `Exception`, log
  `log.exception("skill count failed: the instructions get no count")` and return `resolved`. If
  it gives None, return `resolved`. Otherwise return
  `dataclasses.replace(resolved, skills=listing.count)`. Look `_listing_of` up on the module at
  call time (`skills._listing_of`), so the tests' monkeypatch reaches it.
- `on_initialize` and `on_discover`: after `call_next`, take `fn = self._instructions()` and call
  `_describe(result, fn, await _counted(self._server, fn))`.
- `_describe` takes `resolved` in place of calling `_resolved()` itself. `_echo(resolved)` is
  unchanged, and its keys come from Task 1.
- The module docstring adds: "On the handshake an instructions fn also gets the skills count,
  `Resolved.skills`, from the request's listing (DLV-11, DLV-17)."
- `app.py` passes `self.server`.

- [ ] **Step 4: Run the tests and the checks**

Run: `pytest tests/test_skill_cap.py tests/test_handshake.py tests/test_client_defaults.py tests/test_plugin_views.py -v`
Expected: all PASS.

Run: `pytest`, then `ruff check .`
Expected: all pass, and ruff reports no errors.

- [ ] **Step 5: Commit**

```bash
git add kubed/mcp/_handshake.py kubed/mcp/app.py tests/test_skill_cap.py
git commit -m "feat(delivery): Resolved.skills tells instructions how many skills were listed and cut"
```

### Task 5: DLV-17, the rows it touches, and the changelog

**Files** (all in the wiki submodule except the changelog):
- Modify `docs/superpowers/specs/delivery.md`: DLV-2 (L45–56), DLV-4 (L81–88), DLV-8 (L157–163),
  DLV-11 (L190–206), DLV-12 (L208–212) and DLV-16's table (L103–108), plus a new section with
  DLV-17 after DLV-10.
- Modify `docs/superpowers/specs/skills.md`: SKL-23 (L182–188).
- Modify `docs/superpowers/specs/components.md`: the `delivery` table (L142–148).
- Modify `docs/superpowers/specs/Specification.md`: the Delivery row (L23).
- Modify `CHANGELOG.md`: `[Unreleased]`.

**Interfaces:**
- Consumes: Tasks 1–4 as built.
- Produces: no names.

- [ ] **Step 1: Write the spec text, exactly**

DLV-2: change "at most three inputs" to "at most four inputs". Add the row after `X-MCP-Via`'s:

```markdown
| `X-MCP-Max` | `max` | a whole number of 1 or more, or `all` for no cap; it counts skills only (DLV-17) | `100` |
```

DLV-4:
- The first sentence names "`resources`, `listed`, `via` and `max`, each a string of DLV-2's
  values, `max` also a whole number, or None for the built-in one". The variables are
  "`DELIVERY_RESOURCES`, `DELIVERY_LISTED`, `DELIVERY_VIA` and `DELIVERY_MAX`", and the flags
  "`--delivery-resources`, `--delivery-listed`, `--delivery-via` and `--delivery-max`".
- The last sentence becomes "…a `Protocol` of the same four read-only attributes, where `listed`
  may also be a collection of kinds and `max` a whole number, never a `bool`."

DLV-8: at the end of the paragraph, add: "Its skill rows are capped as DLV-17 says."

DLV-11: change "five read-only attributes" to "seven". After `extensions`, add:

```markdown
- `max`, the cap the request took (DLV-17): a whole number, or None for no cap;
- `skills`, a `kubed.mcp.delivery.SkillCount`, a frozen dataclass of `listed`, how many skills the
  request's `skills/list` shows, the server's own included, and `cut`, how many of the plugins'
  skills the cap left out of it. It is counted on `initialize` and `server/discover` for `fn`,
  from the request's build. Anywhere else it is None, as it is on a server that serves no skill
  through kubed-mcp's Skills extension. A count that fails is logged at error and leaves it None.
  Counting reads the request's build, so a view that fails (PLUG-53) fails the handshake of a
  server with an `fn`.
```

DLV-12: the shape becomes `{"resources": ..., "listed": [...], "via": ..., "prefix": ..., "max":
...}`. After "`prefix` null without one", add ", and `max` the number or `"all"`, never null".
The last sentence becomes "`extensions` is not echoed: the client sent it. Nor is `skills`."

DLV-16's table gains `| `X-MCP-Max` | `Kb-Max` |`.

The new section, after DLV-10:

```markdown
## The cap

**DLV-17.** `X-MCP-Max` caps how many skills a listing shows. It counts skills alone, over the
whole listing and not per page, before the listing is paged, so the page that reaches the cap is
the last. It cuts `skills/list`'s entries and the `SKILL.md` rows of `resources/list`, and so
`list_resources`' (DLV-6). A prompt's or an agent's row, `prompts/list` and `agents/list` are never
counted or cut. Which skills it keeps is a rule, the same on every call:

1. The server's own skills, those no plugin serves, a catalogue it serves with `skills.serve`
   among them, are always listed and never cut (DLV-8, DLV-10). They count toward the cap.
2. The plugins' skills fill the room left, `max` less the server's own skills in the request's
   `skills/list`, and never less than none. They are ranked by plugin, in the order the plugins
   were added (PLUG-4). Within a plugin they are ranked by skills folder, in the order read, and
   within a folder by name (PLUG-19). A listing keeps the first of the plugins' skills it would
   show that fit, so a server chooses which survive by the order it adds its plugins.
3. When the server's own skills alone reach the cap, every one of them is listed and no plugin
   skill is.

A listing shows what it keeps in its own order: `skills/list` sorted by URI (SKL-23). Under
`X-MCP-Via: local`, `skills/list` lists none of the plugins' skills (DLV-9), so none is cut there.
A `resources/list` that lists skills anyway, by `X-MCP-Listed: skills`, keeps the first plugin rows
that fit the same room, so it can show skills `skills/list` does not. Past the cap every skill
still answers `skills/get`, and every file `resources/read`, its folders' `_index.md` and
`_index.json`, its `_manifest` and `resources/directory/read` included (DLV-10). An instructions
fn gets the numbers as `Resolved.skills` (DLV-11), to say the list was cut and point at the rest.
```

SKL-23: after "and pages as FastMCP pages every list", add ", its entries capped first as DLV-17
says".

components.md's `delivery` table gains:

```markdown
| `max` | `str \| int \| None`, a whole number or `all` | `None` | `DELIVERY_MAX` | `--delivery-max` |
```

Specification.md's Delivery row: after "the `X-MCP-Via` preset", add ", the `X-MCP-Max` skills
cap".

- [ ] **Step 2: Add the changelog line**

Under `## [Unreleased]`, add an `### Added` heading above `### Fixed`, with exactly:

```markdown
- Listings show at most 100 skills by default, set with `X-MCP-Max`, `?max=` or `delivery.max` (`all` for no cap); `Delivery` gains `max`, and `Resolved.skills` says how many were listed and cut.
```

- [ ] **Step 3: Check**

Run: `git -C docs diff` and `git diff CHANGELOG.md`
Expected: the spec changes are exactly the edits above. `[Unreleased]` holds `### Added` with one
entry above the existing `### Fixed`, and no version heading was added.

Run: `pytest`, then `ruff check .`
Expected: all pass.

- [ ] **Step 4: Commit the wiki, then the pointer and the changelog**

```bash
git -C docs switch issue-81 2>/dev/null || git -C docs switch -c issue-81
git -C docs add superpowers/specs/delivery.md superpowers/specs/skills.md superpowers/specs/components.md superpowers/specs/Specification.md superpowers/plans/2026-11-27-a-cap-on-listed-skills.md
git -C docs commit -m "DLV-17: a cap on listed skills, X-MCP-Max, and Resolved.skills"
git -C docs push -u origin issue-81
git add docs CHANGELOG.md
git commit -m "docs: the skills cap in DLV, and the changelog"
```
