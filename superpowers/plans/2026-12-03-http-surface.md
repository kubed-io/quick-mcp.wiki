# The HTTP surface Implementation Plan

> **History.** Written for Epic 9: the four parts of [the design](2026-12-03-http-surface-design.md),
> one quick-mcp sub-issue each, run in that order. What it builds is in the living spec as
> *(proposed)* rows until the task that builds each drops the tag: [openapi](../specs/openapi.md)
> (OAS-1 to OAS-14), [health](../specs/health.md) (HLT-1 to HLT-8), [docgen](../specs/docgen.md)
> (DOC-1 to DOC-5), CMP-8's openapi and health parts in [components](../specs/components.md), and
> FAC-13's openapi and health names in [facade](../specs/facade.md). CMP-8's `logging` built-in and
> `commands` member, and FAC-13's CLI and logging names, are Epic 10's.

> **For agentic workers:** REQUIRED SUB-SKILL: Use skill://superpowers/subagent-driven-development/SKILL.md (recommended) or skill://superpowers/executing-plans/SKILL.md to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** A server declares its HTTP routes with `mcp.route`, and gets an OpenAPI 3.1 document
built from pydantic, served beside its config's JSON Schema and written to a checked `generated/`
folder; three probes built from what each component reports; and wiki pages for its tools, config
and routes, written and checked by one command.

**Architecture:** `mcp.route` wraps FastMCP's `custom_route` and records each route in a
per-server registry (`kubed/mcp/openapi.py`). `OpenAPI`, a container singleton, turns the registry
into a document with one `TypeAdapter.json_schemas` call, hoisting raw dicts' and tools' `$defs`
beside pydantic's. Two new built-in components in `_builtins.py`, `openapi` and `health`, serve
the document, the config schema and the probes (`kubed/mcp/health.py`). Two `python -m` commands,
`kubed.mcp.generate` and `kubed.mcp.docs`, share one loader and one write-or-check routine, modelled
on `kubed.mcp.pyroscope`'s `main`.

**Tech Stack:** Python 3.11+, FastMCP `>=4.2,<5` (4.2.6 today), Starlette (FastMCP's), pydantic
2.14, anyio, PyYAML, pytest, ruff; `openapi-spec-validator` in tests only.

**Spec:** [`openapi.md`](../specs/openapi.md), [`health.md`](../specs/health.md),
[`docgen.md`](../specs/docgen.md), CMP-8 in [`components.md`](../specs/components.md), FAC-13 in
[`facade.md`](../specs/facade.md), and [the design](2026-12-03-http-surface-design.md).

## The design this settles

1. **Where things live.**
   - `kubed/mcp/openapi.py`: the registry (`_Route`, `_Routes`, `_declare`), `tool`, the built-in
     `Error` model, `OpenAPI`, `_about` (distribution metadata) and `_security`. Module level
     imports pydantic, PyYAML, Starlette and the standard library; FastMCP's auth classes are
     imported inside `_security`.
   - `kubed/mcp/health.py`: the probes' models and logic (`_Health`), the access-log filter.
   - `kubed/mcp/generate.py`: OAS-12's command, and the two pieces `docs.py` reuses: `_load_app`
     and `_settle` (write or check a set of files).
   - `kubed/mcp/docs.py`: DOC-2's renderers and its command.
   - `kubed/mcp/_builtins.py`: `OpenAPISettings`, `HealthSettings`, `_OpenAPIComponent`,
     `_HealthComponent`. Their `register` imports `.openapi` or `.health` in the method body, so
     FAC-11's import rule for `_builtins` stands (`test_the_config_modules_import_only_...` walks
     the module body only).
   - `kubed/mcp/components.py`: `Readiness` and the three new members, pydantic only.
2. **`mcp.route`.** `QuickMCP.route` calls `openapi._declare(self, methods, path, fn, ...)`, which
   calls `self.server.custom_route(path, methods=[...], include_in_schema=...)(fn)` and records a
   `_Route`. Methods are upper-cased and must be in `GET POST PUT PATCH DELETE OPTIONS`, else
   `ValueError: route method 'X' is not one of GET, POST, PUT, PATCH, DELETE, OPTIONS`. A method
   and path declared twice is `ValueError: route GET /x is declared twice`. `operationId` is the
   function's `__name__`, or `<name>_<method lower>` when the route has more than one method. The
   built-ins call `_declare` with `media_type=`, which `mcp.route` doesn't take (open call 3).
   `_Routes.version` counts every `add` and `schema`, and keys `OpenAPI`'s cache (OAS-8).
3. **Path parameters** are read from the template: `{name}` and `{name:str}` and `{name:path}` are
   `string`, `{id:int}` `integer`, `{x:float}` `number`, `{u:uuid}` `string`/`uuid`; each
   `in: path`, `required: true`. The path is written with converters stripped.
4. **Components.** One `TypeAdapter.json_schemas(inputs, ref_template="#/components/schemas/{model}")`
   call, since `models_json_schema` refuses `list[Model]` (probed: `AttributeError`). Its inputs:
   each route's `body` in `"validation"` mode, each `response` and `responses` model in
   `"serialization"`, every `mcp.schema` model and `Error` in `"serialization"`. Its `$defs` are
   the components; pydantic names a model whose modes differ `<Name>-Input`/`<Name>-Output`, and
   two models sharing `__name__` `<module>__<Name>`. A raw dict, or a tool's schema from
   `get_tool(name).parameters`, is used inline with its `$defs` lifted beside pydantic's and every
   `#/$defs/` reference repointed to `#/components/schemas/`. Two schemas under one name are
   compared with every `title` key removed, since FastMCP strips titles pydantic keeps (open call
   4); still different, the build raises `ValueError: schema <name> is defined twice`. After
   assembly every `$ref` must resolve: `ValueError: schema <name> is referenced but not defined`.
5. **The document's shape.** `info.title` = section `title` or `mcp.server.name`;
   `info.description` = section `description` or the distribution's `Summary`, omitted when
   neither; `info.version` = `mcp.server.version` (FastMCP's `version=` option), else the
   distribution's version, else `0.0.0`; `info.license` = `{"name": expr, "identifier": expr}`
   from `License-Expression`, omitted without one. `servers` is omitted when the section's is
   empty. Paths sorted; methods in the order `get put post delete options patch`; response codes
   as strings in numeric order. `response` is `200` with the docstring's first line as its
   description (`OK` without a docstring); `responses[code] = (description, model | None)`, None
   being no body; `errors[code]` uses `Error`. `requestBody` is `required: true`. `tags` and
   `x-mcp-tool`/`x-mcp-resource` only when given; a `mcp_tool` that `get_tool` doesn't answer is
   `ValueError: route GET /x names tool 'y', which is not registered`, as is `tool("y")`.
6. **Security (OAS-9).** `_security(auth)` maps a `TokenVerifier` to `bearer`
   (`{"type": "http", "scheme": "bearer"}`), an `OIDCProxy` to `oidc` (`openIdConnect`, URL
   `<oidc_config.issuer>/.well-known/openid-configuration`), a `MultiAuth` to the union of its
   server's and verifiers' schemes, and any other `AuthProvider` to `bearer` (open call 5). A
   non-public route's `security` is one requirement per scheme, `[{"bearer": []}, {"oidc": []}]`;
   a public one's is `[]`. With no auth the top level has `security: []` and operations carry none.
7. **The server's distribution** (open call 1, provisional): `QuickMCP(..., distribution: str |
   None = None)`, read-only as `mcp.distribution`. `_about(name)` reads
   `importlib.metadata.metadata(name)`: version, `Summary`, `License-Expression`, and the GitHub
   owner and repository through `pyroscope._github`; a missing distribution, or None, gives Nones.
8. **The written forms.** YAML: `yaml.safe_dump(doc, sort_keys=False, width=100,
   allow_unicode=True)`. JSON: `json.dumps(doc, indent=2, ensure_ascii=False) + "\n"`. The
   config schema's `$id`, served and written, is
   `https://raw.githubusercontent.com/<owner>/<repo>/HEAD/generated/config.schema.json` (`HEAD`
   answers the default branch; `--out` replaces `generated`). Every config schema's root declares
   `"$schema": {"type": "string", "description": "The URL of this schema, for an editor."}`, first,
   so a file carrying it validates (open call 2), and `_read_file` drops a top-level `$schema`.
9. **Loading `APP` (OAS-12, DOC-2).** `_load_app(app, config)` imports `module`, walks the dotted
   attribute, calls it when it isn't a `QuickMCP`, and refuses anything else. While it runs,
   `sys.argv[1:]` is `[]`, so a module-level server built with `argv=sys.argv[1:]` reads none of
   the command's flags, and `--config FILE` sets `CONFIG_FILE=FILE` (open call 6). Both are put
   back after. A failure is exit 2: `kubed.mcp.generate: <APP> is not a QuickMCP or a callable
   returning one`, or the load error's first line.
10. **Health.** A component's key is its section's `@config` key, else its class name, with `-2`,
    `-3` for later components of one key. `/started` is 200 while `mcp._live > 0`: the count of
    lifespan entries whose every `start` has returned and that haven't begun to stop
    (`_with_teardown` gains `on_started` and `on_stopped`). Before then, and after the last entry
    stops, 503; `/ready` then answers 503 `{"status": "failed", "components": {}}` without running
    any `ready()`. A `health()` that raises shows `{"status": "failed", "detail": null}` in its
    place; one that returns None is left out, as is a `ready()` that returns None. A raise is
    logged on `kubed.mcp.health` at error: `<Class> health() raised <ErrorType>`. A `ready()` past
    its timeout is `{"status": "failed", "detail": "timed out after <t>s"}`; one that raises,
    `"detail": "raised <ErrorType>"`. Concurrent `/ready` calls share one run (an `anyio.Lock`);
    `ready_ttl` counts from a run's end, and 0 caches nothing. `clock = time.monotonic` is a module
    attribute for tests.
11. **The probes' access lines (HLT-6).** One `logging.Filter` on `uvicorn.access`, added once per
    process, drops records whose path (`record.args[2]`, query stripped) is a probe's. Epic 10's
    `Logs.filter` (LOG-6) takes it over.
12. **Docs.** Tool names (open call 7): `await mcp.server.local_provider.list_tools()`, FastMCP's
    public provider listing with no session, request or middleware shaping, plus
    `list_resources` and `read_resource` when the server has a plugin; each read with
    `await mcp.get_tool(name)`, sorted by name. Configuration reads the served config schema,
    resolving `$ref` into `$defs`. Each page opens with
    `<!-- Generated by python -m kubed.mcp.docs <APP> from <source>; notes go in notes/<Page>.notes.md -->`.

**Open calls**, built as written above until Dr K rules: 1 the distribution; 2 `$schema` in every
config schema; 3 routes' parameters, optional bodies and media types (not built: `mcp.route`
describes path parameters only, JSON only); 4 comparing schemas without `title`; 5 the security
fallback; 6 how `--config` reaches a built server; 7 which tools `Tools.md` lists. Each is
argued in the builder check that came with this plan, on the epic's issue.

## Global Constraints

- `fastmcp>=4.2,<5`, Python 3.11 floor, no new runtime dependency. `kubed/` has no `__init__.py`.
  `openapi-spec-validator` joins the `test` extra (it brings `jsonschema`, which Task 4 uses).
- New public names, and no others: `kubed.mcp.__all__` gains `OpenAPISettings`, `HealthSettings`
  and `Readiness`, imported eagerly beside the other built-ins' settings (FAC-11);
  `kubed.mcp.openapi.__all__ = ["OpenAPI", "tool"]`; `QuickMCP.route`, `QuickMCP.schema`,
  `QuickMCP(distribution=)` and `mcp.distribution`; `Component.health`, `Component.ready`,
  `Component.health_model`.
- `_builtins.py`, `components.py` and `_config.py` keep FAC-11's module-level imports.
- No log line or error carries an exception's text or a config value: errors are named by type.
- Every new test module has `pytestmark = pytest.mark.unit` and touches no network. Every test that
  builds a document runs `openapi_spec_validator.validate` on it.
- Every task ends with `pytest` and `ruff check .` passing from the repository root after
  `pip install -e .[test,tasks]`.
- `docs/` is the wiki: commit there on the wiki branch named after the pull request's branch, push
  it, then commit the `docs` pointer here. Never push the wiki's `master`.
- CHANGELOG: only `[Unreleased]`, one line per part, no version heading. No part's pull request
  sets a release label: the epic's release candidate is Dr K's call.
- Spec wording: present tense, no issue numbers, no names but Dr K, `example.com` in examples. A
  row loses *(proposed)* only when every clause of it is true of the code.

## Review Focus

1. **A model that a tool's arguments and a route's response both use.** FastMCP strips `title`
   from tool schemas and pydantic keeps it, so a person expects one component, not `defined
   twice`. Pinned in Task 2 by `test_a_model_a_tool_and_a_route_share_is_described_once`.
2. **A path with parameters** (`/flows/{name}`, `/items/{id:int}`). A person expects a valid
   document; without declared parameters it fails validation. Pinned in Task 2 by
   `test_path_parameters_are_declared`.
3. **A module-level server built with `argv=sys.argv[1:]`,** run as
   `python -m kubed.mcp.generate app:mcp --check`. A person expects it to load, not to fail on
   `--check` as an unknown flag. Pinned in Task 4 by
   `test_a_module_level_server_reads_none_of_the_commands_flags`.
4. **A burst of `/ready` probes while a backend hangs.** A person expects one `ready()` per
   component per run, and every answer within `ready_timeout`. Pinned in Task 6 by
   `test_concurrent_probes_share_one_run`.
5. **A config file that carries its `$schema` line.** A person expects the server to load it and
   the editor to validate it against that schema. Pinned in Task 4 by
   `test_a_file_with_its_schema_line_loads_and_validates`.

---

## Part 1: routes and the document (OAS-1 to OAS-11, CMP-8's openapi part, FAC-13's openapi names)

Three tasks: the registry, the document, the built-in.

### Task 1: `mcp.route`, `mcp.schema` and `tool()` (OAS-2 to OAS-5's registry)

**Files:**
- Create: `kubed/mcp/openapi.py`
- Modify: `kubed/mcp/app.py`: `self._routes = _Routes()` before the components register;
  `route`, `schema`, and `distribution` (design call 7)
- Create: `tests/test_routes.py`

**Interfaces:**
- Produces, in `kubed/mcp/openapi.py`:
  - `class _ToolSchema(NamedTuple): name: str`; `def tool(name: str) -> _ToolSchema`.
  - `Shape = type | dict[str, Any] | _ToolSchema` (a non-class pydantic type such as `list[M]`
    counts as `type` here).
  - `@dataclass(frozen=True) class _Route`: `methods: tuple[str, ...]`, `path: str` (as served),
    `endpoint: Callable`, `body: Shape | None`, `response: Shape | None`,
    `responses: Mapping[int, tuple[str, Shape | None]]`, `errors: Mapping[int, str]`,
    `tags: tuple[str, ...]`, `public: bool`, `include_in_schema: bool`, `mcp_tool: str | None`,
    `mcp_resource: str | None`, `media_type: str = "application/json"`.
  - `class _Routes`: `routes: list[_Route]`, `models: list[type[BaseModel]]`, `version: int`;
    `add(route: _Route) -> None`, `schema(model: type[BaseModel]) -> None`.
  - `def _declare(mcp: QuickMCP, method: str | Sequence[str], path: str, fn: F, **fields) -> F`.
  - `def _unlisted(mcp: QuickMCP) -> list[tuple[str, str]]`: `(methods, path)` of each Starlette
    `Route` in `mcp.server._additional_http_routes` whose endpoint no `_Route` holds and whose
    own `include_in_schema` is true; `WebSocketRoute`s are never listed. This read is the second
    place quick-mcp touches the private list (APP-13).
- Produces, on `QuickMCP`: `route(method, path, *, body=None, response=None, responses=None,
  errors=None, tags=(), public=False, include_in_schema=True, mcp_tool=None, mcp_resource=None)`
  returning a decorator that returns the function; `schema(model) -> model`;
  `distribution -> str | None`.

- [ ] **Step 1: Write the failing tests** in `tests/test_routes.py`:

```python
async def test_a_declared_route_is_served_and_recorded():
    mcp = QuickMCP("t", environ={})

    @mcp.route("PUT", "/flows/{name}", body=Flow, response=Saved, errors={404: "No such flow."})
    async def save_flow(request: Request) -> JSONResponse:
        """Save a flow.

        Replaces one of the same name."""
        return JSONResponse({"name": request.path_params["name"]})

    assert save_flow.__name__ == "save_flow"
    (route,) = mcp._routes.routes
    assert (route.methods, route.path, route.body, route.response) == (("PUT",), "/flows/{name}", Flow, Saved)
    async with asgi_server(mcp.server) as running, running.http_client() as http:
        assert (await http.put("/flows/a", json={})).json() == {"name": "a"}

def test_two_servers_never_share_routes(): ...          # a route on one: the other's registry is empty
def test_a_method_list_is_upper_cased(): ...            # ["get", "post"] -> ("GET", "POST")
def test_an_unknown_method_is_refused(): ...            # "FETCH": ValueError "route method 'FETCH' is not one of GET, POST, PUT, PATCH, DELETE, OPTIONS"
def test_a_route_declared_twice_is_refused(): ...       # same GET /x: ValueError "route GET /x is declared twice"
def test_schema_registers_a_model_and_returns_it(): ... # @mcp.schema class M; M in mcp._routes.models; version moved on
def test_tool_names_a_tool(): ...                       # tool("navigate") == _ToolSchema("navigate")

def test_a_plain_custom_route_is_unlisted():
    mcp = QuickMCP("t", environ={})
    mcp.custom_route("/plain", methods=["GET"])(handler)
    mcp.custom_route("/quiet", methods=["GET"], include_in_schema=False)(handler)
    mcp.route("GET", "/declared")(other)
    mcp.websocket_route("/live", echo)
    assert _unlisted(mcp) == [("GET", "/plain")]
```

- [ ] **Step 2: Run them to see them fail**

Run: `pytest tests/test_routes.py -v`
Expected: FAIL with `ModuleNotFoundError: No module named 'kubed.mcp.openapi'`.

- [ ] **Step 3: Implement** the names under Interfaces, by design calls 2 and 7.

- [ ] **Step 4: Run** `pytest tests/test_routes.py tests/test_app.py -v` and `ruff check .`.
  Expected: PASS.

- [ ] **Step 5: Commit:** `feat(openapi): mcp.route and mcp.schema record a server's routes`

### Task 2: The document (OAS-6, OAS-7, OAS-9, OAS-4's resolution)

**Files:**
- Modify: `kubed/mcp/openapi.py`
- Modify: `pyproject.toml`: `openapi-spec-validator` in the `test` extra
- Create: `tests/test_openapi.py`

**Interfaces:**
- Consumes: Task 1's `_Routes`, `_Route`, `_ToolSchema`.
- Produces, in `kubed/mcp/openapi.py`:
  - `class Error(BaseModel)`: `error: str`, `detail: str | None = None`; not in `__all__`.
  - `class _About(NamedTuple)`: `version`, `summary`, `license: str | None`,
    `repository: tuple[str, str] | None`; `def _about(distribution: str | None) -> _About`.
  - `def _security(auth: AuthProvider | None) -> dict[str, dict[str, Any]]` (design call 6).
  - `class OpenAPI`: `__init__(self, mcp: QuickMCP)`; `async document(self) -> dict[str, Any]`,
    built on first call and again when `mcp._routes.version` has moved; `async written(self) ->
    dict[str, Any]`, a copy with `info.version` `0.0.0`. Building raises the `ValueError`s of
    design calls 4 and 5.
  - `_yaml(doc) -> str` and `_json(doc) -> str` (design call 8).
  - `settings: OpenAPISettings | None` is read from `mcp._provided` when Task 3 has registered the
    section, and is treated as all defaults until then.

- [ ] **Step 1: Write the failing tests** in `tests/test_openapi.py`, each document passed
  through `validate`:

```python
async def test_a_route_is_described_from_its_models():
    doc = await OpenAPI(flows_server()).document()   # flows_server: Task 1's save_flow, version="1.2.3"
    op = doc["paths"]["/flows/{name}"]["put"]
    assert doc["openapi"] == "3.1.0" and doc["info"]["version"] == "1.2.3"
    assert (op["operationId"], op["summary"], op["description"]) == ("save_flow", "Save a flow.", "Replaces one of the same name.")
    assert op["requestBody"]["content"]["application/json"]["schema"] == {"$ref": "#/components/schemas/Flow"}
    assert op["responses"]["200"]["content"]["application/json"]["schema"] == {"$ref": "#/components/schemas/Saved"}
    assert op["responses"]["404"]["content"]["application/json"]["schema"] == {"$ref": "#/components/schemas/Error"}
    assert set(doc["components"]["schemas"]["Error"]["properties"]) == {"error", "detail"}

async def test_path_parameters_are_declared():
    # /flows/{name} -> {"name": "name", "in": "path", "required": True, "schema": {"type": "string"}}
    # /items/{id:int} is written /items/{id}, its parameter {"type": "integer"}

async def test_a_model_whose_modes_differ_is_input_and_output():
    # a computed_field model as body and response: "Flow-Input" and "Flow-Output" in components

async def test_a_list_of_models_is_an_array_of_refs():
    # response=list[Item] -> {"type": "array", "items": {"$ref": "#/components/schemas/Item"}}

async def test_a_tools_arguments_are_a_body_and_its_defs_are_components():
    # @mcp.tool def click(selector: Sel, n: int = 1); route body=tool("click"):
    # the body is inline with properties {"selector", "n"}, its "$ref" is "#/components/schemas/Sel",
    # and "Sel" is in components; no "$defs" anywhere in the document

async def test_a_model_a_tool_and_a_route_share_is_described_once():
    # the same Sel in click's arguments and as a route's response: one "Sel", pydantic's

async def test_two_different_schemas_under_one_name_fail_the_build():
    # a raw dict {"$defs": {"Sel": {"type": "string"}}, ...} beside the model Sel
    with pytest.raises(ValueError, match="^schema Sel is defined twice$"): ...

async def test_a_ref_to_nothing_fails_the_build():
    # body={"$ref": "#/components/schemas/Nope"}: ValueError "schema Nope is referenced but not defined"

async def test_a_schema_model_is_described_without_a_route(): ...  # mcp.schema(Extra): "Extra" in components
async def test_a_route_naming_an_unknown_tool_fails_the_build(): ...  # tool("nope") and mcp_tool="nope"
async def test_paths_are_sorted_and_head_is_not_described(): ...   # GET registers HEAD in Starlette; only "get"
async def test_responses_and_errors_are_listed(): ...  # responses={201: ("Created.", Saved), 204: ("Gone.", None)}
async def test_several_methods_get_one_operation_id_each(): ...  # ["GET", "POST"] -> "f_get", "f_post"
async def test_an_operation_id_used_twice_fails_the_build(): ...  # "operationId f is used twice"
async def test_twin_names_are_written(): ...  # mcp_tool="save_flow" -> "x-mcp-tool"; mcp_resource -> "x-mcp-resource"
async def test_info_comes_from_the_distribution():
    # QuickMCP("t", distribution="kubed-mcp"): info.description is its Summary,
    # info.license == {"name": "MIT", "identifier": "MIT"}; distribution=None: neither key

@pytest.mark.parametrize(("auth", "schemes"), [
    (None, {}),
    (StaticTokenVerifier(tokens={"t": {"client_id": "c", "scopes": []}}), {"bearer"}),
    (MultiAuth(verifiers=[StaticTokenVerifier(...), JWTVerifier(public_key=KEY)]), {"bearer"}),
])
async def test_security_is_derived_from_the_auth(auth, schemes):
    # securitySchemes keys == schemes; a public=False route's security == [{s: []} for s in schemes],
    # a public=True route's == []; with no auth the top level has "security": []

async def test_an_oidc_proxy_is_open_id_connect():
    # an OIDCProxy built with get_oidc_configuration patched to issuer "https://id.example.com":
    # {"type": "openIdConnect", "openIdConnectUrl": "https://id.example.com/.well-known/openid-configuration"}

async def test_the_document_is_kept_until_the_routes_change():
    # document() twice: the same object; after mcp.route(...) a new one with the new path

async def test_the_written_document_says_0_0_0(): ...  # written()["info"]["version"] == "0.0.0", document() keeps "1.2.3"
```

- [ ] **Step 2: Run them to see them fail**

Run: `pytest tests/test_openapi.py -v`
Expected: FAIL with `ImportError: cannot import name 'OpenAPI'`.

- [ ] **Step 3: Implement** by design calls 3 to 8. The build, in order: resolve each tool with
  `await mcp.get_tool`; one `TypeAdapter.json_schemas` call; lift and repoint each raw dict's and
  tool's `$defs`, comparing names; assemble `paths`; check operationIds and every `$ref`.

- [ ] **Step 4: Run** `pytest tests/test_openapi.py tests/test_routes.py -v` and `ruff check .`.
  Expected: PASS.

- [ ] **Step 5: Commit:** `feat(openapi): the OpenAPI 3.1 document, built from pydantic`

### Task 3: The `openapi` built-in, serving, and part 1's spec (OAS-1, OAS-5's warning, OAS-8, OAS-10, OAS-11, CMP-8, FAC-13)

**Files:**
- Modify: `kubed/mcp/_builtins.py`: `OpenAPISettings`, `_OpenAPIComponent`; `BUILTINS` and
  `_builtin_components` gain it after `delivery` (after `store` when the store epic has landed)
- Modify: `kubed/mcp/_config.py`: `_Loaded.schema: Callable[[], dict[str, Any]]`;
  `config_schema` split into `_schema_of(composition, hooked) -> dict[str, Any]`, which `_load`
  binds into `_Loaded.schema`
- Modify: `kubed/mcp/app.py`: `self._schema = loaded_config.schema`
- Modify: `kubed/mcp/openapi.py`: `OpenAPI.config_schema(self) -> dict[str, Any]` (with `$id`)
- Modify: `kubed/mcp/__init__.py`: `OpenAPISettings`, eager
- Create: `tests/test_openapi_builtin.py`
- Modify: `tests/test_components.py`: the built-in key sets, the item table, and the hooks error
  text (`one of 'serving', 'telemetry', 'delivery', 'openapi'`); `tests/test_facade.py`:
  `kubed.mcp.openapi` in `FACADES`, `OWN` gains `OpenAPISettings`, `OWN["kubed.mcp.openapi"] =
  {"OpenAPI", "tool"}`
- Wiki: `specs/openapi.md` (OAS-1 to OAS-11 lose the tag; OAS-4's and OAS-7's wording per design
  call 4), `components.md` (CMP-4, CMP-6, the settings table, CMP-8 keeps its tag), `app.md`
  (APP-2's `distribution`, APP-12 names `route` and `schema`, APP-13's "one place" becomes two),
  `facade.md` (FAC-2's table, FAC-11's eager names), `config.md` (CFG-15's hooked-key list)

**Interfaces:**
- Consumes: Task 2's `OpenAPI`, `_yaml`, `_json`, `_unlisted`, `_declare`.
- Produces, in `kubed/mcp/_builtins.py`:
  - `@config("openapi") class OpenAPISettings(Config)`: OAS-10's table verbatim, each field with
    `doc=`, `env=` and `arg=`; `servers: list[dict[str, Any]]` decodes `OPENAPI_SERVERS` as JSON.
  - `class _OpenAPIComponent(Component)`: `register` keeps `mcp`, calls
    `mcp.singleton(OpenAPI, lambda: OpenAPI(mcp))` always, and with `enabled` declares, public:
    `GET /openapi.yaml` (`application/yaml`), `GET /openapi.json`, `GET /config.schema.json`
    (`application/schema+json`); each handler resolves `OpenAPI` through `mcp._container.resolve`,
    since `Inject` resolves only in a call. `start` warns, once per path per component, on
    `kubed.mcp.openapi`: `GET /plain is served but not described: declare it with mcp.route, or
    pass include_in_schema=False`. Off, it warns nothing.

- [ ] **Step 1: Write the failing tests** in `tests/test_openapi_builtin.py`:

```python
async def test_the_document_is_served_as_yaml_and_json():
    mcp = flows_server()
    async with asgi_server(mcp.server) as running, running.http_client() as http:
        as_yaml = await http.get("/openapi.yaml")
        as_json = await http.get("/openapi.json")
    assert as_yaml.headers["content-type"].startswith("application/yaml")
    assert yaml.safe_load(as_yaml.text) == as_json.json()
    assert {"/openapi.yaml", "/openapi.json", "/config.schema.json", "/flows/{name}"} <= set(as_json.json()["paths"])
    assert as_json.json()["paths"]["/openapi.json"]["get"]["security"] == []

async def test_the_config_schema_has_the_components_sections():
    # a component with section Backend: /config.schema.json "properties" holds "backend" and "openapi",
    # content-type application/schema+json; hooks={"serving": ...}: serving.port has no "env"

async def test_off_serves_neither_and_the_routes_still_answer(): ...  # OPENAPI_ENABLED=false: 404s; /flows/a answers
def test_the_section_has_its_names(): ...  # OPENAPI_TITLE, --openapi-title, OPENAPI_SERVERS='[{"url": "/"}]'
async def test_title_description_and_servers_come_from_the_section(): ...
async def test_a_plain_route_is_warned_once(caplog):
    # custom_route("/plain"); two lifespan entries: exactly one WARNING with the text above
async def test_openapi_is_injectable():
    # a tool taking doc: Inject[OpenAPI] answers (await doc.document())["openapi"] == "3.1.0"
def test_openapi_can_be_hooked(): ...  # hooks={"openapi": lambda c: OpenAPISettings(title="x")}
```

- [ ] **Step 2: Run them to see them fail**

Run: `pytest tests/test_openapi_builtin.py tests/test_components.py tests/test_facade.py -v`
Expected: FAIL: the config has no `openapi` section.

- [ ] **Step 3: Implement** the names under Files and Interfaces, and update the two test files.

- [ ] **Step 4: Run** `pytest` and `ruff check .`. Expected: all pass.

- [ ] **Step 5: Spec and changelog.** The wiki edits under Files. Under `[Unreleased]` `### Added`:
  `- **OpenAPI:** declare routes with mcp.route and the server serves its OpenAPI document and config schema.`

- [ ] **Step 6: Commit** (wiki first, then here):
  `feat(openapi): the openapi built-in serves the document and the config schema`

---

## Part 2: generated files (OAS-12 to OAS-14)

### Task 4: `python -m kubed.mcp.generate`, `$schema`, and part 2's spec

**Files:**
- Create: `kubed/mcp/generate.py`
- Modify: `kubed/mcp/_config.py`: `_read_file` drops a top-level `$schema`; `_schema_of` declares
  it (design call 8)
- Create: `tests/test_generate.py`, `tests/generate_app.py` (a module-level server built with
  `argv=sys.argv[1:]`, and a factory `make() -> QuickMCP`)
- Modify: `tests/test_config.py`: the root `properties` now open with `$schema`
- Create, wiki: `HTTP-Surface-Guide.md`, linked from `Home.md`'s table: declaring a route, the
  `generated/` command, the server's CI (a `--check` step in its test workflow, after install:
  `python -m kubed.mcp.generate <APP> --check`), its release (in `publish.yml`, after the tag and a
  `--check` on the tagged commit: `gh release upload "$TAG" generated/*`), and a config file's
  `$schema` line
- Wiki: `openapi.md` (OAS-12, OAS-13 lose the tag; OAS-12's `--config` and `$id` per design calls 8
  and 9; OAS-14 keeps it until the three servers' publish workflows attach the files),
  `config.md` (CFG-6 names the `$schema` exception, CFG-15 the root's `$schema`)

**Interfaces:**
- Consumes: Task 3's `OpenAPI.written()` and `OpenAPI.config_schema()`.
- Produces, in `kubed/mcp/generate.py`:
  - `main(argv: Sequence[str] | None = None) -> int`: `APP`, a required `--write | --check`,
    `--out` (default `generated`), `--config FILE`.
  - `_load_app(app: str, config: str | None) -> QuickMCP`, raising `_Unusable(line)` (design
    call 9).
  - `_settle(folder: Path, files: Mapping[str, str], *, write: bool, only: bool, prog: str,
    regenerate: str) -> int`: with `write`, makes the folder and writes every file, 0. Otherwise
    compares: 0 when all match; 1 when one differs or is missing, its unified diff on stdout
    (`<name> (committed)` against `<name> (generated)`) and `<prog>: <names> stale: regenerate
    with <regenerate>` on stderr; with `only`, a file in the folder that isn't in `files` is
    stale too; 2 when one can't be read. Task 9 reuses it with `only=False`.

- [ ] **Step 1: Write the failing tests** in `tests/test_generate.py`:

```python
def test_write_then_check_is_clean(tmp_path):
    out = tmp_path / "generated"
    assert main(["tests.generate_app:mcp", "--write", "--out", str(out)]) == 0
    assert sorted(p.name for p in out.iterdir()) == ["config.schema.json", "openapi.yaml"]
    assert yaml.safe_load((out / "openapi.yaml").read_text())["info"]["version"] == "0.0.0"
    assert main(["tests.generate_app:mcp", "--check", "--out", str(out)]) == 0

def test_a_changed_or_missing_file_is_stale(tmp_path, capsys): ...  # edit one: 1, a diff on stdout; delete one: 1
def test_a_file_written_by_hand_is_stale(tmp_path): ...             # generated/notes.txt: 1, named on stderr
def test_an_unreadable_file_is_exit_2(tmp_path): ...                # openapi.yaml a directory: 2
def test_a_factory_is_called(tmp_path): ...                         # tests.generate_app:make
def test_an_app_that_is_not_a_server_is_exit_2(capsys): ...         # tests.generate_app:NOT_A_SERVER; "nope:x"
def test_a_module_level_server_reads_none_of_the_commands_flags(tmp_path, monkeypatch):
    monkeypatch.delitem(sys.modules, "tests.generate_app", raising=False)
    assert main(["tests.generate_app:mcp", "--check", "--out", str(tmp_path)]) == 1  # loads; files missing
def test_config_names_the_file_the_server_loads(tmp_path): ...      # --config with openapi: {title: Filed}
def test_the_schema_id_is_the_raw_github_url(tmp_path):
    # generate_app is built with distribution="kubed-mcp":
    # "$id" == "https://raw.githubusercontent.com/kubed-io/quick-mcp/HEAD/generated/config.schema.json"
def test_without_a_github_repository_there_is_no_id(tmp_path): ...  # distribution=None

def test_a_file_with_its_schema_line_loads_and_validates(tmp_path):
    url = "https://raw.githubusercontent.com/kubed-io/quick-mcp/HEAD/generated/config.schema.json"
    data = {"$schema": url, "serving": {"port": 9000}}
    (tmp_path / "c.yaml").write_text(yaml.safe_dump(data))
    assert QuickMCP("t", environ={"CONFIG_FILE": str(tmp_path / "c.yaml")}).config.serving.port == 9000
    jsonschema.validate(data, config_schema())
```

- [ ] **Step 2: Run them to see them fail**

Run: `pytest tests/test_generate.py -v`
Expected: FAIL with `ModuleNotFoundError: No module named 'kubed.mcp.generate'`.

- [ ] **Step 3: Implement** the names under Interfaces, and the `_config.py` changes. `--write`
  never reads the committed files, so a corrupt one is simply replaced.

- [ ] **Step 4: Run** `pytest` and `ruff check .`. Expected: all pass.

- [ ] **Step 5: Spec, guide and changelog.** The wiki edits under Files. Under `[Unreleased]`
  `### Added`:
  `- **Generated files:** python -m kubed.mcp.generate writes and checks a server's generated/openapi.yaml and config.schema.json.`

- [ ] **Step 6: Commit** (wiki first, then here):
  `feat(generate): write and check a server's generated/ folder`

---

## Part 3: health (HLT-1 to HLT-8, CMP-8's health part, FAC-13's health names)

Three tasks: the members and two probes, readiness, the built-ins' reports.

### Task 5: The members, `/started` and `/health` (HLT-2, HLT-3, HLT-4, HLT-6, HLT-7)

**Files:**
- Modify: `kubed/mcp/components.py`: `Readiness`; `Component.health_model`, `health`, `ready`
- Modify: `kubed/mcp/_builtins.py`: `HealthSettings`, `_HealthComponent`, last in `BUILTINS`
- Modify: `kubed/mcp/app.py`: `self._parts = parts` before the components register;
  `self._live = 0`; `_with_teardown(..., on_started, on_stopped)`
- Create: `kubed/mcp/health.py`
- Modify: `kubed/mcp/__init__.py`: `HealthSettings`, `Readiness`, eager
- Create: `tests/test_health.py`
- Modify: `tests/test_components.py`, `tests/test_facade.py`: the sixth built-in, the new names

**Interfaces:**
- Consumes: Task 1's `_declare` (public routes), Task 3's built-in pattern.
- Produces:
  - `components.py`: `class Readiness(BaseModel)`: `status: Literal["ok", "degraded",
    "failed"]`, `detail: str | None = None`. `Component.health_model: ClassVar[type[BaseModel]
    | None] = None`; `def health(self, section) -> BaseModel | dict[str, Any] | None` and
    `async def ready(self, section) -> Readiness | None`, both returning None.
  - `_builtins.py`: `@config("health") class HealthSettings(Config)`: `ready_timeout: float =
    Field(5, gt=0, env="HEALTH_READY_TIMEOUT", arg="--health-ready-timeout")`, `ready_ttl:
    float = Field(2, ge=0, env="HEALTH_READY_TTL", arg="--health-ready-ttl")`, each with `doc=`.
  - `health.py`: `class Started(BaseModel)`: `status: Literal["starting", "started"]`;
    `class Ready(BaseModel)`: `status`, `components: dict[str, Readiness]`;
    `def _health_model(keyed: Mapping[str, type[BaseModel] | None]) -> type[BaseModel]`, a
    `create_model("Health", ...)` whose `components` is a `HealthComponents` model with one
    optional field per key, typed by `health_model` (`dict[str, Any]` without one);
    `def _keys(parts) -> list[tuple[str, Component, BaseModel | None]]` (design call 10);
    `class _Health`: `__init__(self, mcp: QuickMCP, settings: HealthSettings)`,
    `report(self) -> dict[str, Any]` (`name` is `mcp.server.name`, `version` is `info.version`'s,
    design call 5), `async readiness(self) -> tuple[int, dict[str, Any]]` (Task 6);
    `clock = time.monotonic`; `def _quiet_probes() -> None` (design call 11).
  - `_HealthComponent.register` makes a `_Health`, declares `GET /started` (responses 200 and 503,
    `Started`), `GET /health` (200, the `Health` model), `GET /ready` (200 and 503, `Ready`), all
    `public=True`, `tags=("probes",)`, and calls `_quiet_probes()`.

- [ ] **Step 1: Write the failing tests** in `tests/test_health.py`:

```python
class Backend(Component):
    section = BackendSettings          # @config("backend")
    health_model = BackendHealth       # url: str
    def health(self, section): return BackendHealth(url=section.url)

def test_started_is_503_until_every_start_has_returned():
    app = QuickMCP("t", environ={}, components=[Backend()]).server.http_app()
    client = TestClient(app)                       # no lifespan yet
    assert (client.get("/started").status_code, client.get("/started").json()) == (503, {"status": "starting"})
    with TestClient(app) as running:
        assert running.get("/started").json() == {"status": "started"}

async def test_a_start_still_running_keeps_started_at_503():
    # a component whose start awaits an anyio.Event: /started answers 503 through the ASGI app
    # (httpx.ASGITransport, no lifespan) while a lifespan entry waits in a task; 200 once set

def test_health_reports_each_component():
    mcp = QuickMCP("t", environ={}, components=[Backend()], version="1.2.3")
    with TestClient(mcp.server.http_app()) as client:
        answer = client.get("/health")
    assert answer.status_code == 200
    assert answer.json() == {"status": "ok", "name": "t", "version": "1.2.3",
                             "components": {"backend": {"url": "https://backend.example.com"}}}

def test_a_component_without_a_section_is_keyed_by_its_class(): ...  # Plain, Plain -> "Plain", "Plain-2"
def test_a_health_that_raises_is_failed_and_logged_by_type(caplog):
    # health raises RuntimeError("secret"): {"status": "failed", "detail": None}; one ERROR
    # "Raising health() raised RuntimeError"; "secret" in no record
def test_health_never_calls_ready(): ...           # ready() raises AssertionError: /health still 200
def test_the_probes_are_described_and_public(): ... # /health's 200 schema refs "Health", whose components
                                                     # has "backend" -> "#/components/schemas/BackendHealth"; security []
def test_the_probes_log_no_access_line(caplog):
    # a uvicorn.access record ('%s - "%s %s HTTP/%s" %d', addr, "GET", "/ready?x=1", "1.1", 200)
    # is dropped by the filter; one for "/flows/a" is kept; _quiet_probes() twice adds one filter
def test_the_section_has_its_names(): ...           # HEALTH_READY_TIMEOUT, --health-ready-ttl; ready_timeout=0 refused
```

- [ ] **Step 2: Run them to see them fail**

Run: `pytest tests/test_health.py -v`
Expected: FAIL: the server serves no `/started`.

- [ ] **Step 3: Implement** the names under Interfaces, by design calls 10 and 11. `on_started`
  runs right after `_start_all` returns and adds one to `_live`; `on_stopped` takes one off before
  `_stop_all`, also when the server's own lifespan raises.

- [ ] **Step 4: Run** `pytest` and `ruff check .`. Expected: all pass.

- [ ] **Step 5: Commit:** `feat(health): component health and the /started and /health probes`

### Task 6: `/ready` (HLT-5)

**Files:**
- Modify: `kubed/mcp/health.py`
- Create: `tests/test_ready.py`

**Interfaces:**
- Consumes: Task 5's `_Health`, `_keys`, `Readiness`, `clock`.
- Produces: `_Health.readiness() -> tuple[int, dict]`: 503 before started (design call 10);
  otherwise, under one `anyio.Lock`, the cached answer when younger than `ready_ttl`, else a run:
  every `ready()` in one `anyio` task group, each inside `anyio.move_on_after(ready_timeout)`.
  Status is the worst present (`ok` < `degraded` < `failed`, `ok` with none); 503 when `failed`.

- [ ] **Step 1: Write the failing tests** in `tests/test_ready.py`:

```python
def test_ready_is_200_with_each_components_answer(): ...   # {"status": "ok", "components": {"backend": {"status": "ok", "detail": None}}}
def test_a_degraded_component_still_answers_200(): ...     # status "degraded", 200
def test_a_failed_component_answers_503(): ...             # status "failed", 503
def test_a_ready_that_raises_is_failed_by_its_type(caplog): ...  # detail "raised OSError"; text in no record
def test_a_ready_that_returns_none_is_left_out(): ...      # {"status": "ok", "components": {}}

async def test_a_slow_ready_times_out_and_the_others_run_at_once():
    # HEALTH_READY_TIMEOUT=0.2; one ready() sleeps 10s, two sleep 0.1s: the answer comes in < 0.5s,
    # the slow one {"status": "failed", "detail": "timed out after 0.2s"}, the others "ok"

async def test_an_answer_is_reused_for_the_ttl(monkeypatch):
    # health.clock patched: two calls 1s apart run ready() once; at 2.5s it runs again;
    # HEALTH_READY_TTL=0 runs it on every call

async def test_concurrent_probes_share_one_run():
    # ten concurrent /ready while ready() waits on an Event: ready() ran once, ten equal answers
```

- [ ] **Step 2: Run them to see them fail**

Run: `pytest tests/test_ready.py -v`
Expected: FAIL: `/ready` answers without running `ready()`.

- [ ] **Step 3: Implement** `readiness` as above.

- [ ] **Step 4: Run** `pytest tests/test_ready.py tests/test_health.py -v` and `ruff check .`.
  Expected: PASS.

- [ ] **Step 5: Commit:** `feat(health): /ready runs every component's ready() at once, cached`

### Task 7: The built-ins' reports (HLT-8), and part 3's spec

**Files:**
- Modify: `kubed/mcp/_builtins.py`: `_TelemetryComponent.health`, and, when the store epic has
  landed, `_StoreComponent.health` and `ready`
- Modify, when present: `kubed/mcp/tasks.py`: `TasksComponent.health`
- Modify: `tests/test_health.py`
- Wiki: `health.md` (HLT-1 to HLT-7 lose the tag; HLT-8 loses it when its store and tasks rows
  are true), `components.md` (CMP-2's members, CMP-4's list, CMP-6's hooks order: serving,
  telemetry, delivery, store, openapi, health; CMP-8 keeps its tag for Epic 10's logging),
  `facade.md` (FAC-13's openapi and health names, FAC-11's eager names), `app.md` (APP-5 gains
  "marks the server started")

**Interfaces:**
- Produces:
  - `_TelemetryComponent.health_model = TelemetryHealth` (`signals: list[Literal["profiles",
    "otel"]]`); `health` reads the handle on top of `self._signals`: `profiles` when its
    `_profiles` is set, `otel` when its `_otel` is; `[]` with none.
  - With the store built: `StoreHealth` (`scheme: Literal["memory", "redis"]`, `prefix: str`);
    `ready` returns None on `memory://` and pings on `redis://`, `failed` with `"detail":
    "unreachable"` on `StoreUnavailable`.
  - With tasks built: `TasksHealth` (`concurrency: int`, `worker: Literal["running",
    "stopped"]`), `running` while the component's started worker task is not done.

- [ ] **Step 1: Write the failing tests:**

```python
def test_telemetry_names_the_signals_that_are_on(): ...  # default config: {"signals": []}; _start_signals patched to a
                                                          # handle with _otel set: {"signals": ["otel"]}
def test_serving_and_delivery_report_nothing(): ...       # no "serving", no "delivery" key
# With the store epic landed:
def test_the_store_reports_its_scheme_and_prefix(): ...  # {"scheme": "memory", "prefix": "t"}
async def test_a_refused_redis_fails_readiness(): ...     # STORE_URL=redis://127.0.0.1:1: 503, store "failed", "unreachable"
```

- [ ] **Step 2: Run them to see them fail**

Run: `pytest tests/test_health.py -v`
Expected: FAIL: `/health`'s components hold no `telemetry`.

- [ ] **Step 3: Implement** the members above.

- [ ] **Step 4: Run** `pytest` and `ruff check .`. Expected: all pass.

- [ ] **Step 5: Spec, guide and changelog.** The wiki edits under Files, and a probes section in
  `HTTP-Surface-Guide.md` with the Kubernetes `startupProbe`, `livenessProbe` and
  `readinessProbe` on `/started`, `/health` and `/ready`. Under `[Unreleased]` `### Added`:
  `- **Probes:** every server answers /started, /health and /ready from what its components report.`

- [ ] **Step 6: Commit** (wiki first, then here): `feat(health): the built-ins report their health`

---

## Part 4: docs generation (DOC-1 to DOC-5)

### Task 8: The three pages (DOC-2)

**Files:**
- Create: `kubed/mcp/docs.py`
- Create: `tests/test_docs.py`

**Interfaces:**
- Consumes: Task 2's `OpenAPI.written()`, Task 3's `OpenAPI.config_schema()`.
- Produces, in `kubed/mcp/docs.py`:
  - `async def _tools(mcp: QuickMCP) -> list[Tool]` (design call 12).
  - `def _tools_page(tools: Sequence[Tool]) -> str`: a table of names, then per tool `## <name>`,
    its description, and an arguments table: name, type, required, default, description, types
    read through `anyOf` and `$ref` (`Sel`, `string or null`, `list of integer`).
  - `def _configuration_page(schema: dict[str, Any]) -> str`: one table row per item at any depth,
    in schema order: dotted path, `env`, `arg`, type, default, `sensitive` as yes or blank,
    description; a model-typed field is followed by its own fields under `path.field`.
  - `def _endpoints_page(document: dict[str, Any]) -> str`: per operation `## <METHOD> <path>`,
    its summary and description, a curl line, a responses table (code, description, schema link),
    then `## Schemas` with a section per component and a fields table.
  - The curl line: `curl -X PUT "$URL/flows/{name}"`, plus `-H "Authorization: Bearer $TOKEN"`
    when the operation's `security` isn't empty, plus `--json '<body>'` with each required
    property set by type (`"string"`, `0`, `false`, `[]`, `{}`), compact.
  - `_PAGES = ("Tools.md", "Configuration.md", "Endpoints.md")` and
    `async def _pages(mcp: QuickMCP, app: str) -> dict[str, str]`, each page opening with design
    call 12's line, its source being `the server's tools`, `the config schema` or `the OpenAPI
    document`.

- [ ] **Step 1: Write the failing tests** in `tests/test_docs.py`, against a fixture server with a
  tool `click(selector: Sel, n: int = 1)`, a section `Backend` with a `SecretStr` token, and
  Task 1's `save_flow` route:

```python
async def test_tools_lists_every_registered_tool_with_its_arguments():
    page = (await _pages(server(), "tests.docs_app:mcp"))["Tools.md"]
    assert "## click" in page
    assert "| `selector` | `Sel` | yes |" in page and "| `n` | integer | no | `1` |" in page

async def test_tools_reads_get_tool_not_list_tools(monkeypatch):
    # mcp.server.list_tools patched to raise: the page still renders
async def test_the_resource_tools_are_listed_with_a_plugin(): ...  # add_plugin(tests/plugins/...): list_resources, read_resource
async def test_configuration_lists_every_item_at_any_depth(): ...
    # rows for serving.port (PORT, --port, integer, 8000) and backend.token (sensitive "yes", no default)
async def test_endpoints_lists_each_route_with_a_curl_line(): ...
    # "## PUT /flows/{name}", 'curl -X PUT "$URL/flows/{name}"', the 404 row, "### Flow" under "## Schemas"
async def test_each_page_opens_with_its_source_and_command(): ...
    # the first line names "python -m kubed.mcp.docs tests.docs_app:mcp" and "notes/Tools.notes.md"
```

- [ ] **Step 2: Run them to see them fail**

Run: `pytest tests/test_docs.py -v`
Expected: FAIL with `ModuleNotFoundError: No module named 'kubed.mcp.docs'`.

- [ ] **Step 3: Implement** the names above.

- [ ] **Step 4: Run** `pytest tests/test_docs.py -v` and `ruff check .`. Expected: PASS.

- [ ] **Step 5: Commit:** `feat(docs): the Tools, Configuration and Endpoints pages`

### Task 9: `python -m kubed.mcp.docs`, notes, `--check` and `--pages` (DOC-1, DOC-3 to DOC-5), and part 4's spec

**Files:**
- Modify: `kubed/mcp/docs.py`
- Modify: `tests/test_docs.py`; Create: `tests/docs_app.py` (the fixture server, and `extra(server,
  document) -> {"Actions.md": ...}`)
- Wiki: `docgen.md` (DOC-1 to DOC-5 lose the tag; DOC-2 names how the tools are found, per design
  call 12), `HTTP-Surface-Guide.md` (the wiki workflow's step: `python -m kubed.mcp.docs <APP>
  --check --wiki wiki`)

**Interfaces:**
- Consumes: Task 4's `_load_app` and `_settle`; Task 8's `_pages`.
- Produces: `main(argv: Sequence[str] | None = None) -> int`: `APP`, a required `--write |
  --check`, a required `--wiki DIR`, `--config FILE`, and `--pages module:attribute`, repeatable.
  `PageWriter = Callable[[QuickMCP, dict[str, Any]], Mapping[str, str]]`, given the server and
  `OpenAPI.written()`. A writer's page named like a built-in page, or like another writer's, is
  exit 2: `kubed.mcp.docs: page Tools.md is written twice`. A writer that raises is exit 2, named
  by type. After each page's generated part, `<wiki>/notes/<stem>.notes.md`, when it is a file,
  follows a `---` line. Pages go to `_settle(wiki, pages, only=False, ...)`, so `--check` lists
  each stale page and exits 1.

- [ ] **Step 1: Write the failing tests:**

```python
def test_write_then_check_is_clean(tmp_path):
    assert main(["tests.docs_app:mcp", "--write", "--wiki", str(tmp_path)]) == 0
    assert {"Tools.md", "Configuration.md", "Endpoints.md"} <= {p.name for p in tmp_path.iterdir()}
    assert main(["tests.docs_app:mcp", "--check", "--wiki", str(tmp_path)]) == 0

def test_notes_follow_the_generated_part(tmp_path):
    (tmp_path / "notes").mkdir()
    (tmp_path / "notes" / "Tools.notes.md").write_text("Hand-written.\n")
    main(["tests.docs_app:mcp", "--write", "--wiki", str(tmp_path)])
    assert (tmp_path / "Tools.md").read_text().endswith("\n---\n\nHand-written.\n")

def test_a_stale_page_is_listed_and_exits_1(tmp_path, capsys): ...  # edit Tools.md, delete Endpoints.md
def test_other_wiki_pages_are_left_alone(tmp_path): ...             # Home.md present: --check still 0
def test_a_page_writer_adds_a_page(tmp_path): ...                   # --pages tests.docs_app:extra writes Actions.md
def test_a_page_written_twice_is_exit_2(tmp_path): ...              # a writer returning Tools.md
```

- [ ] **Step 2: Run them to see them fail**

Run: `pytest tests/test_docs.py -v`
Expected: FAIL with `ImportError: cannot import name 'main'`.

- [ ] **Step 3: Implement** `main` as above.

- [ ] **Step 4: Run** `pytest` and `ruff check .`. Expected: all pass.

- [ ] **Step 5: Spec, guide and changelog.** The wiki edits under Files. Under `[Unreleased]`
  `### Added`:
  `- **Docs:** python -m kubed.mcp.docs writes and checks a server's Tools, Configuration and Endpoints wiki pages.`

- [ ] **Step 6: Commit** (wiki first, then here): `feat(docs): write and check the wiki pages`

---

## Self-review

- **Coverage.** OAS-1 to OAS-11 in Tasks 1 to 3; OAS-12 and OAS-13 in Task 4; OAS-14 in Task 4's
  guide, kept *(proposed)* until the servers' workflows do it; HLT-1 to HLT-7 in Tasks 5 and 6;
  HLT-8 in Task 7, its store and tasks rows when those land; DOC-1 to DOC-5 in Tasks 8 and 9;
  CMP-8's openapi and health parts in Tasks 3 and 5; FAC-13's openapi and health names in Tasks 3
  and 5.
- **Names.** `_declare`, `_Routes`, `_Route`, `_ToolSchema`, `OpenAPI.document`/`written`/
  `config_schema`, `_load_app`, `_settle`, `_Health.report`/`readiness` and `_pages` are each
  defined once and used as defined.
- **Review Focus.** Each of the five has its test in its owning task.
