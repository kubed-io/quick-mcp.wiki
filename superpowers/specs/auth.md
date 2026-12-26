# Auth

*(proposed in part: OIDC sign-in, `OidcAuth` and `OidcSettings`, is not built; see each row's
*(proposed)* or Mismatch.)*

Who is calling a server, and whether they get in. A server that wants sign-in adds one or both of
two components: `TokenAuth`, for one server token, and `OidcAuth`, for JWTs from an OIDC issuer.
What is set decides who gets in, and every call, route and background task can ask who its caller
is, as a `Principal`. A server never reads a header, a claim or a token itself. This area covers
`kubed.mcp.auth`'s own names: the two components, their sections, `Principal` and `principal()`.

## Use cases

- A server run locally, on stdio or with nothing set, lets everybody in, and its tools still get a
  caller: one anonymous admin.
- A script calls a server with the one server token and is the admin.
- A server behind a gateway takes the JWT the gateway passes on and knows the person by its `sub`.
- A tool that runs as a background task knows who started it, even when the token expired while the
  task waited.
- A server adds its own fields to `oidc` by subclassing the section, as it would a built-in's.
- An operator reads the start line and sees which kinds of sign-in are on.

## Neighbours

**AUTH-1.** The components set `mcp.auth` ([app](app.md), APP-2), and FastMCP checks
the bearer on `/mcp` with it. FastMCP's own auth names stay re-exports ([facade](facade.md),
FAC-2, FAC-16). The OpenAPI document describes the check from `mcp.auth` (OAS-9). What a role
lets somebody do beyond getting in is not this area's, and nor is sending a client to the issuer to
sign in, which a gateway does.

## The components

**AUTH-2.** `TokenAuth()` and `OidcAuth()` are components ([components](components.md),
CMP-2), passed in `components=` and constructed with no arguments. `TokenAuth` takes the section
`AuthSettings` at the key `auth` (AUTH-3), and `OidcAuth` takes `OidcSettings` at the key `oidc`
(AUTH-4). Neither is a built-in, so a server that adds neither has no `auth` or `oidc` section, and
its config, its schema and what it serves are unchanged. A server extends either section by
subclassing it and registering the subclass for its key (CFG-3), and the component's methods get
the subclass's instance (CMP-2). Adding the same component twice is a `ValueError` at construction
that names it.

Mismatch: the code has no `OidcAuth` or `oidc` section yet (AUTH-4).

**AUTH-3.** `auth` has one item:

| Item | Type | Default | Env | Flag |
|---|---|---|---|---|
| `auth.token` | `SecretStr \| None` | None | `AUTH_TOKEN` | `--auth-token` |

The token is sensitive (CFG-7). A blank value leaves it unset (CFG-10), and an empty token given in
code is a `ConfigError` at load that names `auth.token`, so an empty bearer never matches.

**AUTH-4.** *(proposed)* `oidc` has five items:

| Item | Type | Default | Env | Flag |
|---|---|---|---|---|
| `oidc.issuer` | `str \| None`, an `http` or `https` URL | None | `OIDC_ISSUER` | `--oidc-issuer` |
| `oidc.audience` | `str \| None` | None | `OIDC_AUDIENCE` | `--oidc-audience` |
| `oidc.jwks_uri` | `str \| None`, an `http` or `https` URL | None | `OIDC_JWKS_URI` | `--oidc-jwks-uri` |
| `oidc.roles` | list of `str`, `NoDecode`: comma-separated in the env and the flag | `[]` | `OIDC_ROLES` | `--oidc-roles` |
| `oidc.roles_claim` | `str`, a dotted path | `roles` | `OIDC_ROLES_CLAIM` | `--oidc-roles-claim` |

`issuer`, `audience` and `jwks_uri` are set together or not at all. An `oidc` with one or two of
them set is a `ConfigError` at load (CFG-14) that names each of the three missing, so the server
doesn't start. With none of the three set, OIDC is off, and `roles` or `roles_claim` set alone stops
nothing. None of the five is sensitive.

## Who gets in

**AUTH-5.** Over HTTP, what is set decides who gets in:

| Set | Who gets in |
|---|---|
| Nothing | Everybody, as the anonymous principal (AUTH-10) |
| `auth.token` | A bearer equal to the token |
| `oidc` | A bearer that is a JWT AUTH-7 accepts |
| Both | Either, the token tried first |

Off HTTP (on stdio, or through an in-memory client) nothing is checked, whatever is set, and every
call is the anonymous principal. With anything set, FastMCP refuses with `401` every request to
`/mcp` whose bearer doesn't get in. The component whose section is set sets `mcp.auth` in its
`register`. With both set, `mcp.auth` is one `MultiAuth` with the token's check first, whichever
component was added first. A component whose section is set, on a server whose `mcp.auth` was set
by anything but the other sign-in component, is a `ValueError` at its `register` that names both.
What is set is read once, when the server is built: a new token takes a restart.

Mismatch: the code has no `oidc` sign-in yet: the `oidc` and both rows, and `MultiAuth`, are not
built (AUTH-7).

**AUTH-6.** A bearer is the value of an `Authorization: Bearer <value>` header, the
scheme matched in any case. The token is compared in constant time, and a bearer that isn't ASCII
doesn't match it, without an error. A refused request is never told why.

**AUTH-7.** *(proposed)* A JWT gets in when all of these hold:
- it is signed with RS256 by a key in `oidc.jwks_uri`'s set (AUTH-9);
- its `iss` is `oidc.issuer` and its `aud` is or holds `oidc.audience`;
- it has a numeric `exp`, and that time hasn't passed;
- its `nbf`, when it has one, is numeric and no later than FastMCP's clock skew, 30 seconds, from
  now;
- it names a subject (AUTH-10), and its `sub` is not reserved;
- with `oidc.roles` set, its roles (AUTH-8) hold at least one of them.

A boolean is not a number here. A JWT that fails one of these is refused like any bearer that
doesn't get in, a missing role included.

**AUTH-8.** *(proposed)* A JWT's roles are the claim `oidc.roles_claim` names, walked by its dots
through nested objects. The roles are the strings in the list the path ends at, and a path that
ends at anything but a list, or ends nowhere, gives no roles. A key that has a dot in it can't be
named.

**AUTH-9.** *(proposed)* The keys come from `oidc.jwks_uri`, fetched on the first JWT and kept. A
JWT whose key id isn't in the kept set fetches the set again at most once every 60 seconds, a failed fetch included, so a
burst of unknown key ids sends the issuer one request. Calls that miss at once share one fetch, and
a caller that is cancelled doesn't cancel it. A miss inside the 60 seconds is checked against the
last set fetched, and refused when there is none. An issuer that can't be reached refuses the JWT
and never fails the request with a `500`.

## Who is calling

**AUTH-10.** `Principal` is a frozen value with:
- `kind`: `anonymous`, `token` or `oidc`;
- `subject`, a non-empty `str`: `anonymous` for the anonymous principal, `admin` for the token,
  and for a JWT its `sub`, or, when it has none, `preferred_username:` followed by its
  `preferred_username`, never the bare name;
- `username`, a `str` or None: a JWT's `preferred_username` when that is a string, and None
  otherwise;
- `roles`, a tuple of `str`: a JWT's roles (AUTH-8), and empty otherwise;
- `admin`, true for `anonymous` and `token`.

For the subject, a claim that isn't a non-empty string counts as none. A JWT with neither `sub` nor
`preferred_username` names no subject and is refused (AUTH-7). A `sub` of `anonymous` or `admin`, or
one that starts with `preferred_username:`, is reserved and refused, so a JWT can never pass for
another kind of caller or for a name taken from another JWT's `preferred_username`.

Mismatch: the code makes no `oidc` principal yet: nothing reads a JWT (AUTH-7).

**AUTH-11.** A server with either component gets its caller:
- `Inject[Principal]` in a tool, a resource template or a prompt (DI-13). It is the caller of the
  call it is in, read from the request, so unlike a transient (DI-15) it resolves in a `task=True`
  tool's worker too (AUTH-12). A server doesn't register or override it.
- `kubed.mcp.auth.principal()` anywhere a request is served: a route's handler, a resource, a tool.

A request that got in always has a principal, the anonymous one when nothing is set or off HTTP (on
stdio, or through an in-memory client). A request to a route that isn't checked (AUTH-13) has the
principal of its bearer when that gets in, and otherwise, while anything is set, none: `principal()`
returns None there, so an open route never hands out the anonymous admin. On a server with neither
component, `Inject[Principal]` has no recipe (DI-15), and `principal()` raises a `LookupError` that
names the two components.

**AUTH-12.** A `task=True` tool's worker has the principal its call had. The sign-in components
carry it with the request snapshot themselves, under a name of their own that a client can't send
and a server's `carry` can't return (TSK-6, FAC-9), in an ASCII form that holds any subject. It
doesn't ride on the caller's token, so the worker has it even when the token expired while the task
waited, and never one the client wrote. A worker whose HTTP request carried no principal, such as a
task queued before sign-in was added, has none: `principal()` returns None and `Inject[Principal]`
fails the task, never falling back to the anonymous admin. Off HTTP (on stdio, or through an
in-memory client) nothing is carried (TSK-6), and since every call there is the anonymous principal
(AUTH-5), the worker's is the anonymous one too. A `work` function (TSK-9) runs for no caller and
has no principal.

## Routes

**AUTH-13.** Over HTTP with anything set, a route declared with `mcp.route` is checked
as `/mcp` is (AUTH-5), before its handler runs: a request whose bearer doesn't get in is refused
with `401`, the header `WWW-Authenticate: Bearer` and the body
`{"error": "unauthorized", "detail": null}` (OAS-6). A route the document leaves out (OAS-2) is
checked alike. A route declared with `public=True` isn't checked, and nor are the probes (HLT-6) and
the document's own routes (OAS-11). A route served with `mcp.custom_route` is FastMCP's (APP-4),
and isn't checked. With nothing set, or on stdio, no route is checked.

**AUTH-16.** *(proposed)* Over HTTP with anything set, a WebSocket served with `mcp.websocket_route`
is checked as a route is (AUTH-13), at its handshake and before its endpoint runs: a handshake whose
bearer doesn't get in is never accepted. Where the ASGI server offers the denial-response extension,
it answers `401` with AUTH-13's header and body; where it doesn't, the socket is closed unaccepted,
which a client sees as `403`. One served with `public=True` isn't checked. `public=True` on a route
or a WebSocket says that it checks its callers itself, as one whose address is signed does, for a
client that can't send a header on its handshake. In a WebSocket's endpoint, `principal()` gives the
caller as on a route: the principal of its bearer when that gets in, and on one that isn't checked,
while anything is set, None otherwise. With nothing set no WebSocket is checked, and on stdio none
is served (APP-13).

## What it says

**AUTH-14.** No token, bearer or JWT appears in a log line, an error, a repr or a health
report. A JWT refused by a check of AUTH-7 that FastMCP doesn't make logs one info line on
`kubed.mcp.auth` with its `sub`, no other claim, and the reason, one of `no numeric exp`,
`nbf not numeric or in the future`, `no sub or preferred_username`, `sub is reserved` and
`no allowed role`. FastMCP's own lines for the checks it makes are its own, and may name the
token's `iss`, `aud`, `azp`, `client_id` or `sub`. Neither component reports on `/health` or
`/ready`.

Mismatch: the code logs no refused JWT yet (AUTH-7).

**AUTH-15.** At start, one info line on `kubed.mcp.auth`, after the config's boot line
(CFG-11), logged by the first sign-in component to start (CMP-3), says which kinds of sign-in are on and nothing more: `auth: token, oidc`, `auth: token`
or `auth: oidc`, and `auth: none, every caller is admin` when a component is added and nothing is
set. On stdio it is `auth: none on stdio`. A server with neither component logs no line.

Mismatch: the code has no `oidc` line yet.
