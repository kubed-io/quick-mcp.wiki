# Prompt and agent names Implementation Plan

> **History.** Written 2026-11-24 for #19 (quick-mcp#33), step 3 of
> [material delivery](2026-11-24-material-delivery-design.md). What it builds is in the living spec:
> [plugins](../specs/plugins.md) (PLUG-62 to PLUG-65, PLUG-73, PLUG-74), *(proposed)* until the task
> that builds each row drops the tag.

> **For agentic workers:** REQUIRED SUB-SKILL: Use skill://superpowers/subagent-driven-development/SKILL.md (recommended) or skill://superpowers/executing-plans/SKILL.md to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** A server reads commands in its own dialects (`mcp.command_reader`), prompt and agent names
take only the namespace's first segment as their prefix, a second plugin's same-named agent is served
as `name@plugin`, and a server adds its own `_meta` to `agents/get` (`mcp.agent_meta`), with each
agent's file and rename on `Plugin.agent_files`.

**Architecture:** All of it is in `kubed/mcp/plugins.py`'s read and set-entry paths. Reading a
plugin (`Plugins._read`) prefixes names with the first segment and reads commands through the
plugin's reader. Entering a set (`PluginSet._carry`, from `add`, `keep` and `add_plugin`) is where an
agent's served name, its `agent_meta` keys and `Plugin.agents` / `agent_files` are decided, always
from the plugin as read, so `keep` decides afresh. Builds (`_Rewrite`) re-run the reader and
re-apply the entered name and meta to what they re-parse.

**Tech Stack:** Python 3.11+, FastMCP `>=4.2,<5`, pytest, ruff.

**Spec:** [`docs/superpowers/specs/plugins.md`](../specs/plugins.md), "Readers and names". The
issue's brief (#19's notes) is settled with Dr K; this plan records the calls it leaves.

## The design this settles

The spec rows are the contract. These are the calls below them, each one the code must make:

1. **A reader's `path` is a `str`**, root-relative and `/`-separated, as `Plugin.skipped` and
   `AgentFile.path` write it. `plugin` at read is the `Plugin` with `address` and `namespace` set and
   nothing served yet; in a build it is the `Plugin` as served in its set (`Site.plugin`).
2. **A plugin keeps the reader it was read with** (`_Served.reader`). Setting a new reader changes
   the plugins read after it, never how a served plugin's builds re-read.
3. **A build calls the reader again only when its text for the command differs from the text read**;
   otherwise it serves the first `Prompt`. With no rewriter that is every command (selenium-flow's
   parity).
4. **What a reader can do wrong.** A raise is a skip at read and a failure in a build, the reason
   `str(exc)` else the exception's type name. A result that is neither a `Prompt` nor a `str` is the
   reason `command_reader returned <type>, not a Prompt or str`.
5. **The gateway prefix wraps any `Prompt`.** `_Prefixed` stops being a `FilePrompt`: it holds the
   prompt it wraps and writes the prefix into the text of what that prompt renders (#28's hand-off).
6. **An agent clash is any served name already in the set,** not only one under the same prefix: a
   name is one key to `agents/get` whatever namespace made it. Today such a clash refuses the plugin.
7. **`<name>@<plugin>` needs a usable `<plugin>`.** `read_plugin` falls back to the folder's name
   unchecked, so a plugin named `my plugin` cannot rename: that agent is skipped
   (`agent name 'review@my plugin' is not a usable name`).
8. **Set entry starts from the plugin as read.** `_Served` keeps `read` (the `Plugin` before any set)
   and `read_agents`; `_enter` builds the entered `_Served` from those, and returns the read one
   itself when no agent is renamed, skipped or given meta, so a plain server's objects are the ones
   read. A rename's or a skip's warning is logged only when it is new to the plugin, unlike what
   `served.plugin` holds now, so `add_plugin` re-entering a renamed plugin does not warn again.
9. **`agent_meta` runs on every set entry**, `add_plugin` re-entering every served plugin included,
   so it must be pure. Its result is stored as its JSON round trip, a copy the server cannot change
   later. A raise puts the agent in `skipped` as `agent_meta failed: <reason>`, beside the error log,
   so `/health` sees it as it sees the other skips.
10. **Two passes on entry:** names first (renames and third-clash skips), giving the entering
    `Plugin`; then `agent_meta(name, that plugin)` per agent. An agent whose `agent_meta` raises
    claims no name in the set.

## Global Constraints

- `fastmcp>=4.2,<5`; Python 3.11 is the floor and gates every PR.
- `kubed/` has no `__init__.py` (PEP 420).
- A public name is a contract: `Plugin` gains `agent_files` as its **last** field, default `()`;
  `Plugin.agents` stays `tuple[str, ...]`; `load_prompt` is not changed.
- Spec ids count up and are never reused: the new rows are PLUG-73 and PLUG-74.
- `docs/` is the wiki: commit there on its branch `issue-19`, push it, then commit the `docs`
  pointer here. Never push the wiki's `master`.
- Changelog: one short line per entry, only under `[Unreleased]`, `Added` before `Changed`.
- Every task passes, from the repository root: `pytest` and `ruff check .` (what `test.yml` and
  `lint.yml` run), after `pip install -e .[test,tasks]`.
- Tests go through `add_plugin` and a `Client`, no network; new ones in
  `tests/test_readers_and_names.py`, `pytestmark = pytest.mark.unit`, using `tests/plugin_server.py`'s
  helpers (`write`, `served`, `listed`, `command_md`, `agent_md`) and `skill_server.request`.

## Review Focus

1. **A server's reader that raises, or returns `None`**, at read and in a build: a person expects the
   command skipped (or failed for that build) and the rest of the plugin served, never a refused
   plugin or a 500. Tests in Task 2.
2. **A rewritten build of a renamed agent:** the re-parse gives `review`, the set gave `review@beta`;
   a person expects `review@beta` still served, not failed as "its name is now". Test in Task 3.
3. **A plugin whose name is its folder's and not usable** clashing on an agent: the agent is
   skipped with a reason, the plugin is served. Test in Task 3.
4. **`agent_meta` returning a list, a string, a set or NaN**: dropped with a warning, the agent served
   with the layer's `_meta`. Test in Task 4.
5. **A custom `Prompt` that renders messages rather than a string**, behind a gateway prefix: every
   text in it is prefixed. Test in Task 2.

---

### Task 1: The first-segment prefix (PLUG-63)

**Files:**
- Modify: `kubed/mcp/plugins.py` (`Plugins._read`, the `named = ...` line)
- Create: `tests/test_readers_and_names.py`
- Modify: `docs/superpowers/specs/plugins.md` (PLUG-17, PLUG-37, PLUG-63), `CHANGELOG.md`

**Interfaces:**
- Produces: the prefix `prefix.split("/")[0] + "_"` under any namespace other than the server's
  name, `""` under it. Tasks 2 to 4 rely on it for every name.

- [ ] **Step 1: Write the failing tests**

```python
async def test_the_prefix_is_the_namespaces_first_segment():
    mcp = served((DEMO, "kit/tools"))
    assert await listed(mcp) == (
        ["kit_greet"], ["kit_helper"], ["skill://kit/tools/demo-guide/SKILL.md"]
    )

def test_plugins_under_one_first_segment_clash_on_a_prompt(tmp_path):
    loki = write(tmp_path / "loki", {"commands/greet.md": command_md()})
    k6 = write(tmp_path / "k6", {"commands/greet.md": command_md()})
    mcp = served((loki, "grafana/loki"))
    with pytest.raises(PluginError, match="prompt grafana_greet is already served by plugin loki"):
        mcp.add_plugin(k6, namespace="grafana/k6")

async def test_a_namespace_below_the_servers_name_is_prefixed():
    assert (await listed(served((DEMO, "kb/x"), name="kb")))[0] == ["kb_greet"]
```

- [ ] **Step 2: Run them to see them fail**

Run: `pytest tests/test_readers_and_names.py -v`
Expected: the first two FAIL (`kit_tools_greet`, no clash); the third passes already.

- [ ] **Step 3: Implement.** In `_read`, `named = "" if own else prefix.split("/")[0] + "_"`, and its
  comment says the first segment.

- [ ] **Step 4: Run** `pytest` and `ruff check .`. Expected: all pass.

- [ ] **Step 5: Spec and changelog.** PLUG-17: the prefix is the namespace's first segment and `_`
  (PLUG-63), `greet` under `kit/tools` is `kit_greet`. PLUG-37: "`<first segment>_` under another".
  Drop *(proposed)* from PLUG-63. `CHANGELOG.md` `### Changed`: "Under a namespace, prompt and agent
  names are prefixed with its first segment only."

- [ ] **Step 6: Commit** (wiki first, then here): `feat: prefix prompt and agent names with the namespace's first segment`

---

### Task 2: `command_reader` (PLUG-62)

**Files:**
- Modify: `kubed/mcp/prompts.py` (add `read_command`, export it)
- Modify: `kubed/mcp/plugins.py` (`_File`, `_Served`, `_Build`, `_Prefixed`, `_Rewrite.prompt`,
  `Plugins.__init__`, `_load`, `_read`, `_make`)
- Modify: `kubed/mcp/app.py` (`QuickMCP.command_reader`)
- Test: `tests/test_readers_and_names.py`
- Modify: `docs/superpowers/specs/plugins.md` (PLUG-62), `CHANGELOG.md`

**Interfaces:**
- Consumes: Task 1's prefixed names.
- Produces:
  - `kubed.mcp.prompts.read_command(text: str, path: str, name: str, plugin: Plugin) -> FilePrompt | str`:
    `parse_prompt(text, name)`, its `ValueError` / `yaml.YAMLError` message returned as the reason.
    `Plugin` imported under `TYPE_CHECKING` (plugins imports prompts).
  - `kubed.mcp.plugins.CommandReader = Callable[[str, str, str, Plugin], Prompt | str]`.
  - `Plugins.set_command_reader(fn: CommandReader) -> None`; `QuickMCP.command_reader(fn) -> fn`,
    a decorator as `plugin_view` is.
  - `_Served.reader: CommandReader`; `_File.item: Prompt | Agent`; `_Build.prompts: tuple[Prompt, ...]`.
  - `_read_command(reader, text, path, name, plugin) -> Prompt | str` in `plugins.py`: the one place
    a reader is called; a raise and a wrong type become the reasons in design call 4; a `Prompt`
    named otherwise is `model_copy(update={"name": name})`.
  - `_Prefixed(Prompt)`: fields `inner: Prompt` and `prefix: str`, built from
    `{f: getattr(inner, f) for f in Prompt.model_fields}`; `render` returns `inner.render(...)` with
    `gateway.prefixed` applied to a `str` result, or to each text content's text in a messages
    result (read `fastmcp.prompts.Prompt.render`'s return annotation in the installed FastMCP for
    the exact types). Other content passes as it is.

- [ ] **Step 1: Write the failing tests**

```python
class Echo(Prompt):
    async def render(self, arguments=None):
        return "see skill://lib/guide/SKILL.md"

async def test_the_reader_is_given_text_path_name_and_plugin():
    calls = []
    mcp = QuickMCP("t")
    @mcp.command_reader
    def reader(text, path, name, plugin):
        calls.append((text, path, name, plugin.name, plugin.namespace))
        return read_command(text, path, name, plugin)
    mcp.add_plugin(DEMO, namespace="kit")
    assert calls == [((DEMO / "commands/greet.md").read_text(), "commands/greet.md", "kit_greet", "demo", "kit")]

async def test_a_readers_reason_skips_the_command(tmp_path, caplog):
    # reader: "not my dialect" for a path ending .prompt.md, else read_command
    # plugin: commands/a.md and commands/b.prompt.md, both command_md()
    assert plugin.prompts == ("a",)
    assert ("commands/b.prompt.md", "not my dialect") in plugin.skipped
    assert "is skipped: not my dialect" in caplog.text

@pytest.mark.parametrize(("result", "reason"), [
    (ValueError("bad"), "bad"),
    (None, "command_reader returned NoneType, not a Prompt or str"),
])
def test_a_reader_that_raises_or_returns_neither_skips(result, reason):  # Review Focus 1
    # reader raises result when it is an exception, else returns it
    plugin = mcp.add_plugin(DEMO)
    assert plugin.prompts == () and plugin.agents == ("helper",)
    assert ("commands/greet.md", reason) in plugin.skipped

async def test_a_readers_prompt_is_served_under_the_layers_name():
    # reader returns Echo(name="other", description="Echo.")
    async with Client(mcp.server) as client:
        assert [p.name for p in await client.list_prompts()] == ["greet"]
        said = (await client.get_prompt("greet", {})).messages[0].content.text
    assert said == "see skill://lib/guide/SKILL.md"

async def test_a_build_reads_the_rewritten_text(tmp_path):
    # reader records each text; add_rewriter(lambda s, t: t.replace("Greet {{", "Hail {{"))
    # listed(mcp) once, then get_prompt("greet", {"who": "x"})
    assert any(text.startswith("---") and "Hail {{" in text for text in texts)
    assert rendered.startswith("Hail x")

async def test_a_failed_build_read_fails_only_that_prompt(caplog):  # Review Focus 1
    # reader returns "no" when "Hail" in text; same rewriter
    assert await listed(mcp) == ([], ["helper"], [ENTRY])
    assert "prompt greet is not served for view" in caplog.text

async def test_no_rewriter_reuses_the_first_prompt():
    # reader counts its calls
    await listed(mcp); await listed(mcp)
    assert count == 1
    assert (await mcp._plugins.pinned()).build.prompts[0] is mcp._plugins.current[0].prompts[0].item

async def test_a_readers_prompt_is_prefixed_when_rendered(tmp_path):  # Review Focus 5
    # QuickMCP("t"), reader returning Echo for ask.md, then
    # add_plugin(write(tmp_path / "kit", KIT_TREE), namespace="lib"); over_http(mcp, header="kb+")
    assert said == "see kb+skill://lib/guide/SKILL.md"
    # and again with an Echo whose render returns a list of messages holding that text
```

- [ ] **Step 2: Run them to see them fail**

Run: `pytest tests/test_readers_and_names.py -v`
Expected: FAIL (`QuickMCP` has no `command_reader`; `read_command` not importable).

- [ ] **Step 3: Implement.** `Plugins._reader = read_command` by default. `_read` calls
  `_read_command(self._reader, text, path_from_root, name, plugin_with_address_and_namespace)` where
  it calls `parse_prompt` today; a `str` back is the existing `prompt <path> is skipped: <reason>`
  warning and `skip(...)`. `_load` stores the reader on `_Served`. `_Rewrite.prompt` calls
  `_read_command(served.reader, new, file.path, item.name, served.plugin)` when `new != file.text`,
  a `str` back going to `_failed(served, None, ...)`. `_make` wraps with `_Prefixed(inner=prompt,
  prefix=prefix)`. `QuickMCP.command_reader`'s docstring says what PLUG-62 says.

- [ ] **Step 4: Run** `pytest` and `ruff check .`. Expected: all pass, `tests/test_gateway_text.py`
  and `tests/test_rewriters.py` unchanged.

- [ ] **Step 5: Spec and changelog.** Drop *(proposed)* from PLUG-62. `### Added`:
  "`mcp.command_reader(fn)` reads a server's own command dialects as prompts."

- [ ] **Step 6: Commit:** `feat: read commands through mcp.command_reader`

---

### Task 3: Agents renamed on set entry, and `Plugin.agent_files` (PLUG-64, PLUG-65, PLUG-74)

**Files:**
- Modify: `kubed/mcp/plugins.py` (`AgentFile`, `Plugin`, `__all__`, `_File`, `_Served`, `_owned`,
  `PluginSet.keep` / `_carry`, `_Rewrite.agent`, `_load`, `_read`, `_claim`)
- Modify: `kubed/mcp/agents.py` (`served_as`)
- Test: `tests/test_readers_and_names.py`
- Modify: `docs/superpowers/specs/plugins.md` (PLUG-5, PLUG-18, PLUG-64, PLUG-65, PLUG-74), `CHANGELOG.md`

**Interfaces:**
- Consumes: Task 2's `_Served.reader` and `_File`.
- Produces:
  - `@dataclass(frozen=True) class AgentFile: name: str; path: str; renamed: bool = False`, in
    `kubed.mcp.plugins.__all__`.
  - `Plugin.agent_files: tuple[AgentFile, ...] = ()`, the last field. At read: one per agent, the
    read name, `renamed=False`.
  - `kubed.mcp.agents.served_as(agent: Agent, name: str, meta: Mapping[str, object]) -> Agent`: a
    new `Agent` with `card["name"]`, `detail["agent"]` set to `name` and `meta`'s keys added to
    `detail["_meta"]`, the given agent's dicts untouched; `agent` itself when `name == agent.name`
    and `meta` is empty.
  - `_File.read_name: str = ""` (an agent's name as parsed) and
    `_File.meta: Mapping[str, object] = MappingProxyType({})` (Task 4 fills it).
  - `_Served.read: Plugin` and `_Served.read_agents: tuple[_File, ...]`: the plugin and agents as
    read. `_load` sets them to its own `plugin` and `agents`.
  - `_enter(served: _Served, owners: Mapping[str, str], meta: AgentMeta | None) -> _Served`:
    the plugin as it enters a set, from `served.read` and `served.read_agents` (design calls 8
    and 10). Task 3 passes `meta=None`.
- `_read` no longer checks agents against `owners` (only within the plugin, PLUG-18): `_claim` takes
  `owners={}` for agents. `_carry` refuses skills and prompts as today, then `_enter`s, then claims
  the entered agent names.

- [ ] **Step 1: Write the failing tests**

```python
def alpha_beta(tmp_path, *more):
    """Plugins named by manifest, each with agents/review.md."""
    # write(tmp_path / n, {".claude-plugin/plugin.json": json.dumps({"name": name}),
    #                      "agents/review.md": agent_md("review"), ...})

async def test_a_second_plugins_agent_is_served_renamed(tmp_path, caplog):
    mcp = served(*alpha_beta(tmp_path))
    assert (await listed(mcp))[1] == ["review", "review@beta"]
    assert mcp.plugins[1].agents == ("review@beta",)
    assert mcp.plugins[1].agent_files == (AgentFile("review@beta", "agents/review.md", True),)
    assert mcp.plugins[0].agent_files == (AgentFile("review", "agents/review.md", False),)
    async with Client(mcp.server) as client:
        detail = await request(client, "agents/get", name="review@beta")
    assert detail["agent"] == "review@beta"
    mcp.add_plugin(write(tmp_path / "gamma", {"commands/x.md": command_md()}))  # beta re-enters
    warned = [r for r in caplog.records if "serves it as review@beta" in r.getMessage()]
    assert [r.getMessage() for r in warned] == [
        "agent review is already served by plugin alpha, so plugin beta serves it as review@beta"
    ]

async def test_a_kept_plugin_gets_its_plain_name_back(tmp_path):
    mcp = served(*alpha_beta(tmp_path))
    staging = mcp.plugin_set()
    kept = staging.keep(mcp.plugins[1])
    mcp.serve(staging)
    assert kept.agents == ("review",)
    assert kept.agent_files == (AgentFile("review", "agents/review.md", False),)
    assert (await listed(mcp))[1] == ["review"]
    # agents/get "review@beta" fails with "Agent not found"

def test_a_third_clash_skips_just_that_agent(tmp_path):
    # alpha, beta, then a second plugin named "beta" with agents/review.md and agents/other.md
    assert third.agents == ("other",)
    assert ("agents/review.md", "agent review@beta is already served by plugin beta") in third.skipped

def test_a_rename_needs_a_usable_plugin_name(tmp_path):  # Review Focus 3
    # alpha, then a folder "my plugin" with no manifest and agents/review.md and commands/x.md
    assert late.agents == () and late.prompts == ("x",)
    assert ("agents/review.md", "agent name 'review@my plugin' is not a usable name") in late.skipped

async def test_a_rewritten_build_serves_the_renamed_agent(tmp_path):  # Review Focus 2
    mcp = served(*alpha_beta(tmp_path))
    mcp.add_rewriter(lambda site, text: text.replace("Go.", "Went."))
    assert (await listed(mcp))[1] == ["review", "review@beta"]
    # agents/get "review@beta": instructions == "Went."
```

- [ ] **Step 2: Run them to see them fail**

Run: `pytest tests/test_readers_and_names.py -v`
Expected: FAIL (`AgentFile` not importable; the second plugin refused with `agent review is already
served by plugin alpha`).

- [ ] **Step 3: Implement.** `_enter` walks `read_agents` in order: the read name when free in
  `owners`, else `<name>@<plugin.name>` with the warning, else (taken, or `usable_name(plugin.name)`
  false) a skip with a `log.warning` and the `skipped` entry. It returns `served` when nothing
  changed, else `replace(served, plugin=replace(read, agents=..., agent_files=..., skipped=...),
  agents=...)`, each entered `_File` a `replace` whose `item` is `served_as(...)`. `keep` returns the
  entered plugin. `_Rewrite.agent` compares the re-parsed name with `file.read_name` and returns
  `served_as(agent, file.item.name, file.meta)`.

- [ ] **Step 4: Run** `pytest` and `ruff check .`. Expected: all pass, `test_a_set_is_served_whole`'s
  `keep(...) is mcp.plugins[0]` and `test_no_rewriter_serves_the_objects_as_read` included.

- [ ] **Step 5: Spec and changelog.** PLUG-5: `agents` are the names as served in its set; a row
  for `agent_files` (PLUG-74). PLUG-18: agents across plugins follow PLUG-64. Drop *(proposed)* from
  PLUG-64, PLUG-65 and PLUG-74. `### Added`: "Same-named agents from two plugins are both served, the
  later as `name@plugin`." and "`Plugin.agent_files` gives each agent's file and whether it was
  renamed."

- [ ] **Step 6: Commit:** `feat: serve a clashing agent as name@plugin, with Plugin.agent_files`

---

### Task 4: `agent_meta` (PLUG-73)

**Files:**
- Modify: `kubed/mcp/plugins.py` (`AgentMeta`, `Plugins.set_agent_meta`, `_enter`, `_carry`)
- Modify: `kubed/mcp/app.py` (`QuickMCP.agent_meta`)
- Test: `tests/test_readers_and_names.py`
- Modify: `docs/superpowers/specs/plugins.md` (PLUG-31, PLUG-33, PLUG-73),
  `docs/superpowers/plans/2026-11-24-material-delivery-design.md` (History), `CHANGELOG.md`

**Interfaces:**
- Consumes: Task 3's `_enter(served, owners, meta)`, `served_as`, `_File.meta`.
- Produces:
  - `kubed.mcp.plugins.AgentMeta = Callable[[str, Plugin], Mapping[str, object] | None]`.
  - `Plugins.set_agent_meta(fn: AgentMeta) -> None` (replaces); `QuickMCP.agent_meta(fn) -> fn`.
  - `_carry` passes `self._plugins._agent_meta` to `_enter`.
  - The warnings, each `plugin <plugin>: agent_meta for agent <name> ...`: `returned io.kubed/agent,
    which is the layer's; it is dropped`, `returned <type>, not a dict; it is dropped`, `is not
    representable as JSON; it is dropped` (`agents._survives_json`). The error: `plugin <plugin>:
    agent_meta failed on agent <name>, so it is not served: <reason>`.

- [ ] **Step 1: Write the failing tests**

```python
async def test_agent_meta_adds_keys_beside_the_layers():
    mcp = QuickMCP("t")
    @mcp.agent_meta
    def meta(name, plugin):
        return {"io.kubed.mcp-kb/agent": {"library": plugin.namespace, "name": name}}
    mcp.add_plugin(DEMO, namespace="kit")
    # agents/get kit_helper and agents/list
    assert detail["_meta"]["io.kubed.mcp-kb/agent"] == {"library": "kit", "name": "kit_helper"}
    assert "frontmatter" in detail["_meta"][META_KEY]
    assert set(card) == {"name", "description", "capabilities"}

def test_agent_meta_gets_the_served_name(tmp_path):
    # alpha_beta, fn records (name, plugin.name) and returns None
    assert calls[-1] == ("review@beta", "beta")

async def test_the_layers_key_wins(caplog):
    # fn returns {META_KEY: {"x": 1}, "k": 1}
    assert "frontmatter" in detail["_meta"][META_KEY] and detail["_meta"]["k"] == 1
    assert "returned io.kubed/agent, which is the layer's" in caplog.text

@pytest.mark.parametrize("result", [["k"], "k", {"k": {1, 2}}, {"k": float("nan")}])
async def test_a_result_that_is_not_a_json_dict_is_dropped(result, caplog):  # Review Focus 4
    assert set(detail["_meta"]) == {META_KEY}
    assert "it is dropped" in caplog.text

async def test_a_raising_agent_meta_leaves_that_agent_unserved(tmp_path, caplog):
    # plugin with agents/a.md and agents/b.md; fn raises RuntimeError("boom") for "a"
    assert plugin.agents == ("b",)
    assert ("agents/a.md", "agent_meta failed: boom") in plugin.skipped
    assert (await listed(mcp))[1] == ["b"]
    assert "agent_meta failed on agent a, so it is not served: boom" in caplog.text
```

- [ ] **Step 2: Run them to see them fail**

Run: `pytest tests/test_readers_and_names.py -v`
Expected: FAIL (`QuickMCP` has no `agent_meta`).

- [ ] **Step 3: Implement** `_enter`'s second pass (design calls 9 and 10): per named agent,
  `fn(name, entering_plugin)`, the result checked as above and stored as its JSON round trip in
  `_File.meta`; a raise (any `Exception`, `noqa: BLE001` with its reason) skips the agent.

- [ ] **Step 4: Run** `pytest` and `ruff check .`. Expected: all pass.

- [ ] **Step 5: Spec, design and changelog.** PLUG-31's `_meta` row: `io.kubed/agent` and the
  server's keys (PLUG-73). PLUG-33: the server's keys sit beside it and never replace it. Drop
  *(proposed)* from PLUG-73. The design's History: step 3 built (quick-mcp#33), PLUG-62 to PLUG-65,
  PLUG-73 and PLUG-74. `### Added`: "`mcp.agent_meta(fn)` adds a server's own `_meta` to
  `agents/get`."

- [ ] **Step 6: Commit:** `feat: add a server's own agent _meta with mcp.agent_meta`

---

### Task 5: A command file's name drops a trailing `.prompt` (PLUG-22, PLUG-62)

Added by Dr K on quick-mcp#33 after Task 4, for mcp-kb#82 (kb PLG-25, PRM-42). Copilot's prompt
files are `x.prompt.md`, and VS Code runs one as `/x`: `.prompt.md` is the file type, not part of
the name. Today the layer serves it as `x.prompt` (a dot is usable, PLUG-15), not as Copilot names it.

**Files:**
- Modify: `kubed/mcp/plugins.py` (`Plugins._read`, the command name)
- Test: `tests/test_readers_and_names.py`
- Modify: `docs/superpowers/specs/plugins.md` (PLUG-22, PLUG-37's table, PLUG-62), `CHANGELOG.md`

**Interfaces:**
- Produces: a command's last name segment is its file's stem with one trailing `.prompt` removed
  (`x.prompt.md` is `x`, `x.prompt.prompt.md` is `x.prompt`). Nothing else in the
  stem changes. The reader's `path`, the prompt resource's URI (PLUG-66) and agents are unchanged.

- [ ] **Step 1: Write the failing tests**

```python
async def test_a_prompt_files_name_drops_its_file_type(tmp_path):
    root = write(tmp_path / "p", {"commands/x.prompt.md": command_md(),
                                  "commands/db/x.prompt.md": command_md()})
    assert (await listed(served((root, "kit"))))[0] == ["kit_db_x", "kit_x"]

def test_a_command_and_a_prompt_file_of_one_name_clash(tmp_path, caplog):
    # commands/x.md and commands/x.prompt.md: x.md is first in path order
    assert plugin.prompts == ("kit_x",)
    assert ("commands/x.prompt.md", "prompt kit_x is already served by commands/x.md") in plugin.skipped

async def test_a_listed_prompt_file_outside_commands_is_its_stem(tmp_path):
    # manifest={"commands": ["prompts/deep/x.prompt.md"]} serves kit_x
```

- [ ] **Step 2: Run them to see them fail.** Expected: FAIL (served as `kit_x.prompt`, and `x.md` beside it does not clash).

- [ ] **Step 3: Implement.** In `_read`, the last segment is `path.stem.removesuffix(".prompt")`.

- [ ] **Step 4: Run** `pytest` and `ruff check .`. Expected: all pass, and with no `.prompt.md`
  file nothing served changes.

- [ ] **Step 5: Spec and changelog.** PLUG-22: the file name without `.md` and one trailing
  `.prompt`. PLUG-37's command row: `<stem>.md` or `<stem>.prompt.md`. PLUG-62: the rule, and that a
  plugin's prompt files outside `commands/` are served by listing them, files or folders, as
  `commands` entries in the manifest the server passes (PLUG-21). `### Added`: "A Copilot prompt
  file, `x.prompt.md`, is served as the prompt `x`."

- [ ] **Step 6: Commit:** `feat(plugins): name a prompt file x.prompt.md as the prompt x`
