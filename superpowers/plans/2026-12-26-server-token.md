# Sign-in, the server token: Implementation Plan

> **History.** Plan for kubed-io/quick-mcp#258, sub-issue of epic #261 (wave 2), written
> 2026-12-26 on `issue-258`, cut from `issue-261` at ae47cae. Its pull request goes into `issue-261`.
> It builds the token half of the epic's rows, from #258's brief, approved on 2026-12-26 by the
> epic's agent for Dr K: [auth](../specs/auth.md) (AUTH-1, AUTH-3, AUTH-6, AUTH-11 to AUTH-13, and
> the token's parts of AUTH-2, AUTH-5, AUTH-10, AUTH-14 and AUTH-15), [facade](../specs/facade.md)
> (FAC-2's `kubed.mcp.auth` row and FAC-16, for the token's names), [openapi](../specs/openapi.md)
> (OAS-9's last sentence) and [tasks](../specs/tasks.md) (TSK-6's last sentence). The
> [epic's plan](2026-12-26-sign-in.md) holds the epic's decisions; this file holds this change's.
> Built in #267 (into issue-261); not released yet.

> **For agentic workers:** REQUIRED SUB-SKILL: Use
> skill://ultrapowers/superpowers/executing-plans/SKILL.md to implement this plan task-by-task.
> Steps use checkbox (`- [ ]`) syntax for tracking. Each task is one build turn, and the flow
> commits the working tree after the turn, so a task has no commit step. Leave the tree holding that
> task's change and nothing else. Read the rows a task cites before you start it: the spec says
> what each must do. The plan copies only the exact values a test asserts.

**Goal:** a server adds `TokenAuth()`, sets `AUTH_TOKEN`, and from then on `/mcp` and its declared
routes let in only that bearer; every tool, resource, prompt, route and background task can ask who
its caller is.

**Architecture:** `kubed/mcp/auth.py` holds the public names and imports no FastMCP (FAC-16). What
touches FastMCP lives in a new private module, `kubed/mcp/_signin.py`, imported on first use: the
token's verifier, the per-server sign-in record, `principal()`'s body, the route check and the
principal's carry into a task's worker. The route check sits in `mcp.route`'s wrapper (`_declare`).
`Inject[Principal]` resolves through a hook in `inject.py` instead of the container.

**Tech Stack:** Python 3.11 to 3.15, FastMCP `>=4.2.8,<5` (read at 4.2.11), fastmcp-tasks,
Starlette, pydantic, pytest with pytest-asyncio, ruff 0.17.x.

**Spec:** the rows above, on this branch's wiki (`docs/superpowers/specs/`).

## The design this settles

The epic's decisions 1 to 15 stand. This change adds decisions A to N, approved with the brief or
settled from it. They say how the code makes the rows true; the rows say what is true.

- **A. `Principal.kind` is `anonymous | token | oidc` from the start** (AUTH-10). #264 then gives
  the `oidc` value its meaning without changing the type.
- **B. `Principal` is a frozen dataclass that checks itself.** `admin` is a property of its kind,
  and its constructor refuses a subject or roles that AUTH-10 doesn't allow for its kind, so no
  code can build a principal that passes for another kind.
- **C. One sign-in record per server,** in `_signin`, keyed by the server's container
  (`mcp._container`), which every path below can reach. Each sign-in component joins it in
  `register`. The record knows which kinds are set and which components joined, in order.
  `principal()`, the route check, the carry and the start line all read it. A second component of
  a kind already joined (a subclass of `TokenAuth` included), or a set section on a server whose
  `mcp.auth` something else set, is a `ValueError` from `register` (AUTH-2, AUTH-5).
- **D. The verifier's `AccessToken` carries the `Principal`.** `_Signed` subclasses FastMCP's
  `AccessToken` with a `principal` field and keeps `token` out of its repr (AUTH-14). Its
  `subject` and `claims["sub"]` are `admin`, so every task the token starts shares one task scope.
  The server token never expires: `expires_at` is None.
- **E. `principal()` finds its server's container,** in this order: the call (`inject._locate()`,
  which covers tools, resources, prompts, a task's worker and a `work` function), else the live
  request's `app.state.fastmcp_server` through `SERVING` (routes, `custom_route` handlers, a
  mounted app). FastMCP sets that state on every HTTP app it builds. Found nowhere, it raises
  `RuntimeError`, as `lookup()` does (DI-15). A container with no record raises decision H's
  `LookupError`. Then a `work` function gets None (AUTH-12).
- **F. Where `principal()` reads the caller from:** a live request's `scope["user"]`, which
  FastMCP's `AuthenticationMiddleware` fills whenever `mcp.auth` is set; else a task snapshot's
  headers (`get_http_headers(include_all=True)`, non-empty only in the worker of an HTTP call);
  else neither, which is stdio or FastMCP's in-memory transport. AUTH-11 and AUTH-12 say what each
  case gives.
- **G. `Inject[Principal]` resolves through a hook in `inject.py`.** `lookup(key)`'s resolver checks
  a private table keyed by `module.qualname`, as the container's `_HINTS` is, before it goes to the
  container. `kubed.mcp.auth.Principal` maps to `_signin.injected`, imported on first use. A recipe
  a server registers for `Principal` is never consulted (AUTH-11). Where `principal()` gives None,
  `Inject[Principal]` raises `LookupError`, which fails the call or the task.
- **H. The no-sign-in error is one message** for `principal()` and `Inject[Principal]`:
  `Principal is not registered with this QuickMCP: pass kubed.mcp.auth.TokenAuth() or
  OidcAuth() in components=`. It names `OidcAuth` before #264 builds it, as AUTH-11 says, because
  the epic reaches `main` with both.
- **I. The carried value** is the header `x-kubed-principal`, holding the principal as ASCII JSON
  (`json.dumps(..., ensure_ascii=True)`) with the keys `kind`, `subject`, `username` and `roles`.
  TSK-6's `_Carry` moves, unchanged in what it does, to a private module `kubed/mcp/_carry.py`.
  The record adds one `_Carry` of its own, once per server, whose carry returns that name. Every
  other `_Carry` refuses that name as a carry fault (TSK-6).
- **J. Stdio, for the start line,** is a lifespan entered while the server's HTTP app has never been
  built. `QuickMCP`'s `http_app` wrapper records that it was built, and a server that has built it
  counts as HTTP from then on. FastMCP's in-memory transport counts as stdio, for the line and for
  `principal()`.
- **K. The route check reads `scope["user"]`** (decision F). `_declare` registers a wrapper that
  refuses before the handler runs, and records the handler itself, so the OpenAPI document
  doesn't change.
- **L. The expired-token test is #264's.** The server token never expires, so no `TokenAuth` test
  can have one expire while its task waits. AUTH-12 still holds by construction: the worker reads
  only the carried value, never the token. Task 7 proves that (a stripped carry leaves none, a
  forged one is dropped), and #264 adds the test with a JWT whose `exp` passes while its task
  waits.
- **M. A row this change builds only in part loses its *(proposed)* and gains a
  "Mismatch: the code …" line** naming the OIDC part still missing. #264 removes those lines. The
  area's opening note says the same. OAS-1 carries no *(proposed)*, so nothing there changes.
- **N. Release:** one `[Unreleased]` line under `Added` (Task 10). The epic's pull request carries
  `release:minor`.

## Global Constraints

- `kubed/` gets no `__init__.py`. Nothing under `.github/` changes, and no task needs a workflow
  change.
- Importing `kubed.mcp.auth`, or any of its own names, and writing the schema of a config with
  `AuthSettings` imports no FastMCP or MCP SDK module (FAC-16). `auth.py` imports `_signin` only
  inside a function body.
- Fixed values, copied from the spec: the subjects `anonymous` and `admin` (AUTH-10); the env var
  `AUTH_TOKEN` and the flag `--auth-token` (AUTH-3); the refusal `401`, header
  `WWW-Authenticate: Bearer`, body `{"error": "unauthorized", "detail": null}` (AUTH-13); the start
  lines `auth: token`, `auth: none, every caller is admin` and `auth: none on stdio` on the logger
  `kubed.mcp.auth` (AUTH-15).
- No token, bearer or secret in a log line, an error, a repr or a health report (AUTH-14), in any
  task's code or tests' expected messages.
- Neutral examples in code, tests and docs: no tenants, members or A2A.
- `OidcAuth`, `OidcSettings`, JWTs and `MultiAuth` joining are #264's. Leave AUTH-4 and AUTH-7 to
  AUTH-9 *(proposed)*.
- Every task's checks: `ruff check .`, `ruff format --check .`, and `pytest` (CI runs it on 3.11 and
  3.15 after `pip install .[test,tasks]`). A task that edits a spec file also runs the spec check,
  `python3 <model-docs>/scripts/check.py docs/superpowers/specs`: it must print nothing new against
  the base, whose only problems are 44 lines of `PLUG-n is cited but defined nowhere`.
- A task that edits the wiki commits in `docs/` on the wiki branch `issue-258` (create it from the
  submodule's commit the first time), pushes it, and leaves the moved `docs` pointer in the tree.
  Never push the wiki's `master`.

## Review Focus

1. **A client that sends its own `x-kubed-principal`.** It must never reach a worker: with nothing
   set the worker sees kind `anonymous`, with the token kind `token`. Task 7 tests both.
2. **A lower-case `bearer` scheme, and a non-ASCII bearer, on a route.** The first gets in as on
   `/mcp`; the second is a plain `401`, never a `500`. Task 6 tests both.
3. **A route served from a mounted app** (`Mount("/api", app=mcp.server.http_app())`). The check
   and `principal()` still find the server. Task 6 tests it.
4. **Two servers in one process, one with `TokenAuth` and one without.** The record never leaks:
   the plain one's routes stay open and its `principal()` raises the no-sign-in `LookupError`.
   Task 5 tests it.
5. **A server built with `QuickMCP(..., auth=provider)` and `TokenAuth` with a token.** `register`
   refuses it with a `ValueError` naming both, rather than replacing the provider. Task 4 tests it.

---

### Task 1: `kubed.mcp.auth` imports no FastMCP

**Files:**
- Modify: `kubed/mcp/auth.py`
- Test: `tests/test_facade.py`

**Interfaces:**
- Consumes: nothing.
- Produces: `auth.py` with FastMCP's six names resolved on first use, through a module
  `__getattr__` as `kubed/mcp/__init__.py` resolves its own (FAC-11). `OWN_AUTH_NAMES`, a list in
  `tests/test_facade.py` that later tasks add their names to.

**Seams:** importing `kubed.mcp.auth` in a fresh interpreter, and reading a name from it. The
subprocess test catches an eager FastMCP import anywhere in the module; the existing
`test_every_re_export_is_the_same_object` catches a lazy name that resolves to the wrong object.

- [ ] **Step 1: The failing test**

`test_importing_kubed_mcp_auth_imports_no_fastmcp(name)`, parametrized over
`["", *OWN_AUTH_NAMES]` (empty here; the empty string means the import alone): in a subprocess,
`import kubed.mcp.auth`, then `getattr` the name when given, then assert no module of
`fastmcp`, `mcp` or `mcp_types` is in `sys.modules`. Use the file's `_run` helper. Mark it
`# FAC-16`. A second test, `test_the_first_auth_re_export_used_imports_fastmcp`, reads
`kubed.mcp.auth.TokenVerifier` and asserts `fastmcp` is loaded only after.

- [ ] **Step 2: Run it**

Run: `pytest tests/test_facade.py -k auth -v`
Expected: the import test FAILs, `fastmcp` in `sys.modules`.

- [ ] **Step 3: Make the re-exports lazy**

`__all__` keeps its six names. A module `__getattr__(name)` imports `fastmcp.server.auth` or
`fastmcp.server.dependencies` for them and raises `AttributeError` for anything else, with
`TYPE_CHECKING` imports for type checkers.

- [ ] **Step 4: The checks**

Run: `pytest tests/test_facade.py -v`, then `ruff check . && ruff format --check . && pytest`
Expected: all pass.

---

### Task 2: `Principal`

**Files:**
- Modify: `kubed/mcp/auth.py`
- Create: `tests/test_auth.py`
- Modify: `tests/test_facade.py` (own names), `docs/superpowers/specs/auth.md` (AUTH-10)

**Interfaces:**
- Consumes: Task 1's `auth.py`.
- Produces:

```python
@dataclass(frozen=True, slots=True)
class Principal:
    kind: Literal["anonymous", "token", "oidc"]
    subject: str
    username: str | None = None
    roles: tuple[str, ...] = ()

    @property
    def admin(self) -> bool: ...
```

**Seams:** the `Principal` constructor and its `admin`. Tests catch a principal that could pass for
another kind (an `oidc` principal named `admin`), a mutable one, and roles on a non-JWT kind. They
miss how a JWT maps to one, which is #264's.

- [ ] **Step 1: The tests, in `tests/test_auth.py`**

- `test_the_anonymous_and_token_principals_are_admins`:
  `Principal("anonymous", "anonymous").admin is True`, `Principal("token", "admin").admin is True`,
  `Principal("oidc", "u-1").admin is False`.
- `test_a_principal_is_frozen_and_hashable`: assigning `subject` raises
  `dataclasses.FrozenInstanceError`; two equal principals hash alike.
- `test_a_principal_refuses_what_its_kind_cannot_be`, parametrized, each a `ValueError`:
  `("anonymous", "admin")`, `("token", "anonymous")`, `("oidc", "admin")`, `("oidc", "anonymous")`,
  `("oidc", "")`, `("ghost", "x")`, and `Principal("token", "admin", roles=("r",))`.
- `test_an_oidc_principal_may_be_named_by_its_preferred_username`:
  `Principal("oidc", "preferred_username:ann", username="ann").subject` is as given.

- [ ] **Step 2: Run them**

Run: `pytest tests/test_auth.py -v`
Expected: FAIL, `Principal` not defined.

- [ ] **Step 3: Implement `Principal` in `kubed/mcp/auth.py`**

`__post_init__` makes the checks above. `roles` given as a list is stored as a tuple. Add
`Principal` to `__all__`, to the own-names set `"kubed.mcp.auth"` in `tests/test_facade.py`, and to
`OWN_AUTH_NAMES`.

- [ ] **Step 4: The row**

AUTH-10 loses its *(proposed)* and gains, as its last line:
"Mismatch: the code makes no `oidc` principal yet: nothing reads a JWT (AUTH-7)."

- [ ] **Step 5: The checks**

Run: `ruff check . && ruff format --check . && pytest`, then the spec check.
Expected: all pass; the spec check prints nothing new.

---

### Task 3: `AuthSettings`, the `auth` section

**Files:**
- Modify: `kubed/mcp/auth.py`
- Modify: `tests/test_auth.py`, `tests/test_facade.py`, `docs/superpowers/specs/auth.md` (AUTH-3)

**Interfaces:**
- Consumes: `Config`, `Field` and `config` from `kubed.mcp._config`, as `redis.py` uses them.
- Produces:

```python
@config("auth")
class AuthSettings(Config):
    token: SecretStr | None = Field(None, doc=..., env="AUTH_TOKEN", arg="--auth-token")
```

**Seams:** `load_config(sections=[AuthSettings], environ=..., argv=..., config=...)` and
`config_schema(AuthSettings)`. Tests catch a token that an env var, a flag or code can't set, a blank or empty one
that would match an empty bearer, and a token in the boot line. They miss the component, which is
Task 4's.

- [ ] **Step 1: The tests**

- `test_the_token_is_read_from_the_env_and_the_flag`: `AUTH_TOKEN=s3cret` and
  `--auth-token s3cret` each give `token.get_secret_value() == "s3cret"`.
- `test_a_blank_token_is_unset`: `AUTH_TOKEN=""` gives `token is None` (CFG-10).
- `test_an_empty_token_in_code_is_a_config_error`: `config={"auth": {"token": ""}}` raises
  `ConfigError` whose text names `auth.token`.
- `test_the_token_is_sensitive`: the loaded config's `boot_line` holds no `s3cret`, and its source
  for `auth.token` is the env var (CFG-12).
- `test_a_server_extends_the_auth_section_by_subclassing_it`: a `@config("auth")` subclass with
  `realm: str = Field("lab", env="AUTH_REALM")` loads `token` and `realm` together (CFG-3).
- Add `"AuthSettings"` to `OWN_AUTH_NAMES`, and a subprocess test that
  `config_schema(AuthSettings)` loads no FastMCP and has `auth.token` with `sensitive: true`
  (FAC-16, CFG-7).

- [ ] **Step 2: Run them**

Run: `pytest tests/test_auth.py -k token -v`
Expected: FAIL, `AuthSettings` not defined.

- [ ] **Step 3: Implement `AuthSettings`**

A `field_validator` refuses a `SecretStr` whose value is `""`. Add it to `__all__` and the facade
test's own names.

- [ ] **Step 4: The row**

AUTH-3 loses its *(proposed)*.

- [ ] **Step 5: The checks**

Run: `ruff check . && ruff format --check . && pytest`, then the spec check.
Expected: all pass; nothing new.

---

### Task 4: `TokenAuth`, the verifier and the record

**Files:**
- Modify: `kubed/mcp/auth.py`
- Create: `kubed/mcp/_signin.py`
- Modify: `tests/test_auth.py`, `tests/test_facade.py`, `docs/superpowers/specs/auth.md` (AUTH-6)

**Interfaces:**
- Consumes: `Principal`, `AuthSettings`; `Component` from `kubed.mcp.components`.
- Produces:

```python
# kubed/mcp/auth.py
class TokenAuth(Component):
    section = AuthSettings
    def register(self, mcp: QuickMCP, section: BaseModel | None) -> None: ...

# kubed/mcp/_signin.py
ANONYMOUS: Principal          # Principal("anonymous", "anonymous")
ADMIN: Principal              # Principal("token", "admin")
class _Signed(AccessToken):   # principal: Principal; token kept out of the repr
class _TokenVerifier(TokenVerifier):
    def __init__(self, token: SecretStr) -> None: ...
    async def verify_token(self, token: str) -> _Signed | None: ...
@dataclass
class _SignIn:                # kinds: list[str] set ("token"); components: list[Component]
def join(mcp: QuickMCP, component: Component, kind: str, verifier: TokenVerifier | None) -> None
def record(container: Container) -> _SignIn | None
```

`join` creates the server's record on first use (a `WeakKeyDictionary` keyed by
`mcp._container`, decision C), refuses a `kind` already joined, refuses a `verifier` when `mcp.auth` is set and isn't one
of the record's, and sets `mcp.auth` when `verifier` is given. `TokenAuth.register` passes
`_TokenVerifier(section.token)` when the token is set, and None when it isn't.

**Seams:** `QuickMCP(..., components=[TokenAuth()], environ=...)`, then `mcp.auth` and
`await mcp.auth.verify_token(bearer)`, FastMCP's own verifier interface. Tests catch a wrong
bearer that gets in, a non-ASCII bearer that raises, a token in a repr, and the refusals of
`register`. They miss the HTTP path, which Tasks 6 and 9 cover.

- [ ] **Step 1: The tests**

- `test_with_no_token_set_mcp_auth_stays_none`: `environ={}` gives `mcp.auth is None`.
- `test_the_token_gets_in_as_the_admin`: with `AUTH_TOKEN=s3cret`,
  `await mcp.auth.verify_token("s3cret")` has `.principal == Principal("token", "admin")`,
  `.subject == "admin"`, `.claims["sub"] == "admin"` and `.expires_at is None`.
- `test_anything_else_is_a_plain_miss`, parametrized over `"s3cre"`, `"s3cret "`, `""`,
  `"s3cret☃"`: `verify_token` returns None and raises nothing.
- `test_neither_the_verifier_nor_its_token_shows_the_secret`: `"s3cret"` is in neither
  `repr(mcp.auth)` nor `repr(await mcp.auth.verify_token("s3cret"))`.
- `test_token_auth_added_twice_is_refused`: `components=[TokenAuth(), TokenAuth()]`, and
  `TokenAuth()` beside a subclass of it, each raise `ValueError` matching `TokenAuth`.
- `test_a_provider_set_by_something_else_is_refused`: `QuickMCP("t", auth=StaticTokenVerifier(...),
  components=[TokenAuth()], environ={"AUTH_TOKEN": "s3cret"})` raises `ValueError` naming
  `TokenAuth` and `StaticTokenVerifier`. With `environ={}` it builds, and `mcp.auth` is the
  given provider.
- `test_a_server_without_token_auth_has_no_auth_section`: `QuickMCP("t", environ={})`'s
  `config` has no `auth` field and its `/config.schema.json` no `auth` property, while a server
  with `TokenAuth()` has both (AUTH-2).

- [ ] **Step 2: Run them**

Run: `pytest tests/test_auth.py -v`
Expected: the new tests FAIL, `TokenAuth` not defined.

- [ ] **Step 3: Implement `_signin.py` and `TokenAuth`**

`verify_token` returns None for a bearer that isn't ASCII, then compares with
`hmac.compare_digest` on the UTF-8 bytes (AUTH-6). `TokenAuth.register` imports `_signin` in its
body. Add `TokenAuth` to `__all__`, the own names and `OWN_AUTH_NAMES`.

- [ ] **Step 4: The row**

AUTH-6 loses its *(proposed)*.

- [ ] **Step 5: The checks**

Run: `ruff check . && ruff format --check . && pytest`, then the spec check.
Expected: all pass; nothing new.

---

### Task 5: `principal()` and `Inject[Principal]` in a live call

**Files:**
- Modify: `kubed/mcp/auth.py`, `kubed/mcp/_signin.py`, `kubed/mcp/inject.py`
- Modify: `tests/test_auth.py`, `tests/test_facade.py`
- Modify: `docs/superpowers/specs/auth.md` (AUTH-11), `facade.md` (FAC-2's row, FAC-16)

**Interfaces:**
- Consumes: `record`, `ANONYMOUS`, `_Signed` from Task 4; `_locate` in `inject.py`; `SERVING`.
- Produces:

```python
# kubed/mcp/auth.py
def principal() -> Principal | None: ...   # imports _signin and returns _signin.current()

# kubed/mcp/_signin.py
NO_SIGN_IN: str                            # decision H's message
def current() -> Principal | None: ...     # decisions E and F, live request and stdio cases
async def injected() -> Principal: ...     # current(), or LookupError when None

# kubed/mcp/inject.py
_AMBIENT: dict[str, str]  # {"kubed.mcp.auth.Principal": "kubed.mcp._signin:injected"}
```

The worker branch of `current()` (a snapshot's headers) is Task 7's; here, no live request means
the anonymous principal.

**Seams:** `Inject[Principal]` in a tool, a resource template and a prompt, called through
`Client(mcp.server)` and over HTTP (`over_http` in `tests/gateway_server.py`, with
`headers={"Authorization": "Bearer s3cret"}`); `principal()` in a `public=True` `mcp.route`
handler and a `custom_route` handler, requested with `httpx` against `asgi_server(mcp.server)`.
Tests catch the wrong principal for a kind of request, the anonymous admin on an open route, a
server that leaks its record to another, and the wrong error with no sign-in.

- [ ] **Step 1: The tests**

- `test_a_tool_a_template_and_a_prompt_get_the_anonymous_principal_in_memory`: each returns
  `who.subject`; all three are `"anonymous"`, with `AUTH_TOKEN` set and without.
- `test_over_http_the_token_is_the_admin`: a tool over HTTP with the bearer returns
  `{"kind": "token", "subject": "admin", "admin": True}`.
- `test_over_http_with_nothing_set_the_caller_is_anonymous`: the same tool, `environ={}`, no
  bearer, returns kind `anonymous`.
- `test_an_open_route_gets_the_bearers_principal_or_none`: with the token set, a `public=True`
  route returning `{"who": None if (p := principal()) is None else p.subject}` gives `"admin"`
  with the bearer, `None` without one and `None` with a wrong one; a `custom_route` handler alike.
- `test_with_nothing_set_an_open_route_is_anonymous`: the same route, `environ={}`: `"anonymous"`.
- `test_a_server_without_sign_in_has_no_principal`: on `QuickMCP("t", environ={})`, a tool with
  `Inject[Principal]` fails with a tool error naming `TokenAuth()` and `OidcAuth()`, and a route
  calling `principal()` sees `LookupError` with the same text (caught in the handler, returned as
  its body).
- `test_two_servers_keep_their_own_sign_in`: one server with `TokenAuth` and one without, in one
  process: the plain one's route still sees the `LookupError`; the other's sees `"admin"`.
- `test_principal_outside_any_request_is_a_runtime_error`: `principal()` at test level raises
  `RuntimeError`.
- `test_a_server_cannot_override_the_principal`: `mcp.singleton(Principal, lambda:
  Principal("oidc", "x"))` changes nothing a tool's `Inject[Principal]` gets.
- Add `"principal"` to `OWN_AUTH_NAMES`.

- [ ] **Step 2: Run them**

Run: `pytest tests/test_auth.py -v`
Expected: the new tests FAIL.

- [ ] **Step 3: Implement**

`current()` as decisions E and F say. `lookup()`'s resolver looks its key up in `_AMBIENT` by
`f"{key.__module__}.{key.__qualname__}"` and awaits the named function, imported by `importlib`
on first use, before `_locate()`. Add `principal` to `__all__` and the own names.

- [ ] **Step 4: The rows**

AUTH-11 loses its *(proposed)*, and its "or on stdio" becomes "or off HTTP (on stdio, or through an
in-memory client)", as the epic's agent asked on 2026-12-26, so the row says what the tests check.
In FAC-2's `kubed.mcp.auth` row, the *(proposed)* moves to stand
before `OidcAuth` and `OidcSettings` alone:
"`TokenAuth`, `AuthSettings`, `Principal`, `principal`, and *(proposed)* `OidcAuth`,
`OidcSettings`". FAC-16 loses its *(proposed)*, and its Mismatch line becomes
"Mismatch: the code has no `OidcAuth` or `OidcSettings` yet."

- [ ] **Step 5: The checks**

Run: `ruff check . && ruff format --check . && pytest`, then the spec check.
Expected: all pass; nothing new.

---

### Task 6: The route check

**Files:**
- Modify: `kubed/mcp/openapi.py` (`_declare`, ~lines 99-140), `kubed/mcp/_signin.py`
- Create: `tests/test_auth_routes.py`
- Modify: `docs/superpowers/specs/auth.md` (AUTH-13), `openapi.md` (OAS-9)

**Interfaces:**
- Consumes: `record` from Task 4.
- Produces: `_signin.refused(mcp: QuickMCP, request: Request) -> Response | None`: None when the
  route may run; the `401` of AUTH-13 when the record has a kind set and `scope["user"]` isn't
  authenticated. `_declare` serves `checked`, a `functools.wraps` wrapper of `fn` that calls
  `refused` first unless `public=True`, imports `_signin` in its body, and records `fn` in
  `_Route` as now.

**Seams:** HTTP requests with `httpx` against `asgi_server(mcp.server)`, and the OpenAPI document
through `/openapi.json`. Tests catch a route that lets the wrong bearer in, a public route that
refuses, a refusal that says why, and a document changed by the wrapper.

- [ ] **Step 1: The tests**

With `AUTH_TOKEN=s3cret` unless a test says otherwise:
- `test_a_declared_route_refuses_a_missing_or_wrong_bearer`, parametrized over no header,
  `Bearer nope`, `Basic s3cret` and `Bearer s3cret☃` (sent as UTF-8 bytes): status `401`,
  `WWW-Authenticate` is `Bearer`, body `{"error": "unauthorized", "detail": None}`, and the
  handler didn't run.
- `test_a_declared_route_lets_the_token_in`, over `Bearer s3cret` and `bearer s3cret`: `200`.
- `test_a_route_left_out_of_the_document_is_checked`: `include_in_schema=False`: `401` without
  the bearer.
- `test_open_routes_stay_open`: a `public=True` route, `/health`, `/ready`, `/openapi.json`,
  `/openapi.yaml`, `/config.schema.json` and a `custom_route` route answer without a bearer with what they answer when nothing is set.
- `test_with_nothing_set_no_route_is_checked`: `environ={}`: the plain declared route gives `200`
  with no bearer.
- `test_a_mounted_app_is_checked_and_knows_its_caller`: `Mount("/api",
  app=mcp.server.http_app())` in a Starlette app: `/api/<route>` gives `401` without the bearer
  and the handler's `principal().subject == "admin"` with it.
- `test_the_document_is_the_same_with_the_check`: `/openapi.json`'s `paths` for a declared route
  are equal on a server with `TokenAuth` and one without, but for `security`, and the operation's
  `operationId` comes from the handler's name.

- [ ] **Step 2: Run them**

Run: `pytest tests/test_auth_routes.py -v`
Expected: the refusal tests FAIL with `200`.

- [ ] **Step 3: Implement `refused` and the wrapper**

The `401` is a Starlette `JSONResponse`. The wrapper passes the `mcp` that `_declare` already
has.

- [ ] **Step 4: The rows**

AUTH-13 loses its *(proposed)*. In OAS-9, "*(proposed)* Sign-in enforces it" becomes "Sign-in
enforces it".

- [ ] **Step 5: The checks**

Run: `ruff check . && ruff format --check . && pytest tests/test_openapi.py tests/test_routes.py
tests/test_auth_routes.py -v`, then `pytest` and the spec check.
Expected: all pass; nothing new.

---

### Task 7: The principal in a task's worker

**Files:**
- Create: `kubed/mcp/_carry.py` (`_Carry`, moved from `kubed/mcp/tasks.py:251-300`)
- Modify: `kubed/mcp/tasks.py`, `kubed/mcp/_signin.py`
- Create: `tests/test_auth_tasks.py`
- Modify: `tests/test_tasks.py`, `docs/superpowers/specs/auth.md` (AUTH-12), `tasks.md` (TSK-6)

**Interfaces:**
- Consumes: `current()`, `join` and `record` from Tasks 4 and 5.
- Produces:

```python
# kubed/mcp/_carry.py
SIGNED_IN = "x-kubed-principal"
class _Carry(Middleware):
    def __init__(self, carry: Callable[[Request], Mapping[str, str | None]],
                 *, own: bool = False) -> None: ...   # own=False refuses SIGNED_IN

# kubed/mcp/_signin.py
def encode(principal: Principal) -> str: ...          # decision I
def decode(value: str) -> Principal | None: ...       # None for anything that doesn't decode
```

`join` adds `_Carry(lambda request: {SIGNED_IN: encode or None of current()}, own=True)` once per
record. `current()` gains the worker branch of decision F: the snapshot's headers, then `decode` of
`SIGNED_IN`, or None.

**Seams:** a `task=True` tool with `Inject[Principal]`, started with `call_tool_task` over
`over_http` (as `tests/test_tasks.py`'s carry tests do) and through `Client(mcp.server)`;
`principal()` in a `work` function; `TasksComponent(carry=...)` over HTTP. Tests catch a worker
with the wrong or a forged principal, a worker that falls back to the anonymous admin, and a
server's carry that writes the sign-in name.

- [ ] **Step 1: The tests, in `tests/test_auth_tasks.py`**

Each server has `TasksComponent()` and `TokenAuth()`:
- `test_a_worker_has_the_tokens_principal`: with the bearer, the task's result is kind `token`,
  subject `admin`.
- `test_a_worker_over_http_with_nothing_set_is_anonymous`: `environ={}`, no bearer: kind
  `anonymous`.
- `test_a_client_cannot_send_the_principal`: the client sends `x-kubed-principal` holding
  `encode(Principal("oidc", "mallory"))`; with nothing set the worker sees `anonymous`, and with
  the bearer it sees `admin`.
- `test_a_worker_whose_request_carried_no_principal_has_none`: the server adds, after its
  components, a middleware whose `on_call_tool` drops `x-kubed-principal` from
  `get_http_request().scope["headers"]` and pops the request's `_headers` cache. The task's
  `principal()` is None, and a task that takes `Inject[Principal]` fails.
- `test_a_worker_off_http_is_anonymous`: through `Client(mcp.server)` with `AUTH_TOKEN` set, the
  task's principal is kind `anonymous` (AUTH-12's stdio case).
- `test_a_work_function_has_no_principal`: a `work` function enqueued from a tool records
  `principal()`, which is None.

In `tests/test_tasks.py`, beside the carry tests:
- `test_a_carry_that_returns_the_sign_in_name_fails_the_call`: `carry=lambda r:
  {"X-Kubed-Principal": "x"}`: the call fails with `INTERNAL_ERROR` and `the request's carried
  values failed`, and `kubed.mcp.tasks` logs `tasks: carry raised` with the tool's name at
  `ERROR`.

- [ ] **Step 2: Run them**

Run: `pytest tests/test_auth_tasks.py tests/test_tasks.py -v`
Expected: the new tests FAIL.

- [ ] **Step 3: Implement**

Move `_Carry` with its logger lines unchanged (still `kubed.mcp.tasks`'s `tasks: carry raised`).
`_write` treats `SIGNED_IN` among a non-own carry's names as a fault.

- [ ] **Step 4: The rows**

AUTH-12 loses its *(proposed)*, and so does TSK-6's last sentence. AUTH-12's "On stdio nothing is
carried" becomes "Off HTTP (on stdio, or through an in-memory client) nothing is carried", and its
"every call there" stays, as the epic's agent asked on 2026-12-26.

- [ ] **Step 5: The checks**

Run: `ruff check . && ruff format --check . && pytest`, then the spec check.
Expected: all pass; nothing new.

---

### Task 8: The start line, and no secret anywhere

**Files:**
- Modify: `kubed/mcp/auth.py` (`TokenAuth.start`), `kubed/mcp/_signin.py`, `kubed/mcp/app.py`
  (the `http_app` wrapper, ~line 547)
- Modify: `tests/test_auth.py`
- Modify: `docs/superpowers/specs/auth.md` (AUTH-14, AUTH-15)

**Interfaces:**
- Consumes: `record` from Task 4.
- Produces: `QuickMCP._over_http: bool`, False until the `http_app` wrapper runs (decision J);
  `_signin.started(mcp: QuickMCP, component: Component) -> None`, which logs the line when
  `component` is the record's first. `TokenAuth` keeps the `mcp` its `register` was given, for
  `start`.

**Seams:** the lifespan, entered by `Client(mcp.server)` (stdio) and by `asgi_server(mcp.server)`
(HTTP), read with `caplog` on `kubed.mcp.auth` and the config's boot logger; and every output a
whole HTTP session makes. Tests catch a wrong or missing line, a line where there should be none,
and a secret in any output.

- [ ] **Step 1: The tests**

- `test_the_start_line_says_which_sign_in_is_on`, parametrized:
  `AUTH_TOKEN` set over HTTP gives `auth: token`; nothing set over HTTP gives
  `auth: none, every caller is admin`; either through `Client(mcp.server)` gives
  `auth: none on stdio`. Exactly one record on `kubed.mcp.auth` at `INFO`, after the boot line.
- `test_a_server_without_sign_in_logs_no_auth_line`: no record on `kubed.mcp.auth`.
- `test_no_secret_in_any_output`: with `AUTH_TOKEN=s3cret` and `caplog` at `DEBUG` for every
  logger, one session over HTTP that calls a tool with the bearer, requests a declared route
  without it and with `Bearer wrong-s3cret`, runs a task, and reads `/health` and `/ready`.
  `"s3cret"` appears in no log record, no response body or header, `repr(mcp.auth)` or
  `repr(mcp.config)`. The `/health` and `/ready` bodies have no `auth` key. A second server, built
  with `config={"auth": {"token": "s3cret"}}` alone (CFG-18 refuses `environ=` beside `config=`),
  has no `s3cret` in its boot line or `repr(mcp.config)`.

- [ ] **Step 2: Run them**

Run: `pytest tests/test_auth.py -k "start_line or secret or auth_line" -v`
Expected: the start-line tests FAIL; the secret test may already pass.

- [ ] **Step 3: Implement**

`TokenAuth.start(section)` calls `_signin.started(self._mcp, self)`. The line lists the record's
set kinds joined by `, `, or the none line.

- [ ] **Step 4: The rows**

AUTH-14 loses its *(proposed)* and gains "Mismatch: the code logs no refused JWT yet (AUTH-7)."
AUTH-15 loses its *(proposed)* and gains "Mismatch: the code has no `oidc` line yet."

- [ ] **Step 5: The checks**

Run: `ruff check . && ruff format --check . && pytest`, then the spec check.
Expected: all pass; nothing new.

---

### Task 9: Who gets in, end to end

**Files:**
- Create: `tests/test_auth_http.py`, `tests/auth_server.py` (a stdio server for the subprocess test)
- Modify: `docs/superpowers/specs/auth.md` (AUTH-1, AUTH-2, AUTH-5)

**Interfaces:**
- Consumes: everything above. Produces nothing later tasks read.

**Seams:** a real client against a real server: `over_http` and `httpx` against `asgi_server`,
and FastMCP's `Client` over `PythonStdioTransport` to `tests/auth_server.py`. This is the issue's
"Done when" table; it repeats no seam-level case from Tasks 4 to 8.

- [ ] **Step 1: The tests**

- `test_who_gets_in`, parametrized over AUTH-5's two built rows × (`/mcp` tool call, declared
  route, public route) × (no bearer, the token, a wrong bearer): the outcome the table gives,
  a `401` on `/mcp` and on the declared route wherever the bearer doesn't get in.
- `test_on_stdio_nothing_is_checked`: `auth_server.py` run with `AUTH_TOKEN=s3cret` over stdio:
  a tool with `Inject[Principal]` answers `anonymous`, with no bearer sent.
- `test_a_server_with_neither_component_is_unchanged`: `QuickMCP("t", environ={})`:
  `mcp.auth is None`, a declared route answers without a bearer, `/config.schema.json` has no
  `auth` property, and `/openapi.json` has no `securitySchemes`.

- [ ] **Step 2: Run them**

Run: `pytest tests/test_auth_http.py -v`
Expected: PASS. A failure here is a bug in Tasks 4 to 8: fix it there, in this turn.

- [ ] **Step 3: The rows**

AUTH-1 loses its *(proposed)*. AUTH-2 loses its *(proposed)* and gains "Mismatch: the code has no
`OidcAuth` or `oidc` section yet (AUTH-4)." AUTH-5 loses its *(proposed)*, its "On stdio nothing
is checked" becomes "Off HTTP (on stdio, or through an in-memory client) nothing is checked", as the
epic's agent asked on 2026-12-26, and it gains "Mismatch: the code has no `oidc` sign-in yet: the
`oidc` and both rows, and `MultiAuth`, are not built (AUTH-7)." AUTH-15's start line keeps "on
stdio": an in-memory client is not a transport a server runs on.

- [ ] **Step 4: The checks**

Run: `ruff check . && ruff format --check . && pytest`, then the spec check.
Expected: all pass; nothing new.

---

### Task 10: The guide, the changelog and the record

**Files:**
- Create: `docs/Signing-In.md`
- Modify: `docs/_Sidebar.md`, `docs/superpowers/specs/auth.md` (the area's opening note),
  `docs/superpowers/plans/2026-12-26-server-token.md` (History), `docs/superpowers/plans/README.md`
- Modify: `CHANGELOG.md`

**Interfaces:** none. Prose only.

**Seams:** none. The spec check covers the links; no test is added.

- [ ] **Step 1: The guide**

`Signing-In.md`, in the voice of `Configuring-a-Server.md`: a server adds `TokenAuth()` and
sets `AUTH_TOKEN`; a client sends `Authorization: Bearer`; a tool takes `Inject[Principal]` and a
route calls `principal()`; routes are checked unless `public=True`; on stdio and with nothing set
everybody is the anonymous admin; a gateway in front must pass the bearer on (agentgateway keeps
it only with `backend.auth.passthrough` in the route's policy). It cites AUTH IDs and copies no
row. It is built for a second component: its `TokenAuth` part is a section of its own under a
heading `## The server token`, so #264 adds `## JWTs from an OIDC issuer` beside it. In
`_Sidebar.md`, `- [Signing in](Signing-In)` goes under **Do a task**, after *Configuring a
server*.

- [ ] **Step 2: The area's note**

`*(proposed: nothing in this area is built yet)*` becomes
`*(proposed in part: OIDC sign-in, `OidcAuth` and `OidcSettings`, is not built; see each row's
Mismatch.)*`

- [ ] **Step 3: The changelog**

Under `[Unreleased]`, `### Added`:
`- Sign a server in with one token: add \`TokenAuth()\`, set \`AUTH_TOKEN\`, and ask who is calling with \`Inject[Principal]\` or \`principal()\`.`

- [ ] **Step 4: The plan's record**

This plan's History ends with "Built in #<this PR> (into issue-261); not released yet." in place
of "*(proposed)*; not built." Its line in the plans README changes the same way.

- [ ] **Step 5: The checks**

Run: the spec check, then `ruff check . && ruff format --check . && pytest`.
Expected: nothing new; all pass. Commit `docs/` on the wiki branch `issue-258` and push it, as the
Global Constraints say.
