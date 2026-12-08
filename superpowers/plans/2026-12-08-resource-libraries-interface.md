# The Resource Library Interface Implementation Plan

> **History.** Plan for kubed-io/quick-mcp#177, written 2026-12-08, the first sub-issue of Epic 11
> (#176). It builds RES-1 to RES-7 of [resources](../specs/resources.md), from the design
> [2026-12-08-resource-libraries-design](2026-12-08-resource-libraries-design.md) and from Hotline's
> real use: its `a2a://` library (hotline#63, MCP-19, MCP-32 to MCP-34). Controller rulings of the
> same day are folded in: `add_library` takes an instance; a library may not declare `skill`,
> `prompt`, `agent`, `rule` or `ui`; the resolved client (#175) is a seam only; and DLV-6 and
> DLV-7 become "a server with a plugin or a library". RES-8 to RES-15 are #178 to #180.
>
> Built in #177: RES-1 to RES-7 are no longer *(proposed)*. RES-6's twin check is ENT-5's `TypeError`
> for an installed library, because an entry's name is its scheme. A collection's URI reads as a
> miss until #178.
>
> **Do not execute: this plan is history.** Its checkboxes are not kept; the code is the record.

> **For agentic workers:** REQUIRED SUB-SKILL: Use skill://superpowers/subagent-driven-development/SKILL.md
> (recommended) or skill://superpowers/executing-plans/SKILL.md to implement this plan task-by-task.
> Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** A server declares a **resource library**: one scheme, and under it collections, items and
`_`-named specials, answered by code that is handed the request's resolved caller. kubed-mcp finds
libraries through the entry-point group `resources.<project>.kubed.io` or `mcp.add_library`, refuses
the schemes that are not a library's, refuses two libraries on one scheme, and serves a library's
items and specials on `resources/read` (and `read_resource`) beside any plugin. A library is written
with no FastMCP knowledge.

**Architecture:**
- **`kubed/mcp/resources.py`: the interface, import-light.** `Library`, the `@collection`,
  `@item` and `@special` decorators, `Entry`, `Caller`, `NotFound`, `LibraryError`, the scheme rules,
  and `libraries_group(name)`. It imports the standard library and `kubed.mcp.entrypoints` only, as
  `kubed.mcp.queue` does (FAC-11), so Hotline's library module and its tests load no FastMCP.
- **`kubed/mcp/_libraries.py`: the FastMCP side.** `Libraries` (the registry, the checks, the
  container wiring) and `LibraryProvider`, the server's one provider of every library's reads. It
  parallels the plugin layer's `Plugins` and `_Files` (`plugins.py:1899`, `2711-2713`).
- **A library is a class with a per-request hook.** Each decorated method is one node of the tree
  and is the hook for it: a collection method lists, an item or special method reads. The container
  builds the class (by annotation, as ENT-1 says) as a singleton, on the first read.
- **Served as a FastMCP provider, not as `mcp.resource` registrations.** A lookup finds a node by
  pattern and calls no hook; only the read does. That is what makes a consuming special safe.

**Tech Stack:**
- Python ≥ 3.11, FastMCP 4.2.7 (`Provider`, `Resource`, `ResourceTemplate`, `ResourceContent`).
- pytest and pytest-asyncio, `fastmcp.Client` over `mcp.server`, and `gateway_server.over_http` for
  a test that needs real request headers.

**Spec:** [resources](../specs/resources.md) RES-1 to RES-7. Also ENT-1, ENT-2, ENT-5, ENT-10
(a pluggable interface and its group), PLUG-72 (the precedent for reserved schemes), APP-4 and
APP-12 (`mcp.resource`, `add_plugin`), DLV-3, DLV-13 (what a request resolves), DLV-6 and DLV-7
(the two tools), GW-2 and GW-11 (the prefix a caller carries), and FAC-2, FAC-11 (the module list
and its imports). Task 6 amends these rows. Every row this plan fully builds loses *(proposed)*.
What the plan adds is marked **Found** (read in the code or run) or **Decided** (a choice the rows
left open).

## Global Constraints

- **Python 3.11 floor:** no 3.12+ syntax. `kubed/` has no `__init__.py`.
- **Baseline, 2026-12-08, on `issue-177` at 910fa9c, Python 3.14.10, FastMCP 4.2.7, pytest 9.2.0,
  ruff 0.17.6, redis-py 8.2.0, burner-redis 0.1.7:**
  - `STORE_TEST_REDIS_URL=redis://redis.data:6379/15 .venv/bin/python -m pytest -q -p no:cacheprovider`:
    **3309 passed, 8 skipped**, 3 min 52 s. `ruff check .`: all checks passed.
  - The same with the variable unset: **3079 passed, 238 skipped**, 2 min 40 s.
  - A task's count only goes up: with Redis set, passed is 3309 plus every test the plan has added so
    far, and skipped stays 8.
- **Set-up (once, in the worktree):**
  `uv venv --python <3.14> .venv && uv pip install -e ".[test,tasks]" && uv pip install pip`. The
  `pip` is for `tests/test_package.py`. The sibling `quick-mcp-113/.venv` has the same versions
  (`uv pip list --python <venv>/bin/python` to compare).
  - **Run through `.venv/bin/python -m pytest` and `.venv/bin/ruff`.** `uv run` writes an untracked
    `uv.lock` into the tree; if one appears, delete it and never stage it.
  - The checks every task ends with:
    - `.venv/bin/ruff check .`
    - `STORE_TEST_REDIS_URL=redis://redis.data:6379/15 .venv/bin/python -m pytest -q -p no:cacheprovider`
    - `.venv/bin/python -m pytest -q -p no:cacheprovider` with the variable unset
  - **The repo's generate checks** are `tests/test_generate.py`, `tests/test_docs.py` and
    `tests/test_package.py`, all inside the full suite: this repo has no `generated/` folder of its
    own, and `python -m kubed.mcp.generate` and `.docs` run against a test server. Nothing in #177
    changes a generated file, and the Resources page is #180's.
- **Shared Redis:** nothing here touches Redis, but the full suite does. It is shared and
  persistent, so never `FLUSHDB` or `FLUSHALL`, and other worktrees run the suite at the same time.
- **Import constraints (FAC-11):** `kubed.mcp.resources` imports at module level only the standard
  library and `kubed.mcp.entrypoints`. Types from `kubed.mcp.delivery` and the SDK sit under
  `TYPE_CHECKING`. A fresh-interpreter test proves it loads no `fastmcp`.
- **No strategic reflow of existing code.** Task 2's one refactor of `plugins.py` (`_own_reserved`)
  keeps its tests and messages exactly.
- **Public repository hygiene:** examples and tests use invented names (`notes://`, `a2a://` as
  Hotline's public scheme). Never a homelab hostname or a real name.
- Commits are signed (`git commit -S`) and stage exact paths, never `-a`, `git add -A` or `.`. A
  change under `docs/` is first a commit in the wiki repository, on its `issue-177` branch, then a
  commit of the `docs` pointer.

## Design

### Scope

- **In:**
  - RES-1: the neighbours; nothing to build, the rows are re-read.
  - RES-2: the library's declaration (scheme, collections, items, specials) and its validation.
  - RES-3: the per-request hook, the resolved caller, reads of items and specials.
  - RES-4: the group `resources.<project>.kubed.io`, built by the container, and `mcp.add_library`.
  - RES-5: the reserved schemes, all three bullets.
  - RES-6: no two libraries on one scheme.
  - RES-7: a plugin and a library on one server; `list_resources` and `read_resource` for a server
    that has a library (the ruling on DLV-6 and DLV-7).
- **Out (each is a later sub-issue; the seams are at the end of this plan):**
  - Folders, `_index.md`, `_index.json`, directory resources, unlisted specials (#178).
  - The gateway prefix for a library's addresses, `resource_link` (#179).
  - What `resources/list` and `resources/templates/list` show, completion, the Resources page (#180).
  - The resolved client (#175).

### Found

- **A FastMCP read looks a resource up before it reads it, and may look it up twice.** With
  middleware on the server, `FastMCP.read_resource` first canonicalises the URI by a lookup
  (`fastmcp/server/server.py:1862-1870`), then looks up again to read
  (`server.py:1936-1960`). So a hook that ran at lookup time would run twice. A prototype
  (a `Provider` whose `_get_resource` and `_get_resource_template` build the node and whose
  `_read` runs the hook) behind a `QuickMCP` ran the hook once per `resources/read`.
- **A concrete resource wins over a template** (`server.py:1936`, then `1962`). So the special
  `a2a://inbox/_next` beats the template `a2a://inbox/{message_id}` with no ordering code.
- **A template's parameters are matched by FastMCP** (`ResourceTemplate.matches`,
  `fastmcp/resources/template.py:518`), and path-security screening runs on them before the read
  (`server.py:1975-1990`), so a `..` or an absolute path in a value is a miss.
- **The scheme arrives lowercase.** A prototype read of `A2A://tasks/9` reached the provider as
  `a2a://tasks/9`.
- **A `NotFoundError` raised inside a read is not a not-found.** `read_resource` catches every
  exception that is not a `FastMCPError` or an `MCPError` and re-raises it as
  `ResourceError("Error reading resource ...")` (`server.py:1893-1925`). Only a `NotFoundError`
  from the lookup becomes `MCPError(-32602, "Resource not found: '<uri>'", data={"uri": uri})`
  (`fastmcp/server/mixins/mcp_operations.py:380-392`). An `MCPError` raised in a read passes
  through unchanged, as `FolderNotFound` does (`skills.py:472-486`), and a prototype that raised one
  read back as the plain miss. So a library's not-found is raised as that `MCPError`.
- **`ResourceContent` normalises the value.** `str` is text, `bytes` is a blob, and anything else
  (dict, list, a pydantic model) is compact JSON, with the mime type defaulted to match
  (`fastmcp/resources/base.py:36-90`).
- **The container builds a class by annotation and keeps a singleton** (`container.py:45`, `197-257`
  for `Recipe` and `resolve`; DI-3, DI-5). `Implementations._build` registers a missing class as a
  recipe with the group's lifetime (`entrypoints.py:301-315`).
- **The two tools do not depend on a plugin.** `_ResourceTools` takes only a pointer callable
  (`_tools.py:56-62`) and lists itself only when the request's resources are `off`
  (`_tools.py:90-93`). The plugin layer adds it in `_providers` (`plugins.py:2714-2716`) and checks
  for the server's own tool of those names in `_check_first` (`plugins.py:2037-2043`), and
  `check_own_tool` refuses a later one once `self._tools` is set (`plugins.py:2022-2028`).
- **`_own_reserved` reads `LocalProvider._components` synchronously** and warns, naming PLUG-72,
  when FastMCP has no such store (`plugins.py:798-821`). A library's own-resource check needs the
  same read with another predicate.
- **Delivery inputs are resolved per request, and a read already runs inside them.** `_resolved()`
  returns the request's `Resolved` (`delivery.py:706`), and the seam opens the resolution before
  FastMCP's lookup (`_seam.py:51-100`, APP-19), so a hook sees the same one as every tool.
  `request_values()` (`request.py:59`) returns the query and the lowercased headers, or None off
  HTTP. `_client_info(None)` reads the session's clientInfo (`delivery.py:453`).
- **The gateway's schemes are a constant.** `SCHEMES = ("skill", "prompt", "agent", "rule")`
  (`gateway.py:28`) feeds `prefixed` (`gateway.py:51`), `unprefixed` (`gateway.py:87`) and the
  incoming-address pattern `_SERVED` (`gateway.py:110`). `ui://` is the Apps' scheme, which
  `read_resource` refuses (`_tools.py:37`, DLV-6).
- **`add_plugin` and `add_group` precedents.** `QuickMCP.add_group` refuses after serving starts
  (`app.py:950-972`); `add_plugin` does not (`app.py:729`). The installed `loaders.mcp.kubed.io`
  group is read lazily, when an address first needs it (`plugins.py:1946-1985`).
- **`entry_points(group=...)` costs 2.7 ms** with 104 distributions installed, measured here. A
  `Group` per `QuickMCP` adds that to each construction (`QuickMCP(` appears 521 times in the
  tests).
- **How today's servers register by hand** (the cases the interface must cover):
  - selenium-flow: `flow://flows` (a JSON listing) and `flow://flows/{name}` (an item) with
    `mcp.resource`, `kubed/selenium_flow/flows/api.py:348-380`, plus the root item `flow://schema`
    and `session://{name}/console`: an item whose first segment is a variable.
  - mcp-kb: a `Provider` subclass for `skill://{library}/{+path}`, which stays a plugin-layer
    concern (design 3.4).

### Decided

1. **The shape.** A library is a subclass of `kubed.mcp.resources.Library` with a class attribute
   `scheme` and decorated methods. Each decorator records one **node** on the function and nothing
   else; `describe(cls)` collects the nodes of a class (its MRO, by `inspect.getattr_static`),
   validates them and caches the result.

   ```python
   def collection(path: str, *, name: str | None = None, description: str | None = None)
   def item(template: str, *, name=None, description=None, mime_type: str | None = None)
   def special(path: str, *, name=None, description=None, mime_type: str | None = None)
   ```

   | Node | The method is | Signature | Returns |
   |---|---|---|---|
   | `collection` | the **list** hook | `(self, caller, **vars)`, sync or async | a sequence of `Entry` |
   | `item` | the **read** hook | `(self, caller, **vars)`, sync or async | content, or None for not found |
   | `special` | the **read** hook | `(self, caller, **vars)`, sync or async | content, or None |

   - A path is `<segment>/<segment>...`, with no scheme, no leading slash and no query. A segment is
     a literal or `{name}` or `{+name}`; no other template syntax (`{?q}`, `{a*}`) is accepted.
   - `vars` are the path's variable names, each passed as a `str`. The method's parameters after
     `self` and `caller` must be exactly those names.
   - Content is what `fastmcp`'s `ResourceContent` takes: `str`, `bytes`, or anything JSON-able. A
     `mime_type` of None is inferred from the value (text, octet-stream, JSON).
   - **Not found** is a return of None or a raised `NotFound`. The provider turns either into
     `MCPError(-32602, "Resource not found: '<uri>'", data={"uri": <uri>})`, which is what a miss
     already says (Found).
   - **`_`-names are specials** (RES-2). A literal segment that starts with `_` is legal only in a
     `special`, and `_index.md`, `_index.json` and `_manifest` are refused as any node's last
     segment: they are kubed-mcp's (RES-8, #178). A `special`'s last segment must start with `_`.
   - **Items and collections are independent declarations.** An item need not sit under a declared
     collection: selenium-flow's `flow://schema` and `session://{name}/console` have none. How an
     item belongs to a folder is #178's.
   - **Two nodes of one shape** (equal after each variable is replaced by `{}`) are a `LibraryError`.
     Among templates that can both match a URI, the one with more literal characters is tried first,
     then declaration order. A node with no variable is a concrete resource and wins over any
     template (Found).
2. **The caller.** One frozen dataclass, built once per read, by `_libraries._caller()`:

   ```python
   @dataclass(frozen=True)
   class Caller:
       delivery: Resolved                          # DLV-3, DLV-11: resources, listed, via, prefix, extensions, max
       query: Mapping[str, tuple[str, ...]]        # the request's query parameters; empty off HTTP
       headers: Mapping[str, tuple[str, ...]]      # lowercased names; empty off HTTP
       client_info: Implementation | None          # the clientInfo DLV-14 reads
       @property
       def prefix(self) -> str | None: ...         # delivery.prefix (GW-2)
   ```

   - It is the raw request plus what kubed-mcp already resolved, so Hotline reads its tenant, its
     member key and `Hotline-Agents` from `caller.headers`. It does not apply a server's
     `header_prefix` aliases (DLV-16): `Hotline-Agents` is a header Hotline names itself.
   - **A seam for #175:** the dataclass may grow a `client` field. #177 builds nothing for it.
3. **`Entry`**, what a collection hook returns: `Entry(path, name=None, description=None,
   mime_type=None)`, frozen. `path` is relative to the scheme (`tasks/abc`), so a library never
   spells its own scheme. Later sub-issues may add optional fields.
4. **Serving.**
   - One `LibraryProvider` per server, added with `server.add_provider` when the first library is
     added, and no provider on a server that never has one.
   - `_get_resource(uri)` returns a small `Resource` subclass for a node with no variables;
     `_get_resource_template(uri)` returns a `ResourceTemplate` subclass for one with. Both are found
     by pattern, never by calling a hook, and both run the hook in `_read`. The provider's
     `_list_resources`, `_list_resource_templates` and tools list nothing in #177 (#180).
   - **A collection's own URI is a plain miss in #177.** No lookup answers it, so it reads as any
     unknown URI does. A collection hook is reached through `Libraries.entries(uri)`, an internal
     coroutine that returns the hook's `list[Entry]` (None when no collection matches, a `TypeError`
     for anything but `Entry` items); #178 renders folders from it.
   - Nothing is cached: two requests resolved differently may list and read differently (RES-3).
5. **`<project>` and the group.** `libraries_group(name)` returns
   `Group(f"resources.{project}.kubed.io", base=Library, name_attr="scheme")`, where `project` is the
   server's `QuickMCP` name lowercased, each run of characters outside `[a-z0-9._-]` replaced by `-`,
   and `-` and `.` trimmed from both ends; an empty result gives None (no group, none installed).
   Hotline is `resources.hotline.kubed.io`, selenium-flow `resources.selenium-flow.kubed.io`.
   - The existing groups name the project that owns the interface (`stores.mcp.kubed.io`,
     `backends.hotline.kubed.io`). Here each server is its own project, so a third party adds a
     library to Hotline by installing a distribution, and one environment holding two servers never
     loads one's libraries into the other. See Questions.
   - **`name_attr="scheme"`:** an entry's name is its library's scheme, so ENT-5 already refuses
     a wrong name (`TypeError`) and two distributions on one scheme (`TypeError` naming both).
   - **Loaded at construction.** `QuickMCP.__init__` reads the group (metadata only; no import when
     it is empty), imports and checks each library, and registers it, after the plugin layer and the
     resolver exist and before `loaded._claim()` (`app.py:523`), so a library that fails to import
     fails construction before the config is consumed. From then on `mcp.resource` refuses its
     scheme. A broken installed library stops the server (ENT-5: nothing is skipped with a warning).
6. **`mcp.add_library(library)` takes an instance and returns it** (controller ruling).
   - A class is a `TypeError` that says to pass an instance: `add_library takes an instance of a
     Library subclass, got the class <name>: a class is registered by an entry point`.
   - Both forms end up as one registry entry `(cls, source)`, and one container key: an instance is
     `container.provide(cls, instance)` (DI-17); an installed class is
     `container.register(cls, Recipe(cls, SINGLETON))` and built by the container on its first read,
     so its `__init__` takes `Hub`, `Inbox` or any registered key by annotation (ENT-1). An
     installed class a server already registered, or overrode, is left as it is.
   - `mcp.libraries` is the tuple of the libraries' classes in the order added, installed first.
     `add_library` may be called after serving has started, as `add_plugin` may.
   - **Built lazily, on the first read**, not at start: Hotline's hub is made by its own components'
     `start`, after the built-ins, and a library needing it must not be built earlier. A library
     the container can't build fails its first read as FastMCP masks any read's error, with
     the `TypeError` logged at error.
7. **Scheme rules and exact messages.** `who` is `<module>.<qualname>` of the class.
   - A scheme is a lowercase RFC 3986 scheme without `+`: `[a-z][a-z0-9.-]*`. The `+` is the
     gateway's (GW-13: `kb+prompt://`), so a library scheme with one would be ambiguous in #179.
   - `LibraryError` is a `ValueError`, defined in `kubed.mcp.resources`. Its message is
     `library <who> is not added: <reason>`, with these reasons, checked in this order:

     | Case | Reason |
     |---|---|
     | no scheme | `it declares no scheme` |
     | bad scheme | `scheme 'A2A' is not a lowercase RFC 3986 scheme without "+": a letter, then letters, digits, "." or "-"` |
     | `skill` `prompt` `agent` `rule` | `scheme 'skill' belongs to the plugins: skill://, prompt://, agent:// and rule:// are theirs` |
     | `ui` | `scheme 'ui' belongs to MCP Apps: ui:// is for a host to draw` |
     | another library | `a2a:// is already served by library <other who>` (plus ` (registered by <dist>)` when it is an installed one) |
     | the server's own resource | `the server has its own resource at <uri>, and a2a:// is the library's` |
     | a tool of ours | `the server has its own tool list_resources, but a server with a library serves it itself, over every resource (DLV-6): remove the server's list_resources (DLV-7)` |

   - `mcp.resource` (and so `@mcp.resource`) once the server has a library whose scheme the URI
     has, compared in lowercase with whitespace stripped, as `_reserved` does (`plugins.py:788`):
     `ValueError`, `<uri>: a2a:// is reserved for library <who> in a server that has it`. Any other
     scheme is FastMCP's as ever. A resource added straight on `mcp.server`, or through
     `add_provider`, is not checked, as PLUG-72 says of plugins.
   - The scheme list `RESERVED_SCHEMES = ("skill", "prompt", "agent", "rule", "ui")` is the
     gateway's `SCHEMES` plus `ui`; a test pins the first four to `gateway.SCHEMES`.
8. **The two tools for a library** (controller ruling, DLV-6 and DLV-7). It is cheap: the provider
   needs no plugin (Found). `Plugins.serve_tools()` is the existing `_providers` code for `_tools`,
   extracted and made idempotent, with the `_own_tool` check in front. `_providers` calls it, and so
   does `Libraries.add`. `_serves_itself` says "a server with a plugin or a library serves ...
   itself". The tools list the library's resources only once #180 lists them; `read_resource` reads a
   library's item or special in #177.
9. **No FastMCP name in a library.** `NotFound` is a plain `LookupError`, `Entry` and `Caller` are
   dataclasses, and a library's imports are `kubed.mcp.resources` and its own.

## File Structure

| File | Change |
|---|---|
| `kubed/mcp/resources.py` | **New.** The interface (Tasks 1, 3) |
| `kubed/mcp/_libraries.py` | **New.** `Libraries`, `LibraryProvider`, `_caller`, `_LIBRARIES` (Tasks 2 to 5) |
| `kubed/mcp/plugins.py` | `_own_reserved` takes a predicate; `Plugins.serve_tools()` extracted; `_serves_itself` wording (Tasks 2, 4) |
| `kubed/mcp/app.py` | `QuickMCP.add_library`, `libraries`; `resource` also asks the libraries; installed libraries load in `__init__` (Tasks 2, 3) |
| `tests/library_server.py` | **New.** A demo `Notes` library and a server over it, shared by #178 to #180's tests |
| `tests/test_library_interface.py` | **New** (Task 1) |
| `tests/test_library_registry.py` | **New** (Task 2) |
| `tests/test_library_entrypoints.py` | **New** (Task 3) |
| `tests/test_library_serving.py` | **New** (Tasks 4, 5) |
| `tests/test_library_hotline.py` | **New.** The acceptance example (Task 5) |
| `tests/test_facade.py` | `kubed.mcp.resources` in the facade lists and the import-light tests (Task 1) |
| `CHANGELOG.md`, `docs/superpowers/specs/*.md` | Task 6 |

## Review Focus

1. **A hook runs once per read, and never at a lookup.** A consuming special (`_next`) must not
   run twice, however many lookups FastMCP and the middleware make.
2. **Nothing a library says is FastMCP's.** `kubed.mcp.resources` loads no `fastmcp`, and a
   library written against it needs no FastMCP import.
3. **The refusals.** A scheme refused is refused with its owner named, at `add_library` and at
   construction, and `mcp.resource` agrees. No refusal leaves a half-added library.
4. **A plugin and a library are independent.** Adding either first, or both, serves both.
5. **Not found is a miss.** The same `-32602` and `data.uri` as any unknown URI, for None, for
   `NotFound`, for a hook that raises nothing.

---

### Task 1: The interface: `Library`, the decorators, `Entry`, `Caller`, `NotFound` (RES-2)

**Files:**
- Create: `kubed/mcp/resources.py`, `tests/test_library_interface.py`
- Modify: `tests/test_facade.py`

Build Decided 1, 2, 3, 5 (`libraries_group`), 7's scheme rule and `RESERVED_SCHEMES`, and 9. No
FastMCP, no `QuickMCP`. `describe(cls)` returns a frozen `Shape(scheme, nodes)` and raises
`LibraryError` for every case in Decided 7's first four rows and in Decided 1.

- [ ] **Step 1: Write the failing tests** in `tests/test_library_interface.py`
  (`pytestmark = pytest.mark.unit`), over small `Library` subclasses written in the test:
  - `test_a_library_declares_its_tree_in_the_order_written`: `describe` gives the scheme and the
    nodes as `(kind, path, name, description, mime_type)`, in declaration order, with `name`
    defaulting to the method's name.
  - `test_a_subclass_inherits_nodes_and_may_replace_one`: a subclass overriding a decorated method
    with another decorated one replaces the node; overriding with an undecorated method removes it.
  - `test_a_templates_variables_are_the_hooks_parameters`: `{task_id}` with `def task(self, caller,
    id)` is a `LibraryError` naming the template and both name sets; a hook missing `caller` is one
    too; sync and async hooks both pass.
  - `test_only_name_and_plus_name_are_template_syntax`: `{?q}`, `{a*}`, `{}` and an unclosed `{a`
    are refused; `{name}` and `{+path}` pass.
  - `test_a_path_has_no_scheme_slash_or_query`: `a2a://x`, `/x`, `x/`, `x?y=1`, `x//y` and `""`.
  - `test_underscore_names_are_specials`: a `special` whose last segment lacks `_` is refused; an
    `item` or `collection` with a literal `_x` segment is refused; a `special` `inbox/_next` passes.
  - `test_kubed_mcps_index_names_are_no_nodes`: `_index.md`, `_index.json` and `_manifest` as the
    last segment of a special are refused, naming RES-8.
  - `test_two_nodes_of_one_shape_are_refused`: `tasks/{id}` with `tasks/{task}`.
  - `test_the_scheme_rule` (parametrized): `a2a`, `x.y-z` and `s3` pass; `A2A`, `2a`, `a+b`, `a_b`,
    `a b`, `` and a missing `scheme` are a `LibraryError` naming `library <who> is not added:`, and
    the messages are exactly Decided 7's.
  - `test_the_plugin_schemes_and_ui_name_their_owner` (parametrized): `skill`, `prompt`, `agent`,
    `rule` say `belongs to the plugins`; `ui` says `belongs to MCP Apps`.
  - `test_reserved_schemes_are_the_gateways_plus_ui`: `RESERVED_SCHEMES[:4] == gateway.SCHEMES`
    and the fifth is `ui`.
  - `test_describe_is_cached_per_class`.
  - `test_entry_and_caller_are_frozen`, and `Caller.prefix` is `delivery.prefix` (a bare
    `Resolved`).
  - `test_the_group_is_named_for_the_server` (parametrized): `hotline` gives
    `resources.hotline.kubed.io`; `Selenium Flow` gives `resources.selenium-flow.kubed.io`;
    `mcp_kb` keeps its `_`; `--x--` gives `resources.x.kubed.io`; `""` and `!!!` give None; the
    group has `base=Library` and `name_attr="scheme"`, and constructing it imports nothing.
- [ ] **Step 2: In `tests/test_facade.py`**: add `"kubed.mcp.resources"` to `FACADES`, to the
  re-export table (`{}`), and to the `__all__` table
  (`{"Caller", "Entry", "Library", "LibraryError", "NotFound", "RESERVED_SCHEMES", "collection",
  "item", "libraries_group", "special"}`); add `("kubed.mcp.resources", set(), {"entrypoints"})` to
  the import-allowlist test; and add `test_importing_the_resources_loads_no_server_library`, a
  fresh interpreter (`-I`) that imports `kubed.mcp.resources`, defines a library and calls
  `describe`, then asserts `fastmcp`, `mcp`, `mcp_types`, `redis` and `burner_redis` are not in
  `sys.modules`.
- [ ] **Step 3: Run them and watch them fail** (`ModuleNotFoundError: kubed.mcp.resources`).
- [ ] **Step 4: Implement `kubed/mcp/resources.py`.** The shape:

  ```python
  RESERVED_SCHEMES = ("skill", "prompt", "agent", "rule", "ui")
  _OWNERS = {"ui": "MCP Apps: ui:// is for a host to draw"}  # the rest: the plugins

  class LibraryError(ValueError): ...
  class NotFound(LookupError): ...

  @dataclass(frozen=True)
  class Entry: path: str; name: str | None = None; description: str | None = None; mime_type: str | None = None
  @dataclass(frozen=True)
  class Caller: ...                                      # Decided 2

  @dataclass(frozen=True)
  class Node: kind: Literal["collection", "item", "special"]; path: str; attr: str; name: str; description: str | None; mime_type: str | None; variables: tuple[str, ...]; order: int
  @dataclass(frozen=True)
  class Shape: scheme: str; nodes: tuple[Node, ...]

  def collection(path, *, name=None, description=None): ...   # returns a decorator that sets fn.__kubed_node__
  def item(...): ...
  def special(...): ...
  class Library:  scheme: ClassVar[str]
  def describe(cls: type[Library]) -> Shape: ...          # validates, caches in a WeakKeyDictionary
  def libraries_group(name: str) -> Group | None: ...
  ```

  A decorator validates its own path and template at decoration time (so the error points at the
  line) and takes a module-level counter for `order`; `describe` finds the functions with
  `inspect.getattr_static` over `dir(cls)`, checks parameters with `inspect.signature`, and
  `__init_subclass__` is not used, so an abstract base needs no scheme.
- [ ] **Step 5: Run the task's checks** (Global Constraints) and commit:
  `feat(resources): the resource library interface (#177)`.

### Task 2: The registry, `mcp.add_library` and the reserved schemes (RES-4, RES-5, RES-6)

**Files:**
- Create: `kubed/mcp/_libraries.py`, `tests/library_server.py`, `tests/test_library_registry.py`
- Modify: `kubed/mcp/app.py`, `kubed/mcp/plugins.py`

Build Decided 6 and 7, and the `_LIBRARIES` weak registry. No serving yet: a library is added,
checked and recorded; it answers no read.

- [ ] **Step 1: Write the failing tests** in `tests/test_library_registry.py`. `tests/library_server.py`
  holds `Notes(Library)` (scheme `notes`, a `notes` collection, a `notes/{note_id}` item, a
  `notes/_next` special, each returning fixed data and recording its calls) and `served(*libraries)`,
  a `QuickMCP("t")` that has added them.
  - `test_add_library_takes_an_instance_and_returns_it`, and `mcp.libraries` is `(Notes,)`, in the
    order added across two libraries.
  - `test_a_class_is_a_type_error_that_says_to_pass_an_instance`, and so is a non-library
    (`"x"`, `None`, an instance of another class), each naming what it got.
  - `test_the_container_gives_the_instance_that_was_added`: `await mcp.resolve(Notes)` is the same
    object, and `mcp.override(Notes, fake)` replaces it.
  - `test_every_refusal_has_its_exact_message` (parametrized over Decided 7's table): no scheme, a
    bad scheme, each of the five reserved ones, a second library on `notes`, and the server's own
    resource, each a `LibraryError` (a `ValueError`) matching the message in full, with `who`.
  - `test_a_refused_library_leaves_nothing`: after each refusal `mcp.libraries` and the container
    are as before, and the same library can be added once the cause is gone.
  - `test_two_libraries_on_one_scheme_name_both`: the second `add_library` names the first's `who`.
  - `test_the_servers_own_resource_under_the_scheme_refuses_the_library`: `mcp.resource("notes://x")`
    first, then `add_library` fails with `the server has its own resource at notes://x, and
    notes:// is the library's`; a template (`notes://{id}`) too; an upper-case `NOTES://x` too.
  - `test_without_the_store_a_library_is_added_with_a_warning`, as `test_without_the_store_the_first_plugin_serves_with_a_warning`
    does it (`del mcp.server.local_provider._components`): one warning containing
    `LocalProvider has no _components`, and the library is added.
  - `test_mcp_resource_refuses_a_libraries_scheme` (parametrized `notes://x`, `NOTES://{id}`,
    ` notes://x`): `ValueError` matching `reserved for library .*Notes in a server that has it`; any
    other scheme is FastMCP's, the decorator returns the function, and a server with no library
    takes `notes://` freely.
  - `test_mcp_server_resource_is_not_checked`: `mcp.server.resource("notes://x")` is accepted.
  - `test_the_plugins_own_refusal_is_unchanged`: the existing `prompt://` tests are untouched, and
    a server with a library and a plugin refuses `prompt://x` and `notes://x` both on `mcp.resource`.
  - `test_the_tool_names_are_refused_for_a_library`: a server whose own tool is `list_resources`
    cannot add a library (the Decided 7 row), and once a library is added `mcp.tool("read_resource")`
    is a `ValueError` saying `a server with a plugin or a library` (Task 4 builds the tools; this
    test is written in Task 4, Step 1 and listed here for the message).
  - `test_the_registry_knows_the_schemes`: `_LIBRARIES[mcp.server].schemes == frozenset({"notes"})`,
    and the entry is gone with the server (`WeakKeyDictionary`).
- [ ] **Step 2: Run them and watch them fail.**
- [ ] **Step 3: Refactor `plugins._own_reserved`** (`plugins.py:798`) into
  `_own_resource(server, matches, rule)`, which returns the first own resource or template URI whose
  string `matches`, and warns `FastMCP's LocalProvider has no _components: the server's own
  resources are not checked against <rule>` when FastMCP has no store. `_own_reserved(server)` calls
  it with `_reserved` and `f"{_RESERVED_TEXT} (PLUG-72)"`, so its tests and its message do not
  change. Run `tests/test_prompt_and_agent_resources.py` before and after.
- [ ] **Step 4: Implement `_libraries.py`.**

  ```python
  _LIBRARIES: WeakKeyDictionary[FastMCP, Libraries] = WeakKeyDictionary()   # the seam #179 reads

  class Libraries:
      def __init__(self, server, container, plugins, name) -> None: ...     # group = libraries_group(name)
      @property
      def classes(self) -> tuple[type[Library], ...]: ...
      @property
      def schemes(self) -> frozenset[str]: ...
      def add(self, library: Library) -> Library: ...                       # instance: provide + register
      def _register(self, cls, source: str, instance=None) -> None: ...     # describe, check, record, container
      def check_own(self, uri: object) -> None: ...                         # mcp.resource's refusal
  ```

  `_register` runs `describe`, the reserved check, the duplicate check, then
  `_own_resource(server, lambda u: scheme_of(u) == scheme, ...)`, then (Task 4) the tool check; it
  records only after every check has passed. `QuickMCP.__init__` makes
  `self._libraries = Libraries(...)` right after `self._plugins = Plugins(...)` (`app.py:497`) and
  sets `_LIBRARIES[self.server]`. `QuickMCP.add_library(library)` and the `libraries` property sit
  beside `add_plugin` and `plugins` (`app.py:729`, `910`), and `QuickMCP.resource` calls
  `self._libraries.check_own(uri)` after `self._plugins.check_own(uri)` (`app.py:681`).
- [ ] **Step 5: Run the task's checks** and commit:
  `feat(resources): mcp.add_library, reserved schemes, one library per scheme (#177)`.

### Task 3: Installed libraries: `resources.<project>.kubed.io` (RES-4)

**Files:**
- Create: `tests/test_library_entrypoints.py`
- Modify: `kubed/mcp/_libraries.py`, `kubed/mcp/app.py`

Build Decided 5 and 6's installed half. The fake distributions are `tests/entrypoint_dists.py`'s
(`dist`, `installed`, `fake_modules`).

- [ ] **Step 1: Write the failing tests** in `tests/test_library_entrypoints.py`, each building
  `QuickMCP("t")` after `installed(monkeypatch, tmp_path)`:
  - `test_an_installed_library_is_registered_at_construction`: a distribution registering
    `notes = @lib:Notes` in `resources.t.kubed.io` gives `mcp.libraries == (Notes,)` before any
    request, and `mcp.resource("notes://x")` is refused at once (RES-5).
  - `test_it_is_built_by_the_container_on_its_first_read_not_before`: a library whose `__init__`
    takes a registered singleton and counts constructions has none at construction and one after
    `await mcp.resolve(Notes)`, however often it is resolved. A second server on the same
    distribution builds its own.
  - `test_another_servers_libraries_are_not_loaded`: a library in `resources.other.kubed.io` is not
    in `QuickMCP("t")`, and `QuickMCP("Other")` has it; a name of `!!!` loads nothing and does not
    fail.
  - `test_a_server_that_has_none_imports_none`: with the distribution installed under another
    project, constructing `QuickMCP("t")` imports none of its modules (check `sys.modules`).
  - `test_the_entry_name_is_the_scheme`: `a2a = @lib:Notes` where `Notes.scheme == "notes"` is a
    `TypeError` from construction naming the group, `a2a` and the distribution (ENT-5).
  - `test_two_distributions_on_one_scheme_are_a_type_error_naming_both` (ENT-5).
  - `test_an_installed_library_and_add_library_on_one_scheme_name_both`: `add_library(Notes())` after
    the installed `Notes` fails with `already served by library ... (registered by <dist>)`.
  - `test_a_library_that_fails_to_import_stops_construction`: `ImportError` naming the group, the
    entry and the distribution, with the import's error as its cause; nothing is registered.
  - `test_a_failed_construction_does_not_claim_the_config`: with `loaded = load_config(...)`, the
    `QuickMCP(..., loaded=loaded)` that fails on a broken library leaves `loaded` usable, so the same
    `loaded` builds a server once the distribution is removed.
  - `test_what_is_not_a_library_is_a_type_error`: an entry whose object is not a `Library` subclass.
  - `test_an_installed_library_with_a_refused_scheme_stops_construction`: `skill` and `ui` give the
    Task 2 messages with `(registered by <dist>)`.
  - `test_a_library_registered_by_the_server_replaces_nothing_it_overrode`: `mcp.override(Notes,
    fake)` made after construction is what resolves.
- [ ] **Step 2: Run them and watch them fail.**
- [ ] **Step 3: Implement.** `Libraries.load_installed()` reads `group.names` (metadata only),
  `group.get(name)` for each (ENT-4, ENT-5: import, `base`, `name_attr`), and `_register(cls,
  source=f"registered by {dist}")`, where the distribution comes from `group.registered_by(cls)`.
  `QuickMCP.__init__` calls it just before `loaded._claim()` (`app.py:523`). It does not call
  `mcp.add_group`: the container resolves the class directly (Decided 6), so no
  `Implementations[Library]` is injected.
- [ ] **Step 4: Run the task's checks** and commit:
  `feat(resources): libraries found through resources.<project>.kubed.io (#177)`.

### Task 4: Serving items and specials; plugin and library together; the two tools (RES-3, RES-7)

**Files:**
- Modify: `kubed/mcp/_libraries.py`, `kubed/mcp/plugins.py`, `tests/library_server.py`
- Create: `tests/test_library_serving.py`

Build Decided 4, 8 and the error handling of Decided 1. The caller is a stub here: `_caller()` is
Task 5's, and Task 4's hooks may ignore it.

- [ ] **Step 1: Write the failing tests** in `tests/test_library_serving.py`, through
  `Client(mcp.server)`:
  - `test_an_item_is_read_by_its_address`: `read_resource("notes://notes/7")` calls the hook with
    `note_id="7"` once and returns its content; a dict arrives as JSON with `application/json`, a
    `str` as `text/plain`, a `bytes` as a blob, and a declared `mime_type` is the content's.
  - `test_a_special_is_read_and_beats_the_item_template`: `notes://notes/_next` runs the special,
    `notes://notes/7` the item, whichever was declared first.
  - `test_the_hook_runs_once_per_read` (Review Focus 1): a special that counts calls, read once with
    and without a middleware on the server, ran once; and read through the `read_resource` tool, once.
  - `test_a_lookup_runs_no_hook`: `await mcp.server.get_resource("notes://notes/_next")` and
    `get_resource_template("notes://notes/7")` return the node and the counter stays 0.
  - `test_not_found_is_a_miss` (parametrized): a hook returning None, one raising `NotFound`, and an
    address no node matches, each an `MCPError` with code `-32602`, message
    `Resource not found: '<uri>'` and `data == {"uri": uri}`; and the `read_resource` tool says the
    same text as a tool error.
  - `test_a_hook_that_raises_is_a_masked_read_error_and_logged`.
  - `test_a_collections_own_address_is_a_plain_miss` (the Decided 4 line: #178 changes it), and
    `await libraries.entries("notes://notes")` is the hook's `list[Entry]` for the request, None for
    `notes://other`, a `TypeError` for a hook that returns strings, and nothing is cached: two calls
    run the hook twice.
  - `test_a_collection_template_gets_its_variables`: `session://{name}/downloads` as a collection
    passes `name`.
  - `test_an_upper_case_scheme_reads` and `test_a_value_that_climbs_is_a_miss` (`notes://notes/..`,
    FastMCP's screening) and `test_a_value_with_a_slash_is_a_miss` for `{note_id}`; `{+path}` takes one.
  - `test_the_hook_may_be_sync_or_async`.
  - `test_nothing_is_listed_in_177`: `list_resources()` and `list_resource_templates()` are empty for
    the library (the seam #180 fills), and a server with no library has no extra provider.
  - `test_a_library_that_cannot_be_built_fails_its_first_read`: an installed or provided class whose
    `__init__` needs an unregistered key gives a masked read error, with a log record at error naming
    the library and the parameter.
  - **RES-7**, `test_a_plugin_and_a_library_are_both_served`: parametrized over adding the plugin
    first, the library first, and both through one `plugin_set`/`serve`, a skill, a prompt and a
    library item are all read; `mcp.resource("prompt://x")` and `mcp.resource("notes://x")` are
    both refused; the plugin's `skills/list` is unchanged; and a skill whose text names
    `notes://notes/7` and the item read return the same address.
  - **The tools**, `test_a_server_with_only_a_library_serves_the_two_tools`: with
    `X-MCP-Resources: off` (over HTTP) `tools/list` has `list_resources` and `read_resource`;
    `read_resource("notes://notes/7")` returns the item; with `on` they are not listed and still
    answer by name.
  - `test_a_tool_of_that_name_is_refused_once_there_is_a_library`: `mcp.tool("list_resources")` and
    `@mcp.tool(name="read_resource")` are a `ValueError` saying `a server with a plugin or a
    library serves ... itself`; a server whose own tool has that name cannot add the library
    (Decided 7's last row), a library added first stops `mcp.tool`, and the plugin tests' messages for
    DLV-7 are the new wording (update `tests/test_resource_tools.py`'s expected text in this task).
- [ ] **Step 2: Run them and watch them fail.**
- [ ] **Step 3: Extract `Plugins.serve_tools()`** from `_providers` (`plugins.py:2714-2716`): it
  refuses a server's own `list_resources` or `read_resource` (`_own_tool`, `plugins.py:824`), makes
  the `_ResourceTools` once and adds it as a provider; `_providers` calls it where it built the
  tools. `_serves_itself` (`plugins.py:841`) now says `a server with a plugin or a library serves
  <name> itself, over every resource (DLV-6)`. `check_own_tool` is unchanged and keeps working
  because `self._tools` is set by either caller.
- [ ] **Step 4: Implement `LibraryProvider`** in `_libraries.py`: `_get_resource(uri)` and
  `_get_resource_template(uri)` parse the lowercased scheme, find the library and the node as
  Decided 1 orders them, and return `_NodeResource` or `_NodeTemplate` (FastMCP `Resource` and
  `ResourceTemplate` subclasses with the node, the library's class and the container in private
  attributes). `_read` resolves the library through `Container.resolve(cls)` inside the request's
  call slot, calls the hook (awaiting an awaitable), maps None or `NotFound` to the `MCPError` of
  Decided 1, and wraps the value in `ResourceResult([ResourceContent(value, mime_type=node.mime_type)])`.
  `Libraries.entries(uri)` does the same for a collection node and checks the items are `Entry`.
  `Libraries.add` makes the provider and calls `plugins.serve_tools()` the first time. The template's
  `parameters` is `{"type": "object", "properties": {v: {"type": "string"}}, "required": [...]}`
  (as mcp-kb's `_parameters` builds it).
- [ ] **Step 5: Run the task's checks** and commit:
  `feat(resources): serve a library's items and specials, and the two resource tools (#177)`.

### Task 5: The resolved caller, and Hotline's library as the acceptance test (RES-3)

**Files:**
- Modify: `kubed/mcp/_libraries.py`, `tests/test_library_serving.py`
- Create: `tests/test_library_hotline.py`

Build Decided 2's `_caller()`, and run the library of the sketch below against the interface.

- [ ] **Step 1: Write the failing tests.**
  - In `tests/test_library_serving.py`, over `over_http` (real headers) with a hook that returns
    its caller:
    - `test_the_caller_carries_the_request`: `headers` has the lowercased names and tuple values
      (`Hotline-Agents: a, b` arrives under `hotline-agents`), a repeated header has two values,
      `query` has `?agents=x`, and the values are immutable.
    - `test_the_caller_carries_the_delivery_inputs`: `X-MCP-Resources: off` and `X-MCP-Via: local`
      show in `caller.delivery`, `X-MCP-Resource-Prefix: kb+` is `caller.prefix == "kb+"`, and a
      server's `header_prefix` alias (`Kb-Resources`) resolves as DLV-16 says, because the hook sees
      what the request resolved.
    - `test_the_caller_has_the_client_info`: `Client(client_info=Implementation(name="x",
      version="1"))` gives `caller.client_info.name == "x"`; with none, None.
    - `test_two_requests_resolved_differently_see_different_reads` (RES-3): two clients with
      different tenant headers read one address and get their own.
    - `test_on_stdio_style_in_memory_the_caller_is_empty`: no headers and no query, no prefix.
    - `test_one_read_resolves_the_caller_once`.
  - In `tests/test_library_hotline.py`, the acceptance example below with an invented in-memory
    `Hub` and the real `Inbox` on the `memory` engine through `Inject[Inbox]`: the six addresses
    (`a2a://agents`'s hook through `entries`; `a2a://agents/{namespace}/{name}`,
    `a2a://tasks/{task_id}`, `a2a://inbox/{message_id}`, `a2a://inbox/_next` through reads), with
    `Hotline-Tenant` and `Hotline-Member` headers: a task of another tenant is a miss; a non-member's
    inbox reads are a miss (MCP-34); `_next` run twice in one test moves along the box (the hub
    records each call); an agent outside `Hotline-Agents` is a miss; `a2a://inbox/_next` is not
    listed (nothing is, in #177). The library module imports only `kubed.mcp.resources`
    (`ast`-checked in the test).
- [ ] **Step 2: Run them and watch them fail.**
- [ ] **Step 3: Implement `_caller()`**: `_resolved()` for `delivery`, `request_values()` for the
  two mappings (each value a tuple, each mapping a `MappingProxyType`; empty off HTTP), and
  `_client_info(None)` for `client_info`. Build it once per read, in `_NodeResource._read` and
  `_NodeTemplate._read` and `Libraries.entries`.
- [ ] **Step 4: Run the task's checks** and commit:
  `feat(resources): the resolved caller, and Hotline's a2a library as the acceptance test (#177)`.

#### The acceptance example: Hotline's `a2a://` library against the interface

```python
from kubed.mcp.resources import Caller, Entry, Library, NotFound, collection, item, special

class A2A(Library):
    """Agents, tasks and the caller's mail."""
    scheme = "a2a"

    def __init__(self, hub: Hub, inbox: Inbox) -> None:           # built by the container, by annotation
        self.hub, self.inbox = hub, inbox

    @collection("agents", description="The agents this caller can message.")
    async def agents(self, caller: Caller) -> list[Entry]:
        return [Entry(f"agents/{a.namespace}/{a.name}", a.name, a.summary)
                for a in await self.hub.agents(tenant(caller), selection(caller))]

    @item("agents/{namespace}/{name}", description="An agent's A2A card.")
    async def card(self, caller: Caller, namespace: str, name: str):
        return await self.hub.card(tenant(caller), selection(caller), namespace, name)   # None: not found

    @item("tasks/{task_id}", description="One of the caller's tasks.")
    async def task(self, caller: Caller, task_id: str):
        return await self.hub.task(tenant(caller), task_id)

    @collection("inbox", description="The caller's mail, read-only.")
    async def mail(self, caller: Caller) -> list[Entry]:
        return [Entry(f"inbox/{m.id}", m.id, m.subject) for m in await self.hub.peek(member(caller))]

    @item("inbox/{message_id}", description="One message.")
    async def message(self, caller: Caller, message_id: str):
        return await self.hub.message(member(caller), message_id)

    @special("inbox/_next", description="Acknowledges what you last read, then gives the next message.")
    async def cursor(self, caller: Caller):
        return await self.hub.next_message(member(caller))
```

`tenant(caller)` and `member(caller)` read `caller.headers` (`Hotline-Tenant`, the member headers of
MBR-7) and raise `NotFound` for a caller that is no member; `selection(caller)` reads
`hotline-agents` (MCP-23). That is 26 lines with no FastMCP name, and `Hub` and `Inbox` are injected.
Nothing here needs `prefixed`: #179 writes the prefix into what it returns. What it cannot do until
#178 is have `a2a://agents` read as a folder, and until #180 be listed.

### Task 6: The spec, the changelog and the plan's history

**Files:**
- Modify (wiki, branch `issue-177`): `superpowers/specs/resources.md`, `app.md`, `delivery.md`,
  `plugins.md`, `entrypoints.md`, `facade.md`, and this plan's History header if anything changed
- Modify: `CHANGELOG.md`, and the `docs` pointer

- [ ] **Step 1: `resources.md`.**
  - **RES-1:** drop *(proposed)*.
  - **RES-2:** drop it. Say a library is a `Library` subclass whose decorated methods declare the
    tree and are its hooks (`collection`, `item`, `special`), that a path may hold `{name}` and
    `{+name}`, that an item need not sit in a declared collection, and that a literal `_` segment is
    a special's alone.
  - **RES-3:** drop it. Name `Caller` (`delivery`, `query`, `headers`, `client_info`, `prefix`), and
    say the client is a field #175 may add.
  - **RES-4:** drop it. The group is `resources.<project>.kubed.io` with `<project>` the server's
    name as Decided 5 derives it, an entry's name is its scheme, and installed libraries load at
    construction. `mcp.add_library(library)` takes an instance and returns it; a class is an entry
    point's, built by the container on its first read.
  - **RES-5:** drop it. Add `ui` to the schemes (`skill`, `prompt`, `agent`, `rule`, `ui`), and the
    three exact messages of Decided 7.
  - **RES-6:** drop it, with `LibraryError`'s message; an installed twin is ENT-5's `TypeError`
    naming both distributions, because the entry's name is its scheme.
  - **RES-7:** drop it, and say the two tools are served for a library as for a plugin.
  - **The intro:** unchanged.
  - RES-8 to RES-15 keep *(proposed)*.
- [ ] **Step 2: `app.md`.**
  - **APP-4:** `mcp.resource` also refuses a registered library's scheme.
  - **APP-12:** add `mcp.add_library(library)` and `mcp.libraries`, with RES-4.
- [ ] **Step 3: `delivery.md`.**
  - **DLV-6:** "A server with a plugin or a library serves two tools".
  - **DLV-7:** the same, and the refusal runs at the first `add_library` too.
  - The *(proposed)* bullets that name RES-9 and RES-10 stay: they are #180's.
- [ ] **Step 4: `plugins.md`.** PLUG-72: one sentence saying a library's scheme is reserved the
  same way (RES-5), and that `skill://` is no library's.
- [ ] **Step 5: `entrypoints.md`.** ENT-11's list of groups inside kubed-mcp gains
  `resources.<project>.kubed.io`, one group per server, with `base=Library`; ENT-12 is not
  contradicted (a library adds a resource, never a component, tool or route) and the sentence says so.
- [ ] **Step 6: `facade.md`.**
  - **FAC-2:** "Thirteen modules", and the row `kubed.mcp.resources` | `Library`, `collection`,
    `item`, `special`, `Entry`, `Caller`, `NotFound`, `LibraryError`, `RESERVED_SCHEMES`,
    `libraries_group` ([resources](resources.md)).
  - **FAC-11:** `kubed.mcp.resources` imports the standard library and `kubed.mcp.entrypoints` only.
- [ ] **Step 7: `CHANGELOG.md`.** One `### Added` line under `[Unreleased]`: "`kubed.mcp.resources`:
  a server declares a resource library, one scheme with its items and specials answered per request,
  and adds it with `mcp.add_library` or an entry point." No BREAKING entry: a name added, none
  changed. The DLV-7 message wording changes with it.
- [ ] **Step 8: Commit and push the wiki.** Commit in `docs/` on the wiki's `issue-177` branch and
  push that branch, never `master`. Then commit the `docs` pointer:
  `docs: the resource library interface's rows are built (#177)`.

## Self-review

- **Spec coverage.** RES-2 (Task 1), RES-3 (Tasks 4, 5), RES-4 (Tasks 2, 3), RES-5 (Tasks 1, 2, 3),
  RES-6 (Tasks 2, 3), RES-7 (Task 4), RES-1 (Task 6).
- **Hotline's needs.** `a2a://agents`, `agents/{namespace}/{name}`, `tasks/{task_id}`, `inbox`,
  `inbox/{message_id}` and `inbox/_next` are the sketch, run as a test in Task 5; the tenant, the
  member and the selection come from `caller.headers`; MCP-34's non-member is `NotFound`; a hook
  consumed once is Review Focus 1.
- **No placeholders.** Every `Task` names its tests first. The one forward reference, the tool-name
  test of Task 2, is written in Task 4 Step 1 and says so.

## What is left for the next sub-issues

The seams, so their planners know where #177 stops:

- **#178, folders.**
  - A collection as a directory resource with `_index.md` and `_index.json`, rendered from
    `Libraries.entries(uri)` (`_libraries.py`). Today a collection's URI reads as any unknown one
    (Decided 4), and `describe` already refuses `_index.md`, `_index.json` and `_manifest` to an
    author.
  - The index line that shows an item's template, and how an item belongs to a folder (items and
    collections are independent in #177).
  - Unlisted specials: `special(..., listed=False)` is an optional argument to add (RES-10). In #177
    nothing is listed, so every special is already unlisted in effect.
  - Binding `resources/directory/read` when no plugin extension has: `SkillsExtension` is added by
    the plugin layer when a plugin ships skills (`plugins.py:2703-2705`, `skills.py` `Folders`), so a
    library-only server has none. `FolderNotFound` and `NameTheIndex` (`skills.py:472-506`) name the
    index in a folder's miss.
  - `Entry` may grow optional fields.
- **#179, the gateway.**
  - The prefix is taken off incoming reads and written into a library's addresses in tool-result
    text, tool descriptions, instructions, `list_resources` rows and `resource_link` uris, never into
    protocol-structured results such as `resources/list`.
  - Where it plugs in: `gateway.SCHEMES`, the `prefixed` and `unprefixed` patterns and `_SERVED`
    (`gateway.py:28`, `51`, `87`, `110`) are constants of the four plugin schemes and must learn
    the current server's library schemes from `_libraries._LIBRARIES[server].schemes`, the weak
    registry #177 adds (parallel to `delivery._RESOLVERS`, `delivery.py:645`).
  - A library scheme has no `+` (Decided 7), so `<target>+<scheme>://` parses; the hook already gets
    the plain address, because FastMCP's lookup runs after the seam takes the prefix off for the
    schemes `_plain` knows (`_seam.py:51-100`), and `caller.prefix` is there for a hook that
    writes its own.
  - The `resource_link` helper, and the library module's own `prefixed` of what a hook returns.
- **#180, delivery.**
  - `LibraryProvider._list_resources` and `_list_resource_templates` return nothing in #177.
    `resources/list` is to show a library's collections and listed specials only, items coming
    through the index or the template; templates go in `resources/templates/list`; and
    `list_resources` rows follow (DLV-6, DLV-8). The two tools exist for a library already (Task 4).
  - A hook's listing is resolved once per request (DLV-13): not cached in #177.
  - Completion of template values: an optional hook on `Library`, not in #177.
  - The Resources page: `Node` (`kind`, `path`, `name`, `description`, `mime_type`) and the class
    docstring are what it prints.
  - Whether `X-MCP-Listed` needs a kind for libraries (DLV-8 lists four): left open, see Questions.
- **#175, the client.** `Caller` may grow a `client`; `client_info` is the raw clientInfo today.
- **Downstream.** Hotline builds `A2A` against this plan's sketch; selenium-flow's `flow://schema`
  and `session://{name}/console` are items with no collection, which the interface allows.

## Questions for the controller

1. **The group's `<project>`.** The existing groups name the project that owns the interface
   (`stores.mcp.kubed.io`, `backends.hotline.kubed.io`). I made it the server's own name
   (`resources.hotline.kubed.io`), so a third party extends one server by installing a package and
   two servers in one environment never load each other's libraries. The alternative is one global
   `resources.mcp.kubed.io`, where every installed library loads into every server unless the server
   filters by distribution. Which does Dr K mean by `resources.<project>.kubed.io`?
2. **A collection reads as a miss until #178.** A model cannot read `a2a://agents` through MCP in
   #177; Hotline unit-tests its list hooks through `entries(uri)` and reads items and specials end
   to end. Serving JSON at the collection's address now would be overturned by RES-8, so I did not.
   Acceptable?
3. **`name_attr="scheme"`.** An entry's name must be its scheme, so two distributions on one scheme
   are ENT-5's `TypeError` and not RES-6's `ValueError`. RES-6's text is amended in Task 6. The
   alternative is free entry names and a `ValueError` for same-scheme twins.
4. **No `+` in a library scheme, and lazy build.** I banned `+` (GW-13's `kb+prompt://` would be
   ambiguous) and build a library on its first read, not at start (Hotline's hub is made by its own
   components, after the built-ins). Both are mine; the spec is silent.
5. **`X-MCP-Listed` and libraries.** DLV-8 always lists "the server's other own resources", which
   will include a library's collections in #180. Should an operator be able to hide them (a new kind
   in `X-MCP-Listed`)? Not planned.
6. **The changelog line.** I add one in #177, as the inbox plan did. If the epic is to carry one
   line at its end, drop Step 7 and label the PR `no changelog`.

## Decisions since

- A declaration is checked when the class is described: a segment that mixes literal text with a
  variable, a variable used twice, a `_`-led segment in a collection or an item, two nodes of one
  shape and a hook whose parameters are not `(self, caller, <variables in path order>)` are each a
  `LibraryError` (RES-2).
- Any `_x` value that is not `_index.md`, `_index.json` or `_manifest` reaches a template's hook,
  which answers `NotFound` for a typo (RES-2, from #178).
