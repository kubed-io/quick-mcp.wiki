# Via, instructions per request, and a client's default Implementation Plan

> **History.** Written 2026-11-25 for #22 (quick-mcp#43), step 6 of
> [material delivery](2026-11-24-material-delivery-design.md) and the family's last step, after #21.
> What it builds is in the living spec: [delivery](../specs/delivery.md) DLV-9 to DLV-14, DLV-15
> (new), DLV-3's levels 4 and 6, and DLV-16's `Kb-Via` row, plus [gateway](../specs/gateway.md)
> GW-9. Those rows were rewritten this round from #22's approved notes and stay *(proposed)* until
> the task that builds each one drops the tag. The tasks also edit [app](../specs/app.md) APP-12.
> No separate design file: the rows are the spec, and the calls below them are here.

> **For agentic workers:** REQUIRED SUB-SKILL: Use skill://superpowers/subagent-driven-development/SKILL.md (recommended) or skill://superpowers/executing-plans/SKILL.md to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:**
- A client says how it takes a server's material (`X-MCP-Via: mcp | extension | local`), and the
  listings stop showing what it already has, while everything still reads.
- A server writes its instructions per request from what the request resolved, and every handshake
  says what it resolved.
- A server sets a client's defaults from its `clientInfo`, and kubed-mcp knows VS Code's.

**Architecture:**
- `kubed/mcp/delivery.py` gains:
  - the `Via` input;
  - the public `Resolved`, which replaces `_Resolved`;
  - two levels: the server's per-client default and the known-clients table;
  - the readers of a request's `clientInfo` and declared extensions.
- The plugin layer's four listers read `_resolved().via`. Their getters do not.
- A new private middleware, `kubed/mcp/_handshake.py`, writes `instructions` and
  `_meta["io.kubed/delivery"]` into the `initialize` and `server/discover` results.

**Tech Stack:** Python 3.11+, FastMCP `>=4.2,<5`, pytest, ruff.

**Spec:** [`docs/superpowers/specs/delivery.md`](../specs/delivery.md). The rows are the contract.
#22's notes in quick-mcp#22 are the brief, approved by Dr K (`spec approved`, 2026-11-25). This
plan records the calls they leave to the builder.

## The design this settles

1. **`Via` is one more `_INPUTS` row**, with query `via`, attribute `via`, built-in `"mcp"`, and the
   rule `"it is mcp, extension or local"`. It is resolved by #21's walk and warned the same way.
   `blank=False`, `plus=False`.
2. **The preset ranks at the level its `Via` value came from** (DLV-3, DLV-9; Dr K, 2026-11-25,
   changing this plan's first draft). The walk resolves `Via` first and keeps the index of the
   level that answered it, then walks `Listed`'s levels up to and including that index, with
   `_PRESET[via]` as its end:
   - `mcp` gives `{skills}`;
   - `extension` and `local` give `{}`.

   So a client's `X-MCP-Via: local` lists none over a config that lists skills, and only an
   `X-MCP-Listed` from the same level or an earlier one beats the preset. A `Via` the server
   supplies (`delivery_default`, the config) or the client table puts its preset at that level,
   and with none the preset is the built-in default. For the indexes to line up, `Via` and
   `Listed` have the same levels: the config level is always there for an input with a `Delivery`
   attribute, giving nothing when the config gives nothing. The listings of DLV-9's other three
   columns follow `via` itself, whatever `listed` resolved to.
3. **`Resolved` is public**, `kubed.mcp.delivery.Resolved`. It is a frozen dataclass with these
   fields:
   - `resources: str`;
   - `listed: frozenset[str]`;
   - `via: str`;
   - `prefix: str | None`;
   - `extensions: frozenset[str] | None = None`.

   It replaces `_Resolved` by name. `_resolved()` keeps its name and returns one, so
   selenium-flow's option A keeps working until it moves to option B (`mcp.instructions`).
   `extensions` is resolved with the rest, once per request, so every reader sees one answer.
4. **A level reads one `_Asked`, not `values`.** The new type is
   `Level = Callable[[_Asked], Found | None]`, and `_Asked` is a frozen dataclass with three
   fields:
   - `values: tuple[Values, Values] | None`;
   - `client: Implementation | None`;
   - `answer: object | None`, which is `delivery_default`'s answer, asked once per resolution.

   `_header`, `_query` and the config level read `asked.values`. The two #21 tests that append a
   stand-in `lambda values: ...` still pass unchanged, since the lambda ignores its argument.
5. **The levels, in DLV-3's order:**
   1. `<Prefix>-<Name>`;
   2. `X-MCP-<Name>`;
   3. the query;
   4. `delivery_default`;
   5. the config;
   6. the client table.

   With no `header_prefix`, the first goes. Levels 4 and 6 exist only for inputs with a `Delivery`
   attribute, which leaves out `Resource-Prefix`.

   #16's message put DLV-14 at "index 2 with a `header_prefix`, 1 without". Counted from 0, that
   is *before* the query, which contradicts the order the same message spells out. This plan
   follows the spelled-out order, which is also DLV-3's.
6. **`delivery_default` is asked once per resolution**, when the resolver has one, whether or not
   a walk reaches level 4. That makes "called once when the inputs are resolved" exact, and it is
   the only way the call count is testable.
   - An `fn` that raises is logged at error on `kubed.mcp.delivery` and answers None.
   - Each attribute is coerced as the config's is: a string, or for `listed` a collection joined
     with `,`.
   - An untaken value falls through, warned once as `delivery_default <attr>`.
7. **The client table is module data:**

   ```python
   _KNOWN_CLIENTS = MappingProxyType(
       {"Visual Studio Code": _Partial(resources="off")}
   )
   ```

   - `_Partial` is a private frozen dataclass of three `str | None` fields, defaulting to None,
     which satisfies `Delivery`.
   - Matching is `name.startswith(key)`, case-sensitive, and the longest key wins.
   - The level's source is `f"known client {key}"`. Its values are always valid, so it never warns.
8. **Where `clientInfo` is read** (DLV-14): `_client_info(context) -> Implementation | None`.
   1. On `initialize`, from `context.message.clientInfo`.
   2. Otherwise, from the request's `_meta["io.modelcontextprotocol/clientInfo"]`, validated as an
      `Implementation`. The message is a model on built-in methods and a `Mapping` on extension
      methods, as `_TakeThePrefix` already handles.
   3. Otherwise, from the session's initialize params, through `_session_client_info()`, its own
      function so a test can make it raise.
   4. Otherwise None.

   Any exception in a lookup, or a value that does not validate, counts as none, and the next
   source is tried.
9. **Where `extensions` is read** (DLV-11): `_extensions(context) -> frozenset[str] | None`.
   - On `initialize`, it is the keys of `context.message.capabilities.extensions`, an empty
     `frozenset` when the client declares none.
   - On any other request, it is read from the same source FastMCP 4.2's
     `client_supports_extension` reads. Task 3 Step 1 reads that source. It is the full set of
     ids, not one bool.
   - A failed lookup is None.
10. **Hiding is done in the listers, and the getters are left alone:**
    - `_Prompts._list_prompts` gives `[]` unless `via == "mcp"`.
    - `_Prompts._get_prompt(name, version)` searches every prompt of the pinned build, so it does
      not depend on how the base class finds a prompt.
    - `AgentsExtension` gains `async def _listed(self) -> Sequence[Agent]`, which defaults to
      `_agents()`, and `list_agents` reads it. `_Agents._listed` gives `()` under `local`.
      `get_agent` still searches `_agents()`.
    - `skills/list`: under `local`, it drops `_Skills`' entries alone. Task 1 Step 1 picks the
      hook:
      - if FastMCP's `skills/list` handler asks its providers through a method that `skills/get`
        does not use, `_Skills` overrides that method;
      - otherwise, `SkillsExtension` wraps its `skills/list` binding and drops every entry whose
        URI is a `SKILL.md` of a provider whose `_skills_listed()` is False.

      `EntryOnlySkillProvider._skills_listed(self) -> bool` defaults to True, and `_Skills`
      returns `_resolved().via != "local"`. Either way `skills/get` is untouched.
11. **The handshake middleware**, `_handshake._Describe`, is added by `QuickMCP.__init__` after the
    inserts, appended with `add_middleware`. It can sit anywhere inside `_ResolveScope`. It does
    two things:
    - **The echo.** Every `initialize` and `server/discover` result gets
      `_meta["io.kubed/delivery"]`, merged into any `_meta` already there. This is on every
      `QuickMCP` server, with or without a plugin. It is the one named change to the handshake's
      bytes, and it is outside the parity dumps.
    - **The instructions.** With an `fn` set, `fn(_resolved())` is called once per handshake
      result. A string is written as `gateway.prefixed(text, prefix)`. None, a raise or a
      non-string keeps the built instructions, and the last two are logged at error on
      `kubed.mcp.delivery`.
12. **`server/discover`.** Task 3 Step 1 finds the hook, in this order of preference:
    1. a `Middleware` method FastMCP 4.2 calls for it;
    2. `on_request` with `context.method == "server/discover"`, if its result passes back through
       the middleware;
    3. failing both, a wrap of the discover handler. This is the one private touch, recorded in
       the module docstring as `_own_tool`'s is.
13. **The public names are all additive.** There are no `BREAKING:` lines.
    - In `kubed.mcp.delivery.__all__`: `Resolved`, `Instructions = Callable[[Resolved], str | None]`
      and `DeliveryDefault = Callable[[Implementation | None], Delivery | None]`.
    - `QuickMCP.instructions(fn)` and `QuickMCP.delivery_default(fn)`. Both return `fn`, and a
      second call replaces the first.
    - `Implementation` is `mcp_types.Implementation`, already reachable as
      `kubed.mcp.protocol.types.Implementation`.

## Global Constraints

- `fastmcp>=4.2,<5`. Python 3.11 is the floor, and it gates every PR.
- `kubed/` has no `__init__.py` (PEP 420).
- `docs/` is the wiki. Commit there on its branch `issue-22`, push it, then commit the `docs`
  pointer here. Never push the wiki's `master`.
- Changelog: edit only `[Unreleased]`, one short line per entry, all under `### Added`. Each task
  adds its own lines.
- Every task must pass two checks from the repository root, after `pip install -e .[test,tasks]`:
  - `pytest`, which `test.yml` runs;
  - `ruff check .`, which `lint.yml` runs.
- Tests go through a `Client`, over `gateway_server.over_http` wherever a header or query is sent,
  with no network, and `pytestmark = pytest.mark.unit`.
  - The legacy handshake is `mode="legacy"`.
  - `server/discover` is the default mode.
  - A client is named with FastMCP `Client`'s `client_info=`; Task 2 Step 1 confirms the keyword.
- Parity: with no input sent and a client matching no row, every listing, tool and read is what it
  is today. `tests/test_listed.py`, `tests/test_resource_tools.py` and
  `tests/test_delivery_inputs.py` pass unchanged, except where a task names an edit.

## Review Focus

1. **A malformed `clientInfo`.** The modern request's `_meta` holds a string, or a dict with no
   `name`.
   - A person expects it to count as no name, then the session's to answer, and never a failed
     request.
   - Test in Task 2.
2. **A `delivery_default` or `instructions` callable that raises, or returns the wrong type.**
   - A person expects the next level, or the built instructions, and an error in the log.
   - Tests in Task 2 and Task 3.
3. **`local` with the server's own material beside the plugins'.** A server has its own prompt and
   a `skills.serve` catalogue.
   - A person expects both still listed under `local` and `extension`, and every plugin entry
     still answering its `get`.
   - Test in Task 1.
4. **`X-MCP-Via` invalid or empty.** `via=bogus`, `X-MCP-Via: " LOCAL "`, `X-MCP-Via:` empty.
   - A person expects one warning and `mcp` for the bogus value.
   - They expect `local` for the second.
   - They expect the next source, with no warning, for the empty one.
   - Test in Task 1.
5. **Instructions behind a gateway prefix.** An `fn` returns text naming `skill://lib/guide/SKILL.md`
   while the request sends `X-MCP-Resource-Prefix: kb+`.
   - A person expects `kb+skill://…` in the instructions, and `"prefix": "kb+"` in the echo.
   - Test in Task 3.

---

### Task 1: `X-MCP-Via` and the listings that follow it (DLV-2's `Via` row, DLV-4's `via`, DLV-9, DLV-10, DLV-16's `Kb-Via`)

**Files:**
- Modify: `kubed/mcp/delivery.py`:
  - add `_take_via`, the `Via` row and `_PRESET`;
  - add `Resolved`, which replaces `_Resolved`;
  - `_Resolver.resolve` walks `Via` before `Listed`;
  - `_INPUTS["Listed"].default` goes unused: the walk is given the preset.
- Modify: `kubed/mcp/plugins.py`:
  - `_Prompts._list_prompts` and `_Prompts._get_prompt`;
  - `_Skills`, by the Step 1 hook;
  - `_Agents._listed`.
- Modify: `kubed/mcp/agents.py` (`AgentsExtension._listed`, which `list_agents` reads)
- Modify: `kubed/mcp/skills.py`, only if Step 1 picks the wrap: `EntryOnlySkillProvider._skills_listed`,
  and the `skills/list` wrap in `SkillsExtension.methods`.
- Modify: `tests/test_delivery_inputs.py`. `snapshot()` gains `"via"`, and
  `test_on_stdio_the_defaults_answer` expects `"via": "mcp"`.
- Create: `tests/test_via.py`
- Modify these specs:
  - `docs/superpowers/specs/delivery.md`:
    - drop *(proposed)* from DLV-9, DLV-10, DLV-2's `X-MCP-Via` row and DLV-16's `Kb-Via` row;
    - in DLV-4, drop the sentence "*(proposed)* `via` is read once DLV-9 is built.";
    - in DLV-3, drop the *(proposed)* before "`X-MCP-Listed`'s default at level 7".
- Modify: `CHANGELOG.md`

**Interfaces:**
- Consumes: #21's `_INPUTS`, `_Resolver`, `_walk`, `_config_level` and `_ResolveScope`.
- Produces, in `kubed/mcp/delivery.py`:
  - `_VIAS = ("mcp", "extension", "local")`;
  - `_take_via(raw: str) -> str`, which strips and lowercases, and raises `ValueError` outside
    `_VIAS`;
  - `_PRESET: Mapping[str, frozenset[str]]`, set to
    `{"mcp": frozenset({"skills"}), "extension": frozenset(), "local": frozenset()}`;
  - `@dataclass(frozen=True) class Resolved`, design call 3, in `__all__`;
  - `_Resolver._walk(self, entry, values, warn, default, upto=None) -> tuple[Any, int]`, where
    `default` is the walk's end, `upto` the number of levels walked (all when None), and the int
    the index of the level that answered, or the number walked when the default did. Task 2
    retypes `values` as `_Asked`.
- Produces, in `kubed/mcp/agents.py`: `AgentsExtension._listed(self) -> Sequence[Agent]` (async).
- Produces, in `kubed/mcp/plugins.py`: `_Prompts._get_prompt(self, name: str, version: VersionSpec | None = None) -> Prompt | None`.

- [ ] **Step 1: Read the installed FastMCP.** Find three things:
  - which `Provider` method `prompts/get` reaches (`_get_prompt`, or a listing), and how the base
    one matches `version`;
  - how `skills/list` gathers its entries, through which provider method, and whether `skills/get`
    shares it;
  - the shape of a `skills/list` entry, which field holds its `SKILL.md` URI.

  Pick design call 10's `skills/list` hook from what you find and say which in the commit. If
  `prompts/get` cannot reach a prompt that `_list_prompts` leaves out, even with `_get_prompt`
  overridden, stop and report on the PR.

- [ ] **Step 2: Write the failing tests** in `tests/test_via.py`. The server is `copy(tmp_path)`,
  the demo plugin, which has skills, commands and agents. It also has these of its own:
  - a prompt `own_prompt`;
  - a resource `state://own`;
  - a `skills.serve` catalogue of one skill, `skill_server.make_skill`.

  `PLUGIN_PROMPTS`, `PLUGIN_SKILLS` and `PLUGIN_AGENTS` are what each listing gives under no input,
  less the server's own.

```python
async def lists(client) -> dict[str, list[str]]:
    # {"prompts": names, "skills": SKILL.md URIs, "agents": names, "resources": URIs}

@pytest.mark.parametrize("by", ["header", "query", "kb-header"])  # kb-header: header_prefix="Kb", Kb-Via
async def test_local_lists_none_of_the_plugins(tmp_path, by):
    got = await lists(client)
    assert got["prompts"] == ["own_prompt"]
    assert got["skills"] == [OWN_SKILL]
    assert got["agents"] == []
    assert got["resources"] == [OWN_SKILL, "state://own"]       # sorted; listed preset is none

async def test_extension_drops_prompts_and_keeps_the_extensions(tmp_path):
    assert got["prompts"] == ["own_prompt"]
    assert sorted(got["skills"]) == sorted([*PLUGIN_SKILLS, OWN_SKILL])
    assert got["agents"] == PLUGIN_AGENTS
    assert not any(u.startswith(("skill://t/", "prompts://", "agents://")) for u in got["resources"])

async def test_mcp_is_today(tmp_path):
    # no input, X-MCP-Via: mcp, and ?via=mcp: lists() equals each other and the pre-change shape
    # (plugin prompts + own_prompt, every skill, every agent, SKILL.md rows + own)

@pytest.mark.parametrize("via", ["extension", "local"])
async def test_every_get_answers_in_every_mode(tmp_path, via):     # DLV-10, Review Focus 3
    # for each name in PLUGIN_PROMPTS: client.get_prompt(name) renders as under mcp
    # skills/get of each PLUGIN_SKILLS entry, agents/get of each PLUGIN_AGENTS name: equal to mcp's
    # resources/read of a SKILL.md, a prompts:// file and an agents:// file: equal to mcp's

@pytest.mark.parametrize("via", ["extension", "local"])
async def test_an_explicit_listed_beats_the_preset(tmp_path, via):
    # headers {"X-MCP-Via": via, "X-MCP-Listed": "skills,agents"}: resources/list has the plugin
    # SKILL.md rows and agents:// rows; prompts/list still only own_prompt

async def test_a_client_via_beats_a_config_listed(tmp_path):      # design call 2
    # config(listed="skills") with X-MCP-Via: local -> resources/list has no plugin SKILL.md row;
    # config(listed="skills", via="local") -> the config's listed, the same level, lists them

async def test_a_config_sets_via(tmp_path):                        # DLV-4
    # config(via="local"), no input: lists() as under local; X-MCP-Via: mcp beats it

@pytest.mark.parametrize(("raw", "via", "warned"), [
    (" LOCAL ", "local", 0), ("bogus", "mcp", 1), ("", "mcp", 0),   # Review Focus 4
])
async def test_via_values(tmp_path, raw, via, warned, caplog):
    # header X-MCP-Via=raw: snapshot()["via"] == via; len(warnings(caplog)) == warned, naming "header X-MCP-Via"

async def test_an_empty_via_header_falls_to_the_query(tmp_path):
    # {"X-MCP-Via": ""} + ?via=local: "local", no warning
```

  In `tests/test_delivery_inputs.py`, `snapshot()` gains `"via": r.via`.

- [ ] **Step 3: Run them to see them fail**

  Run: `pytest tests/test_via.py -v`
  Expected: FAIL. `Resolved` has no `via`, and `X-MCP-Via` changes nothing. `test_mcp_is_today`
  passes already.

- [ ] **Step 4: Implement** the Interfaces above, with design calls 1, 2, 3 and 10.

- [ ] **Step 5: Run** `pytest` and `ruff check .`. Expected: all pass. `tests/test_listed.py`,
  `tests/test_agents.py` and `tests/test_plugins.py` pass unchanged.

- [ ] **Step 6: Spec and changelog** (the Files list above). Under `### Added`:
  "`X-MCP-Via: extension` or `local` (or `?via=`) stops listing what a client's hook or local
  install already has, while every read still answers."

- [ ] **Step 7: Commit** (the wiki first, then here):
  `feat(delivery): X-MCP-Via presets what each listing shows`

---

### Task 2: A client's default, and kubed-mcp's known clients (DLV-3, DLV-14, DLV-15)

**Files:**
- Modify: `kubed/mcp/delivery.py`. Add these:
  - `_Asked`, with `Level` retyped;
  - `_Partial` and `_KNOWN_CLIENTS`;
  - `_client_info`, `_session_client_info`, `_default_level` and `_known_level`;
  - `DeliveryDefault`, in `__all__`;
  - `_Resolver.default` and `_Resolver._answer`.

  `_ResolveScope` passes the client to `resolve`. `_resolved()` off a request passes
  `_client_info(None)`.
- Modify: `kubed/mcp/app.py` (`QuickMCP.delivery_default`)
- Create: `tests/test_client_defaults.py`
- Modify these specs:
  - `docs/superpowers/specs/delivery.md`: drop *(proposed)* from DLV-14 and DLV-15, and delete
    DLV-3's sentence "*(proposed)* Levels 4 and 6 are read once DLV-14 and DLV-15 are built."
  - `docs/superpowers/specs/app.md`: APP-12 gains "`mcp.delivery_default(fn)` sets a client's
    defaults from its `clientInfo` (DLV-14)."
- Modify: `CHANGELOG.md`

**Interfaces:**
- Consumes: `Resolved` and the `Via` walk from Task 1.
- Produces, in `kubed/mcp/delivery.py`:
  - `@dataclass(frozen=True) class _Asked`, design call 4.
    `Level = Callable[[_Asked], Found | None]`.
  - `@dataclass(frozen=True) class _Partial` with `resources`, `listed` and `via`, each
    `str | None = None`. `_KNOWN_CLIENTS: Mapping[str, _Partial]` is design call 7.
  - `DeliveryDefault = Callable[[Implementation | None], Delivery | None]`, with `Implementation`
    from `mcp_types`.
  - `_client_info(context: Any | None) -> Implementation | None`, design call 8.
    `_session_client_info() -> Implementation | None` reads the current context's session.
  - `_default_level(entry: _Input) -> Level`. It reads `getattr(asked.answer, entry.attr, None)`,
    coerced as `_config_level` coerces, with source `f"delivery_default {entry.attr}"`.
    `_config_level`'s coercion becomes a shared `_raw(entry, value) -> str | None`.
  - `_known_level(entry: _Input) -> Level`, design call 7.
  - `_Resolver.default: DeliveryDefault | None = None`.
    `_Resolver.resolve(values, client=None, extensions=None, *, warn=True) -> Resolved` asks
    `_answer(client)` once (design call 6), and builds the levels in design call 5's order.
    `extensions` is passed through to `Resolved` and is filled from Task 3.
- Produces, in `kubed/mcp/app.py`:
  `def delivery_default(self, fn: DeliveryDefault) -> DeliveryDefault`, which sets
  `self._resolver.default`. Its docstring comes from DLV-14.

- [ ] **Step 1: Read the installed FastMCP and MCP SDK.** Find four things:
  - what `context.message` is for `initialize` in a middleware's `on_request`, and its
    `clientInfo`;
  - where a modern request's `_meta` sits on the message, for a built-in method and for an
    extension method;
  - how a session's initialize params are reached from `get_context()` on a legacy connection;
  - `Client`'s keyword for `clientInfo`, and whether the default mode sends it in each request's
    `_meta["io.modelcontextprotocol/clientInfo"]`.

  If the default-mode client sends no `clientInfo` in `_meta`, test that source by a raw request
  that carries it, and say so in the commit.

- [ ] **Step 2: Write the failing tests** in `tests/test_client_defaults.py`. Reuse
  `test_delivery_inputs`' `server()`, `config()`, `seen()` and `warnings()`. `VSC` is
  `Implementation(name="Visual Studio Code", version="1.99")`, and `INSIDERS` is
  `"Visual Studio Code - Insiders"`.

```python
@pytest.mark.parametrize("name", ["Visual Studio Code", "Visual Studio Code - Insiders"])
@pytest.mark.parametrize("mode", ["legacy", "auto"])          # the session's, and the request's _meta
async def test_vs_code_gets_resources_off(name, mode):
    assert (await seen(client))["resources"] == "off"
    assert "list_resources" in [t.name for t in await client.list_tools()]   # with a plugin served

@pytest.mark.parametrize("name", ["visual studio code", "VS Code", "Claude Code", "Code"])
async def test_other_names_match_no_row(name):                # case-sensitive prefix
    assert (await seen(client))["resources"] == "on"

def test_no_client_info_gives_the_built_ins():                 # off any request
    assert delivery._client_info(None) is None
    assert mcp._resolver.resolve(None).resources == "on"         # no client: no row, the built-in

@pytest.mark.parametrize("beats", ["header", "query", "delivery_default", "config"])
async def test_a_servers_setting_beats_the_row(beats):
    # VSC plus resources "on" at `beats`: "on"

async def test_the_longest_prefix_wins(monkeypatch):
    # monkeypatch delivery._KNOWN_CLIENTS with {"Visual": _Partial(resources="off"),
    #   "Visual Studio Code": _Partial(resources="on")}: VSC -> "on"; "Visual Basic" -> "off"

async def test_delivery_default_gets_the_client_once_per_request():
    calls = []
    @mcp.delivery_default
    def fn(info): calls.append(info); return SimpleNamespace(resources="off", listed=None, via="local")
    # legacy, VSC: two tool calls; each call's resolution saw info.name == "Visual Studio Code";
    # len(calls) == number of outer requests (count them with a Middleware, as #21's nested test does)
    assert (await seen(client))["via"] == "local"

async def test_delivery_default_returning_none_leaves_every_input():
    # fn returns None: seen() is the built-ins

async def test_delivery_default_returns_a_listed_collection():
    # fn returns SimpleNamespace(listed=["prompts"], ...): ["prompts"]

async def test_an_invalid_default_falls_through_named(caplog):
    # fn returns resources="maybe", config resources "off": "off"; one warning
    # starting "delivery_default resources 'maybe' is ignored"

async def test_a_raising_delivery_default_gives_nothing(caplog):         # Review Focus 2
    # fn raises: seen() is the built-ins; one error record on kubed.mcp.delivery; the request succeeds

@pytest.mark.parametrize("meta", ["Visual Studio Code", {"version": "1"}, 3])
async def test_a_malformed_meta_client_info_counts_as_none(meta):        # Review Focus 1
    # a request whose _meta["io.modelcontextprotocol/clientInfo"] is `meta`, on a legacy session
    # named VSC: "off" (the session answers); with no session: "on"

async def test_a_failed_session_lookup_counts_as_none(monkeypatch):
    # monkeypatch delivery._session_client_info to raise RuntimeError; legacy VSC with no _meta: "on"
```

- [ ] **Step 3: Run them to see them fail**

  Run: `pytest tests/test_client_defaults.py -v`
  Expected: FAIL. There is no `delivery_default` and no table row, so VS Code gets `"on"`.

- [ ] **Step 4: Implement** the Interfaces above, with design calls 4 to 8.

- [ ] **Step 5: Run** `pytest` and `ruff check .`. Expected: all pass. `tests/test_delivery_inputs.py`
  passes, its stand-in levels included.

- [ ] **Step 6: Spec and changelog** (the Files list above). Under `### Added`:
  - "`mcp.delivery_default(fn)` sets a client's delivery defaults from its `clientInfo`."
  - "VS Code clients get `list_resources` and `read_resource` with no header sent."

- [ ] **Step 7: Commit:** `feat(delivery): a client's default from its clientInfo, and VS Code's built in`

---

### Task 3: Instructions per request, and the handshake says what it resolved (DLV-11, DLV-12, DLV-13, GW-9)

**Files:**
- Create: `kubed/mcp/_handshake.py` (`_Describe`)
- Modify: `kubed/mcp/delivery.py`:
  - add `_extensions` and `Instructions` (in `__all__`);
  - `_ResolveScope` passes `extensions` to `resolve`, and `_resolved()` off a request passes
    `_extensions(None)`.
- Modify: `kubed/mcp/app.py`:
  - `self._instructions: Instructions | None = None`;
  - append `_Describe(lambda: self._instructions)`;
  - add `QuickMCP.instructions`.
- Create: `tests/test_handshake.py`
- Modify these specs:
  - `docs/superpowers/specs/delivery.md`: drop *(proposed)* from DLV-11, DLV-12 and DLV-13.
  - `docs/superpowers/specs/gateway.md`: drop *(proposed)* from GW-9.
  - `docs/superpowers/specs/app.md`: APP-12 gains "`mcp.instructions(fn)` writes the
    instructions per request (DLV-11)."
  - `docs/superpowers/plans/2026-11-24-material-delivery-design.md`: the History gains "Step 6 is
    built (quick-mcp#43): DLV-9 to DLV-15 and GW-9, which ends the family."
- Modify: `CHANGELOG.md`

**Interfaces:**
- Consumes: `Resolved` (Task 1), `_Resolver.resolve(..., extensions=)` (Task 2), and
  `gateway.prefixed`.
- Produces:
  - In `kubed/mcp/delivery.py`:
    - `Instructions = Callable[[Resolved], str | None]`;
    - `_extensions(context: Any | None) -> frozenset[str] | None`, design call 9;
    - `_ECHO_ORDER = ("skills", "prompts", "agents")`;
    - `_echo(r: Resolved) -> dict`, which gives
      `{"resources": r.resources, "listed": [k for k in _ECHO_ORDER if k in r.listed], "via": r.via, "prefix": r.prefix}`.
  - In `kubed/mcp/_handshake.py`:
    - `META_KEY = "io.kubed/delivery"`;
    - `class _Describe(Middleware)`, built as
      `__init__(self, instructions: Callable[[], Instructions | None])`, with the hooks Step 1
      picks (design call 12);
    - `_describe(result: Any, fn: Instructions | None) -> None`, which follows design call 11 and
      changes `result` in place.
  - In `kubed/mcp/app.py`: `def instructions(self, fn: Instructions) -> Instructions`. Its
    docstring comes from DLV-11.

- [ ] **Step 1: Read the installed FastMCP.** Find four things:
  - how `server/discover` is answered, and which hook in design call 12's order sees its result;
  - the discover result's `instructions` and `_meta` fields;
  - where `client_supports_extension` reads a client's extensions, on a legacy session and on a
    modern request;
  - how the test `Client` exposes each handshake's result: `initialize_result`, or a discover
    result.

  If only a wrap reaches `server/discover`, use one and name the private attribute in
  `_handshake`'s docstring.

- [ ] **Step 2: Write the failing tests** in `tests/test_handshake.py`. `result(client)` returns
  the handshake result the client holds, whichever handshake it made.

```python
@pytest.mark.parametrize("mode", ["legacy", "auto"])               # initialize, server/discover
async def test_instructions_get_the_resolution(mode):
    got = []
    @mcp.instructions
    def fn(d): got.append(d); return f"via {d.via}, resources {d.resources}."
    # headers {"X-MCP-Via": "local", "X-MCP-Resources": "off"}:
    assert result(client).instructions == "via local, resources off."
    assert got[-1].listed == frozenset() and got[-1].prefix is None
    assert isinstance(got[-1], Resolved)

async def test_instructions_are_prefixed(tmp_path):                 # Review Focus 5, GW-7
    # kit(tmp_path), fn returns "Start at skill://lib/guide/SKILL.md.", header "kb+":
    assert result(client).instructions == "Start at kb+skill://lib/guide/SKILL.md."
    assert result(client).meta["io.kubed/delivery"]["prefix"] == "kb+"

@pytest.mark.parametrize("mode", ["legacy", "auto"])
async def test_the_echo(mode):                                       # DLV-12, GW-9
    # headers {"X-MCP-Listed": "agents,skills,prompts"}
    assert result(client).meta["io.kubed/delivery"] == {
        "resources": "on", "listed": ["skills", "prompts", "agents"], "via": "mcp", "prefix": None}

async def test_the_echo_keeps_other_meta():
    # a middleware before _Describe's call_next returns sets result meta {"x": 1}: both keys present

@pytest.mark.parametrize(("declared", "expected"), [
    ({"io.modelcontextprotocol/skills": {}}, frozenset({"io.modelcontextprotocol/skills"})),
    ({}, frozenset()),
])
@pytest.mark.parametrize("mode", ["legacy", "auto"])
async def test_extensions_are_the_clients(declared, expected, mode):   # DLV-11, mcp-kb#87
    # the client declares `declared` in its capabilities; got[-1].extensions == expected;
    # and a tool reading _resolved().extensions on a later request sees the same
    # "extensions" not in result(client).meta["io.kubed/delivery"]

async def test_no_instructions_fn_keeps_the_built_ones():
    # QuickMCP("t", instructions="Fixed."): result(client).instructions == "Fixed." in both modes

@pytest.mark.parametrize("fn", [lambda d: None, lambda d: 1 / 0, lambda d: 3])
async def test_a_failing_fn_keeps_the_built_ones(fn, caplog):       # Review Focus 2
    # QuickMCP("t", instructions="Fixed."): "Fixed."; an error record on kubed.mcp.delivery for
    # the raise and the 3, none for None; the handshake succeeds

async def test_vs_code_is_echoed_off():                              # DLV-15 seen by a client
    # client_info VSC, legacy: meta["io.kubed/delivery"]["resources"] == "off"

async def test_a_second_instructions_call_replaces_the_first()
```

- [ ] **Step 3: Run them to see them fail**

  Run: `pytest tests/test_handshake.py -v`
  Expected: FAIL. There is no `mcp.instructions`, and no `_meta["io.kubed/delivery"]`.
  `test_no_instructions_fn_keeps_the_built_ones` passes already.

- [ ] **Step 4: Implement** the Interfaces above, with design calls 9, 11 and 12.

- [ ] **Step 5: Run** `pytest` and `ruff check .`. Expected: all pass. Then check that no
  *(proposed)* tag is left in `delivery.md` and that GW-9 has none.

- [ ] **Step 6: Spec, changelog and History** (the Files list above). Under `### Added`:
  - "`mcp.instructions(fn)` writes a server's instructions per request, from what the client
    sent."
  - "`initialize` and `server/discover` results report what the server resolved, in
    `_meta[\"io.kubed/delivery\"]`."

  Check that `[Unreleased]` holds Task 1's and Task 2's lines and these two, one line each.

- [ ] **Step 7: Commit:** `feat(delivery): instructions per request, and the handshake echoes what it resolved`

---

## After the tasks

Dr K's QA, not CI:
- Both servers are byte-identical under `mcp` for a client matching no row. The handshake's new
  `_meta` key is the one named change.
- selenium-flow's VS Code behaviour is unchanged with its own sniffing removed (selenium-flow#190,
  option B on rc3).
- Under `local`, a client lists none of the plugins' material and still reads all of it.
- mcp-kb: a VS Code client now gets `resources` `off` from the table, unless kb's config sets
  `resources`. That is a named change for kb's dump taken with a VS Code `clientInfo`.

rc3 is cut after this merges, then Dr K merges #38 for 0.2.0.
