# Signing in

A server can decide who gets in, and every tool, route and background task can ask who is calling.
You add a sign-in component, set what it needs, and read the caller as a `Principal`. Your code
never reads a header or a token. The exact rules are the [auth](auth) spec area.

A server with no sign-in component is as it was: it checks nobody, and has no `auth` or `oidc`
section.

## The server token

One shared token makes its holder the admin. Add `TokenAuth()` to the server's components:

```python
from kubed.mcp import Cli, QuickMCP
from kubed.mcp.auth import TokenAuth


def build(loaded) -> QuickMCP:
    return QuickMCP("weather", loaded=loaded)


cli = Cli("weather", build=build, components=[TokenAuth()])

if __name__ == "__main__":
    raise SystemExit(cli())
```

Then set the token, in the env or with a flag (AUTH-3):

```sh
AUTH_TOKEN=not-a-real-token python server.py serve
python server.py serve --auth-token not-a-real-token
```

A client sends it as a bearer (AUTH-6):

```sh
curl -H "Authorization: Bearer not-a-real-token" http://127.0.0.1:8000/mcp
```

- A request to `/mcp` whose bearer is not the token is refused with `401`, and is never told why
  (AUTH-5, AUTH-6).
- A blank `AUTH_TOKEN` leaves the token unset, so the server lets everybody in (see below). An empty
  token given in code is an error at load (AUTH-3).
- The token is read once, when the server is built: a new one takes a restart (AUTH-5).
- The token is never in a log line, an error or a repr (AUTH-14).
- `TokenAuth` sets `mcp.auth`. With a token set, a server whose `mcp.auth` something else set fails
  when it is built, with a `ValueError` naming `TokenAuth` and the other provider (AUTH-5).

## JWTs from an OIDC issuer

A server behind a gateway can let in the JWTs an OIDC issuer such as Keycloak signs, and know each
person by the JWT. Add `OidcAuth()` to the server's components, as `TokenAuth()` above, and set the
issuer, the audience a JWT must hold, and where the issuer publishes its keys (AUTH-4):

```sh
OIDC_ISSUER=https://id.example.com/realms/example \
OIDC_AUDIENCE=https://mcp.example.com \
OIDC_JWKS_URI=https://id.example.com/realms/example/protocol/openid-connect/certs \
python server.py serve
```

- The three are set together or not at all. Setting one or two is an error at load that names the
  missing ones, so the server doesn't start (AUTH-4).
- `OIDC_ROLES=mcp,ops` lets in only a JWT that holds one of those roles. The roles are read from
  the claim `OIDC_ROLES_CLAIM` names, `roles` by default, and a dotted path such as
  `realm_access.roles` walks into objects (AUTH-8).
- What a JWT must hold to get in is AUTH-7. A JWT refused by one of its checks logs one line with
  its `sub` and the reason, and nothing else (AUTH-14).
- The keys are fetched on the first JWT and kept, and fetched again at most once a minute, so a
  rotated key gets in within a minute, and an issuer that's down refuses the JWT rather than
  failing the request (AUTH-9).
- The caller is `kind="oidc"`, with the JWT's `sub` as its subject, its `preferred_username` and its
  roles, and is never the admin (AUTH-10).

Add both components to take the token and JWTs. The token is tried first, whichever you add first
(AUTH-5):

```python
from kubed.mcp.auth import OidcAuth, TokenAuth

cli = Cli("weather", build=build, components=[TokenAuth(), OidcAuth()])
```

A server extends `oidc` by subclassing `OidcSettings` and registering it for `oidc`, as it would
`AuthSettings` (AUTH-2).

## Asking who is calling

A caller is a `Principal`: its `kind`, its `subject`, its `username` and `roles`, and `admin`. With
the token, the caller is `kind="token"`, subject `admin`; with a JWT, `kind="oidc"` (AUTH-10). A tool names it like any injected value, and the client
never sees that parameter:

```python
from kubed.mcp import Inject
from kubed.mcp.auth import Principal


@mcp.tool
def whoami(who: Inject[Principal]) -> str:
    """The caller's subject."""
    return who.subject
```

A route's handler, a resource or a tool can call `principal()` instead:

```python
from starlette.responses import JSONResponse

from kubed.mcp.auth import principal


@mcp.route("GET", "/whoami")
async def whoami_route(request) -> JSONResponse:
    found = principal()
    return JSONResponse({"subject": found.subject if found else None})
```

A `task=True` tool's worker gets the caller that started it, even when its JWT expired while the
task waited (AUTH-12). A `work` function runs
for no caller, so its `principal()` is `None`. The snapshot a task keeps holds the caller's token,
so a server that runs tasks on Redis should set `TasksComponent(encryption_key=...)` (TSK-13).

A server with no sign-in component has no `Principal` to inject, and `principal()` raises a
`LookupError` that tells you to add `TokenAuth()` or `OidcAuth()` (AUTH-11).

## Which routes are checked

With a token or `oidc` set, a route declared with `mcp.route`, and a WebSocket served with
`mcp.websocket_route`, are checked as `/mcp` is: a bearer that doesn't get in is refused with `401`
before the handler runs (AUTH-13), and for a WebSocket that check is made at its handshake. A refused
handshake gets the same `401`, or, on an ASGI server that can't send one, a socket closed before it
opens, which the client sees as `403`. In the WebSocket's endpoint, `principal()` gives the caller as
in a route (AUTH-16). These are not checked:

- a route or a WebSocket declared with `public=True`;
- the probes (`/started`, `/health`, `/ready`) and the OpenAPI document's own routes;
- a route served with `mcp.custom_route`, which is FastMCP's own.

While anything is set, `principal()` in a public route or WebSocket is `None` unless the bearer gets
in, so an open one never hands out the anonymous admin (AUTH-11).

`public=True` says that the route or WebSocket checks its callers itself. A browser, for one, can't
put a header on a WebSocket's handshake. A server can hand it an address that carries a signed value
good for one use, and serve that WebSocket open; its endpoint checks the value before it accepts:

```python
mcp.websocket_route("/live/{name}", live, name="live", public=True)
```

## Nothing set, and stdio

With a sign-in component added and nothing set, over HTTP every caller gets in as the anonymous admin:
subject `anonymous`, `admin` true. On stdio, and through an in-memory client, nothing is checked
whatever is set, and every call is that same anonymous caller (AUTH-5, AUTH-10, AUTH-11). A tool
that reads its caller works the same when you run it locally.

## A gateway in front

The server checks the bearer itself, the token or the JWT, so a gateway has to pass it on. agentgateway drops the
`Authorization` header unless the route's policy has `backend.auth.passthrough`. Without it the
server sees no bearer and answers `401` to a client that sent the right one.

## What the log says

At start, one line on the `kubed.mcp.auth` logger says which kinds of sign-in are on, and nothing
more (AUTH-15):

```text
auth: token
```

With `oidc` set it reads `auth: oidc`, and with both `auth: token, oidc`. With a component added and
nothing set it reads `auth: none, every caller is admin`, and on stdio `auth: none on stdio`. An
operator reads it to confirm the token or the issuer was picked up.

---

See also: [Configuring a server](Configuring-a-Server) · [HTTP surface guide](HTTP-Surface-Guide) ·
[auth](auth)
