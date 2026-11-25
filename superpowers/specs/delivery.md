# Delivery

How a client says what it can take, and what the server lists for it. Material is always served:
every skill, prompt and agent reads by its exact address on every request (PLUG-67, SKL-9). Three
inputs choose only what is listed, which tools stand in for resources, and where the instructions
point. This area covers the inputs, their defaults, the resource tools and the instructions.

## Use cases

- Claude Code's main session reads resources natively: it lists one row per skill and reads them,
  with no tools in the way.
- A client that cannot read resources, a background subagent or a tools-only client, sends
  `X-MCP-Resources: off` and gets `list_resources` and `read_resource` over every resource the
  server has.
- A client that wants prompts in its resource listing as well as skills sends
  `X-MCP-Listed: skills,prompts`.
- A server that lists only its own resources for now sets its config's `listed` to none.
- A client with the server's bundle installed sends `X-MCP-Via: local`: the server lists none of
  the bundle's material and leaves `prompts/list` empty, so nothing arrives twice, while a stale
  link still reads.
- A hook that registers agents and commands from the server sends `X-MCP-Via: extension` on the
  connections it serves.
- A gateway route that cannot know its client injects a default header, and a client that sends
  its own wins.
- A server names its own headers once, `Kb-Listed` beside the shared `X-MCP-Listed`, and every
  client of every kubed-mcp server can still use the shared names.
- A server whose clients sniff badly, a VS Code client that reads no resources, sets that client's
  default from its `clientInfo`.

## Neighbours

**DLV-1.** What a plugin serves, and at which address, is the [plugin layer](plugins.md)'s. One
`SKILL.md` row per skill is [skills](skills.md)'s (SKL-8). The gateway prefix, and how an address is
taken off and written, are the [gateway](gateway.md)'s (GW-2 to GW-5); it resolves as the inputs
here do (DLV-3). The bundles a `local` client installs are [bundles](bundles.md)'. Which defaults a
gateway route injects belongs to the deployment.

## The inputs

**DLV-2.** A request carries at most three inputs, each as a header or a query parameter of the
connection's URL:

| Header | Query | Values | Default |
|---|---|---|---|
| `X-MCP-Resources` | `resources` | `on` (or `true`, `1`, `yes`), `off` (or `false`, `0`, `no`, `none`) | `on` |
| `X-MCP-Listed` | `listed` | a comma-separated set of `skills`, `prompts` and `agents`; empty or `none` for none | from `X-MCP-Via` (DLV-9) |
| `X-MCP-Via` *(proposed, DLV-9)* | `via` | `mcp`, `extension`, `local` | `mcp` |

Values are matched case-insensitively, with spaces around them ignored. Of a repeated header or
parameter the first value is read. An empty value is no value, and the next source answers, except
`X-MCP-Listed`'s, which lists none.

**DLV-3.** Each input is resolved on its own, once per request, by walking its sources in order and
stopping at the first with a value the input takes:

1. the server's own header, `<Prefix>-<Name>`, when it names a prefix (DLV-16);
2. the shared header, `X-MCP-<Name>`;
3. the query parameter;
4. the server's default for this client (DLV-14);
5. the config's default (DLV-4);
6. the default in DLV-2.

A header a gateway injects is a header. So that a client's own value wins, a route injects an
input's header only when the request carries neither of its spellings. The gateway prefix
(GW-2) resolves by the same walk, over its two headers and its query parameter; with none of them
the request has no prefix. On stdio there is no header and no query, so the defaults answer. A
request made inside another, a tool's read, shares the resolution of the one it is made in, and
every listing, tool and read of a request reads that one resolution.

**DLV-4.** `Delivery` is a `Protocol` of three read-only attributes, `resources`, `listed` and
`via`, each the default for its input or None for the built-in one. `QuickMCP` reads the config's
`delivery` attribute when it has one, as it reads `Serving` (APP-7). A server's own config section
satisfies it, and `QuickMCP` never knows its class. `resources` and `via` are strings of DLV-2's
values; `listed` is one too, or a collection of kinds, and an empty one or `none` lists none.
*(proposed)* `via` is read once DLV-9 is built. A value its input does not take is dropped with
one warning when `QuickMCP` is built, naming `config delivery.<attribute>`, and that source gives
nothing.

**DLV-5.** A value an input does not take is ignored, and the next source in DLV-3 answers: an
invalid server header falls to the shared one, an invalid header to the query parameter, and so on
to the default. It is logged once at warning, naming its source (`header Kb-Listed`, `header
X-MCP-Listed`, `query parameter listed`) and the value, cut to 64 characters. Once is once per
session, source and value when the request has a session, and once per source and value across the
server when it has none, as on the 2026-07-28 protocol. The warnings remembered are bounded, the
oldest forgotten first. Unknown kinds in `X-MCP-Listed` are dropped and the rest kept; a value with
no kind left, other than an empty one or `none`, is not taken.

**DLV-16.** `QuickMCP(..., header_prefix="Kb")` names the server's own headers. Every input read
from a header is then read under two names, `X-MCP-<Name>`, the alias every kubed-mcp server answers
to, and `<Prefix>-<Name>`:

| Shared alias | With `header_prefix="Kb"` |
|---|---|
| `X-MCP-Resource-Prefix` | `Kb-Resource-Prefix` |
| `X-MCP-Resources` | `Kb-Resources` |
| `X-MCP-Listed` | `Kb-Listed` |
| `X-MCP-Via` | `Kb-Via` *(proposed, DLV-9)* |

The server's own name wins when both arrive (DLV-3), and an invalid one falls to the alias with a
warning (DLV-5). A query parameter has one spelling. With no `header_prefix` only the `X-MCP-*`
names are read. A `header_prefix` is a header-name token, letters and digits with a `-` only
between them (`Kb`, `Sf`, `My-Co`), matched case-insensitively. A blank one, one with a leading or
trailing `-` or any other character, and `X-MCP` itself are refused with a `ValueError`. A
server's self-description names both spellings of each input's header (DLV-12).

## Resources off

**DLV-6.** A server with a plugin serves two tools, `list_resources()` and `read_resource(uri)`,
over every resource it has, the plugins' and its own. With `X-MCP-Resources: off` they are in
`tools/list`; with `on` they are left out of it and stay callable. Both are titled ("List
resources", "Read a resource"), in their annotations too, and annotated read-only, idempotent, not
destructive and closed-world.

- `list_resources` returns one text content, the JSON `{"resources": [...]}`: the rows
  `resources/list` returns for the request, each as it is sent, less any whose URI is `ui://`. It
  lists no template.
- `read_resource` returns what `resources/read` returns for `uri`, one content per content read.
  A content's media type is the one it declares, or one guessed from `uri`'s extension when it
  declares none or `application/octet-stream`. Text is text. A blob is image content when it is a
  PNG, JPEG, GIF or WebP, with no size limit, and text when it is `text/*` or SVG and its bytes
  are UTF-8. Any other blob is a text content holding the JSON
  `{"uri": ..., "mime_type": ..., "bytes": ..., "binary": true, "read": ...}`, `uri` as sent,
  `bytes` its length, and `read` the sentence `Not returned: binary content is not text.`, followed
  after a space by the server's pointer when it gives one.
- `mcp.binary_pointer(fn)` sets that pointer, and returns `fn`: `fn(uri)`, called with `uri` as
  sent, returns where the blob's link is listed, or None, and an empty string is none. An `fn`
  that raises, or returns anything but a string, is logged at error and gives none. A second call
  replaces the first.
- `read_resource` refuses a `ui://` address, with or without a gateway prefix before it, with the
  tool error `<uri> is an app for a host to draw, not to read.` An MCP Apps resource is for a host
  to draw, not for a model.
- A miss is a tool error with the message `resources/read` gives for `uri`.
- Behind a gateway prefix, `read_resource` takes its `uri` as `resources/read` takes one (GW-4).
  Each `list_resources` row's `uri` is written with the prefix as GW-5 writes an address, since a
  gateway rewrites no tool result. The rest of both results is what the request's build serves,
  prefixed already (GW-5), or the server's own, which is not rewritten (GW-10).

**DLV-7.** A server that has its own tool named `list_resources` or `read_resource` is refused at
its first `add_plugin`, or its first `serve`, with a `PluginError` naming the tool and saying the
plugin layer serves it over every resource (DLV-6). Once it has a plugin, `mcp.tool` refuses either
name with a `ValueError` that says the same. A tool added past `mcp.tool`, through `mcp.server` or
a provider (`add_provider`), is not checked.

## Listing

**DLV-8.** `resources/list` shows the kinds `X-MCP-Listed` names, as the request resolved it
(DLV-3): for `skills`, one row per skill (SKL-8); for `prompts`, one row per prompt, its
`prompts://` file; for `agents`, one row per agent, its `agents://` file. A prompt's or agent's row
is the row its folder lists it by (PLUG-68), its description and `_meta` included. Folders and
indexes are never listed. The server's own resources, those no plugin serves, a catalogue it serves
with `skills.serve` among them, are always listed. `prompts/list`, `skills/list` and `agents/list`
do not change with it.

## Via

**DLV-9.** *(proposed)* `X-MCP-Via` is a preset: it sets the default of `X-MCP-Listed` and says
whether MCP prompts are listed and which instructions apply. An explicit `X-MCP-Listed` still wins
over its default.

| Via | `X-MCP-Listed` default | `prompts/list` | Instructions |
|---|---|---|---|
| `mcp` | `skills` | the plugins' prompts | as served over MCP |
| `extension` | none | empty of the plugins' prompts | loaded by the client's hook |
| `local` | none | empty of the plugins' prompts | from the installed bundle |

**DLV-10.** *(proposed)* An empty `prompts/list` leaves out the plugins' prompts only. Each still
answers `prompts/get` by name, and the server's own prompts are always listed. `agents/list` and
the extensions are the same in every mode (PLUG-71).

## Instructions

**DLV-11.** *(proposed)* `mcp.instructions(fn)` sets the server's instructions to `fn(delivery)`,
called once per `initialize` and `server/discover`, with the request's resolved inputs: `resources`,
`listed`, `via` and the gateway `prefix` (GW-2). Its string is the result's `instructions`, written
with the prefix as served text is (GW-5) after `fn` returns it. A server with none keeps the
`instructions` it was built with, the same for every request.

**DLV-12.** *(proposed)* `initialize` and `server/discover` results carry the resolved inputs, as
`_meta["io.kubed/delivery"]` `{"resources": ..., "listed": [...], "via": ..., "prefix": ...}`, the
`prefix` null without one, so a client or a hook can see what the server took from it.

## Defaults per client

**DLV-13.** *(proposed)* A request resolves its inputs once, at its start, and every listing,
tool, prompt and instruction in it reads the same resolution.

**DLV-14.** *(proposed)* `mcp.delivery_default(fn)` sets a per-client default: `fn(client_info)`,
called with the `initialize` request's `clientInfo`, returns a partial `Delivery`, None for any
input it leaves alone. Its answer sits between the inputs the request carries and the config's
default (DLV-3).
