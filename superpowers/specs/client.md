# Client

Which client is calling. A request names no client for certain: its `clientInfo` is the client's
own word for itself, a gateway may have put its name there, and the `User-Agent` is often a
library's. This area resolves all of it, once per request, to one `Client`: a short known name such
as `claude` or `codex`, and what the request actually said. Every part of a server reads that one
answer, so two parts of a server, and two servers, agree on who called. This area covers
`kubed.mcp.client`, the cascade, the table of known clients and how a server adds to it, and the
span attributes.

## Use cases

- Hotline names a caller's default member `claude` or `codex` when the client sends no name of its
  own, and shapes a hook's behaviour per client.
- selenium-flow names a client's default workspace after the client, when no `Sf-Workspace` is sent.
- mcp-kb lists a different set of skills to one client than to another.
- A client behind a gateway that puts its own name in `clientInfo`, as a gateway does for a
  backend that keeps no session, is still told apart by its `User-Agent`.
- A client that cannot be told apart by anything it sends is named by the operator: the
  connection's URL carries `?client=claude`, or a route injects `X-MCP-Client`.
- A server that serves its own client, one this package has never heard of, adds a row to the
  table and gets a short name for it.
- An operator reads a trace and sees which client made each call, as `mcp.client.name`.
- A server's delivery defaults for VS Code apply however the client is recognised (DLV-15).

## Neighbours

**CLT-1.** The delivery inputs, their walk of sources, the server's `header_prefix`
and how `delivery_default` is given a `clientInfo` are [delivery](delivery.md)'s (DLV-3, DLV-14,
DLV-16). Where the request's values are read from is the [facade](facade.md)'s `request_values()`
(FAC-8). A recipe's lifetime and `Inject[T]` are the [container](container.md)'s (DI-8, DI-13).
Spans and what a metric may be labelled by are [telemetry](telemetry.md)'s. The client is
self-asserted: what a deployment trusts is its gateway's.

## The Client

**CLT-2.** `kubed.mcp.client.Client` is a frozen dataclass, the answer for one request.
It has five read-only attributes and is never None: a request that names no client has a `Client`
whose `name` is None.

| Attribute | Type | What it holds |
|---|---|---|
| `name` | `str \| None` | the short name: a known one (CLT-7) such as `claude`, or the explicit input's value (CLT-4); None when no step answered |
| `raw_name` | `str \| None` | the `clientInfo.name` the client sent, as sent, cut to 256 characters, whether or not it is in the table; None when none was read or it is a gateway's (CLT-6) |
| `version` | `str \| None` | the `clientInfo.version`, cut to 256 characters, or, when the `User-Agent` answered and no `clientInfo` gave one, the version after the `/` of its product; else None |
| `user_agent` | `str \| None` | the request's `User-Agent` header, whole, cut to 256 characters; None when the request has none or is off HTTP |
| `source` | `"explicit"`, `"request"`, `"session"`, `"user_agent"` or `"none"` | which step of the cascade gave `name` (CLT-3); `"none"` when `name` is None |

`raw_name`, `version` and `user_agent` are what the request carries and are filled whichever step
answered, so a client that is not in the table still has its own name and version for a log line.
`Client` compares by value and is hashable.

## The cascade

**CLT-3.** `name` and `source` come from the first of these steps that answers, in this
order:

1. **explicit:** the request names its client (CLT-4);
2. **request:** the `clientInfo` of the request itself, its
   `_meta["io.modelcontextprotocol/clientInfo"]` on any request or its `params.clientInfo` on
   `initialize`, when its name is in the table (CLT-7);
3. **session:** the `clientInfo` from the session's `initialize`, when its name is in the table;
4. **user_agent:** the `User-Agent`'s product, when it is in the table (CLT-8);
5. **none:** `name` is None.

A step answers only with a name. A `clientInfo` that is a gateway's (CLT-6) is skipped as though
absent. A `clientInfo` that is neither a gateway's nor in the table does not answer, and the walk
goes on: `raw_name` and `version` keep what it said, and a later step may still name the client.
Off HTTP there is no header, no query and no `User-Agent`, so steps 1 and 4 do not answer; the
others answer as on HTTP.

**CLT-4.** The explicit input is read as the delivery inputs are (DLV-2, DLV-3): the
server's own header `<Prefix>-Client` when it names a `header_prefix` (DLV-16), then the shared
header `X-MCP-Client`, then the query parameter `client`. A route injects it as a header, only when
the request carries neither spelling. The value is trimmed and lower-cased, and is a token of
letters, digits, `.`, `_` and `-`, starting with a letter or digit, at most 32 characters. It need
not be in the table: the explicit input is the sender's own choice of short name, so `name` is the
value. Of a repeated header or parameter the first value is read; an empty value is none. A value
that is not a token is ignored, the next source answers, and it is logged once as DLV-5 says, naming
its source (`header X-MCP-Client`, `query parameter client`) and the value cut to 64 characters. A
background task's worker has its request's headers and not its query, so it reads only a header.

**CLT-5.** The `clientInfo` of steps 2 and 3 is read as DLV-14 reads it: on `initialize` from its
`params.clientInfo`, on any other request from its `_meta` first and then from the session's
`initialize`. Step 2 is the request's own, and step 3 the session's: on `initialize` its
`params.clientInfo` answers at step 2, and on a legacy session whose later requests carry no `_meta`
the session's `clientInfo` answers at step 3. A lookup that fails, or a value that is not a
`clientInfo`, counts as none.

**CLT-6.** A `clientInfo` whose name starts with a gateway's own name, matched
case-insensitively, is the gateway's and never the client's: no step answers with it, and its name
and version are in no attribute. A gateway puts its own `clientInfo` in a request when it fronts a
backend that keeps no session. The names ignored are `agentgateway` and any a server adds (CLT-9).

## Known clients

**CLT-7.** kubed-mcp carries a table of known clients: each row a short name, the
prefixes of `clientInfo.name` that mean it, and the `User-Agent` products that mean it.

| `name` | `clientInfo.name` starts with | `User-Agent` product |
|---|---|---|
| `claude` | `claude-code` | `claude-code` |
| `antigravity` | `antigravity-client` | `Go-http-client` (a guess) |
| `codex` | `codex-mcp-client` | `codex-mcp-client` |
| `gemini` | `gemini-cli-mcp-client` | `node` (a guess) |
| `vscode` | `Visual Studio Code` | |
| `cursor` | `cursor-vscode` | |

`Go-http-client` and `node` name a language's HTTP library, not a client: Antigravity sends the
first and the Gemini CLI the second, and any other program in those languages sends them too. Their
rows are guesses, and answer only at the `user_agent` step (CLT-3), and only when no `clientInfo`
was read at all, a gateway's excepted (CLT-6), as when the client sits behind a gateway that keeps
no session. A client that sent its own `clientInfo`, in the table or not, is never guessed: a
`clientInfo` of `claude-ai` with the User-Agent `node` has no `name`, and `raw_name` keeps
`claude-ai`. `source` is `user_agent`, which is what tells a caller the name is a guess, and the
`Client` keeps the whole `user_agent`, so two clients that are not in the table still differ. A
server that knows better replaces them with `mcp.add_client` (CLT-9), and a `User-Agent` product
added there is no guess and answers whatever `clientInfo` was read.

**CLT-8.** A `clientInfo` name matches a row by a prefix, matched case-sensitively as
DLV-15 matches, so `Visual Studio Code - Insiders` is `vscode`. A `User-Agent` matches by its
product, the text before its first `/` or space, compared whole and case-insensitively:
`claude-code/2.1.337 (claude-vscode, agent-sdk/0.3.337)` is `claude`. When several prefixes match,
the longest wins. Of rows of the same prefix or product the later one wins: a row a server adds
(CLT-9) beats a built-in row, and of two added rows the one added last.

**CLT-9.** `mcp.add_client(name, *, client_info=(), user_agent=())` adds a row: `name`
is the short name, a token as CLT-4's, `client_info` the prefixes of `clientInfo.name` that mean it,
and `user_agent` the products that mean it, each a non-empty string. A `name` already in the table
gains the new matches. `mcp.ignore_client(*names)` adds names a gateway puts in `clientInfo`
(CLT-6). A value that is not as described is a `ValueError`, and nothing is added. Neither changes
a request already being resolved.

## One resolution

**CLT-11.** A request resolves its `Client` once, in the same step and by the same
resolver as its delivery inputs, and keeps it for the request (DLV-13): `Resolved.client`, a
`Client`, is the eighth attribute of the `Resolved` an instructions fn is given (DLV-11), and
nothing in the request reads the headers or the `clientInfo` for the client again. A request made
inside another shares its resolution. The handshake's `_meta["io.kubed/delivery"]` does not echo
it: the client sent it.

**CLT-12.** Every part of a server reads the one resolution:
- `kubed.mcp.client.current()` returns the current request's `Client`, never None. Off a request,
  as in a custom route or a background task's worker, it resolves afresh from what the context
  and the carried headers kept, as `kubed.mcp.gateway.prefix()` does (GW-11); with nothing it is
  the `Client` with no name. A worker has its request's headers and no session, so its `Client` is
  the explicit header's or the `User-Agent`'s, else none.
- `Inject[Client]` is that `Client` in a tool, a prompt or a template: every server registers
  `Client` as a transient (DI-8) whose factory is `current()`. A custom route and a worker, where a
  transient is refused (DI-18), call `current()`.
- A fn given a `Resolved`, such as the instructions fn, reads it as `resolved.client`.

**CLT-13.** The request's span carries the client (TEL-29): `mcp.client.name`,
`mcp.client.raw_name`, `mcp.client.version` and `kubed.client.source`, each only when set. Neither
the `User-Agent` nor any header is put on the span. The client is never a metric label: an explicit
name is the sender's own, and the series would not be bounded.

**CLT-14.** A `Client` is a hint, never an identity. Every source of it is the client's
own word, set by anything that sends the request. A server never grants access, picks a tenant or
trusts a caller on it. A deployment that must tell callers apart has its gateway set a verified
claim.

## Delivery

**CLT-15.** Delivery's per-client defaults key off the resolved client. DLV-14 is
unchanged: `delivery_default(fn)` is given the request's `clientInfo` as before, a gateway's
included. DLV-15's table, level 6 of DLV-3, is keyed by the short name of CLT-7, matched
against `Client.name`, so a client named by any step gets its row. Its one row today is `vscode`:
`resources` `off`. The table says what delivery does for a client, and this area says who the
client is.

### What clients send

Why the table has the rows it has, as captured from each client:

| Client | `clientInfo.name` | HTTP `User-Agent` |
|---|---|---|
| Claude Code | `claude-code` | `claude-code/<version> (<entrypoint>, ...)` |
| Antigravity | `antigravity-client` | `Go-http-client/1.1` (a guess) |
| Codex CLI | `codex-mcp-client` | `codex-mcp-client/<version>` |
| Gemini CLI | `gemini-cli-mcp-client` | `node` (a guess) |
| VS Code | `Visual Studio Code` | not captured |
| Cursor | `cursor-vscode` | not captured |

- Over stdio only `clientInfo` reaches a server, and its name is the same as over HTTP.
- A gateway copies a client's headers to the backend, so the `User-Agent` arrives. On a backend
  that keeps no session it sends its own `clientInfo`, named `agentgateway`.
- Claude Code sends the same `clientInfo` in a `claude -p` run, in the Agent SDK and interactively.
  Only its `User-Agent` names the entrypoint, and `Client` does not carry it (DLV-15).

## Importing

**CLT-16.** `kubed.mcp.client` exports `Client` and `current`, and imports only the
standard library at module level, so importing it loads no FastMCP, as FAC-11 asks of the modules
that need none. `Client` is not re-exported from `kubed.mcp`, whose names are FastMCP's and a
server's own, and which a server imports beside FastMCP's own `Client`, a different class.

## Not now

- **A metric label for the client.** Unbounded by an explicit name (CLT-13).
- **Telling Claude Code's modes apart.** Nothing a client sends says whether a session is
  interactive (DLV-15).
- **A sure `User-Agent` row for a language's HTTP library.** It names a program's language, not a
  client: the two rows there are guesses (CLT-7).
- **Trusting a client on its name.** CLT-14.
