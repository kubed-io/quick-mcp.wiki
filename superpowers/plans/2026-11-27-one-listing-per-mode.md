# Each delivery mode lists a kind one way, and a cap too long to parse is ignored Implementation Plan

> **History.** Shipped in 0.7.0. Written 2026-11-27 for #80 (quick-mcp#96), standalone, released as 0.7.0
> (`release:minor`). Task 5 changes the living spec:
> - [delivery](../specs/delivery.md): DLV-2, DLV-4, DLV-5, DLV-8, DLV-9, DLV-10, DLV-11 and
>   DLV-17 change, and the use cases. Four subsections are new: *Where each kind comes from*,
>   *Edge cases*, *Captured declarations* and *Known limits*.
> - [skills](../specs/skills.md): SKL-8, SKL-9, SKL-23 and SKL-26 change.
>
> The brief is #80's notes, as Dr K settled them on #80 (17:43, 17:55 and 18:16 UTC). Dr K settled
> the one point the notes left open on #96 (18:45 UTC).
> Since then: the plural `prompts://` and `agents://` are `prompt://` and `agent://` (0.9.0,
> PLUG-77); `serving` is `server`, `store.url` is `store.engine` beside the `redis` section, and the
> `tasks`, `openapi` and `health` sections are code arguments or `server.openapi` (0.10.0, CFG-21).
> Read the body as history; the spec has the present.
>
> **Do not execute: this plan is history.** Its checkboxes are not kept; the code is the record.

**Goal:**
- Under each `X-MCP-Via`, each skill, prompt and agent is listed one way: `mcp` as resource rows,
  `extension` in `skills/list`, `local` by the installed plugin. The server's own `skills.serve`
  skills follow the same rule.
- Serving never changes.
- A cap value too long to parse falls through with a warning.

**Architecture:**
- The listings already ask the resolution (`_resolved()`). Only three gates change:
  - the plugins' `skills/list` lists only under `extension`;
  - the plugins' `prompts/list` lists unless `local`;
  - the server's own catalogue (`EntryOnlySkillProvider`) gains the gates the plugin layer's
    `_Skills` has. It applies them only where a `QuickMCP` resolves delivery.
- The cap and the handshake count follow the listing the mode shows skills in.

**Tech Stack:** Python 3.11+, FastMCP 4.2.x (`fastmcp>=4.2,<5`), pytest, ruff.

**Spec:** No separate design file: this plan is the record. The design is below. The contract is
the DLV/SKL text Task 5 writes.

## The design this settles

1. **Listings follow the mode. Serving never does.**
   - `resources/list`, `skills/list`, `prompts/list` and `agents/list` follow `Via` and `Listed`.
   - `resources/read`, `skills/get` and `resources/directory/read` answer in every mode, under
     the view (DLV-10, PLUG-54).
   - The Skills extension, with `directoryRead`, is declared in every mode. The handshake's
     capabilities don't change. Nothing in `_handshake.py` or `protocol.py` changes.
2. **The mode comes from `Via` alone.** A request's declared extensions never choose it: there
   is no per-request rule and no per-client default. DLV-3 and DLV-15 are unchanged, with no new
   row.
3. **Per mode and kind** (DLV-9's new table):

   | Via | `Listed` default | rows | `skills/list` | `prompts/list` | `agents/list` |
   |---|---|---|---|---|---|
   | `mcp` | `skills` | the plugins' skills and the server's own | none at all | the plugins' and the own | the plugins' |
   | `extension` | none | none | the plugins' and the own | the plugins' and the own | the plugins' |
   | `local` | none | none | the own only | the own only | none of the plugins' |

   - "The own" in `skills/list` and as rows means every `skills.serve` catalogue's skills, which
     are now gated like the plugins'. Every other resource of the server's own is always
     listed.
   - An explicit `Listed` is honoured over the preset in every mode, even when it lists a kind
     twice: `skills` under `extension`, `prompts` or `agents` under `mcp`. Under `local`, an
     explicit `Listed: skills` still lists the plugins' rows, as today.
4. **Only `QuickMCP` gates the server's own catalogue** (Dr K, #96 18:45 UTC).
   - `delivery._delivered()` is the request's `Resolved` where a `QuickMCP` resolves delivery,
     and None anywhere else.
   - On None, `EntryOnlySkillProvider` lists as it does today, in both listings. So a bare
     FastMCP server's `skills/list` does not go empty.
   - Mounted servers' skills are out of scope.
5. **A listing that lists no plugin skill builds nothing for them.**
   - Under `mcp` and `local`, `_Skills._list_skill_entries` returns `[]` before it pins, as
     `local` does today.
   - So a failing view (PLUG-53) does not fail that `skills/list`. Every other listing and read
     still pins.
6. **The cap and the count.** The room is unchanged, `max − own`, because the server's own
   skills appear in every listing that shows plugin skills.
   - `Resolved.skills` counts the mode's listing:
     - under `mcp`, the rows when `Listed` names `skills`, else `SkillCount(0, 0)`;
     - under `extension`, `skills/list`;
     - under `local`, `SkillCount(own, 0)`.
   - When the count needs no build, it pins none: under `local`, and under `mcp` without
     `skills` listed.
7. **The cap guard.**
   - `X-MCP-Max` takes at most 10 digits once trimmed, leading zeros counted. A longer value
     falls through with DLV-5's warning.
   - An int from `delivery_default` or the config with `abs(v) >= 10**10` is never turned into
     text. `_raw` gives `"a number of more than 10 digits"` in its place, which `_take_max`
     refuses, so it warns and falls through.
   - The rule a warning quotes becomes `it is a whole number of 1 or more, at most 10 digits, or
     all for no cap`.

## Global Constraints

- Replace or override no FastMCP handler. `EntryOnlySkillProvider._list_skill_entries` overrides
  the provider method `_Skills` already overrides (`SkillManifestProvider._list_skill_entries`),
  and calls `super()`.
- Public names don't change. Behaviour does: `skills/list` under the default `mcp` lists nothing
  on a `QuickMCP`, and the plugins' prompts are listed under `extension`. Everything added is
  private (`_`).
- `kubed/` has no `__init__.py`. `skills.py` may import from `delivery.py`, because `delivery.py`
  imports neither `skills` nor `plugins`. `python -c "import kubed.mcp.skills"` must still work
  in a fresh interpreter.
- Tests are pytest with no network, `pytestmark = pytest.mark.unit`. Every listing and handshake
  test runs in both eras (`MODES = ["legacy", "auto"]`).
- `BOTH = {"delivery": {"via": "extension", "listed": "skills"}}` lives in `tests/skill_server.py`.
  It is the opt-in that lists skills both ways, and is used only by tests of skill rules, never
  of delivery.
- Checks, as CI runs them: `pytest` (test.yml, 3.11 and 3.14 on a pull request) and
  `ruff check .` (lint.yml). Every task ends with both passing.
- The wiki (`docs/`) is its own repository. Commit there on the wiki branch `issue-80`, then commit
  the `docs` pointer here. Never push the wiki's `master`.
- CHANGELOG: edit only `[Unreleased]`, with no version heading.

## Review Focus

1. **A gateway prefix (`kb+`) under `extension`.** Neither the plugins' nor the own skills are in
   `resources/list`, and `skills/list` lists both with plain URIs (GW-8). Pinned in Task 4 by
   `test_a_prefixed_extension_lists_one_way`.
2. **A server that isn't a `QuickMCP`.** A bare `FastMCP` with `skills.serve` lists its skills in
   both listings, in both eras, and `_delivered()` is None outside any request. Pinned in Task 4
   by `test_a_plain_fastmcp_server_lists_its_skills_both_ways` and
   `test_delivered_is_none_off_quickmcp`.
3. **Paging an empty `skills/list`.** Under `mcp` with `list_page_size` set, it is one empty page
   with no `nextCursor`. Pinned in Task 4 by `test_an_empty_skills_list_is_one_page`.
4. **A view that fails, under each mode.**
   - `skills/list` fails as PLUG-53 says only under `extension`. Under `mcp` and `local` it lists
     nothing.
   - `prompts/list` now pins, and fails, under `extension`.
   - Pinned in Task 2 by `test_extension_prompts_list_pins` and in Task 4 by
     `test_a_skills_list_that_lists_no_plugin_skill_pins_nothing`.
5. **Leading zeros and spaces in a cap.**
   - `" 0000000007 "` is taken as 7.
   - `"00000000007"` (11 characters) falls through.
   - Pinned in Task 1 by `test_a_cap_of_ten_digits_is_taken` and `test_an_untaken_cap_falls_through`.

---

### Task 1: The cap guard

**Files:**
- Modify: `kubed/mcp/delivery.py`: `_take_max` (L173–183), the `Max` entry's rule in `_INPUTS`
  (L246–255) and `_raw` (L337–346). Add the constant `_TOO_LONG` beside `_take_max`.
- Modify: `tests/test_skill_cap.py`

**Interfaces:**
- Produces: `delivery._TOO_LONG = "a number of more than 10 digits"`. `_take_max(raw: str) -> int | None`
  keeps its signature.
- Produces, in `tests/test_skill_cap.py`: `RULE = "it is a whole number of 1 or more, at most 10 digits, or all for no cap"`.

- [ ] **Step 1: Run the full suite first**

Run: `pytest`
Expected: all pass. Record any failure that predates this change, and don't fix it here.

- [ ] **Step 2: Write the failing tests**

In `test_an_untaken_cap_falls_through`, add `"00000000007"` and `"10000000000"` to the
parameters, and end the message with `RULE`. Add:

```python
TOO_LONG = "9" * 5000


@pytest.mark.parametrize("raw", ["9999999999", " 0000000007 "])
async def test_a_cap_of_ten_digits_is_taken(raw):
    async with over_http(server(), headers={"X-MCP-Max": raw}) as client:
        assert await cap(client) == int(raw)


@pytest.mark.parametrize(
    ("sent", "source"),
    [
        ({"headers": {"X-MCP-Max": TOO_LONG}, "params": {"max": "7"}}, "header X-MCP-Max"),
        ({"params": {"max": TOO_LONG}}, "query parameter max"),
    ],
)
async def test_a_cap_too_long_to_parse_falls_through(sent, source, caplog):
    mcp = server(DeliverySettings(max="7"))
    with caplog.at_level(logging.WARNING, logger="kubed.mcp.delivery"):
        async with over_http(mcp, **sent) as client:
            assert await cap(client) == 7
    (record,) = warnings(caplog)
    assert record.getMessage() == (
        f"{source} {TOO_LONG[:64]!r} is ignored, and the next source answers: {RULE}"
    )


async def test_a_huge_delivery_default_cap_falls_through(caplog):
    mcp = server(DeliverySettings(max=7))
    mcp.delivery_default(lambda client: SimpleNamespace(max=10**5000))
    with caplog.at_level(logging.WARNING, logger="kubed.mcp.delivery"):
        async with over_http(mcp) as client:
            assert await cap(client) == 7
    (record,) = warnings(caplog)
    assert record.getMessage() == (
        "delivery_default max 'a number of more than 10 digits' is ignored, "
        f"and the next source answers: {RULE}"
    )


async def test_a_huge_config_cap_warns_once_at_build(caplog):
    with caplog.at_level(logging.WARNING, logger="kubed.mcp.delivery"):
        mcp = server(DeliverySettings(max=10**5000))
        async with Client(mcp.server) as client:
            assert await cap(client) == 100
    (record,) = warnings(caplog)
    assert record.getMessage().startswith(
        "config delivery.max 'a number of more than 10 digits' is ignored"
    )


async def test_an_empty_cap_is_no_value(caplog):  # DLV-2
    with caplog.at_level(logging.WARNING, logger="kubed.mcp.delivery"):
        async with over_http(
            server(), headers={"X-MCP-Max": ""}, params={"max": "7"}
        ) as client:
            assert await cap(client) == 7
    assert not warnings(caplog)
```

Pydantic may refuse `DeliverySettings(max=10**5000)`. In that case build it with
`DeliverySettings.model_construct(max=10**5000)`: the guard under test is in `_raw`, not in the
settings.

- [ ] **Step 3: Run them to see them fail**

Run: `pytest tests/test_skill_cap.py -v -k "cap"`
Expected: FAIL.
- The two `delivery_default` and config tests raise `ValueError: Exceeds the limit (4300
  digits)`.
- The 11-digit values are taken.
- The rule text differs.

- [ ] **Step 4: Implement**

- `_take_max`: after the `isascii`/`isdecimal` check, `len(value) > 10` raises
  `ValueError(raw)` before `int()`.
- `_raw`: for `Max`, an `int` that isn't a `bool` gives `str(value)` when
  `abs(value) < 10**10`, and `_TOO_LONG` otherwise. Compare ints only: never `str()` a big one.
  The docstring says so.
- The `Max` rule becomes `RULE`'s text.

- [ ] **Step 5: Run the tests and the checks**

Run: `pytest tests/test_skill_cap.py tests/test_delivery_inputs.py tests/test_client_defaults.py -v`
Expected: all PASS.

Run: `pytest`, then `ruff check .`
Expected: all pass, and ruff reports no errors.

- [ ] **Step 6: Commit**

```bash
git add kubed/mcp/delivery.py tests/test_skill_cap.py
git commit -m "fix(delivery): a cap of more than 10 digits falls through with a warning"
```

### Task 2: The plugins' prompts are listed under `extension`

**Files:**
- Modify: `kubed/mcp/plugins.py`: `_Prompts._list_prompts` (L701–705).
- Modify: `tests/test_via.py`, `tests/test_plugin_views.py`, `tests/plugin_server.py`

**Interfaces:**
- Produces: `plugin_server.served(*plugins, name="t", config: dict | None = None)` and
  `test_plugin_views.failing(monkeypatch, failure, via: str = "mcp")`, which Tasks 3 and 4 use.

- [ ] **Step 1: Write the failing tests**

In `tests/test_via.py`:
- Rename `test_extension_drops_prompts_and_keeps_the_extensions` to
  `test_extension_lists_the_plugins_prompts`, and assert
  `got["prompts"] == sorted([*PLUGIN_PROMPTS, OWN_PROMPT])`.
- In `test_an_explicit_listed_beats_the_preset`, the prompts assertion becomes
  `got["prompts"] == (sorted([*PLUGIN_PROMPTS, OWN_PROMPT]) if via == "extension" else [OWN_PROMPT])`.

In `tests/test_plugin_views.py`, add:

```python
@pytest.mark.parametrize("mode", MODES)
async def test_extension_prompts_list_pins(monkeypatch, mode):  # Review Focus 4
    mcp = failing(monkeypatch, "make", via="extension")
    async with Client(mcp.server, mode=mode) as client:
        with pytest.raises(MCPError) as caught:
            await client.list_prompts()
    assert caught.value.error.code == INTERNAL_ERROR
```

- `failing(monkeypatch, failure, via="mcp")` gains `via`. It builds its server with
  `config={"delivery": {"via": via}}`, through the `config` that Task 3 gives
  `plugin_server.served`. Add that keyword here: `served(*plugins, name="t", config=None)`
  passes `config or {}` to `QuickMCP`.
- `client.list_prompts()` raises as `request(client, "prompts/list")` does. If it doesn't, use
  `request`.

- [ ] **Step 2: Run them to see them fail**

Run: `pytest tests/test_via.py tests/test_plugin_views.py -v -k "extension or preset"`
Expected: FAIL. `prompts/list` under `extension` holds the own prompt alone and pins nothing.

- [ ] **Step 3: Implement**

`_Prompts._list_prompts`: return `[]` when `_resolved().via == "local"`, and the build's
prompts otherwise. Its comment becomes: "Unlisted under local alone, and prompts/get finds every
one (DLV-9, DLV-10)."

- [ ] **Step 4: Run the tests and the checks**

Run: `pytest tests/test_via.py tests/test_plugin_views.py tests/test_prompt_and_agent_resources.py -v`
Expected: all PASS.

Run: `pytest`, then `ruff check .`
Expected: all pass.

- [ ] **Step 5: Commit**

```bash
git add kubed/mcp/plugins.py tests/test_via.py tests/test_plugin_views.py tests/plugin_server.py
git commit -m "feat(plugins): X-MCP-Via: extension lists the plugins' prompts"
```

### Task 3: Tests of skill rules read under the opt-in that lists both ways

This task changes tests only. It passes before Task 4 and after it. Under today's code, `BOTH`
lists exactly what the default `mcp` lists, now that Task 2 has run. So these tests stop
depending on the mode.

**Files** (each server built for a test that reads `skills/list` takes `config=BOTH`, or the
headers `{"X-MCP-Via": "extension", "X-MCP-Listed": "skills"}` over HTTP):
- Modify `tests/skill_server.py`:
  - add `BOTH`;
  - `demo(config=BOTH)`;
  - `served(tmp_path, files, *, config=BOTH, **skill_options)` passes `config` to `QuickMCP`
    and `skill_options` to `make_skill`.
  - Both docstrings say why: they list both ways, the opt-in (DLV-8, DLV-9).
- Modify `tests/gateway_server.py`: `kit(tmp_path, header_prefix=None, config=None)`.
- Modify `tests/test_skills.py`: `nested()`, the inline servers of
  `test_a_catalogue_of_two_skills_lists_each_entry` and
  `test_serving_twice_adds_a_provider_and_one_extension`, and
  `test_a_mounted_server_keeps_the_extension_it_brings` (`demo()` is BOTH already).
- Modify `tests/test_sep_2640.py`:
  - `connect()`: the plugin kinds pass `config=BOTH`, and `kit(..., config=BOTH)`;
  - `three()` defaults to `config=BOTH`, which `options` may override;
  - in `test_an_unlisted_skill_is_still_got`, the listed half sends `X-MCP-Via: extension`.
- Modify `tests/test_skill_folders.py`: the inline `QuickMCP`s of
  `test_a_provider_built_from_a_skill_leaves_out_index_named_files`,
  `test_folders_and_indexes_follow_a_catalogue_loaded_per_request` and
  `test_a_catalogue_is_loaded_once_per_request`.
- Modify `tests/test_hidden_paths.py`: every kind `build(kind)` makes.
- Modify `tests/test_skill_text_files.py`: `with_files`, and the server of
  `test_the_prefix_reaches_a_skills_json`.
- Modify `tests/test_skill_discovery.py`: `grafana()`, and the server of
  `test_a_skill_md_inside_a_skill_is_one_of_its_files`.
- Modify `tests/test_gateway_text.py`: its three `kit()` servers.
- Modify `tests/test_rewriters.py`: `test_a_rewritten_skill_agrees_on_digest_and_size`.
- Modify `tests/test_plugins.py`: `test_two_plugins_merge_under_one_namespace`.
- Modify `tests/test_telemetry.py`:
  - `listings_served(name, tmp_path, delivery=None, **options)` merges `delivery` into its
    config;
  - `test_a_listing_behind_a_prefix_is_one_unnamed_series` and
    `test_a_get_and_a_directory_read_record_nothing` pass `delivery=BOTH["delivery"]`;
  - `test_a_paged_listing_is_one_series` builds with `config={**its config, **BOTH}`.
- Modify `tests/test_plugin_views.py`:
  - `READS` becomes `(method, params, via)`, `"extension"` for `skills/list` and `"mcp"` for
    the rest;
  - the tests parametrized over it pass `via` to `failing`;
  - `test_a_failure_to_pin_fails_the_request_over_http` and the `skills/list` cases of
    `test_a_view_that_raises_an_mcp_error_sends_it_whole`,
    `test_the_original_error_is_logged_once_with_its_traceback` and
    `test_a_build_that_raises_an_mcp_error_sends_it_whole` use `via="extension"`;
  - `test_a_slow_async_view_stalls_no_other_request` builds with
    `config={"delivery": {"via": "extension"}}`.
- Modify `tests/test_skill_cap.py`, for every test that reads `listing()` expecting plugin
  skills:
  - in process, `capped(..., config={"delivery": {"via": "extension"}})`;
  - over HTTP, add `"X-MCP-Via": "extension"` to its headers;
  - where the same client also reads `rows()`, use `BOTH` or its two headers;
  - the tests: `test_the_default_lists_100_of_101`, `test_the_cap_is_set_per_request` (the
    config case becomes `{"delivery": {"max": 150, "via": "extension"}}`),
    `test_delivery_default_caps_the_listing`, `test_the_order_holds_on_every_call_and_page`,
    `test_the_order_plugins_are_added_in_chooses_who_survives`,
    `test_the_servers_own_skills_are_never_cut`, `test_the_cut_adds_no_visibility_check`,
    `test_a_cut_skill_is_still_served`, `test_resources_list_cuts_at_the_same_places` (BOTH),
    `test_a_prefixed_listing_is_cut_alike` (BOTH) and
    `test_a_broken_own_catalogue_hides_no_plugin_skill` (BOTH);
  - `test_a_failing_pin_leaves_the_count_out` sends `resources/list` in place of `skills/list`.

**Interfaces:**
- Produces, in `tests/skill_server.py`: `BOTH: dict`, `demo(config: dict = BOTH) -> QuickMCP` and
  `served(tmp_path, files, *, config: dict = BOTH, **skill_options) -> QuickMCP`.
- Produces: `plugin_server.served(..., config: dict | None = None)` (already added in Task 2),
  `gateway_server.kit(..., config: dict | None = None)`,
  `test_plugin_views.failing(monkeypatch, failure, via: str = "mcp")` and
  `test_telemetry.listings_served(..., delivery: dict | None = None, ...)`.

- [ ] **Step 1: Make the changes above**

Change no assertion except where the file list says so. The `test_skill_cap` tests that Task 4
rewrites stay as they are: `test_count`, `test_instructions_see_the_cap_and_the_count`,
`test_the_count_follows_skills_list_not_resources_list` and `test_extension_mode_is_cut_alike`.

- [ ] **Step 2: Run the checks**

Run: `pytest`, then `ruff check .`
Expected: all pass, as before the task: the code hasn't changed.

- [ ] **Step 3: Prove the tests no longer depend on the mode**

Temporarily make `_Skills._list_skill_entries` return `[]` unless `_resolved().via ==
"extension"`, and run
`pytest tests/test_skills.py tests/test_sep_2640.py tests/test_skill_folders.py tests/test_hidden_paths.py tests/test_skill_text_files.py tests/test_skill_discovery.py tests/test_gateway_text.py tests/test_rewriters.py tests/test_plugins.py tests/test_telemetry.py tests/test_plugin_views.py`.
Expected: all PASS. Then revert the change (`git checkout kubed/mcp/plugins.py`). Any failure
there names a test this task missed: give it `BOTH` and run again.

- [ ] **Step 4: Commit**

```bash
git add tests/
git commit -m "test: skill-rule tests list skills both ways, by the explicit opt-in"
```

### Task 4: Skills, the plugins' and the server's own, listed one way per mode

**Files:**
- Modify: `kubed/mcp/delivery.py`: add `_delivered` after `_resolved` (L658–676).
- Modify: `kubed/mcp/skills.py`:
  - `EntryOnlySkillProvider` (L583–674): add `_lists_rows` and `_lists_entries`;
  - gate `_list_resources` (L646–649);
  - add a `_list_skill_entries` override;
  - import `_delivered` from `.delivery`.
- Modify: `kubed/mcp/plugins.py`:
  - `_count` (L628–636);
  - `_Skills` (L639–677): override `_lists_rows` and `_lists_entries`, and use them in
    `_list_resources` and `_list_skill_entries`;
  - `Plugins.skill_count` (L2029–2043).
- Modify: `tests/test_via.py`, `tests/test_listed.py`, `tests/test_skill_cap.py`,
  `tests/test_skills.py` and `tests/test_plugin_views.py`.

**Interfaces:**
- Consumes: Task 3's `BOTH` and `failing(..., via=)`.
- Produces, in `kubed/mcp/delivery.py`: `def _delivered() -> Resolved | None`.
  - It is the open resolution when `_RESOLVED` holds one.
  - Otherwise it is `_resolved()` when the context's server (`get_context().fastmcp`) is in
    `_RESOLVERS`.
  - Otherwise it is None, with no context counting as no server.
- Produces, in `kubed/mcp/skills.py`, on `EntryOnlySkillProvider`:
  - `def _lists_rows(self) -> bool`: True when `_delivered()` is None, else
    `"skills" in resolved.listed`;
  - `def _lists_entries(self) -> bool`: True when `_delivered()` is None, else
    `resolved.via != "mcp"`;
  - `async def _list_skill_entries(self, context: Any) -> Sequence[Any]`: `[]` unless
    `self._lists_entries()`, else `super()`'s.
- Produces, in `kubed/mcp/plugins.py`:
  - `_Skills._lists_rows()` is `"skills" in _resolved().listed`;
  - `_Skills._lists_entries()` is `_resolved().via == "extension"`;
  - `def _count(own: int, plugin: int, cap: int | None, via: str, listed: frozenset[str]) -> SkillCount`.

- [ ] **Step 1: Write the failing tests**

In `tests/test_via.py`, replace `own_skill`, `local_shape`, `test_local_lists_none_of_the_plugins`,
`test_extension_lists_the_plugins_prompts`, `test_mcp_is_today` and `test_a_config_sets_via`'s
expectations with one table:

```python
OWN_SKILL = "skill://tmp-skill/SKILL.md"
SHAPES = {  # DLV-9: each kind one way per mode
    "mcp": {
        "prompts": sorted([*PLUGIN_PROMPTS, OWN_PROMPT]),
        "skills": [],
        "agents": PLUGIN_AGENTS,
        "resources": sorted([*PLUGIN_SKILLS, OWN_SKILL, OWN_STATE]),
    },
    "extension": {
        "prompts": sorted([*PLUGIN_PROMPTS, OWN_PROMPT]),
        "skills": sorted([*PLUGIN_SKILLS, OWN_SKILL]),
        "agents": PLUGIN_AGENTS,
        "resources": [OWN_STATE],
    },
    "local": {
        "prompts": [OWN_PROMPT],
        "skills": [OWN_SKILL],
        "agents": [],
        "resources": [OWN_STATE],
    },
}


@pytest.mark.parametrize("mode", MODES)
@pytest.mark.parametrize("via", list(SHAPES))
@pytest.mark.parametrize("by", ["header", "query", "kb-header", "config"])
async def test_each_mode_lists_each_kind_one_way(tmp_path, mode, via, by):
    sent = {
        "header": {"headers": {"X-MCP-Via": via}},
        "query": {"params": {"via": via}},
        "kb-header": {"headers": {"Kb-Via": via}},
        "config": {},
    }[by]
    mcp = make(
        tmp_path,
        config(via=via) if by == "config" else None,
        header_prefix="Kb" if by == "kb-header" else None,
    )
    async with over_http(mcp, mode=mode, **sent) as client:
        assert await lists(client) == SHAPES[via]


@pytest.mark.parametrize("mode", MODES)
async def test_no_via_is_mcp_even_when_skills_list_declares_skills(tmp_path, mode):
    async with over_http(
        make(tmp_path), mode=mode, extensions=[SkillsClientExtension()]
    ) as client:
        assert await lists(client) == SHAPES["mcp"]


@pytest.mark.parametrize("mode", MODES)
@pytest.mark.parametrize("via", list(SHAPES))
async def test_the_skills_extension_is_declared_in_every_mode(tmp_path, mode, via):
    async with over_http(make(tmp_path), mode=mode, headers={"X-MCP-Via": via}) as client:
        declared = client.session.server_capabilities.extensions or {}
    assert declared[SkillsExtension.identifier] == {"directoryRead": True}


@pytest.mark.parametrize("mode", MODES)
async def test_mcp_listing_none_lists_skills_nowhere(tmp_path, mode):  # DLV-9 edge
    async with over_http(make(tmp_path), mode=mode, headers={"X-MCP-Listed": "none"}) as client:
        got = await lists(client)
        for uri in (*PLUGIN_SKILLS, OWN_SKILL):
            assert await client.read_resource(uri)
            assert (await request(client, "skills/get", uri=uri))["skill"]["uri"] == uri
    assert (got["skills"], got["resources"]) == ([], [OWN_STATE])


async def test_an_explicit_listed_prompts_under_mcp_lists_them_twice(tmp_path):
    async with over_http(make(tmp_path), headers={"X-MCP-Listed": "skills,prompts"}) as client:
        got = await lists(client)
    assert PROMPT_FILE in got["resources"] and "greet" in got["prompts"]


async def test_a_prefixed_extension_lists_one_way(tmp_path):  # Review Focus 1
    async with over_http(
        make(tmp_path), header="kb+", headers={"X-MCP-Via": "extension"}
    ) as client:
        got = await lists(client)
    assert got["skills"] == sorted([*PLUGIN_SKILLS, OWN_SKILL])
    assert not [u for u in got["resources"] if "skill://" in u]


def test_delivered_is_none_off_quickmcp():  # Review Focus 2
    assert delivery._delivered() is None
```

Also in `tests/test_via.py`:
- `test_every_get_answers_in_every_mode` is parametrized over all three modes.
- `gets()` also takes `skills/get` and `resources/read` of `OWN_SKILL`, and
  `resources/directory/read` (`read_directory`) of `skill://tmp-skill` and of
  `skill://t/demo-guide`.
- In `test_an_explicit_listed_beats_the_preset`, assert `OWN_SKILL in got["resources"]` too.
- In `test_a_client_via_beats_a_config_listed`, assert `OWN_SKILL not in got["resources"]` in the
  first half.
- `MODES = ["legacy", "auto"]`.
- Import `SkillsClientExtension` from `fastmcp.skills`, `SkillsExtension` from
  `kubed.mcp.skills`, `read_directory` from `skill_server`, and `delivery` from `kubed.mcp`.

In `tests/test_listed.py`:
- Rename `test_an_empty_listed_shows_only_the_servers_own` to
  `test_an_empty_listed_shows_the_servers_own_resources_and_no_skill`. Its last assertion
  becomes `not any(u.endswith("tmp-skill/SKILL.md") for u in listed)`.
- `test_the_other_lists_do_not_change` sends `X-MCP-Via: extension` on both connections.

In `tests/test_skills.py`:

```python
@pytest.mark.parametrize("mode", ["auto", "legacy"])
async def test_a_plain_fastmcp_server_lists_its_skills_both_ways(mode):  # Review Focus 2
    server = FastMCP("plain")
    serve(server, [load_skill(DEMO)])
    async with Client(server, mode=mode) as client:
        entries = [e["uri"] for e in (await request(client, "skills/list"))["skills"]]
        rows = [str(r.uri) for r in await client.list_resources()]
    assert entries == [ENTRY_URI]
    assert ENTRY_URI in rows
```

In `tests/test_plugin_views.py`:

```python
@pytest.mark.parametrize("mode", MODES)
@pytest.mark.parametrize("via", ["mcp", "local"])
@pytest.mark.parametrize("failure", FAILURES)
async def test_a_skills_list_that_lists_no_plugin_skill_pins_nothing(
    monkeypatch, failure, via, mode
):  # Review Focus 4
    mcp = failing(monkeypatch, failure, via=via)
    async with Client(mcp.server, mode=mode) as client:
        assert (await request(client, "skills/list"))["skills"] == []
```

In `tests/test_skill_cap.py`:

```python
@pytest.mark.parametrize(
    ("own_", "plugin_", "cap_", "via", "listed", "count"),
    [
        (0, 101, 100, "mcp", {"skills"}, (100, 1)),
        (3, 101, 100, "mcp", {"skills"}, (100, 4)),
        (3, 101, 100, "mcp", set(), (0, 0)),
        (5, 101, 3, "extension", set(), (5, 101)),
        (0, 101, None, "extension", set(), (101, 0)),
        (3, 101, 100, "local", set(), (3, 0)),
        (3, 101, 100, "local", {"skills"}, (3, 0)),
        (2, 0, 100, "mcp", {"skills"}, (2, 0)),
    ],
)
def test_count(own_, plugin_, cap_, via, listed, count):
    assert plugins._count(own_, plugin_, cap_, via, frozenset(listed)) == SkillCount(*count)


async def shown(client, via: str) -> list[str]:
    """The listing ``via`` shows skills in (DLV-11)."""
    return await (rows(client) if via == "mcp" else listing(client))
```

- `test_instructions_see_the_cap_and_the_count`:
  - each case gains `via`, the mode its headers resolve to: `"local"` for the `X-MCP-Via: local`
    case and `"mcp"` for the other four, whose counts stand;
  - add `(0, {"X-MCP-Via": "extension"}, 100, (100, 1))` and
    `(5, {"X-MCP-Via": "extension", "X-MCP-Max": "3"}, 3, (5, 101))`;
  - assert `delivery.skills.listed == len(await shown(client, via))`.
- Rename `test_the_count_follows_skills_list_not_resources_list` to
  `test_the_count_follows_the_modes_listing`, parametrized as
  `(headers, rows_len, listing_len, count)`:
  - `({"X-MCP-Listed": "none"}, 0, 0, (0, 0))`;
  - `({"X-MCP-Via": "extension"}, 0, 100, (100, 1))`;
  - `({}, 100, 0, (100, 1))`.

  It asserts `len(await rows(client))`, `len(await listing(client))` and `got[0].skills`.
- Import `BOTH` from `skill_server`.
- `test_extension_mode_is_cut_alike` asserts `listing(client)` is `[]` under `mcp` and
  `uris("a", range(100))` under `extension`.
- `test_local_counts_without_the_view` is parametrized over `{"X-MCP-Via": "local"}` →
  `SkillCount(2, 0)` and `{"X-MCP-Listed": "none"}` → `SkillCount(0, 0)`.

Add:

```python
@pytest.mark.parametrize("mode", MODES)
async def test_mcp_lists_skills_as_rows_alone(tmp_path, mode):
    async with Client(capped(tmp_path, ("a", 101), own=3).server, mode=mode) as client:
        assert await listing(client) == []
        assert sorted(await rows(client)) == uris("a", range(97)) + own(range(3))


@pytest.mark.parametrize("mode", MODES)
async def test_an_explicit_listed_doubles_skills_capped_alike(tmp_path, mode):  # DLV-17
    mcp = capped(tmp_path, ("a", 101), own=3, config=BOTH)
    async with Client(mcp.server, mode=mode) as client:
        listed = await listing(client)
        shown_ = await rows(client)
    assert listed == uris("a", range(97)) + own(range(3))
    assert sorted(shown_) == listed


@pytest.mark.parametrize("mode", MODES)
async def test_an_empty_skills_list_is_one_page(tmp_path, mode):  # Review Focus 3
    mcp = capped(tmp_path, ("a", 20), list_page_size=7)
    async with Client(mcp.server, mode=mode) as client:
        assert await page_sizes(client, "skills/list", "skills") == [0]
```

- [ ] **Step 2: Run them to see them fail**

Run: `pytest tests/test_via.py tests/test_listed.py tests/test_skill_cap.py tests/test_skills.py tests/test_plugin_views.py -v`
Expected: FAIL.
- `skills/list` under `mcp` lists the plugins' and the own skills.
- The own skill rows show under `extension` and `local`.
- `_count` takes no `listed`, and `delivery._delivered` doesn't exist.
- The plain FastMCP test passes already.

- [ ] **Step 3: Implement**

- `delivery._delivered()`, as its Interfaces line says. Its docstring says that only `QuickMCP`
  resolves delivery, and that a server it does not wrap lists as FastMCP does (DLV-10).
- `EntryOnlySkillProvider`:
  - `_list_resources` returns `[]` unless `self._lists_rows()`;
  - the new `_list_skill_entries` returns `[]` unless `self._lists_entries()`;
  - the class docstring adds: "Where a `QuickMCP` resolves delivery, its rows follow
    `X-MCP-Listed` and its `skills/list` entries `X-MCP-Via` (DLV-8, DLV-10). Anywhere else
    both are listed."
- `_Skills`:
  - `_list_resources` gates on `self._lists_rows()`, then cuts the build's rows as now;
  - `_list_skill_entries` returns `[]` unless `self._lists_entries()`, before anything pins,
    and otherwise cuts `super()`'s entries as now;
  - the comment says that under `mcp` and `local` it lists none and builds none (DLV-9,
    DLV-10).
- `_count(own, plugin, cap, via, listed)`:
  - under `local`, `SkillCount(own, 0)`;
  - under `mcp` with no `"skills"` in `listed`, `SkillCount(0, 0)`;
  - otherwise the room's count as now.
  - The docstring says it counts the listing the mode lists skills in (DLV-11).
- `Plugins.skill_count`:
  - pass `resolved.listed` to `_count`;
  - without pinning, return the count for no plugin skill under `local`, and under `mcp` when
    `"skills"` isn't in `resolved.listed`;
  - its docstring names both.

- [ ] **Step 4: Run the tests and the checks**

Run: `pytest tests/test_via.py tests/test_listed.py tests/test_skill_cap.py tests/test_skills.py tests/test_plugin_views.py tests/test_sep_2640.py tests/test_handshake.py -v`
Expected: all PASS.

Run: `python -c "import kubed.mcp.skills"`
Expected: no error, so the import is not circular.

Run: `pytest`, then `ruff check .`
Expected: all pass.
- A test that still fails because it reads `skills/list` from a `QuickMCP` under the default
  mode is a skill-rule test that Task 3 missed: give it `BOTH`.
- Any other failure: stop and raise it on the PR.

- [ ] **Step 5: Commit**

```bash
git add kubed/mcp/delivery.py kubed/mcp/skills.py kubed/mcp/plugins.py tests/
git commit -m "feat(delivery): each mode lists a skill one way, the server's own included"
```

### Task 5: The spec and the changelog

**Files** (all in the wiki submodule except the changelog):
- Modify `docs/superpowers/specs/delivery.md`: the use cases (L21–24), DLV-2's `X-MCP-Max` row
  (L53), DLV-4 (L82–90), DLV-5 (L92–99), DLV-8 (L160–167), DLV-9 (L171–182), DLV-10 (L184–190),
  DLV-11's `extensions` and `skills` bullets (L233–245) and DLV-17 (L194–221).
  - Add *Where each kind comes from* and *Edge cases* after DLV-10.
  - Add *Captured declarations* and *Known limits* after DLV-15.
- Modify `docs/superpowers/specs/skills.md`: SKL-8 (L92–95), SKL-9 (L104–105), SKL-23's
  `skills/get` bullet (L197–198) and SKL-26 (L209–215).
- Modify `CHANGELOG.md`: `[Unreleased]`.

**Interfaces:** Consumes Tasks 1–4 as built. Produces no names.

- [ ] **Step 1: Write the spec text, exactly**

Use cases. Replace the `extension` hook item (L21–24) with these two:

```markdown
- A client that takes skills by the Skills extension, as interactive Claude Code does, sends
  `X-MCP-Via: extension` (`Kb-Via`, `Sf-Via`): `skills/list` lists the skills, the server's own
  included, `resources/list` leaves them out, and prompts are still listed. Under `mcp` and
  `extension` alike, the kb-agents hook installs the plugins' agents from `agents/list`, the only
  path for agents until Claude Code takes the agents extension.
- Each mode lists a skill one way: `mcp` as a resource row, `extension` in `skills/list`, `local`
  by the installed plugin. A skill reads, and `skills/get` answers, in every mode. An explicit
  `X-MCP-Listed` shows a kind as rows anyway.
```

DLV-2's row: the values become "a whole number of 1 or more, at most 10 digits, or `all` for no
cap; it counts skills only (DLV-17)".

DLV-4: after "never a `bool`.", add: "A whole number of more than 10 digits is not taken, and is
never turned into text to be checked."

DLV-5: after "cut to 64 characters.", add: "A `max` of more than 10 digits, leading zeros counted,
is not taken from any source."

DLV-8, whole:

```markdown
**DLV-8.** `resources/list` shows the kinds `X-MCP-Listed` names, as the request resolved it
(DLV-3): for `skills`, one row per skill (SKL-8), the plugins' and those of each catalogue the
server serves with `skills.serve` alike; for `prompts`, one row per prompt, its `prompts://` file;
for `agents`, one row per agent, its `agents://` file. A prompt's or agent's row is the row its
folder lists it by (PLUG-68), its description and `_meta` included. Folders and indexes are never
listed. The server's other own resources, those no plugin serves and no `skills.serve` catalogue
holds, are always listed. `prompts/list`, `skills/list` and `agents/list` do not change with it:
they follow `X-MCP-Via` (DLV-9, DLV-10). An explicit `X-MCP-Listed` that names a kind its
`X-MCP-Via` lists elsewhere lists that kind twice, as the operator chose (DLV-9).
`resources/list`'s skill rows are capped as DLV-17 says.
```

DLV-9:
- "says which of the plugins' prompts, skills and agents their own listings show" becomes "says
  what `prompts/list`, `skills/list` and `agents/list` show".
- The table becomes:

```markdown
| Via | `X-MCP-Listed` default | `prompts/list` | `skills/list` | `agents/list` |
|---|---|---|---|---|
| `mcp` | `skills` | the plugins' and the server's own | none: no plugin's, and none of the server's own | the plugins' |
| `extension` | none | the plugins' and the server's own | the plugins' and the server's own | the plugins' |
| `local` | none | the server's own only | the server's own only | none of the plugins' |
```

- After the table:

```markdown
The Skills extension is declared in every mode, `directoryRead` included (SKL-20); only what the
listings show follows `X-MCP-Via`. The mode comes from `X-MCP-Via` alone, never from what one
request declares: a `skills/list` whose `_meta` declares the Skills extension is answered as its
mode says. An `X-MCP-Listed` that wins over the preset (DLV-3) is honoured in every mode, even
where it lists a kind twice: `skills` under `extension`, `prompts` or `agents` under `mcp`.
```

DLV-10, whole:

```markdown
**DLV-10.** Hiding is unlisting, never unserving. In every mode each plugin prompt still answers
`prompts/get`, each skill `skills/get`, each agent `agents/get`, every file `resources/read` and
every folder `resources/directory/read`, all under the request's view (PLUG-54). The server's own
prompts are always in `prompts/list`. The skills of a catalogue it serves with `skills.serve` are
listed as the plugins' are, one way per mode: in `resources/list` as `X-MCP-Listed` says (DLV-8),
and in `skills/list` under `extension` and `local`, never under `mcp`. Under `mcp` and
`extension`, the kb-agents hook installs the plugins' agents from `agents/list`; under `local`,
the installed plugin brings them. A `skills/list` that lists none of the plugins' skills, under
`mcp` and `local`, builds nothing for them, so a view that fails (PLUG-53) fails no such listing.

This holds where `QuickMCP` resolves delivery. A catalogue served with `skills.serve` on a FastMCP
server no `QuickMCP` wraps lists its skills in both `resources/list` and `skills/list`, as it
always has.
```

After DLV-10:

```markdown
### Where each kind comes from

| Via | skills | prompts | agents |
|---|---|---|---|
| `mcp` | `resources/list` rows, the server's own included | `prompts/list` | the kb-agents hook, from `agents/list` |
| `extension` | `skills/list`, the server's own included | `prompts/list` | the kb-agents hook, from `agents/list` |
| `local` | the installed plugin; the server's own in `skills/list` | the installed plugin; the server's own in `prompts/list` | the installed plugin |

Agents switch the way skills do once Claude Code takes the agents extension (PLUG-27 is
unchanged).

### Edge cases

| Case | What a client sees |
|---|---|
| `mcp`, `X-MCP-Listed` none | skills listed nowhere; every one reads, and `skills/get` answers; the instructions' `_index.md` finds them |
| `mcp`, a `skills/list` whose `_meta` declares Skills | still `mcp`: no plugin's and none of the server's own skills listed |
| `extension` with an explicit `X-MCP-Listed: skills` | skills in `skills/list` and as rows, both capped alike (the opt-in) |
| `mcp` with an explicit `X-MCP-Listed: prompts` or `agents` | those kinds as rows and in `prompts/list` / `agents/list` (the opt-in) |
| the server's own `skills.serve` skills | `mcp` rows; `extension` `skills/list`; `local` `skills/list`; rows anywhere an explicit `X-MCP-Listed` names `skills` |
| a `skills.serve` catalogue on a FastMCP server no `QuickMCP` wraps | rows and `skills/list` both, in every request (DLV-10) |
| `skills/get`, `resources/read`, `resources/directory/read` under any mode | answer, under the view |
| a legacy 2025-11-25 session | resolved per request as on 2026-07-28; `initialize` declares Skills (SKL-22) in every mode |
| the cap and the handshake count | the cap cuts the mode's listing; `Resolved.skills` counts it (DLV-11) |
| `-p` / the SDK under `extension` | no skills listed: they never call `skills/list` (Known limits) |
```

DLV-11:
- At the end of the `extensions` bullet, add: "Instructions key on `via`, not on it: no
  declaration chooses a mode (DLV-9)."
- The `skills` bullet up to "It is counted on" becomes:

```markdown
- `skills`, a `kubed.mcp.delivery.SkillCount`, a frozen dataclass of `listed`, how many skills the
  request lists, the server's own included, in the listing its mode lists skills in: under `mcp`
  the `SKILL.md` rows of `resources/list`, as `X-MCP-Listed` gives them, and under `extension` and
  `local` `skills/list`; and `cut`, how many of the plugins' skills the cap left out of that
  listing. A listing that shows no plugin skill (`local`, or `mcp` with `X-MCP-Listed` leaving out
  `skills`) cuts none, and counting it builds nothing. It is counted on
```

  Keep the rest of the bullet.

DLV-17:
- In the first paragraph, "It cuts `skills/list`'s entries and the `SKILL.md` rows of
  `resources/list`, and so `list_resources`' (DLV-6)." becomes "It cuts the listing the request's
  mode lists skills in (DLV-9): the `SKILL.md` rows of `resources/list`, and so
  `list_resources`' (DLV-6), or `skills/list`'s entries. When an explicit `X-MCP-Listed` shows
  skills in both, it cuts both by the same rule."
- Rule 1 becomes "The server's own skills, those of each catalogue it serves with `skills.serve`,
  are never cut (DLV-8, DLV-10), and are listed wherever the mode lists skills, as SKL-23 serves
  them. They all count toward the cap, those `skills/list` withholds from a caller (SKL-23)
  included."
- The paragraph after the rules, from "Among the plugins' skills" up to "so it can show skills
  `skills/list` does not.", becomes:

```markdown
When both listings show skills, `skills/list` keeps the first that fit of those it serves the
caller, so one it withholds (SKL-23) gives its place to the next, and `resources/list` fills the
same room from the build's rows: the two can differ by such a skill. Under `X-MCP-Via: local`,
`skills/list` lists none of the plugins' skills (DLV-9), so none is cut there; a `resources/list`
that lists skills anyway, by an explicit `X-MCP-Listed: skills`, keeps the first plugin rows that
fit the same room.
```

After DLV-15:

```markdown
### Captured declarations

Why the table has no row for Claude Code. Claude Code 2.1.332 was captured on 2026-11-27 against
an echo server that answers `server/discover` at 2026-07-28 and declares Skills:

| Client | User-Agent | First request | Extensions declared | Calls `skills/list` |
|---|---|---|---|---|
| `claude -p` | `claude-code/2.1.332 (sdk-cli)` | `server/discover` 2026-07-28 | `tasks`, every request | never |
| Agent SDK spawn (VS Code, stream-json) | `claude-code/2.1.332 (claude-vscode, agent-sdk/0.3.332)` | same | `tasks`, every request | never |
| either, discover refused | — | `initialize` 2025-11-25 | none (`extensions` absent) | — |
| interactive Claude Code (VS Code) | `claude-code/2.1.332 (claude-vscode, agent-sdk/0.3.332)` | same | `tasks`; plus `skills` on `skills/list` only | yes |

- All send clientInfo `claude-code` / "Claude Code" / `2.1.332`, roots `listChanged`, and
  elicitation form and url.
- The interactive order is discover → `prompts/list` → `skills/list` → `resources/list` →
  `tools/list`. A skill's `SKILL.md` is read with plain `resources/read`, declaring `tasks` only.
  It never sends `initialize`, `subscriptions/listen`, `resources/templates/list`,
  `resources/directory/read` or `skills/get`, and it shows a skill as `<server>:<skill>`.
- Its discover is byte-for-byte the SDK spawn's, and its Skills declaration rides on one request.
  So neither clientInfo nor a declaration chooses the mode: every client gets `X-MCP-Via`'s
  default, `mcp`, unless it sends one.

### Known limits

- A config that interactive Claude Code shares with `claude -p`, the SDK or a generic subagent
  cannot serve both natively. With `X-MCP-Via: extension` there, `-p` lists no skills, because it
  never calls `skills/list`.
- The recommendation: `-p`, the SDK and the runners use the default `mcp`, which works, subagents
  included. `mcp` resources reach the most clients today; `extension` is newer and has gaps.
- Untested, and easier said than done: a defined subagent (an agent file with frontmatter) might
  carry its own MCP settings, such as another `X-MCP-Via`. It is for a later test, not a promise.
- Claude Code and the MCP protocol move fast, and agentgateway 1.8
  ([#82](https://github.com/kubed-io/quick-mcp/issues/82)) is pending. Either may change this.
```

SKL-8: "A plugin's skills are listed only when the request lists skills, as it does by default
(DLV-8)." becomes "A plugin's skills, and those of a catalogue served with `skills.serve`, are
listed only when the request lists skills, as it does by default under `mcp` (DLV-8). On a FastMCP
server no `QuickMCP` wraps, a catalogue's rows are always listed (DLV-10)."

SKL-9 and SKL-26: each "resource-mode clients" becomes "clients under `X-MCP-Via: mcp` (DLV-9)".

SKL-23's bullet: "as under `X-MCP-Via: local`" becomes "as under `mcp` and `local`".

- [ ] **Step 2: Add the changelog lines**

Under `## [Unreleased]`, exactly:

```markdown
### Changed

- Each delivery mode lists a skill one way, a server's own included: `mcp` as a resource, `extension` and `local` in `skills/list`.
- `X-MCP-Via: extension` lists the plugins' prompts.

### Fixed

- A delivery cap thousands of digits long is ignored with a warning instead of failing the request.
```

- [ ] **Step 3: Check**

Run: `git -C docs diff` and `git diff CHANGELOG.md`
Expected:
- the spec changes are exactly the edits above, and every DLV/SKL id they cite exists;
- `[Unreleased]` holds the two sections, and no version heading was added.

Run: `pytest`, then `ruff check .`
Expected: all pass.

- [ ] **Step 4: Commit the wiki, then the pointer and the changelog**

```bash
git -C docs switch issue-80 2>/dev/null || git -C docs switch -c issue-80
git -C docs add superpowers/specs/delivery.md superpowers/specs/skills.md superpowers/plans/2026-11-27-one-listing-per-mode.md
git -C docs commit -m "DLV-8 to DLV-11, DLV-17: each mode lists a kind one way; the cap guard"
git -C docs push -u origin issue-80
git add docs CHANGELOG.md
git commit -m "docs: one listing per mode in DLV and SKL, and the changelog"
```
