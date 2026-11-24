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
- A client with the server's bundle installed sends `X-MCP-Via: local`: the server lists none of
  the bundle's material and leaves `prompts/list` empty, so nothing arrives twice, while a stale
  link still reads.
- A hook that registers agents and commands from the server sends `X-MCP-Via: extension` on the
  connections it serves.
- A gateway route that cannot know its client injects a default header, and a client that sends
  its own wins.
- A server whose clients sniff badly, a VS Code client that reads no resources, sets that client's
  default from its `clientInfo`.

## Neighbours

**DLV-1.** *(proposed)* What a plugin serves, and at which address, is the [plugin layer](plugins.md)'s.
One `SKILL.md` row per skill is [skills](skills.md)'s (SKL-8). The bundles a `local` client installs
are [bundles](bundles.md)'. Which defaults a gateway route injects belongs to the deployment.

## The inputs

**DLV-2.** *(proposed)* A request carries at most three inputs, each as a header or a query
parameter of the connection's URL:

| Header | Query | Values | Default |
|---|---|---|---|
| `X-MCP-Resources` | `resources` | `on`, `off` | `on` |
| `X-MCP-Listed` | `listed` | a comma-separated set of `skills`, `prompts` and `agents`, or empty for none | from `X-MCP-Via` (DLV-9) |
| `X-MCP-Via` | `via` | `mcp`, `extension`, `local` | `mcp` |

Values are matched case-insensitively, with spaces around them ignored.

**DLV-3.** *(proposed)* Each input is resolved on its own, the first present winning: the header,
the query parameter, the server's default for this client (DLV-14), the config's default (DLV-4),
then the default in DLV-2. A header a gateway injects is a header.

**DLV-4.** *(proposed)* `Delivery` is a `Protocol` of three read-only attributes, `resources`,
`listed` and `via`, each the default for its input or None for the built-in one. `QuickMCP` reads
the config's `delivery` attribute when it has one, as it reads `Serving` (APP-7). A server's own
config section satisfies it, and `QuickMCP` never knows its class.

**DLV-5.** *(proposed)* A value an input does not take is dropped with a warning, once per
connection, and the next source in DLV-3 answers. Unknown kinds in `X-MCP-Listed` are dropped and
the rest kept.

## Resources off

**DLV-6.** *(proposed)* With `X-MCP-Resources: off`, `tools/list` also shows `list_resources()` and
`read_resource(uri)`. They are over every resource the server has, the plugins' and its own: the
first returns what `resources/list` returns for this request, the second what `resources/read`
returns for `uri`, text as text and a blob as its base64, and a miss as a tool error with the same
message. With `on` they are left out of `tools/list` and stay callable. Behind a gateway prefix,
`read_resource` takes its `uri` as `resources/read` takes one (GW-4), and both tools' results are
written with the prefix as served text is (GW-5), since a gateway rewrites no tool result.

**DLV-7.** *(proposed)* A server that already has tools named `list_resources` or `read_resource`
of its own is refused at the first `add_plugin`, naming the tool.

## Listing

**DLV-8.** *(proposed)* `resources/list` shows the kinds `X-MCP-Listed` names: for `skills`, one
row per skill (SKL-8); for `prompts`, one row per prompt, its `prompts://` file; for `agents`, one
row per agent, its `agents://` file. A row's description is its prompt's or agent's. Folders and
indexes are never listed. The server's own resources, those no plugin serves, are always listed.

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
