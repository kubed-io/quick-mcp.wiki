# Prompts and agents as unlisted resources Implementation Plan

> **History.** Written 2026-11-24 for #20 (PR #36), step 4 of [material
> delivery](2026-11-24-material-delivery-design.md). Shipped in 0.2.0. What it built lives in
> [plugins](../specs/plugins.md) (PLUG-66 to PLUG-72). Overtaken by 0.9.0: the plural `prompts://`
> and `agents://` below are `prompt://` and `agent://` now (PLUG-77).
> Since then: the plural `prompts://` and `agents://` are `prompt://` and `agent://` (0.9.0,
> PLUG-77); a `skill://` address behind a gateway prefix is `skill://<target>/...`, not
> `kb+skill://` (0.9.0, GW-13); call 9 (no folder above a namespace without a plugin under it)
> is overtaken 12-09 by the [namespace-folders design](2026-12-09-namespace-folders-design.md)
> (PLUG-79). Read the body as history; the spec has the present.
>
> **Do not execute: this plan is history.** Its checkboxes are not kept; the code is the record.

**Goal:** Every prompt and agent a plugin serves reads as raw markdown at `prompts://` and
`agents://`. The files are unlisted, and their folders are directory resources whose `_index.json`
holds what a hook needs to register every command and agent.

**Architecture:** Everything is in `kubed/mcp/plugins.py`'s read path, set entry and build.
- Reading a plugin gives each command and agent file its address, `_File.uri`. Entering a set
  moves a renamed agent's address and claims every address.
- A build holds each served file's text and index row (`_Build.files`) and each folder's children
  (`_Build.folders`). A rewritten build also holds each folder's indexes, rendered and rewritten as
  a skill folder's are.
- One new provider, `_Files`, serves both schemes from the request's pin, and never lists them.
- The agents extension binds `resources/directory/read`, so the folders answer without the Skills
  extension.

**Tech Stack:** Python 3.11+, FastMCP `>=4.2,<5`, pytest, ruff.

**Spec:** [`docs/superpowers/specs/plugins.md`](../specs/plugins.md), "Prompts and agents as
resources". The rows there are the contract, worded this round. #20's notes are settled with Dr K,
and this plan records the calls they leave.

## The design this settles

The spec rows say what a client sees. These are the calls below them, each one the code must make:

1. **An address is computed once, at read,** and kept in `_File.uri`, beside `_File.place`: its
   segments below the namespace. `_md_files` gives each file's `place` beside its name segments:
   - a file under a folder entry: its path below that entry;
   - a listed file: its path below the kind's conventional folder when the entry's first segment is
     that folder (`commands`, `agents`), else its whole root-relative path.

   The entry string decides, never the resolved path.
2. **`_file_uri(scheme, namespace, place)`** quotes with `safe="/@"`, so a renamed agent is
   `review@beta.md` as PLUG-66 writes it. A client copies the row's `uri`, and `%40` would not
   survive a client that normalises it.
3. **A renamed agent's address is its served name, wherever it was renamed.** That includes a
   clash across namespaces (#19's call 6), because the `@` name is unique in the set and can never
   collide with a file's own name (PLUG-65). Under `kit` the address is
   `agents://kit/kit_review@beta.md`. `_enter` sets `uri` and `place` together with `item`, and
   starts from `read_agents`, so a kept plugin that gets the plain name back has its file's address
   back.
4. **The claim of a file is its address and its name together.** `_claim` takes both, checks both,
   and records neither unless both are free, so a file skipped for one never holds the other.
   `seen` and `owners` key an address by its URI. Its scheme keeps it apart from a skill URI and
   from the `prompt:` and `agent:` keys.
5. **Across plugins:**
   - `_owned` adds every prompt and agent file's URI;
   - `_carry` refuses a prompt's URI before entry, as it refuses a prompt's name;
   - `_enter` checks each agent's URI against the set's owners once its name is decided, and an
     agent whose URI is held is skipped (`_skip_agent`), never refusing the plugin (Dr K's ruling
     on #36, PLUG-64). The skipped agent claims no name.

   A prompt URI is also refused at read (`_read`'s `_claim` with `owners`), as a prompt name is.
6. **A text is served as it was read unless the build changed it.** `_Material.text` is
   `file.data.decode("utf-8")` when no rewriter ran or the chain left `file.text` as it was, so a
   CRLF file reads with CRLF. Otherwise it is the chain's output.
7. **The build holds the folder table, rewritten or not.** It is cheap (one pass over the files)
   and builds are memoised. Indexes follow skills:
   - a build with no rewriter renders an index on read from `build.folders`;
   - a rewritten build holds them in `build.indexes`, rendered and rewritten when it is made, so
     the gateway prefix writes the URIs in `_index.json`, the agents' `skills` included (GW-5).

   Rows in `build.folders`, and so in `resources/directory/read`, are structured and never
   prefixed (GW-8).
8. **A file's row is the wire form of its resource,** `skills._wire(resource)`: `uri`, `name` (the
   MCP name), `description` (the prompt's, else none; the agent card's), `mimeType`
   `text/markdown`, and `_meta`. The resource read is the same `TextResource`, so a read's contents
   may carry the `_meta` too. DLV-8 (#21) lists these same rows.
9. **A folder's rows come from every admitted file's URI.** Every proper prefix of a file's
   address, from `<scheme>://<namespace>` down, is a folder. So with plugins under `kit` and
   `kit/tools`, `prompts://kit/tools` is a child of `prompts://kit`. Without a plugin under `kit`
   that serves a prompt, `prompts://kit` is no folder.
10. **The folder methods ride on whichever extension comes first.** `_Agents`, which the first
    plugin always brings (PLUG-27), binds `resources/directory/read` as `SkillsExtension` does,
    and `_Agents.children` asks every provider as `SkillsExtension.children` does. Each leaves the
    binding out when another extension already bound it (`skills._answered_elsewhere`, reading
    FastMCP's `_extension_methods`), so it is bound once in every order, a server's own
    `skills.serve` included, and no new extension id is declared. Built so in Task 4, replacing
    this plan's `_PluginSkillsExtension`, which failed `skills.serve` then `add_plugin`, and a
    prompts-only plugin then `skills.serve`. `skills.serve` checks for `NameTheIndex` and for its
    legacy advertising separately, so a prompts-only first plugin that added `NameTheIndex` does
    not stop a later skills plugin from being advertised.
11. **"Has a plugin" is `Plugins._files is not None`.** That provider is added with the first plugin
    served and never removed, which is the moment PLUG-27 names. The reserved check (PLUG-72) reads
    the server's local resources and templates synchronously, because `add_plugin` is sync and is
    called inside running loops.

## Global Constraints

- `fastmcp>=4.2,<5`; Python 3.11 is the floor and gates every PR.
- `kubed/` has no `__init__.py` (PEP 420).
- A public name is a contract: no public name is renamed or retyped. `mcp.resource` keeps
  FastMCP's signature (APP-4) and only refuses the reserved schemes.
- `docs/` is the wiki: commit there on its branch `issue-20`, push it, then commit the `docs`
  pointer here. Never push the wiki's `master`.
- Changelog: one line, under `[Unreleased]` `### Added`, in Task 2.
- Every task passes, from the repository root: `pytest` and `ruff check .` (what `test.yml` and
  `lint.yml` run), after `pip install -e .[test,tasks]`.
- Tests go through `add_plugin` and a `Client`, no network, in a new
  `tests/test_prompt_and_agent_resources.py` with `pytestmark = pytest.mark.unit`. They use
  `tests/plugin_server.py`'s helpers (`write`, `served`, `skill`, `command_md`, `agent_md`, `DEMO`),
  `skill_server.request` / `read_directory`, and `gateway_server.kit` / `over_http`.
- The index tests read `_index.json` directly. They never assume `agents/list` or the delivery
  inputs' defaults for what an index holds: #21 and #22 change those.

## Review Focus

1. **A prompts-only first plugin, then a skills plugin.** A person expects the folders and skills
   both browsable, the Skills extension still declared on a legacy `initialize`, and
   `resources/directory/read` and `NameTheIndex` each there once. Test in Task 4.
2. **A command or agent file named `_index.md`, or under a folder named `_index.json`.** A person
   expects that file skipped with a reason, and the folder's own index still read. Test in Task 1.
3. **A CRLF command file.** With no rewriter a person expects the read to give the bytes on disk,
   and with a rewriter the rewritten text. Test in Task 2.
4. **Behind a gateway prefix.** A person expects `kb+prompts://…` to read, and `_index.json`'s
   text to carry `kb+` on every URI, the agents' `skills` included. `resources/directory/read`
   rows carry none. Test in Task 2 (files and folders) and Task 3 (rows).
5. **A reader's dialect with no frontmatter, or a header that is not a mapping.** A person expects
   the row to have `name` and `arguments`, no invocation keys, and no error. Test in Task 3.

---

### Task 1: Addresses and their claims (PLUG-66's addresses)

**Files:**
- Modify: `kubed/mcp/plugins.py` (`_md_files`, `_file_uri`, `_File`, `_owned`, `_enter`,
  `PluginSet._carry`, `Plugins._claim`, `Plugins._read`)
- Create: `tests/test_prompt_and_agent_resources.py`
- PLUG-66 keeps its *(proposed)* tag until Task 2 serves the files.

**Interfaces:**
- Produces:
  - `_md_files(base, kind, entries, notes) -> list[tuple[Path, tuple[str, ...], tuple[str, ...]]]`:
    each file, its name segments (as today) and its `place` (design call 1).
  - `_file_uri(scheme: str, namespace: str, place: Iterable[str]) -> str`, quoting with
    `safe="/@"`.
  - `_File.place: tuple[str, ...] = ()`, after `folders`: the address's segments below the
    namespace. `_File.uri` is `_file_uri(scheme, namespace, place)`, always.
  - `Plugins._claim(self, claims: Sequence[tuple[str, str]], plugin, seen, path, skip, owners, *,
    files=True) -> bool`. Each claim is `(key, what)`. The first one held decides the refusal or
    the skip, with today's messages, and every key is recorded only when all are free. The skill
    call site passes one claim.
  - `_owned(served)` also maps each `file.uri` of `served.prompts` and `served.agents` to the
    plugin.
  - In `_enter`, a renamed agent's `_File` is `replace(file, item=..., uri=..., place=(f"{name}.md",))`.

- [ ] **Step 1: Write the failing tests.** Addresses are observed through a rewriter that records
  `site.uri` per kind, since nothing serves them yet.

```python
def addresses(mcp) -> list:
    seen = []
    mcp.add_rewriter(lambda site, text: (seen.append((site.kind, site.uri)), text)[1])
    return seen

async def addressed(mcp, kind):  # one build, then the URIs a rewriter saw for kind
    # seen = addresses(mcp) must be called before; listed(mcp) makes the build

async def test_a_file_is_at_its_path_below_its_folder(tmp_path):
    root = write(tmp_path / "p", {"commands/db/migrate.md": command_md(),
                                  "commands/x.prompt.md": command_md(),
                                  "agents/review/security.md": agent_md("security")})
    # served((root, "kit")) -> command URIs, agent URIs
    assert commands == ["prompts://kit/db/migrate.md", "prompts://kit/x.prompt.md"]
    assert agents == ["agents://kit/review/security.md"]

async def test_a_listed_file_outside_its_folder_is_at_its_root_path(tmp_path):
    # plugin.json {"name": "p", "commands": ["./extra/x.md", "./commands/db/y.md"],
    #              "agents": ["./more/scout.md", "./agents/sub/helper.md"]}
    assert commands == ["prompts://kit/db/y.md", "prompts://kit/extra/x.md"]
    assert plugin.prompts == ("kit_x", "kit_y")  # manifest order; names stay the stem (PLUG-22)
    assert agents == ["agents://kit/more/scout.md", "agents://kit/sub/helper.md"]

async def test_a_renamed_agent_is_at_its_served_name(tmp_path):
    mcp = served(*alpha_beta(tmp_path))  # copy alpha_beta from test_readers_and_names.py
    assert ("agent", "agents://t/review@beta.md") in seen
    staging = mcp.plugin_set(); staging.keep(mcp.plugins[1]); mcp.serve(staging)
    # the next build's agent URI is agents://t/review.md

def test_an_address_two_files_want_skips_the_later(tmp_path, caplog):
    # plugin.json {"commands": ["./commands/", "./extra/a.md"]};
    # commands/extra/a.md (kit_extra_a) and extra/a.md (kit_a)
    assert plugin.prompts == ("kit_extra_a",)
    assert ("extra/a.md", "prompts://kit/extra/a.md is already served by commands/extra/a.md") in plugin.skipped
    assert "prompts://kit/extra/a.md is already served by" in caplog.text

def test_a_file_skipped_for_its_address_claims_no_name(tmp_path):
    # as above, with "./more/a.md" listed last: the skipped extra/a.md never held kit_a
    assert plugin.prompts == ("kit_extra_a", "kit_a")

def test_a_later_plugins_address_refuses_it(tmp_path):
    # alpha under kit: commands/extra/a.md; beta under kit: manifest lists ./extra/a.md
    with pytest.raises(PluginError, match=r"prompts://kit/extra/a\.md is already served by plugin alpha"):
        mcp.add_plugin(beta, namespace="kit")

def test_a_later_plugins_agent_address_skips_the_agent(tmp_path, caplog):
    # alpha agents/x.md named y; beta agents/x.md named z and agents/w.md, both under kit
    beta = mcp.add_plugin(beta_root, namespace="kit")  # not refused (PLUG-64)
    assert beta.agents == ("kit_w",)  # z never claimed its name; kit_ is PLUG-63's prefix
    assert ("agents/x.md", "agents://kit/x.md is already served by plugin alpha") in beta.skipped
    assert "agent file agents/x.md is skipped: agents://kit/x.md is already served by plugin alpha" in caplog.text

@pytest.mark.parametrize("path", ["commands/_index.md", "commands/_index.json/x.md", "agents/_index.md"])
def test_a_file_at_an_index_address_is_skipped(tmp_path, path):  # Review Focus 2
    # plugin with that file (command_md or agent_md("i")) beside commands/ok.md
    assert any(p == path and r.startswith("its address ") and r.endswith(" is its folder's index")
               for p, r in plugin.skipped)
```

- [ ] **Step 2: Run them to see them fail**

Run: `pytest tests/test_prompt_and_agent_resources.py -v`
Expected: FAIL. Listed files are at `prompts://kit/x.md`, the renamed agent at `review.md`, and
there are no address skips or refusals.

- [ ] **Step 3: Implement** design calls 1 to 5. In `_read`, a file whose `place` has a segment for
  which `skills._is_index` is true is skipped (warning `prompt <path> is skipped: <reason>` or
  `agent file <path> is skipped: <reason>`) before it is parsed. A command claims
  `((uri, uri), (f"prompt:{name}", f"prompt {name}"))` through `_claim` and an agent
  `((uri, uri), (f"agent:{name}", f"agent {name}"))`, agents keeping `{}` for owners. `_carry` skips `agent:` and `agents://` keys before `_enter`,
  and `_enter` skips an agent whose URI, as its name gives it, is in `owners` or taken by an agent
  entered before it, with the reason `<uri> is already served by plugin <owner>`.

- [ ] **Step 4: Run** `pytest` and `ruff check .`. Expected: all pass, and
  `tests/test_readers_and_names.py` and `tests/test_rewriters.py` are unchanged. `Site.uri` for a
  file under its folder is what it was.

- [ ] **Step 5: Commit** (wiki first, then here): `feat(plugins): give each prompt and agent file its address, claimed as a name is`

---

### Task 2: `_Files`: the files, their folders and indexes (PLUG-66, PLUG-67, PLUG-68's folders, PLUG-71)

**Files:**
- Modify: `kubed/mcp/plugins.py` (`_Material`, `_Build`, `_folder_rows`, `_Files`,
  `_Rewrite.prompt` / `agent` / new `file_indexes`, `Plugins._make`, `Plugins._providers`)
- Test: `tests/test_prompt_and_agent_resources.py`
- Modify: `docs/superpowers/specs/plugins.md` (drop *(proposed)* from PLUG-66, PLUG-67, PLUG-71),
  `CHANGELOG.md`

**Interfaces:**
- Consumes: Task 1's `_File.uri` and `_File.place`.
- Produces:
  - `@dataclass(frozen=True) class _Material`: `served: _Served`, `file: _File`, `text: str` (as
    served, design call 6), `row: Mapping[str, Any]` (design call 8).
  - `_material(served, file, item: Prompt | Agent, text: str) -> _Material`, the one place a row is
    made. Task 3 adds `_meta` here.
  - `_Build.files: Mapping[str, _Material]` by URI, and `_Build.folders: Mapping[str, tuple[dict, ...]]`,
    each folder URI's children sorted by URI. Both default to an empty `MappingProxyType`.
  - `_folder_rows(materials: Iterable[_Material]) -> dict[str, tuple[dict, ...]]`, design call 9,
    with the folder rows `skills._folder(uri, f"{namespace}/{path}", f"A folder of prompts in {namespace}")`
    (`agents` for `agents://`). A top folder that is a row in another namespace's folder is
    named `{namespace}` alone. A folder two plugins share takes its row from the first.
  - `_Rewrite.prompt(served, file) -> tuple[Prompt, str | None] | None` and
    `_Rewrite.agent(served, file) -> tuple[Agent, str | None] | None`: the served text is None
    when unchanged.
  - `_Rewrite.file_indexes(folders, files) -> dict[str, TextResource | None]`: both indexes of
    every folder, rewritten under PLUG-68's `Site` rule, with `kind="index"` and `uri` the index's.
  - `class _Files(Provider)`: `_list_resources() -> []`, `get_tasks() -> []`,
    `_get_resource(uri, version=None) -> Resource | None` (a file from `build.files`, or an index:
    `build.indexes.get(uri)` when `build.rewritten`, else `skills._index_of` over `build.folders`),
    and `children(uri) -> list[dict] | None`. It answers only `prompts://` and `agents://`.
  - `Plugins._files: _Files | None`, added in `_providers` with the first plugin, after `_Prompts`.

- [ ] **Step 1: Write the failing tests**

```python
FLOW = {  # selenium-flow's shape, served with no namespace on a server named selenium-flow
    "skills/driving-a-browser/SKILL.md": skill("driving-a-browser"),
    "commands/build_flow.md": "---\ndescription: Build a flow.\nargument-hint: <site>\n"
        "arguments:\n- name: site\n  required: true\n---\nBuild a flow for {{ site }}.\n",
    "commands/repair_flow.md": "---\ndescription: Repair a flow.\ndisable-model-invocation: true\n"
        "arguments:\n- name: flow\n  required: true\n---\nRepair {{ flow }}.\n",
    "agents/explorer.md": agent_md("explorer", "Explores a site."),
}

async def test_each_prompt_and_agent_reads_at_its_address(tmp_path):
    # for build_flow.md, repair_flow.md (prompts://selenium-flow/...) and agents://selenium-flow/explorer.md:
    assert content.text == FLOW[file] and content.mimeType == "text/markdown"

async def test_they_are_never_listed(tmp_path):
    # list_resources and list_resource_templates hold no prompts:// or agents:// URI

async def test_the_namespace_is_the_top_folder(tmp_path):
    # read_directory(uri="prompts://selenium-flow")
    assert [r["uri"] for r in rows] == ["prompts://selenium-flow/build_flow.md",
                                        "prompts://selenium-flow/repair_flow.md"]
    assert rows[0]["name"] == "build_flow" and rows[0]["description"] == "Build a flow."
    # _index.md: "prompts://selenium-flow/build_flow.md: Build a flow.\n..."
    # _index.json == json.dumps(rows, indent=2)

async def test_a_nested_file_makes_its_folders(tmp_path):
    # commands/db/migrate.md under kit: prompts://kit lists a row
    # {"uri": "prompts://kit/db", "mimeType": "inode/directory", "name": "kit/db",
    #  "description": "A folder of prompts in kit"}; prompts://kit/db lists migrate.md
    # under kit/tools only: read_directory(uri="prompts://kit") fails "Directory not found"

async def test_a_folder_read_names_its_index(tmp_path):
    # resources/read prompts://selenium-flow fails with
    # "prompts://selenium-flow is a folder: read prompts://selenium-flow/_index.md to list it."

async def test_a_plugin_the_view_leaves_out_has_no_files(tmp_path):
    # two plugins under kit and lab; a view admitting kit only
    # prompts://lab/x.md fails as a missing URI; prompts://lab is "Directory not found"

async def test_a_rewriters_text_is_what_reads(tmp_path):
    # add_rewriter replacing "Build" with "Make", recording (site.kind, site.uri)
    assert read("prompts://selenium-flow/build_flow.md").startswith("---\ndescription: Make a flow.")
    assert ("index", "prompts://selenium-flow/_index.json") in seen
    assert "Make a flow." in read("prompts://selenium-flow/_index.md")

async def test_a_failed_prompt_has_no_file(tmp_path):
    # a rewriter raising on build_flow.md: its read misses, its row is gone from the index

async def test_a_file_reads_as_its_bytes(tmp_path):  # Review Focus 3
    # commands/c.md written with write_bytes(b"---\r\ndescription: C.\r\n---\r\nDo it.\r\n")
    assert text == data.decode("utf-8")                   # no rewriter: CRLF kept
    # with add_rewriter(lambda s, t: t.replace("Do it", "Done")): LF text, "Done."

async def test_the_files_read_behind_a_prefix(tmp_path):  # Review Focus 4
    mcp = kit(tmp_path)
    async with over_http(mcp, header="kb+") as client:
        # resources/read kb+prompts://lib/ask.md: text holds "kb+prompts://lib/ask.md"
        #   and "kb+skill://lib/guide/SKILL.md"
        # resources/read kb+agents://lib/_index.json: text holds "kb+agents://lib/scout.md"
        # resources/directory/read kb+prompts://lib: rows' uri == "prompts://lib/ask.md"

async def test_the_extensions_are_unchanged():  # PLUG-71
    assert await listed(served((DEMO, None))) == (["greet"], ["helper"], [ENTRY])
    # prompts/get greet {"who": "x"} renders "Greet x warmly. ..."; agents/get helper's keys as before
```

- [ ] **Step 2: Run them to see them fail**

Run: `pytest tests/test_prompt_and_agent_resources.py -v`
Expected: Task 2's tests FAIL with `Resource not found`; Task 1's pass.

- [ ] **Step 3: Implement.**
  - `_make` makes a `_Material` per prompt and agent it serves, in plugin order, then
    `files = {m.file.uri: m}` and `folders = _folder_rows(...)`. A rewritten build also adds
    `rewrite.file_indexes(...)` to `indexes`. The no-rewriter branch still serves the objects
    read: `test_no_rewriter_serves_the_objects_as_read` must pass unchanged.
  - `_get_resource` returns `TextResource(uri=..., name=row["name"], description=...,
    mime_type="text/markdown", text=material.text)`, the same one `_material` dumped for its row.
  - In `_Rewrite.file_indexes`, the `Site.plugin` of a folder is its first material's `served`.
    Its `path` is `_joined` of that material's `file.path` folder less
    `len(place) - 1 - depth` trailing segments, `depth` being the folder's depth below the
    namespace.

- [ ] **Step 4: Run** `pytest` and `ruff check .`. Expected: all pass;
  `tests/test_gateway_addresses.py::test_prompts_and_agents_addresses_lose_the_prefix` still
  passes (Task 5 replaces it).

- [ ] **Step 5: Spec and changelog.** Drop *(proposed)* from PLUG-66, PLUG-67 and PLUG-71.
  `### Added`: "Each prompt and agent a plugin serves reads as markdown at `prompts://` and
  `agents://`, with folder indexes."

- [ ] **Step 6: Commit:** `feat(plugins): serve each prompt and agent file at prompts:// and agents://`

---

### Task 3: Rows that register (PLUG-69, PLUG-70)

**Files:**
- Modify: `kubed/mcp/prompts.py` (`META_KEY`, `index_meta`)
- Modify: `kubed/mcp/plugins.py` (`_material`)
- Test: `tests/test_prompt_and_agent_resources.py`
- Modify: `docs/superpowers/specs/plugins.md` (drop *(proposed)* from PLUG-69, PLUG-70)

**Interfaces:**
- Consumes: Task 2's `_material(served, file, item, text)`.
- Produces:
  - `kubed.mcp.prompts.META_KEY = "io.kubed/prompt"` and
    `INVOCATION_KEYS = ("disable-model-invocation", "user-invocable", "argument-hint")`.
  - `kubed.mcp.prompts.index_meta(prompt: Prompt, text: str) -> dict`: `{META_KEY: {"name":
    prompt.name, "arguments": [...], **keys}}`. `arguments` are `prompt.to_mcp_prompt().arguments`
    dumped `mode="json", by_alias=True, exclude_none=True`, `[]` for none (check the installed
    FastMCP's `Prompt` for the method's name). `keys` are those of `INVOCATION_KEYS` in
    `split_frontmatter(text)`'s header when that is a mapping, each kept when
    `agents._survives_json` passes. A `yaml.YAMLError` or no header gives none.
  - In `_material`, a prompt's row `_meta` is `index_meta(item, text)`. An agent's is a deep copy
    of `item.detail["_meta"]`, with `"name": item.name` put first in its `io.kubed/agent`.

- [ ] **Step 1: Write the failing tests**

```python
async def test_the_root_index_alone_registers_both_commands(tmp_path):
    # rows = json.loads(read("prompts://selenium-flow/_index.json")); by _meta[META_KEY]["name"]
    # listed = {p.name: [a.model_dump(mode="json", by_alias=True, exclude_none=True) for a in p.arguments]}
    assert build["arguments"] == listed["build_flow"] and build["argument-hint"] == "<site>"
    assert repair["disable-model-invocation"] is True and "user-invocable" not in repair

async def test_a_prompt_files_row_maps_its_address_to_its_name(tmp_path):
    # commands/x.prompt.md under kit: the row's uri ends "/x.prompt.md", _meta[META_KEY]["name"] == "kit_x"

async def test_a_nested_prompts_row_carries_its_meta(tmp_path):
    # commands/db/migrate.md: prompts://kit/db/_index.json's row has _meta[META_KEY]["name"] == "kit_db_migrate"
    # and the same row in resources/directory/read prompts://kit/db

@pytest.mark.parametrize("text", ["Just a body.\n", "---\n- a list\n---\nBody.\n", "---\n: [\n---\nBody.\n"])
async def test_a_readers_prompt_without_a_header_registers_too(tmp_path, text):  # Review Focus 5
    # command_reader returning Prompt.from_function(lambda: "x", name=name) for every file
    assert set(meta[META_KEY]) == {"name", "arguments"}

async def test_an_agents_row_is_what_agents_get_gives(tmp_path):
    # agent_meta returning {"io.kubed.mcp-kb/agent": {"library": plugin.namespace}}
    # row = the explorer row of agents://selenium-flow/_index.json; got = agents/get explorer
    assert row["_meta"] == {**got["_meta"], META_KEY: {"name": "explorer", **got["_meta"][META_KEY]}}

async def test_the_rows_text_is_prefixed_and_their_fields_are_not(tmp_path):  # Review Focus 4
    # kit over_http header kb+: agents://lib/_index.json's text holds "kb+skill://lib/guide/SKILL.md"
    # (scout's skills); resources/directory/read kb+agents://lib's row _meta skills == {"guide": "skill://lib/guide/SKILL.md"}
```

- [ ] **Step 2: Run them to see them fail.** Expected: FAIL (`index_meta` not importable; rows
  have no `_meta`).

- [ ] **Step 3: Implement** the Interfaces above. Then check, in the installed FastMCP, that
  `TextResource(meta=...)` reaches the wire as `_meta` through `to_mcp_resource()`. If its field
  has another name, use that.

- [ ] **Step 4: Run** `pytest` and `ruff check .`. Expected: all pass.

- [ ] **Step 5: Spec.** Drop *(proposed)* from PLUG-69 and PLUG-70.

- [ ] **Step 6: Commit:** `feat(plugins): put each prompt's and agent's registration in its index row`

---

### Task 4: The folder methods without skills (PLUG-68's binding)

> **As built:** design call 10's ruling replaces `_PluginSkillsExtension` below. Whichever of
> the agents and Skills extensions registers first binds `resources/directory/read`, and the other
> leaves it out. The tests assert that exactly one extension binds it, in every order.

**Files:**
- Modify: `kubed/mcp/skills.py` (`serve`; `SkillsExtension.children` body into
  `_served_children`)
- Modify: `kubed/mcp/plugins.py` (`_Agents`, `_PluginSkillsExtension`, `_Skills.required_extensions`,
  `Plugins._providers`)
- Test: `tests/test_prompt_and_agent_resources.py`
- Modify: `docs/superpowers/specs/plugins.md` (drop *(proposed)* from PLUG-68)

**Interfaces:**
- Consumes: Task 2's `_Files.children`.
- Produces:
  - `skills._served_children(server: FastMCP, uri: str) -> list[dict] | None`:
    `async with Context(fastmcp=server)`, then `_children(server.providers, uri)`.
    `SkillsExtension.children` calls it.
  - `skills.serve` adds `AdvertiseLegacyExtensions({SkillsExtension.identifier: SETTINGS})` unless
    a middleware of that class already declares `SkillsExtension.identifier`, and `NameTheIndex`
    unless one is there. These are two separate checks (design call 10).
  - `class _PluginSkillsExtension(skills.SkillsExtension)`: `methods()` is the parent's without
    the `skills.DIRECTORY_READ` binding, and `clone()` returns `type(self)()`. `_Skills.required_extensions()`
    returns `(_PluginSkillsExtension(),)`.
  - `_Agents.methods()` is `(*super().methods(), skills._DirectoryRead(self).binding())`, and
    `_Agents.children(uri)` is `skills._served_children(self._plugins._server, uri)`.
  - `_providers` adds `skills.NameTheIndex()` with the first plugin when the server has none.

- [ ] **Step 1: Read the installed FastMCP** `ServerExtension`, `MethodBinding` and
  `FastMCP.add_extension`: the binding's method field name, and what two bindings of one method do.
  Use the field name in the test below. If FastMCP refuses a second binding, that proves "once"
  by construction, so say so in the commit.

- [ ] **Step 2: Write the failing tests**

```python
async def test_folders_answer_with_no_skill(tmp_path):
    # a plugin with commands/db/migrate.md alone, served under t
    # read_directory(uri="prompts://t") lists the folder prompts://t/db
    # resources/read prompts://t/db names prompts://t/db/_index.md
    # mode="legacy" initialize declares no io.modelcontextprotocol/skills (PLUG-20)

async def test_a_skills_plugin_after_a_prompts_one(tmp_path):  # Review Focus 1
    # served((prompts_only, None)); then mcp.add_plugin(DEMO, namespace="kit")
    # read_directory works on prompts://t and skill://kit/demo-guide
    assert sum(isinstance(m, NameTheIndex) for m in mcp.server.middleware) == 1
    # over_http(mcp, mode="legacy"): server_capabilities.extensions holds the Skills extension
    #   with {"directoryRead": True} and the agents extension
    # the registered Skills extension's methods() hold no DIRECTORY_READ binding

async def test_a_skills_server_built_with_serve_still_binds_directory_read():
    # skills.serve(FastMCP("s"), [load_skill(...)]): resources/directory/read answers (SKL-20 unchanged)
```

- [ ] **Step 3: Run them to see them fail.** Expected: FAIL (`Method not found` with no skill).

- [ ] **Step 4: Implement** the Interfaces above.

- [ ] **Step 5: Run** `pytest` and `ruff check .`. Expected: all pass, `tests/test_skill_folders.py`
  and `tests/test_skills.py` unchanged.

- [ ] **Step 6: Spec.** Drop *(proposed)* from PLUG-68.

- [ ] **Step 7: Commit:** `feat(plugins): answer resources/directory/read from the first plugin, skills or not`

---

### Task 5: The reserved schemes (PLUG-72), and the design's History

**Files:**
- Modify: `kubed/mcp/plugins.py` (`RESERVED`, `_reserved`, `_own_reserved`, `Plugins.check_own`,
  `Plugins._load`, `Plugins.serve`)
- Modify: `kubed/mcp/app.py` (`QuickMCP.resource` in place of the alias)
- Test: `tests/test_prompt_and_agent_resources.py`; delete
  `tests/test_gateway_addresses.py::test_prompts_and_agents_addresses_lose_the_prefix` (Task 2's
  prefix test covers it, with the plugin's own files)
- Modify: `docs/superpowers/specs/plugins.md` (drop *(proposed)* from PLUG-72),
  `docs/superpowers/specs/app.md` (APP-4),
  `docs/superpowers/plans/2026-11-24-material-delivery-design.md` (History)

**Interfaces:**
- Produces:
  - `RESERVED = ("prompts", "agents")` and `_reserved(uri: str) -> bool`, the scheme before `://`
    compared in lowercase.
  - `_own_reserved(server: FastMCP) -> str | None`: the URI or URI template of the first local
    resource or template under a reserved scheme. Read `server.local_provider`'s synchronous store
    in the installed FastMCP. It is private, so one comment says so, as `websocket_route` does.
  - `Plugins.check_own(uri: str) -> None`: a `ValueError`
    `f"{uri}: prompts:// and agents:// are reserved for the plugins in a server that has one"`
    when `self._files is not None` and `_reserved(uri)`.
  - `QuickMCP.resource(self, uri: str, *args: Any, **kwargs: Any) -> Any`:
    `self._plugins.check_own(uri)`, then `self.server.resource(uri, *args, **kwargs)`.
  - The reason `f"the server has its own resource at {uri}, and prompts:// and agents:// are the plugins'"`,
    raised as a `PluginError`:
    - in `_load`, inside its `try`, when `self._files is None`, so `add_plugin` and `staging.add`
      give `plugin <address> is not served: <reason>`;
    - in `serve`, before `_providers`, when `self._files is None` and the set is not empty, as
      `the plugin set is not served: <reason>`.

- [ ] **Step 1: Write the failing tests**

```python
@pytest.mark.parametrize("uri", ["prompts://own/x.md", "AGENTS://own/{id}"])
def test_a_server_with_a_plugin_refuses_its_own(uri):
    mcp = served((DEMO, None))
    with pytest.raises(ValueError, match="reserved for the plugins"):
        mcp.resource(uri)
    mcp.resource("own://x")(lambda: "x")  # any other scheme is FastMCP's as ever

def test_its_own_refuses_the_first_plugin():
    mcp = QuickMCP("t")
    mcp.resource("agents://own/y.md")(lambda: "y")
    with pytest.raises(PluginError, match=r"own resource at agents://own/y\.md"):
        mcp.add_plugin(DEMO)
    assert mcp.plugins == () and mcp.generation == 0

def test_a_staged_set_is_refused_too():
    # staging.add(DEMO), then mcp.resource("prompts://own/x.md"), then mcp.serve(staging) raises
    # PluginError "the plugin set is not served: ..."; mcp.plugins == ()
```

- [ ] **Step 2: Run them to see them fail.** Expected: FAIL (nothing refused).

- [ ] **Step 3: Implement** the Interfaces above. The check in `serve` runs before `_providers`, so
  a refused set adds no provider.

- [ ] **Step 4: Run** `pytest` and `ruff check .`. Expected: all pass, `tests/test_app.py`'s
  `grid://{name}/status` template included.

- [ ] **Step 5: Spec and design.** Drop *(proposed)* from PLUG-72. APP-4: `mcp.resource` is
  FastMCP's, except that it refuses `prompts://` and `agents://` once the server has a plugin
  (PLUG-72). The design's History: step 4 built (quick-mcp#36), PLUG-66 to PLUG-72.

- [ ] **Step 6: Commit:** `feat(plugins): reserve prompts:// and agents:// for the plugins`
