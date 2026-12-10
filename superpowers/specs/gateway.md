# Gateway

How a server serves through a gateway that multiplexes several servers on one connection, as
agentgateway does. Such a gateway names its target in every address in the structured fields it
passes through, and routes a read by it. A `skill://` address keeps its scheme and takes the target
as its first segment, `skill://x` becoming `skill://kb/x`. Any other scheme takes the target and a
`+` in front, `prompt://x` becoming `kb+prompt://x`. It never rewrites text. So the server learns
the prefix from the route, takes it off every address a client sends, and writes it into every
address in the text it serves the way the gateway writes it, and a link a model copies out of a
served file is the same address the gateway lists. This area covers the prefix input, the incoming
addresses and the outgoing text.

## Use cases

- A model reads `skill://kb/grafana/loki/SKILL.md` through a gateway route, follows a link in its
  body, and the link is `skill://kb/grafana/loki/references/logql.md`, the address the gateway
  lists for that file, which it routes back to the same server.
- A host that approves and verifies skills by address (SEP-2640) sees one address per file: the
  one in `skills/list` and the one in the text are the same.
- A folder's `_index.md`, a prompt's text, an agent's instructions and the server's instructions all
  carry the prefix, so nothing a model reads names an address the gateway refuses.
- The same server on a direct connection, with no prefix, serves the same text without one, and a
  client that sends a prefixed address to it, or another server's prefix, finds nothing.
- `skills/list`, the `_manifest` and reads agree on every digest, prefix or not, because the
  prefixed text is what the build holds.
- A server that writes its own text, mcp-kb's instructions, prefixes it with the same rule the
  plugin layer uses.

## Neighbours

**GW-1.** Rewriters, the build and its key are the [plugin layer](plugins.md)'s (PLUG-55 to
PLUG-59). The other inputs, and how every input resolves, the prefix included, are
[delivery](delivery.md)'s (DLV-2, DLV-3, DLV-16). The resource tools (DLV-6), the instructions
(DLV-11) and the `_meta` that reports what a request resolved (DLV-12) are delivery's too, and each
takes the prefix as that requirement says. Which route injects which prefix belongs to the
deployment.

## The input

**GW-2.** A request may name its prefix as the header `X-MCP-Resource-Prefix`, the server's own
`<Prefix>-Resource-Prefix` (DLV-16), or the query parameter `prefix`, resolved in DLV-3's order. A
route injects it as a header. Of a repeated one the first value is read, and an empty value is none.
Spaces around a header's value are ignored. A space in the query value reads as `+`, since a URL's
`+` decodes to a space. With none, the request has no prefix. A background task's worker has its
request's headers but not its query, so it reads only a header's prefix.

**GW-3.** A valid prefix is a letter, then letters, digits, `+`, `-` or `.`, ending in `+`, at most
64 characters: `kb+`. An invalid one is ignored as DLV-5 says, and the next source answers: an
invalid header falls to the query parameter, then to no prefix.

## Incoming addresses

**GW-4.** An address of a scheme the plugins serve (`skill://`, `prompt://`,
`agent://`, `rule://`), or of a [resource library](resources.md)'s scheme (RES-13), in
`resources/read`, `skills/get`, `rules/get` and `resources/directory/read` is taken before any
provider is asked, in this order, so every provider sees the plain address:

1. An address whose path holds an escaped `/`, `%2F` or `%2f`, resolves to nothing, with or
   without a prefix (GW-14). No escape is decoded here, and a provider that decoded one would find
   another address.
2. The request's own prefix is taken off, in either of its forms (GW-13): `kb+skill://x` and
   `skill://kb/x` are both `skill://x`.
3. The address's dot segments are resolved, in its path alone: an empty or
   `.` segment goes, a `..` takes the segment before it, and a `..` with none before it resolves to
   nothing. A trailing `/` is kept, so it names no folder (SKL-11) and misses as it does without a
   gateway. A query or fragment is kept as sent.

An address with any other prefix, or a prefixed one on a request with none, is left as sent and
finds nothing. An address that resolves to nothing fails as a missing one does: the same code,
message and `data`, naming the address the client sent. A read answers with the URI the client
sent, and a folder's hint (SKL-18) names the folder as sent. An address of any other scheme is
passed on untouched. `skills/get` and `resources/directory/read` answer with the plain address's
entry or children, whose URIs are structured (GW-8).

**GW-14.** GW-4's step 1 counts an escaped `/` in the address's path alone: a `%2F`
in its query or fragment is kept as sent, as the rest of the query is. So a prompt's
`?arguments=` (PLUG-82) carries a value holding an encoded `/`, and
`kb+prompt://kit/greet.md?arguments=%7B%22path%22%3A%22a%2Fb%22%7D` renders under the prefix as
it does without one.

**GW-15.** GW-4 reads the scheme of an address in any ASCII case, as RFC 3986 reads a scheme.
Before its steps, a served scheme spelled in any case (`NOTES://x`, `Skill://x`) is written in
lowercase, after the request's prefix when it has one (`kb+NOTES://x`). The prefix and a `skill://`
target are compared as sent: under `kb+`, `KB+notes://x` is another prefix's address, and
`skill://KB/x` is the namespace `KB`'s. So a fixed address, a templated one, an index and a folder
read alike in any case, through `resources/read`, the `read_resource` tool, `skills/get`,
`rules/get` and `resources/directory/read`. A read answers, and a miss names, the address as sent;
`skills/get` and a directory read answer the plain address's entry (GW-4).

## Outgoing text

**GW-5.** With a prefix, every address of a scheme the plugins serve (`skill://`,
`prompt://`, `agent://`, `rule://`), or of a resource library's scheme, in text a client reads is
written in the gateway's form (GW-13), except where the scheme follows a letter, digit, `+`, `-` or
`.`, so `myskill://` and another target's `n8n+prompt://` stay as they are. A library's scheme is
written as `<prefix><scheme>://`, and the library layer writes it into its own indexes and its
hooks' text (RES-13). It is the last rewriter of every build (PLUG-56), so it runs after the
server's own and sees their addresses, and no rewriter of the server's sees its output. It runs
over skill files, command, agent and rule files and folder indexes alike: a folder's `_index.md` and
`_index.json` are rendered from the request's build and written as text, the URIs in
`_index.json` included. With no prefix nothing is written, and a build is what it is without a
gateway.

**GW-6.** The prefix is part of a build's key, beside the generation and the view's key
(PLUG-55): each (generation, view key, prefix) is built once, and a request with no prefix reuses no
prefixed build. A prefixed build's key also holds the server's served schemes when it has library
schemes beyond the plugins', so a library added later is written into the next prefixed build; a
build with no prefix, and a prefixed build of a server with no library, are keyed as before. When
more builds are kept than PLUG-55 allows, a prefixed build is dropped first, so
a client naming prefixes never pushes out a build with none.

**GW-7.** A plugin prompt's rendered text is written with the prefix after its
arguments are filled in, so an address an argument brings is prefixed too, and one already prefixed
is not prefixed again. The instructions take the prefix as DLV-11 says, and the resource tools'
results as DLV-6 says.

**GW-8.** A structured address is never prefixed, since the gateway prefixes it itself: a listing
row's `uri` and `name`, a template's `uriTemplate`, a Skills entry's `uri` and each file `uri`, a
folder child's `uri`, and an agent's `_meta["io.kubed/agent"]` skills. A Skills entry's
`frontmatter` is text and is prefixed, the same text its `SKILL.md` holds. A `_manifest` holds
paths, not addresses, so it is the same with a prefix or without one, apart from the digests and
sizes of the files the prefix changed. agentgateway writes a Skills entry's `uri` and each
file's `uri` itself, from 1.8 on, in GW-13's form.

**GW-9.** The resolved prefix is reported in `_meta["io.kubed/delivery"]` as DLV-12
says.

**GW-10.** The server's own resources and prompts, those no plugin serves, are not rewritten. A
server whose own text names its own addresses behind a gateway prefixes them itself (GW-11). That
holds for the server's own resources registered with plain `mcp.resource`, and for the text of its
own `mcp.prompt` and `mcp.resource`, as `prompts/get` and `resources/read` serve it. What its tools
send is written by kubed-mcp, since a gateway rewrites no tool result (DLV-6): in a server with a
plugin or a library, every address of a scheme it serves, the plugins' and its libraries', is
written in GW-13's form into a tool result's text, the `uri` of a `ResourceLink` block a tool builds
itself and a tool's description (RES-14). So under `sf+` a tool's hint `skill://lib/guide/SKILL.md`
is sent as `skill://sf/lib/guide/SKILL.md`, and `prompt://lib/ask.md` as `sf+prompt://lib/ask.md`,
the addresses the gateway routes back. Through the `read_resource` tool the server's own text is a
tool result too, and is written. A result's `structured_content` is not written, and a server with
neither a plugin nor a library has nothing written into what its tools send. The `resource_link`
helper (RES-11) writes every served scheme.

**GW-17.** *(proposed)* An error a tool call answers with is text a client reads, and is written as a
result's text is (GW-10): in a server with a plugin or a library, the text of a `ToolError`, and of
any FastMCP error a call answers as an `is_error` result, has every address of a scheme the server
serves written in GW-13's form. So under `kb+` a tool's refusal `read notes://current?wait=30s
first` reaches the client as `read kb+notes://current?wait=30s first`, the address the gateway
routes back. The error keeps its type and its cause; text with no address, and every error on a
request with no prefix, goes on as it came. The `read_resource` tool's misses are tool errors, so
there a library's `NotFound` reason (RES-24) and a folder's hint (SKL-18) are written too, while
`resources/read` answers them as GW-4 says. The writer sits where GW-10's does, so an error raised
by a tool or by a middleware the server adds after its first plugin or library is written, and one
raised by a middleware added before them is not. A `task=True` tool's error, when it runs as a
task, returns through the tasks extension and is not written, as its result is not (RES-14).

## For a server's own text

**GW-11.** `kubed.mcp.gateway.prefix()` returns the current request's prefix, resolved
as GW-2 and GW-3 say, or None, and None outside a request. `kubed.mcp.gateway.prefixed(text,
prefix)` returns `text` written by GW-5's rule under `prefix`, and `text` unchanged when `prefix` is
None. Both helpers take the library schemes of the current request's server, and off a request the
plugins' alone. `kubed.mcp.gateway.unprefixed(uri, prefix=None)` is its inverse for one address:
the plain address when `uri` is one of a scheme the plugins serve or a library's (RES-13), in
either of `prefix`'s forms (GW-13), and `uri` unchanged otherwise or when `prefix` is None. It
resolves no dot segment and refuses no `%2F`, which are GW-4's other steps, and GW-4 takes the
request's prefix off with it. A `prefix` GW-3 refuses raises `ValueError`
in either.

## Rules

**GW-12.** `rule://` is a scheme the plugins serve. GW-4 takes it in `resources/read`,
`rules/get` and `resources/directory/read`, GW-5 writes it in served text, and GW-11's helpers treat
it as they treat `skill://`. A rules entry's `uri` is structured and never prefixed (GW-8). Its
`frontmatter` is text and is prefixed, the same text the rule's file holds.

## The gateway's form

**GW-13.** A prefix names a target: `kb+` is the target `kb`. Under it, an address is written as
agentgateway (1.8 and later) writes it on a multiplexed route:

| Plain | Written |
|---|---|
| `skill://grafana/loki/SKILL.md` | `skill://kb/grafana/loki/SKILL.md` |
| `prompt://grafana/x.md`, `agent://…`, `rule://…` | `kb+prompt://grafana/x.md`, `kb+agent://…`, `kb+rule://…` |

- An address already in either form of the request's prefix is not written again, so
  `prefixed` is idempotent: `skill://kb/x` and `kb+skill://x` both come out `skill://kb/x`.
  `kb+skill://` is the form before 1.8; the gateway still routes it, so a link a model kept from
  an older build still reads, and text the server writes no longer carries it.
- So under the prefix `kb+`, a `skill://kb/…` address is always taken as the target's, never as
  the plain address of a plugin namespace named `kb`. A server behind a route names no namespace
  after its own target. GW-16 says what a server that does is told.
- A request with no prefix writes nothing and takes nothing off: on a direct connection
  `skill://kb/x` is the plain address of the namespace `kb`.

**GW-16.** A target that is the first segment of one of the server's plugin namespaces, such as
`kb+` on a server with the namespace `kb` or `kb/inner`, cannot be served. `skill://kb/kb/x` is both
the namespace's `kb/x`, written for the target, and the plain address of its `kb/kb/x`, and nothing
in the text tells them apart. GW-13's reading holds: the address is the target's. The first time the
server builds its plugins for such a prefix (GW-6), it logs one warning on `kubed.mcp.plugins`, once
per target for the server's life: `gateway target '<target>' is also a plugin namespace: its
skill://<target>/ addresses cannot be told from the gateway's form, so serve this server under
another target`. The other schemes are unaffected, since `kb+prompt://kb/x` has one reading.
