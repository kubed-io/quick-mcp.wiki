# Sign-in checks `mcp.websocket_route`, the plan of #269

> **History.** Written on 2026-12-26 on `issue-269`, from the spec the epic's agent approved on
> #269 (AUTH-16, APP-13's `public`) and the epic's decision 18. Checked against the code on
> `issue-261` at `32a01d4`, after #264 merged, with Starlette 1.11.2, uvicorn 0.58.0, websockets
> 17.4 and FastMCP 4.2.11. Built on `issue-269`; not released yet. It finishes no draft spec: the
> rows it builds are already in the living spec, [auth](../specs/auth.md) (AUTH-16) and
> [app](../specs/app.md) (APP-13). The epic's order and decisions are in
> [the epic's plan](2026-12-26-sign-in.md).
>
> **For agentic workers:** one task is one build turn and one commit, made for you after the turn.
> Read each row before the task that builds it, and cite its ID rather than restate it. Write tests
> only at the seams each task names. The tasks are small enough to build without subagents.

**Goal:** AUTH-16 and APP-13's `public` are true of the code.

**Architecture:** `websocket_route` passes Starlette's own `middleware=` to the `WebSocketRoute` it
builds: one ASGI class, `_signin.Handshake`, on every WebSocket, public or not. When the route isn't
public, `Handshake` asks `_signin.refused`, the same decision a declared route takes (AUTH-13,
decision 17 included). It sends the refusal as a denial response, or closes the socket unaccepted.
When the endpoint runs, `Handshake` puts the WebSocket in a private context variable, which
`_signin._live_request()` falls back to when FastMCP has no HTTP request. That is how `principal()`
finds the caller in the endpoint.

**Tech stack:** Python 3.11 to 3.15; Starlette's `WebSocketRoute(middleware=…)`, `WebSocket` and
`TestClient`; FastMCP's auth middleware; `uvicorn.Server`; the `websockets` client, which
FastMCP's server extra brings; pytest with pytest-asyncio; ruff.

**Spec:** [auth](../specs/auth.md) and [app](../specs/app.md), in the wiki at `docs/superpowers/specs/`.

## Decisions

1. **The check is Starlette route middleware, not a wrapped endpoint.** `WebSocketRoute`'s
   `middleware=` runs around the route's own app, whether the endpoint is a function (which Starlette
   wraps in `websocket_session`) or a `WebSocketEndpoint` class. So one path serves both, and nothing
   touches a private attribute of the route.
2. **One decision of who gets in.** `Handshake` calls `refused(mcp, websocket)` and never reads
   `scope["user"]` itself. `refused`'s parameter is widened from `Request` to Starlette's
   `HTTPConnection`, which both `Request` and `WebSocket` are. Its body reads only `.scope`, so
   nothing else changes.
3. **Denial or close, by the extension.** When `scope["extensions"]` holds
   `"websocket.http.response"`, `Handshake` sends `refused`'s response with
   `WebSocket.send_denial_response`. Otherwise it closes with `WebSocket.close()` before any accept.
   Starlette's `TestClient` and uvicorn's default WebSocket implementation (`websockets-sansio`,
   which `auto` picks) offer the extension. Uvicorn's `websockets` and `wsproto` implementations
   don't. The `403` a client then sees is the ASGI server's answer to a close before accept, as
   the ASGI spec has it, so task 3 tests our half through a raw ASGI call: the close, and no
   accept.
4. **`principal()` in an endpoint comes from a private context variable**, `_signin._SOCKET:
   ContextVar[HTTPConnection | None]`. `Handshake` sets it around the endpoint's run and resets it
   in `finally`. `_live_request()` returns FastMCP's HTTP request when there is one, and otherwise
   `_SOCKET.get()`, which is None everywhere else. `current()` already reads only the scope's
   `app` and `user` and the server's `auth`, so AUTH-11's answers carry over to the endpoint
   unchanged. FastMCP's auth middleware is Starlette's `AuthenticationMiddleware`, which sets
   `scope["user"]` and `scope["auth"]` on `websocket` scopes too.
5. **`public` is keyword-only, after `name`, and defaults to `False`** (APP-13). An existing call
   keeps working, and is checked once its server sets something (decision 18).
6. **`app.py` imports `_signin` inside `websocket_route`**, as `openapi._checked` does, since
   `_signin` imports `openapi`'s `Error`.
7. **No workflow change, and no new dependency.** No task touches `.github/`. `fastmcp` requires
   `fastmcp-slim[client,server]`, whose `server` extra brings `uvicorn` and `websockets`, so task
   7's server and client come with the package's own dependency.
8. **The handshake's `Authorization` line is masked in the log.** At DEBUG the `websockets`
   library writes each header of a handshake on the logger uvicorn hands it, `uvicorn.error`, so a
   bearer on a handshake would reach the log (AUTH-14). `kubed.mcp.logs` puts a filter on
   `uvicorn.error` from import, as LOG-8's masks are: it writes that line's value `***` and drops
   no record. Task 7 found it, and builds it.

## Global constraints

- Python 3.11 to 3.15; FastMCP `>=4.2.8,<5`.
- Neutral names in code, tests and the guide: paths such as `/live/{name}`, the token `s3cret`, and
  #264's `Issuer` subjects. No caller's own concepts.
- A refusal says nothing beyond AUTH-13's body (decision 9). The token never appears in a log line,
  an error or a repr (AUTH-14).
- `mcp.custom_route` stays unchecked (APP-4, AUTH-13). `kubed/` gets no `__init__.py`.
- Tests take an in-process `TestClient`, or a real `uvicorn.Server` that binds port 0 itself and
  reads back the port it got from its socket. Never pick a free port first and bind it after, as
  FastMCP's `run_server_async` does, and never use a fixed port: CI runs four workers, file by file,
  in shuffled order.
- All the new tests go in one new file, `tests/test_auth_websockets.py`. Task 7's test runs a real
  server and may go in a file of its own.
- Each task's checks, from the repository root, with a venv made as CONTRIBUTING says:
  - `.venv/bin/pytest -n 4 --dist loadfile` passes;
  - `.venv/bin/ruff check .` and `.venv/bin/ruff format --check .` pass;
  - when it touches `docs/superpowers/`: `python3 <model-docs>/scripts/check.py docs/superpowers/specs
    --cite docs/superpowers/plans/2026-12-26-websocket-sign-in.md` prints `ok`, or nothing beyond
    the base's lines. On `issue-261` at `32a01d4` the base fails with 44 lines, all `PLUG-n is cited
    but defined nowhere`, and none of them in `auth.md`, `app.md` or this plan. `<model-docs>` is
    the [model-docs](skill://ultrapowers/model-docs/SKILL.md) skill's folder.

## Review focus

These are the inputs a person meets first that no row's own test would catch. Each has its test in
the task named.

1. **A browser on a real server.** A real uvicorn server, reached by a real WebSocket client with
   no header, answers `401` and doesn't hang. Task 7.
2. **A bearer that gets in but lacks the provider's `required_scopes`** is refused at the
   handshake, as on a route. Task 6.
3. **A wrong bearer on a public WebSocket** is still accepted, and `principal()` is None, never the
   anonymous admin. Task 4.
4. **A path with parameters and a name** (`/live/{name}`, `name="live"`) still reaches the
   endpoint with its parameter, and `url_path_for` still resolves, behind the middleware. Task 1.
5. **The token's text, in no log record at DEBUG on any logger**, across a refused handshake and
   an accepted one. Task 7.

---

### Task 1: `public`, and `principal()` in an endpoint

**Files:**
- Modify: `kubed/mcp/app.py` (`websocket_route`), `kubed/mcp/_signin.py`
- Test: `tests/test_auth_websockets.py` (new)

**Interfaces:**
- Produces: `QuickMCP.websocket_route(self, path: str, endpoint: Callable[..., Any], *, name: str
  | None = None, public: bool = False) -> None`. `_signin.Handshake(app: ASGIApp, mcp: QuickMCP,
  public: bool)`, an ASGI class. `_signin._SOCKET`. `_live_request() -> HTTPConnection | None`.
- The test file's helper for later tasks: `_server(environ: dict[str, str] | None = None, *,
  public: bool = False, endpoint=None) -> tuple[QuickMCP, list[str]]`. It builds a server with
  `TokenAuth()` and `AUTH_TOKEN=s3cret` unless `environ` is given, serves `endpoint` (by default
  `_who`) at `/live/{name}` with `name="live"`, and returns the server and the names its endpoint
  ran for. `_who` accepts the socket, sends `{"who": subject or None, "name": path parameter}` and
  closes.

**Seams:** `mcp.websocket_route`, served by `TestClient(mcp.server.http_app())`. `principal()` is
read inside the endpoint and reported over the socket. These tests catch the endpoint not finding its
caller, and the middleware breaking a path parameter or a route name.

- [ ] **Step 1:** nothing set, parametrized over `TokenAuth()` and `OidcAuth()` with
  `environ={}`: a handshake with no header gets in. The endpoint reports
  `{"who": "anonymous", "name": "a"}`, and `app.url_path_for("live", name="a") == "/live/a"`.
- [ ] **Step 2:** a server built as `QuickMCP("t")`, with no sign-in component, serves its own
  endpoint, which calls `principal()`, catches the `LookupError` and sends its text over the
  socket. The text names `TokenAuth` and `OidcAuth` (AUTH-11).
- [ ] **Step 3:** build decisions 1, 4, 5 and 6. `Handshake` checks nothing yet. `websocket_route`'s
  docstring gains `public`, and `_live_request`'s says it falls back to the WebSocket being served.
  Run the checks. `tests/test_app.py`'s `test_a_websocket_route_is_served_over_http` must still
  pass as it is.

### Task 2: the check at the handshake

**Files:**
- Modify: `kubed/mcp/_signin.py` (`Handshake`, and `refused`'s parameter type)
- Test: `tests/test_auth_websockets.py`

**Interfaces:**
- Consumes: task 1's `Handshake` and `_server`.
- Produces: `refused(mcp: QuickMCP, request: HTTPConnection) -> Response | None` (decision 2).

**Seams:** `mcp.websocket_route` through `TestClient`. A refusal is caught as Starlette's
`WebSocketDenialResponse`, which is an `httpx2.Response`. These tests catch an endpoint that runs for
a caller who didn't get in, and a refusal that doesn't match AUTH-13's.

- [ ] **Step 1:** a test parametrized like `test_auth_routes`' first one, with no header,
  `Bearer nope` and `Basic s3cret` (AUTH-16). `client.websocket_connect("/live/a", headers=…)`
  raises `WebSocketDenialResponse` with `status_code == 401`,
  `headers["www-authenticate"] == "Bearer"` and `json() == {"error": "unauthorized",
  "detail": None}`. The endpoint never ran: `ran == []`.
- [ ] **Step 2:** `Authorization: Bearer s3cret` gets in, and the endpoint reports
  `{"who": "admin", …}`.
- [ ] **Step 3:** build the denial half of decision 3, and decision 2. `refused`'s docstring says
  it serves a checked WebSocket's handshake too. Run the checks.

### Task 3: closed unaccepted without the extension

**Files:**
- Modify: `kubed/mcp/_signin.py` (`Handshake`)
- Test: `tests/test_auth_websockets.py`

**Seams:** the server's HTTP app as an ASGI callable, called with a `websocket` scope that offers
no `extensions`. `receive` yields `{"type": "websocket.connect"}`, and `send` records each message.
This test catches a server that would hang, raise, or accept the socket where the denial can't be
sent.

- [ ] **Step 1:** with the token set and no header, sending the handshake to `/live/a` records exactly one message,
  `websocket.close`, and no `websocket.accept`. `ran == []`, and no exception escapes (AUTH-16).
- [ ] **Step 2:** build the close half of decision 3, then run the checks.

### Task 4: `public=True`

**Files:**
- Test: `tests/test_auth_websockets.py`

**Seams:** `mcp.websocket_route(..., public=True)` through `TestClient`. These tests catch a public
WebSocket that refuses anyone, or that hands out the anonymous admin.

- [ ] **Step 1:** with the token set and `public=True`, run three handshakes, each of which gets
  in. With `Bearer s3cret` the endpoint reports `"who": "admin"`; with no header, `None`; and with
  `Bearer nope`, `None` (AUTH-16, AUTH-11).
- [ ] **Step 2:** tasks 1 and 2 already build this, so the tests should pass. If one fails, fix
  `Handshake` and say so. Run the checks.

### Task 5: a class endpoint

**Files:**
- Test: `tests/test_auth_websockets.py`

**Seams:** `mcp.websocket_route` with a Starlette `WebSocketEndpoint` subclass. Its `on_connect`
accepts and sends the caller from `principal()`. This test catches a check, or a caller, that holds
for function endpoints only (decision 1).

- [ ] **Step 1:** with the token set, a handshake with no header is refused with `401`, and the
  class's `on_connect` never runs. With `Bearer s3cret`, `on_connect` reports `"admin"`.
- [ ] **Step 2:** the tests should pass as built. Run the checks.

### Task 6: a JWT, and a provider's scopes

**Files:**
- Test: `tests/test_auth_websockets.py`

**Interfaces:**
- Consumes: #264's `tests/jwks.py`: `from jwks import Issuer, issuer_fixture  # noqa: F401`, the
  `issuer` fixture, `issuer.mint(...)`, `issuer.issuer`, `issuer.audience` and `issuer.jwks_uri`.

**Seams:** `mcp.websocket_route` through `TestClient`, on a server built as
`test_auth_oidc_http`'s `_server` builds one. These tests catch a WebSocket that takes a different
decision from a route for a JWT or for a provider's `required_scopes` (decision 17).

- [ ] **Step 1:** with `OidcAuth()` and `OIDC_ROLES=mcp`, a handshake with `Bearer
  {issuer.mint()}` gets in, and the endpoint reports subject `6b0f`.
  `issuer.mint(claims={"roles": ["viewer"]})` is refused with `401` (AUTH-16, AUTH-7).
- [ ] **Step 2:** a server built as `test_auth_routes`' `required_scopes` test builds one, with
  `MultiAuth(verifiers=[StaticTokenVerifier(tokens)], required_scopes=["read"])` and
  `TokenAuth()`. Bearer `a`, which lacks the scope, is refused with `401`. Bearer `b` gets in, and
  `principal()` is None (decision 16).
- [ ] **Step 3:** the tests should pass as built. Run the checks.

### Task 7: over a real server, and nothing told

**Files:**
- Modify: `kubed/mcp/logs.py` (decision 8)
- Test: `tests/test_auth_websockets.py`, or `tests/test_auth_websockets_server.py` if the real
  server's setup crowds the file

**Seams:**
- A `uvicorn.Server` on `mcp.server.http_app()` with `port=0` and `log_config=None`, its port read
  from `server.servers[0].sockets[0]`, reached with `websockets.asyncio.client.connect`. This test catches the denial failing on uvicorn's default
  implementation, the one a deployed server runs.
- The log, through `caplog` at DEBUG on the root logger, and the text of every exception raised.
  This test catches the token leaking (AUTH-14).

- [ ] **Step 1:** with the token set, connecting to `ws://…/live/a` with no header raises
  `websockets.exceptions.InvalidStatus`, whose `response.status_code == 401` and whose headers hold
  `WWW-Authenticate: Bearer`. With `additional_headers={"Authorization": "Bearer s3cret"}`, the
  connection gets in and receives `"admin"`.
- [ ] **Step 2:** with `caplog` at DEBUG, across a refused handshake with `Bearer nope-s3cret-x`
  and an accepted one with `Bearer s3cret` on the real server: neither `nope-s3cret-x` nor
  `s3cret` is in the `getMessage()` of any of the server's `caplog.records` (the test's own client
  logs its headers on `websockets.client`), nor in `str()` or `repr()` of the `InvalidStatus`
  raised. The same holds through `TestClient`, for `str()` and `repr()` of the
  `WebSocketDenialResponse` (AUTH-14).
- [ ] **Step 3:** build decision 8, which step 2's test found, then run the checks. A `TestClient`
  writes its handshake headers into the dict it is given, so each call gets a copy of a shared one.

### Task 8: the guide

**Files:**
- Modify: `docs/Signing-In.md` (the wiki), under *Which routes are checked*

**Seams:** none: no code changes. The checks cover it.

- [ ] **Step 1:** the section's opening sentence names a WebSocket served with
  `mcp.websocket_route` beside a route declared with `mcp.route`, checked at its handshake. The
  `mcp.websocket_route` bullet leaves the list of what isn't checked. One sentence says what a
  refused handshake gets, and that `principal()` in the endpoint is as on a route, linking
  AUTH-16.
- [ ] **Step 2:** add a paragraph on what `public=True` asks of a route or a WebSocket: it checks
  its callers itself. The example is a WebSocket whose address is signed and good for one use,
  for a client such as a browser that can't send a header on the handshake. Keep it neutral.
- [ ] **Step 3:** run the checks.

### Task 9: the last marks and the changelog

**Files:**
- Modify: `docs/superpowers/specs/auth.md`, `docs/superpowers/specs/app.md`, `CHANGELOG.md`

**Seams:** none: no code changes. The checks cover it.

- [ ] **Step 1:** take *(proposed)* off AUTH-16, and remove the area note at the top of `auth.md`,
  *(proposed in part: AUTH-16.)*. After that, nothing in the area is proposed.
- [ ] **Step 2:** take *(proposed)* off APP-13's `public` sentence. `grep -n "proposed"
  docs/superpowers/specs/auth.md docs/superpowers/specs/app.md` must show neither row.
- [ ] **Step 3:** add one line under `[Unreleased]`, such as "A server's WebSockets are checked
  at their handshake once sign-in is set; serve one with `public=True` to open it."
- [ ] **Step 4:** run the checks, the spec check included.
