# Library Delivery Implementation Plan

> **History.** Plan for kubed-io/quick-mcp#180, written 2026-12-08, the fourth and last sub-issue
> of Epic 11 (#176). It builds RES-9, RES-12 and RES-15 of [resources](../specs/resources.md), the
> library clauses of DLV-6 and DLV-8 of [delivery](../specs/delivery.md), and DOC-2's
> `Resources.md` and DOC-6 of [docgen](../specs/docgen.md), from the design
> [2026-12-08-resource-libraries-design](2026-12-08-resource-libraries-design.md) and the seams
> the earlier plans left
> ([interface](2026-12-08-resource-libraries-interface.md),
> [folders](2026-12-08-library-folders.md) and [gateway](2026-12-08-library-gateway.md), *What is
> left*). It also settles three review notes carried on the issue: the library miss's ERROR log
> (#177 M-4), the listed media type (#177 M-6) and a library left half-added by `add_extension`
> (#178).
>
> **Built in #180:** RES-9, RES-12 and RES-15, the library clauses of DLV-6 and DLV-8, DOC-2's
> `Resources.md` and DOC-6 are no longer *(proposed)*. The controller's rulings settled the
> Questions: a fixed item is a row; a collection with a variable is a template with
> `inode/directory`; completion comes from the nearest collection's hook; the `_Complete`
> middleware answers it with the request's caller; a miss logs at DEBUG; the page shows unlisted
> specials, marked; a collection's row is spelled as a folder's child row. The plugin layer's
> half-added `add_extension` stayed a follow-up.
>
> **Do not execute: this plan is history.**

> **For agentic workers:** REQUIRED SUB-SKILL: Use
> skill://superpowers/subagent-driven-development/SKILL.md (recommended) or
> skill://superpowers/executing-plans/SKILL.md to implement this plan task-by-task. Steps use
> checkbox (`- [ ]`) syntax for tracking.

**Goal:** A library is listed and documented as a plugin is: its collections, its listed specials
and its fixed items are rows of `resources/list` (and so of `list_resources`), its templates are in
`resources/templates/list`, `completion/complete` offers a template's values from the collection
that lists them, for the request's caller, and `python -m kubed.mcp.docs` writes a `Resources.md`
page for a server that has one.

**Architecture:**
- **Listing is declarations, never a hook.** `Libraries.listing()` builds the rows and templates
  from `describe(cls).nodes` alone; `LibraryProvider._list_resources` and
  `_list_resource_templates` wrap them in listing-only FastMCP objects. No hook runs on a listing,
  so DLV-13's one resolution per request is all a listing reads.
- **Completion reads the folder.** A template's values are the matching rows of its nearest
  collection's folder (`Libraries.folder`, #178), so completion lists exactly what the caller's
  listing shows, runs no item or special hook and consumes nothing. One middleware answers a
  library's references before FastMCP's single completion handler, so a server's own handler,
  set before or after, keeps every other reference.
- **The page reads the shape.** `docs._resources_page` prints `describe(cls)` for each class in
  `mcp.libraries`; a server with none gets no page.

**Tech Stack:** Python ≥ 3.11, FastMCP 4.2.7 (`Provider`, `Resource`, `ResourceTemplate`,
`Middleware.on_request`, `add_completion_handler`, `fastmcp.server.completions
.normalize_completion`, `FastMCPError.log_level`), `mcp_types` (`CompleteResult`,
`ResourceTemplateReference`, `PromptReference`), pytest, pytest-asyncio,
`gateway_server.over_http` for real headers and both eras.

**Spec:** [resources](../specs/resources.md) RES-9, RES-10, RES-12, RES-15;
[delivery](../specs/delivery.md) DLV-6, DLV-8, DLV-13, DLV-17; [docgen](../specs/docgen.md)
DOC-2 to DOC-6; [gateway](../specs/gateway.md) GW-4, GW-8. Task 8 amends these rows.

## Found (probed on `issue-180` at db298c4)

A server `t` with a library `mail` (a collection `inbox`, an item `inbox/{message_id}` declared
`application/json`, a listed special `inbox/_count`, an unlisted `inbox/_next`, a collection
`{owner}/files` with an item `{owner}/files/{+path}`, a special `_status` and a fixed item
`flow/schema`), alone and beside the `gateway_server.kit` plugin, over HTTP in both eras:

- **Nothing of a library is listed.** `resources/list` has no `mail://` row and
  `resources/templates/list` is empty; `LibraryProvider` overrides neither `_list_resources` nor
  `_list_resource_templates`, so FastMCP's empty defaults answer. The `list_resources` tool is
  `{"resources": []}` on a library-only server, and the skill row alone beside the plugin. With
  `X-MCP-Resources: off` and `X-MCP-Resource-Prefix: kb+`, the skill row's `uri` is
  `skill://kb/lib/guide/SKILL.md` in the tool and plain in `resources/list` (GW-8 holds).
- **There is no completion.** `completion/complete` is `-32601 Method not found` on every server:
  kubed-mcp registers no handler, and FastMCP binds the method only once
  `add_completion_handler` is called. A server has one handler; a second call replaces the first.
  FastMCP's `_on_complete` answers an empty completion for a reference it cannot find among the
  listed templates (`_completion_target`), and `normalize_completion` caps values at 100 with
  `has_more`.
- **`completion/complete` passes the middleware.** A `Middleware.on_request` sees
  `context.method == "completion/complete"` with `context.message` a `dict` (`ref`, `argument`,
  `context.arguments`, `_meta` on the modern era), in both eras, and a `CompleteResult` it
  returns is the answer (prototyped). No GW-4 step takes a prefix off `ref.uri` today; a
  prefixed one names no template, so FastMCP answers empty.
- **A library miss logs an ERROR with a traceback.** `Libraries.read` raises
  `MCPError(-32602)` for a hook's `None` or `NotFound`; FastMCP's `read_resource` logs every
  `MCPError` with `logger.exception` (`server.py:1995`) before passing it on, while a lookup miss
  (`NotFoundError`) and the folder miss (`FolderNotFound`, raised in middleware) log nothing. A
  `FastMCPError` is logged at its own `log_level` (`server.py:1991`), and `to_mcp_error` returns an
  `MCPError` unchanged, so an exception that is both reaches the client as the same `-32602`
  with `data == {"uri": uri}` and logs at the level it carries: prototyped at `DEBUG`, a missing
  item and the `read_resource` tool's miss logged nothing at WARNING or above.
- **FastMCP coerces a missing media type.** `Resource.mime_type` and `ResourceTemplate.mime_type`
  default to `text/plain`, and `None` becomes `text/plain` too; `_declared` (`_libraries.py:510`)
  passes `text/plain` for a node that declares none. A read's content is right regardless
  (`ResourceContent` infers `application/json` for a dict), and a folder's rows already omit an
  undeclared type (`_libraries.py:453-471`). Both `to_mcp_resource` and `to_mcp_template` take
  `**overrides` keyed by the wire name (`mimeType`).
- **`add_extension` can raise `ValueError` after the record.** `_register` records the class, adds
  the provider, the tools and `_WriteThePrefix`, then `_bind_folders` calls `add_extension`, which
  raises `ValueError` when `resources/directory/read` already has a custom request handler or
  `io.kubed/resources` is registered explicitly. The library is then recorded and served while
  `add_library` raises.
- **Docs.** `docs._pages` writes three pages; `_tools` adds the two resource tools only `if
  mcp.plugins`, so a library-only server's `Tools.md` leaves them out though DLV-6 serves them.
  `inspect.getdoc` of a `Library` subclass with no docstring returns `Library`'s own ("Base of a
  resource library…").
- **Leftover rows.** PLUG-72's bullet on `mcp.add_library` is still *(proposed)*, though #177
  built it (`test_library_registry.py`).

## Decided

1. **What `resources/list` shows (RES-9, DLV-8).** For each class in `Libraries.classes` (the
   order added), for each node in declaration order with no variable and `listed`: one row,
   `uri` `<scheme>://<path>`, `name` the node's name, `description` the node's, and `mimeType`
   `inode/directory` for a collection, else the node's declared type, absent when it declares
   none. So: the collections, the listed specials, and the fixed items (an item with no variable,
   such as selenium-flow's `flow://schema`, has no template to be found by). Items with a
   variable are never rows; the hook's entries are never rows. `X-MCP-Listed`, `X-MCP-Via` and
   `X-MCP-Max` do not change the rows, and the cap never counts them (DLV-17).
2. **What `resources/templates/list` shows (RES-9).** Every listed node with a variable, in the
   same order: `uriTemplate` the node's address in FastMCP's spelling (`_template`: `{+path}` is
   `{path*}`, as `_index.md` writes it), `name`, `description`, and `mimeType` as in Decided 1. A
   collection with a variable (`mail://{owner}/files`) is listed here with `inode/directory`; an
   unlisted special is listed nowhere (RES-10).
3. **The listing objects.** `Libraries.listing() -> Listing`, a frozen dataclass of `resources:
   tuple[mcp_types.Resource, ...]` and `templates: tuple[mcp_types.ResourceTemplate, ...]`, the
   wire rows of Decided 1 and 2, from declarations alone. `LibraryProvider` wraps each in
   `_Row(Resource)` or `_RowTemplate(ResourceTemplate)`, listing-only: their `to_mcp_resource` /
   `to_mcp_template` return the wire row (FastMCP's overrides applied, the media type kept as
   the row has it), and their `_read` raises `NotFoundError`. A read never reaches them: FastMCP
   finds a resource through `_get_resource` and `_get_resource_template`, which are unchanged.
4. **The listed media type (M-6).** `_NodeResource` and `_NodeTemplate`, the lookup objects, keep
   `_declared`'s model value; only what goes on the wire changes. The rule is one helper,
   `_listed_mime(node: Node) -> str | None`.
5. **`list_resources` (DLV-6).** No new code: the tool lists `get_context().list_resources()`,
   which now holds the rows, and writes each `uri` with the prefix (#179). It lists no template.
   The rows stay plain in `resources/list` and `resources/templates/list` (GW-8).
6. **Completion (RES-12).** `Libraries.complete(uri: str, argument: str, value: str, context:
   Mapping[str, str]) -> list[str] | None`:
   - `None` when `uri`'s scheme is no library's: the request goes on to the server's handler.
   - Otherwise the node is the listed node with a variable whose `_template(scheme, path)` equals
     `uri`; none, or `argument` not one of its variables, is `[]`.
   - Its nearest collection is `describe(cls)._nearest(node)`; none is `[]`. The collection's
     variables are filled from `context`; one missing is `[]`.
   - The values are read from `self.folder(<filled collection address>)`: `None` is `[]`. For each
     row, in order, whose `_node(row["uri"])` is the referenced node, that lookup's variables are
     the row's values; a row whose other variables disagree with a value in `context` is
     skipped; the argument's value is kept when it starts with `value`. Repeats are dropped.
   - So the collection hook runs once, through `folder`, which already drops unlisted rows and
     repeated addresses, and answers a hook that raises with a logged `-32603 Internal server
     error`. No item or special hook runs.
7. **Completion's wiring.** With the first library, beside `_WriteThePrefix`:
   `server.add_middleware(_Complete(self))`, and `server.add_completion_handler(_no_completion)`
   only when `server._completion_handler is None`, so the method is bound and the capability
   declared. `_no_completion(ref, argument, context) -> None`. `_Complete.on_request` acts only on
   `completion/complete` with `ref.type == "ref/resource"`: it takes the request's prefix off
   `ref.uri` for the library schemes (`gateway._take(uri, _resolved().prefix,
   tuple(sorted(schemes)))`), asks `Libraries.complete`, and returns
   `mcp_types.CompleteResult(completion=normalize_completion(values))` unless that is `None`, when
   it calls `call_next` with the message as sent. A server's own handler, set before or after the
   library, answers prompt references and its own templates. A server with no library has no
   handler from kubed-mcp, and `completion/complete` stays `Method not found`.
8. **A library miss is quiet (M-4).** `_libraries._Miss(MCPError, FastMCPError)`, built as
   `_Miss(uri)`: code `INVALID_PARAMS`, message `Resource not found: <uri!r>`, `data {"uri":
   uri}`, `log_level = logging.DEBUG`. `Libraries.read` and `_IndexResource._read` raise it where
   they raise the plain miss today. The wire is unchanged. A hook that raises anything but
   `NotFound` is still logged at ERROR with its traceback (FastMCP's masking for an item, the
   library layer's for a folder).
9. **A refused folder binding adds nothing (#178).** `_register`, for the first library, calls
   `_bind_folders` after every check and before the record. A `ValueError` from `add_extension` is
   re-raised as `LibraryError(f"library {who} is not added: resources/directory/read cannot be
   bound: {exc}")` from it, with nothing recorded, provided, added or bound. The `RuntimeError`
   of a library added after serving starts keeps its warning. The plugin layer's same shape is
   left alone (Questions).
10. **The Resources page (RES-15, DOC-2, DOC-6).** `docs._resources_page(mcp: QuickMCP) -> str`,
    in `_pages` as `"Resources.md": ("the server's resource libraries", ...)` after `Tools.md`,
    only when `mcp.libraries` is not empty. Its text:

    ```
    # Resources

    Each collection is a folder: read its `_index.md` to list it, or its `_index.json`.

    | Scheme | Library | Description |
    | --- | --- | --- |
    | [`mail://`](#mail) | `docs_app.Mail` | The mail. |

    ## mail://

    The mail.

    Read it all.

    | Address | Kind | Media type | Description |
    | --- | --- | --- | --- |
    | `mail://inbox` | collection | `inode/directory` | The mail. |
    | `mail://inbox/{message_id}` | item | `application/json` | One message. |
    | `mail://inbox/_next` | special, unlisted |  | Takes the next one. |
    ```

    - Libraries in `mcp.libraries` order, nodes in declaration order, every node shown, an
      unlisted special too (a page is not a listing): the kinds are `collection`, `item`,
      `special` and `special, unlisted`.
    - The address is `_template(scheme, path)`, the spelling clients list. The media type is
      `_listed_mime`, in backticks, blank when none.
    - The summary's description is the docstring's first line; the section has the whole
      docstring, cleaned with `inspect.cleandoc`. Only a docstring the class itself declares
      (`cls.__dict__.get("__doc__")`): an inherited one is none, and then the summary cell is
      blank and the section has no paragraph.
    - The anchor is the scheme with every character outside `a-z`, `0-9`, `-` and `_` dropped.
    - Addresses are plain: a page is not a request (#179).
    - `_tools` adds `list_resources` and `read_resource` when `mcp.plugins or mcp.libraries`.
    - A `--pages` writer's `Resources.md` is DOC-5's exit 2 on a server with a library, and
      allowed on one with none.
11. **Not here.** The plugin layer's own `add_extension` rollback; a background task's result
    text; the server's own `mcp.prompt` and `mcp.resource` text under a prefix (#179 R5); an
    `X-MCP-Listed` kind for libraries.

## Global Constraints

- **Python 3.11 floor:** no 3.12+ syntax. `kubed/` has no `__init__.py`.
- **Baseline, 2026-12-08, on `issue-180` at db298c4, Python 3.14.10, FastMCP 4.2.7, pytest
  9.2.0, ruff 0.17.6:**
  - With `STORE_TEST_REDIS_URL` pointed at the shared test Redis, database 15,
    `.venv/bin/python -m pytest -q -p no:cacheprovider`: **3634 passed, 8 skipped, 3
    warnings**, 3 min 32 s. `.venv/bin/ruff check .`: all checks passed.
  - The same with the variable unset: **3387 passed, 255 skipped, 3 warnings**, 2 min 53 s.
  - A task's count only goes up: with Redis set, passed is the baseline plus every test the plan
    has added so far, skipped stays 8, and no new warning appears.
- **Set-up (done for this worktree):** `uv venv --python 3.14 .venv && uv pip install --python
  .venv/bin/python -e ".[test,tasks]" && uv pip install --python .venv/bin/python pip`. Run
  through `.venv/bin/python -m pytest` and `.venv/bin/ruff`; never `uv run` or `uv sync`, which
  write an untracked `uv.lock` (delete one if it appears, never stage it).
- **The checks every task ends with:**
  - `.venv/bin/ruff check .` and `.venv/bin/ruff format --check` on the files the task touched;
  - with `STORE_TEST_REDIS_URL` set, `.venv/bin/python -m pytest -q -p no:cacheprovider`;
  - `.venv/bin/python -m pytest -q -p no:cacheprovider` with the variable unset.
- **Shared Redis** is persistent and shared with other worktrees: never `FLUSHDB` or `FLUSHALL`.
- **Import constraints (FAC-11):** `kubed.mcp.resources` imports only the standard library and
  `kubed.mcp.entrypoints` at module level (`test_importing_the_resources_loads_no_server_library`
  holds). `docs.py` imports `_libraries` names inside the functions that use them, as it imports
  `openapi`. No new public name: FAC-2 is unchanged.
- **Kept as they are:** `Libraries.folder`, `entries` and `read` keep their signatures; every
  existing test passes unchanged except where a task says so.
- **Public repository hygiene:** invented names only (`mail://`, `post://`, `a2a://`, `kb+`). No
  real name or hostname.
- Commits are signed (`git commit -S`) and stage exact paths, never `-a`, `git add -A` or `.`.
  A change under `docs/` is a commit in the wiki repository on its `issue-180` branch, then a
  commit of the `docs` pointer.

## File map

- `kubed/mcp/_libraries.py`: `_Miss` (Task 1); `_register`'s order (Task 2); `Listing`,
  `Libraries.listing`, `_listed_mime`, `_Row`, `_RowTemplate`, `LibraryProvider._list_resources`
  and `_list_resource_templates` (Tasks 3, 4); `Libraries.complete`, `_Complete`,
  `_no_completion` (Tasks 5, 6).
- `kubed/mcp/docs.py`: `_resources_page`, `_pages`, `_tools` (Task 7).
- `tests/test_library_delivery.py`: **new**, Tasks 3 to 6.
- `tests/test_library_serving.py`: the quiet miss (Task 1).
- `tests/test_library_folders.py`: the refused binding, the quiet index miss (Tasks 1, 2).
- `tests/test_library_hotline.py`: the acceptance test (Task 6).
- `tests/docs_app.py`, `tests/test_docs.py`: the page (Task 7).
- `CHANGELOG.md`, `docs/superpowers/specs/*.md`, this plan's History, the design's History:
  Task 8.

## Review Focus

1. **An unlisted special never leaks.** Not a row, not a template (with a variable or without),
   not a `list_resources` row, not a completion value when the collection hook names it, and its
   hook never runs for a listing or a completion (Tasks 3, 4, 5).
2. **Completion discloses nothing the listing hides and consumes nothing.** It honours the
   caller's selection and tenant through the collection hook, runs no item or special hook, and
   an inbox completed twice still holds its mail (Tasks 5, 6).
3. **A server's own completion handler survives in either order.** Set before `add_library` or
   after, it still answers its prompts and its own templates, and the library's references are
   still the library's (Task 5).
4. **Prefixes stay where they belong.** Under `kb+`, `resources/list` and
   `resources/templates/list` are plain, `list_resources` rows are written, and a completion whose
   `ref.uri` is `kb+mail://inbox/{message_id}` completes as the plain one does (Tasks 3, 6).
5. **A miss is quiet and a failure is not.** No record at WARNING or above for an item's `None`,
   its `NotFound`, an unlisted special's `None` or an empty folder's index; a hook that raises is
   still one ERROR with its traceback, and its text never reaches the client (Task 1).

---

### Task 1: A library miss is quiet (#177 M-4)

**Files:**
- Modify: `kubed/mcp/_libraries.py`, `tests/test_library_serving.py`,
  `tests/test_library_folders.py`

**Interfaces:**
- Produces: `class _Miss(MCPError, FastMCPError)`, `_Miss(uri: str)` (Decided 8).

- [ ] **Step 1: Write the failing tests.**
  - In `tests/test_library_serving.py`, `test_a_library_miss_logs_nothing_above_debug`
    (parametrized over `notes://notes/none` and `notes://notes/lost`): with
    `caplog.set_level(logging.DEBUG)` on the root logger, `resources/read` fails with code
    `-32602`, message `Resource not found: '<uri>'` and `data == {"uri": uri}`, and
    `[r for r in caplog.records if r.levelno >= logging.WARNING] == []`. The `read_resource`
    tool's error text for the same `uri` is `Resource not found: '<uri>'`, and it logs nothing
    above INFO either.
  - `test_a_hook_that_raises_is_a_masked_read_error_and_logged` holds unchanged.
  - In `tests/test_library_folders.py`, `test_an_empty_folders_index_is_a_quiet_miss`: a
    collection hook that returns None; `_index.md` of it fails as above and logs nothing at
    WARNING or above.
- [ ] **Step 2: Run them, watch them fail:** an ERROR record `Error reading resource '<uri>'` with
  a traceback (Found).
- [ ] **Step 3: Implement** Decided 8: `_Miss` beside `log`, raised in `Libraries.read` and
  `_IndexResource._read` in place of the two plain `MCPError`s.
- [ ] **Step 4: Run the task's checks.** Commit: `fix(resources): a library miss is not logged as
  an error (#180)`.

### Task 2: A library whose folders cannot be bound is not added (#178)

**Files:**
- Modify: `kubed/mcp/_libraries.py`, `tests/test_library_folders.py`

**Interfaces:**
- Consumes: `Libraries._register`, `_bind_folders`.

- [ ] **Step 1: Write the failing test** `test_an_unbindable_library_adds_nothing`: on
  `QuickMCP("t")`, bind a custom handler first,
  `mcp.server._mcp_server.add_request_handler("resources/directory/read", <a params model>,
  <a handler>)`; keep `(list(server._extensions), list(server.middleware),
  list(server.providers))`. `mcp.add_library(Box())` raises `LibraryError` matching `library
  .*Box is not added: resources/directory/read cannot be bound: `; afterwards `mcp.libraries ==
  ()`, the three lists are as kept, `mcp.resource("box://x")(lambda: "x")` is accepted (the
  scheme was never reserved), and a second `add_library(Box())` raises the same error, not
  RES-6's.
- [ ] **Step 2: Run it, watch it fail:** a bare `ValueError` from FastMCP, and `mcp.libraries`
  holds `Box`.
- [ ] **Step 3: Implement** Decided 9: in `_register`, after the `_own_tool` check and before
  `self._added[cls] = ...`, when `not self._serving`, call `self._bind_folders(server, cls)` in a
  `try` that turns its `ValueError` into the `LibraryError`; the rest of the first-library branch
  stays after the record.
- [ ] **Step 4: Run the task's checks** (`test_a_refused_library_adds_no_extension` and
  `test_folders_answer_with_a_plugin_in_either_order` hold). Commit: `fix(resources): a library
  whose folders cannot be bound is not added (#180)`.

### Task 3: A library's rows in `resources/list` and `list_resources` (RES-9, DLV-6, DLV-8)

**Files:**
- Modify: `kubed/mcp/_libraries.py`
- Create: `tests/test_library_delivery.py`

**Interfaces:**
- Produces: `@dataclass(frozen=True) class Listing: resources: tuple[mcp_types.Resource, ...];
  templates: tuple[mcp_types.ResourceTemplate, ...]`; `Libraries.listing() -> Listing`;
  `_listed_mime(node: Node) -> str | None`; `class _Row(Resource)`;
  `LibraryProvider._list_resources() -> list[Resource]`.

- [ ] **Step 1: Write the failing tests** in the new `tests/test_library_delivery.py`
  (`pytestmark = pytest.mark.unit`), defining for this and later tasks:

  ```python
  class Mail(Library):
      """The mail.

      Read it all.
      """

      scheme = "mail"
      # Every hook appends (hook name, *values) to self.calls.
      @collection("inbox", description="The mail.")
      def inbox(self, caller): ...
      # [Entry("inbox/a", "a"), Entry("inbox/b"), Entry("inbox/_count"),
      #  Entry("inbox/_next"), Entry("inbox/a")], or self.raising when it is set
      @item("inbox/{message_id}", description="One message.", mime_type="application/json")
      def message(self, caller, message_id): ...   # {"id": message_id}; None for "zz"
      @special("inbox/_count", description="How many.")
      def count(self, caller): ...                 # "2"
      @special("inbox/_next", description="Takes the next one.", listed=False)
      def cursor(self, caller): ...                # None
      @collection("{owner}/files", description="An owner's files.")
      def files(self, caller, owner): ...
      # alice: [Entry("alice/files/a.md"), Entry("alice/files/docs/b.md")]; else None
      @item("{owner}/files/{+path}", description="A file.")
      def file(self, caller, owner, path): ...     # path
      @special("{owner}/_next", listed=False)
      def owner_next(self, caller, owner): ...     # owner
      @special("_status", description="The status.")
      def status(self, caller): ...                # "ok"
      @item("schema", description="The schema.", mime_type="application/schema+json")
      def schema(self, caller): ...                # {}

  class Post(Library):
      scheme = "post"
      @collection("box")
      def box(self, caller): ...                   # [Entry("box/1")]
      @item("box/{n}")
      def letter(self, caller, n): ...             # n

  def mailed(*more: Library) -> tuple[Mail, QuickMCP]: ...  # QuickMCP("t") + Mail() + more
  def wire(rows) -> list[dict]: ...  # model_dump(mode="json", by_alias=True, exclude_none=True)
                                     # less "_meta", for resources and templates alike
  ```

  - `test_resources_list_shows_collections_listed_specials_and_fixed_items`: on `mailed(Post())`,
    `wire(await client.list_resources())` is exactly
    `[{"uri": "mail://inbox", "name": "inbox", "description": "The mail.", "mimeType":
    "inode/directory"}, {"uri": "mail://inbox/_count", "name": "count", "description": "How
    many."}, {"uri": "mail://_status", "name": "status", "description": "The status."}, {"uri":
    "mail://schema", "name": "schema", "description": "The schema.", "mimeType":
    "application/schema+json"}, {"uri": "post://box", "name": "box", "mimeType":
    "inode/directory"}]`.
  - `test_listing_runs_no_hook`: after `resources/list`, `resources/templates/list` and the
    `list_resources` tool, `mail.calls == []`.
  - `test_the_delivery_inputs_do_not_apply_to_a_library` (parametrized over the headers
    `{"X-MCP-Listed": "none"}`, `{"X-MCP-Via": "local"}`, `{"X-MCP-Via": "extension"}`,
    `{"X-MCP-Max": "1"}`), over `over_http`: the `mail://` and `post://` rows are the five above.
  - `test_the_cap_never_counts_a_library_row`: `gateway_server.kit(tmp_path)` plus `Mail()`, with
    `X-MCP-Max: 1`: the rows hold `skill://lib/guide/SKILL.md` and the four `mail://` rows.
  - `test_list_resources_lists_the_library_rows` (parametrized over no prefix and `kb+`), with
    `X-MCP-Resources: off`: `list_resources` is in `tools/list`, and its JSON rows' `uri`s are the
    four `mail://` addresses, each `kb+mail://…` under `kb+`; under `kb+`, `resources/list`'s
    `uri`s are plain.
  - `test_every_row_reads_as_its_kind`: with `X-MCP-Resources: off`, `read_resource` of
    `mail://inbox/_count` is `2` and of `mail://schema` is `{}`; of `mail://inbox` the tool error
    names `mail://inbox/_index.md`.
  - `test_a_server_with_no_library_lists_as_before`: a bare `QuickMCP("t")` with the kit plugin
    lists the skill row alone.
- [ ] **Step 2: Run them, watch them fail:** no `mail://` row (Found).
- [ ] **Step 3: Implement** Decided 1, 3 and 4 for rows. `_listed_mime` is `INODE_DIRECTORY` for
  a collection, else `node.mime_type`. `Libraries.listing()` builds both tuples (the templates
  are Task 4's; return an empty tuple until then). `_Row` holds its wire row in a `PrivateAttr`.
- [ ] **Step 4: Run the task's checks.** Commit: `feat(resources): a library's collections,
  specials and fixed items are listed (#180)`.

### Task 4: A library's templates in `resources/templates/list` (RES-9, RES-10, M-6)

**Files:**
- Modify: `kubed/mcp/_libraries.py`, `tests/test_library_delivery.py`

**Interfaces:**
- Consumes: Task 3's `Listing`, `_listed_mime`.
- Produces: `class _RowTemplate(ResourceTemplate)`;
  `LibraryProvider._list_resource_templates() -> list[ResourceTemplate]`.

- [ ] **Step 1: Write the failing tests:**
  - `test_templates_list_shows_each_listed_node_with_a_variable`: on `mailed(Post())`,
    `wire(await client.list_resource_templates())` is exactly `[{"uriTemplate":
    "mail://inbox/{message_id}", "name": "message", "description": "One message.", "mimeType":
    "application/json"}, {"uriTemplate": "mail://{owner}/files", "name": "files", "description":
    "An owner's files.", "mimeType": "inode/directory"}, {"uriTemplate":
    "mail://{owner}/files/{path*}", "name": "file", "description": "A file."}, {"uriTemplate":
    "post://box/{n}", "name": "letter"}]`.
  - `test_an_undeclared_media_type_is_not_listed_as_text`: no listed row or template of a node
    that declares none has a `mimeType` (`mail://inbox/_count`, `mail://{owner}/files/{path*}`),
    while reading `mail://inbox/a` gives `application/json` and `mail://alice/files/a.md` gives
    `text/plain` (the read's own type).
  - `test_every_listed_template_reads`: `mail://inbox/{message_id}` filled with `a`, and
    `mail://{owner}/files/{path*}` with `alice` and `docs/b.md`, each read; the collection
    template filled with `alice` reads `_index.md` beside it.
  - `test_templates_stay_plain_under_a_prefix`: under `kb+` the `uriTemplate`s are as above.
- [ ] **Step 2: Run them, watch them fail:** the list is empty (Found).
- [ ] **Step 3: Implement** Decided 2 in `Libraries.listing()` and `_RowTemplate`; its
  `parameters` are those `_get_resource_template` gives.
- [ ] **Step 4: Run the task's checks.** Commit: `feat(resources): a library's templates are in
  resources/templates/list (#180)`.

### Task 5: Completion of a template's values from its collection (RES-12)

**Files:**
- Modify: `kubed/mcp/_libraries.py`, `tests/test_library_delivery.py`

**Interfaces:**
- Consumes: `Libraries.folder`, `Libraries._node`, `Shape._nearest`, `_template`, Task 4's
  listed templates.
- Produces: `Libraries.complete(uri: str, argument: str, value: str, context: Mapping[str, str])
  -> list[str] | None`; `class _Complete(Middleware)`, built as `_Complete(libraries:
  Libraries)`; `_no_completion(ref, argument, context) -> None`.

- [ ] **Step 1: Write the failing tests.** A helper `complete(client, uri, name, value="",
  context=None) -> mcp_types.Completion` calls `client.complete(ResourceTemplateReference(type=
  "ref/resource", uri=uri), {"name": name, "value": value}, context)`.
  - `test_an_items_values_come_from_its_collection` (parametrized): on `mailed()`,
    - `mail://inbox/{message_id}`, `message_id`, `""` → `["a", "b"]` (no `_count`, no `_next`,
      `a` once);
    - the same with `"b"` → `["b"]`;
    - `mail://{owner}/files/{path*}`, `path`, `""`, `{"owner": "alice"}` →
      `["a.md", "docs/b.md"]`;
    - the same with `"docs"` → `["docs/b.md"]`;
    - the same with `{"owner": "bob"}` → `[]`; with no context → `[]`;
    - `mail://{owner}/files/{path*}`, `owner` → `[]`; `mail://{owner}/files`, `owner` → `[]`;
    - `mail://inbox/{message_id}`, `nope` → `[]`; `mail://inbox/{nope}`, `nope` → `[]`;
    - `mail://{owner}/_next`, `owner` → `[]` (unlisted).
  - `test_completion_runs_only_the_collection_hook`: after completing `message_id`,
    `mail.calls == [("inbox",)]`; after `mail://{owner}/_next`, no `owner_next` call.
  - `test_completion_is_capped_at_100`: a library whose collection lists 150 entries gives 100
    values, `total == 150`, `has_more is True`.
  - `test_a_failing_collection_fails_the_completion`: `mail.raising = RuntimeError("secret")`:
    the request fails with `-32603` and a message without `secret`, and one ERROR record names
    the collection.
  - `test_completion_is_declared_with_a_library` (over `over_http`, `mode="legacy"`):
    `client.session.server_capabilities.completions` is not None; on a bare `QuickMCP("t")`
    `completion/complete` fails with `-32601`.
  - `test_the_servers_own_completion_keeps_its_references` (parametrized `"before"`, `"after"`
    the library): `mcp.resource("own://items/{item_id}")` and a prompt `ask(topic)`, and
    `mcp.server.completion(own)` where `own` answers `["mine"]`; then `own://items/{item_id}` and
    the prompt's `topic` complete `["mine"]`, and `mail://inbox/{message_id}` completes `["a",
    "b"]`.
  - `test_another_reference_with_no_own_handler_is_empty`: on `mailed()`, the prompt `ask` and
    `own://items/{item_id}` complete `[]`.
- [ ] **Step 2: Run them, watch them fail:** `-32601 Method not found` (Found).
- [ ] **Step 3: Implement** Decided 6 and 7. `_Complete` reads `context.message` as a `dict`,
  as `_TakeThePrefix.on_request` does; `Libraries._register` adds it, and the handler when none
  is set, in the first-library branch after `_WriteThePrefix`.
- [ ] **Step 4: Run the task's checks.** Commit: `feat(resources): completion of a library
  template's values from its collection (#180)`.

### Task 6: Completion behind a gateway and Hotline's delivery (RES-12, GW-4, DLV-13)

**Files:**
- Modify: `kubed/mcp/_libraries.py` (only if a test fails), `tests/test_library_delivery.py`,
  `tests/test_library_hotline.py`

**Interfaces:**
- Consumes: Task 5's `_Complete`, `gateway._take`; `test_library_hotline.served`, `RED`.

- [ ] **Step 1: Write the failing tests:**
  - In `tests/test_library_delivery.py`, `test_a_prefixed_reference_completes` (parametrized
    over `auto` and `legacy`): over `over_http(mcp, header="kb+")`,
    `kb+mail://inbox/{message_id}` and `mail://inbox/{message_id}` both complete `["a", "b"]`;
    `n8n+mail://inbox/{message_id}` completes `[]`.
  - `test_a_library_added_while_connected_completes`: on a bare `QuickMCP("t")`, open the client,
    `add_library(Mail())` (it warns, Found of #178), then `message_id` completes `["a", "b"]`.
  - In `tests/test_library_hotline.py`, `test_hotline_lists_and_completes_for_its_caller`: over
    `over_http(mcp, headers={**RED, "Hotline-Agents": "alpha"})`:
    - the `a2a://` rows are `a2a://agents` and `a2a://inbox`, both `inode/directory`;
    - the templates are `a2a://agents/{namespace}/{name}`, `a2a://tasks/{task_id}` and
      `a2a://inbox/{message_id}`, and no listing holds `_next`;
    - `name` with `{"namespace": "ns"}` completes `["alpha"]` (the selection holds), `namespace`
      completes `["ns"]`, `task_id` completes `[]` (no collection lists tasks);
    - `message_id` completes `["a", "b"]` twice, and afterwards `hub.calls == []` and the red
      member's box still holds `a` and `b`;
    - with no `Hotline-Tenant`, `name` completes `[]`.
- [ ] **Step 2: Run them, watch them fail:** the prefixed reference completes `[]` if Task 5 did
  not take the prefix; Hotline's test fails only if a rule above is broken. A test that passes
  at once pins its rule; say so in the report.
- [ ] **Step 3: Implement** whatever the tests show missing; Decided 7 is the rule.
- [ ] **Step 4: Run the task's checks.** Commit: `test(resources): completion behind a gateway,
  and Hotline's listing and completion (#180)`.

### Task 7: The Resources page (RES-15, DOC-2, DOC-6)

**Files:**
- Modify: `kubed/mcp/docs.py`, `tests/docs_app.py`, `tests/test_docs.py`

**Interfaces:**
- Consumes: `describe`, `_template`, Task 3's `_listed_mime`, `mcp.libraries`.
- Produces: `docs._resources_page(mcp: QuickMCP) -> str`.

- [ ] **Step 1: Write the failing tests.** In `tests/docs_app.py`, a `Mail` library with the
  docstring `"""The mail.\n\n    Read it all.\n    """`, `inbox` (`description="The mail."`),
  `inbox/{message_id}` (`"One message."`, `application/json`) and an unlisted `inbox/_next`
  (`"Takes the next one."`), and a `Bare` library (`scheme = "bare"`, no docstring, one item
  `x/{y}`); `make(libraries: bool = False)` adds both when asked, and `with_libraries =
  make(libraries=True)` is a module attribute beside `mcp`.
  - `test_resources_page_only_with_a_library`: `make()`'s pages are `_PAGES`;
    `make(libraries=True)`'s are `Tools.md`, `Resources.md`, `Configuration.md`, `Endpoints.md`,
    and `Resources.md`'s first line names `from the server's resource libraries`.
  - `test_resources_page_shows_every_node`: `Resources.md` holds Decided 10's text for `mail://`
    line for line (with `` `{Mail.__module__}.Mail` `` as the library cell), then `## bare://`, no
    paragraph, and the row ``| `bare://x/{y}` | item |  |  |``.
  - `test_an_inherited_docstring_is_not_the_librarys`: the summary row for `bare://` is
    ``| [`bare://`](#bare) | `<module>.Bare` |  |``, and "Base of a resource library"
    appears nowhere.
  - `test_the_resource_tools_are_listed_with_a_library`: `make(libraries=True)`'s `Tools.md` has
    `## list_resources` and `## read_resource`.
  - `test_a_writer_may_not_write_resources_md_beside_a_library`: a `--pages` writer returning
    `{"Resources.md": "x"}` exits 2 with `page Resources.md is written twice` for an app with a
    library (`tests.docs_app:with_libraries`), and writes its page for `tests.docs_app:mcp`.
  - `test_a_stale_resources_page_is_listed`: `--write`, then edit `Resources.md`, then `--check`
    exits 1 naming `Resources.md`.
- [ ] **Step 2: Run them, watch them fail:** no `Resources.md` (Found).
- [ ] **Step 3: Implement** Decided 10. `_pages` inserts the page after `Tools.md` when
  `mcp.libraries`; `_tools` reads `mcp.plugins or mcp.libraries`.
- [ ] **Step 4: Run the task's checks**, and `python -m kubed.mcp.docs tests.docs_app:mcp --check
  --wiki <tmp>` after a `--write` exits 0. Commit: `feat(docs): a Resources page for a server
  with a resource library (#180)`.

### Task 8: The spec, the changelog, the plan's history and the epic's notes

**Files:**
- Modify (wiki, branch `issue-180`): `superpowers/specs/resources.md`, `delivery.md`,
  `docgen.md`, `plugins.md`, this plan's History, and
  `superpowers/plans/2026-12-08-resource-libraries-design.md`'s History
- Modify: `CHANGELOG.md`, and the `docs` pointer

- [ ] **Step 1: `resources.md`.**
  - **RES-9:** drop *(proposed)*; the rows are the collections, the listed specials and the
    items with no variable, each collection `inode/directory`; the templates are every listed
    node with a variable, a collection's included; a media type a node does not declare is not
    listed. Replace "Folders and indexes are not listed (DLV-8)" with "A collection's indexes are
    not listed (DLV-8)". No hook runs for a listing.
  - **RES-12:** drop *(proposed)*; a template's values come from its nearest collection's
    folder for the caller, filled from the request's other values, matching what is typed so
    far; no item or special hook runs; an unlisted special completes nothing; a prefixed
    `ref.uri` is taken as GW-4 takes an address; a server's own completion handler keeps every
    other reference.
  - **RES-15:** drop *(proposed)*; every node, an unlisted special marked so, addresses in the
    listing's spelling, the class's own docstring.
  - **RES-8:** add that a library's miss, and its index's, is logged at debug, and a hook that
    raises at error. **RES-4 or RES-5:** add that a library whose `resources/directory/read`
    cannot be bound is refused with a `LibraryError` and adds nothing.
- [ ] **Step 2: `delivery.md`.** DLV-6: drop the bullet's *(proposed)*; "its items" becomes "its
  items with a variable". DLV-8: drop *(proposed)*; name the fixed items and that the cap never
  counts a library row.
- [ ] **Step 3: `docgen.md`.** DOC-2's bullet and DOC-6: drop *(proposed)*; DOC-2 lists the
  resource tools on `Tools.md` "with a plugin or a library"; DOC-6 names the page's opening
  source, `the server's resource libraries`, and that a `--pages` writer's `Resources.md` exits
  2 beside a library.
- [ ] **Step 4: `plugins.md`.** PLUG-72's bullet on `mcp.add_library`: drop *(proposed)* (built
  in #177).
- [ ] **Step 5: `CHANGELOG.md`.** One `### Added` line under `[Unreleased]`: "A library's
  collections, specials and templates are listed, `completion/complete` offers a template's
  values from its collection, and `python -m kubed.mcp.docs` writes a `Resources.md` page for a
  server with a library." One `### Fixed` line: "A library miss is no longer logged as an error,
  and a library whose folders cannot be bound is not half-added."
- [ ] **Step 6: This plan's History.** Replace "Proposed; not built." with "Built in #180:
  RES-9, RES-12 and RES-15, the library clauses of DLV-6 and DLV-8, DOC-2's `Resources.md` and
  DOC-6 are no longer *(proposed)*", plus any change a task made to Decided, and "Do not execute:
  this plan is history."
- [ ] **Step 7: The epic's notes.** The design's History gains one line: Epic 11 is built (#177
  to #181), and what it left: a `task=True` tool's result text under a prefix, the server's own
  `mcp.prompt` and `mcp.resource` text under a prefix, the plugin layer's half-added
  `add_extension`, resource subscriptions (design §5), and anything this plan's Questions leave
  open.
- [ ] **Step 8: Commit and push the wiki** on `issue-180` (never `master`, never force), then
  commit the `docs` pointer: `docs: the library delivery rows are built (#180)`.

## Self-review

- **Spec coverage.** RES-9's rows (Task 3) and templates (Task 4); RES-10 in every listing and
  in completion (Tasks 3 to 5); RES-12 (Tasks 5, 6); RES-15 and DOC-2, DOC-6 (Task 7); DLV-6's
  library rows through `list_resources` (Task 3); DLV-8's "do not apply" and DLV-17's cap
  (Task 3); DLV-13, no hook on a listing and one on a completion (Tasks 3, 5); GW-8's plain
  structured rows and GW-4 for `ref.uri` (Tasks 3, 4, 6). DOC-3 and DOC-4 for the new page
  (Task 7).
- **The carried notes.** M-4 (Task 1), M-6 (Tasks 3, 4, Decided 4), the half-added library
  (Task 2). #179's *What is left*: list rows with a `kb+` assertion (Task 3), completion's
  prefix (Task 6), a plain Resources page (Task 7); the rest is Decided 11.
- **Hotline's use.** `a2a://agents` and `a2a://inbox` listed, `_next` nowhere, its templates
  completed for its caller without consuming the inbox (Task 6).
- **Types.** `Listing`, `listing()`, `_listed_mime`, `_Row`, `_RowTemplate`, `complete(uri,
  argument, value, context)`, `_Complete`, `_no_completion`, `_Miss` and `_resources_page` are
  named the same in every task and in the File map.

## What is left

For Hotline #64 and #65, which consume this:
- `a2a://agents` and `a2a://inbox` are rows of `resources/list` and of `list_resources` with
  `inode/directory`; a client reads them through `_index.md` or `resources/directory/read`, and a
  read of the bare address is the folder miss naming `_index.md`.
- `a2a://tasks/{task_id}` is a template with nothing to complete from, since no collection lists
  tasks. A `tasks` collection would give it values; that is Hotline's choice.
- `a2a://inbox/_next` reads, and is in no listing, template listing, index or completion. An
  empty inbox's `_next` is now a quiet miss, so polling it logs nothing.
- Completion of `a2a://agents/{namespace}/{name}` honours the tenant and the agent selection,
  because it is the `agents` hook's own listing.

For kubed-mcp, after the epic: the items of Decided 11, and:
- The plugin layer's `add_extension` can still leave a plugin half-added when it fails; the
  library layer is fixed, the plugin's is a follow-up.
- `a2a://tasks/{task_id}` completes nothing, since no collection lists tasks; a hook on `Library`
  for an item in no collection is a later choice.
- A `task=True` tool's result text stays plain under a prefix (RES-14).
- The server's own `mcp.prompt` and `mcp.resource` text stays plain under a prefix (RES-14).

## Questions for the controller

1. **Fixed items as rows.** The ruling says `resources/list` shows a library's collections and
   listed specials only. An item with no variable (`flow://schema`, which has no collection) has
   no template either, so it would be found nowhere. I list it as a row. Keep, or leave such
   items to an index?
2. **A collection with a variable.** `mail://{owner}/files` cannot be a row; I list it in
   `resources/templates/list` with `inode/directory`, so every collection is listed somewhere
   (RES-10). The alternative is listing only items' templates.
3. **Completion from the collection, not a new hook.** RES-12's "from its hook" I read as the
   collection hook the folder already runs: no new author API, and completion never shows what
   the listing hides. The #177 plan had "an optional hook on `Library`"; one could be added
   later for an item in no collection (`a2a://tasks/{task_id}`). Agreed?
4. **A middleware answers a library's completions.** So a server's own `mcp.server.completion`,
   set before or after, keeps its references, and FastMCP's one-handler rule cannot drop the
   library's. It runs before any middleware added after the first library, an authorization
   middleware included; a library filters by its own rules (RES-3). Acceptable?
5. **A quiet miss.** A library's miss logs at DEBUG, like a lookup miss and the folder miss,
   which log nothing; a failing hook stays ERROR. DEBUG or INFO?
6. **Rolling back.** I refuse the library before anything is recorded when its folders cannot be
   bound, and leave the plugin layer's same shape for a follow-up issue. Fix the plugin side here
   too?
7. **Unlisted specials on the page.** `Resources.md` shows `a2a://inbox/_next` marked unlisted:
   the page is for a person, and a page is not a listing. Leave it off instead?
8. **The collection's row is its folder.** A `resources/list` row for `mail://inbox` reads as
   the folder miss naming `_index.md`, as SKL-18 says. Listing `mail://inbox/_index.md` instead
   reads at once for a client that knows no directories, but is not "the collection". Which?
