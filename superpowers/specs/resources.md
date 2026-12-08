# Resource libraries

A server's own resources, declared as a library: one scheme, the folders under it, the items in
them and a few special entries, answered by code that sees the request. kubed-mcp registers a
library, lists it, serves it, renders its folders, writes its addresses in the gateway's form and
documents it, as it does for a plugin's skills. This area covers the library interface, its
entry-point group, `mcp.add_library`, the folders and indexes, the listing, `resource_link`,
completion and the generated Resources page.

## Use cases

- Hotline serves `a2a://` as a library: its agents, its tasks and its inbox are collections, and
  `a2a://inbox/_next` is a special that hands a reader its next message. A model reads the
  listings and the cards and acts only through the one tool that sends.
- selenium-flow's `workspace://`, `session://`, `flow://` and `secret://` are libraries, each a
  collection and an item template, and the hints a tool returns name addresses that carry the
  request's gateway prefix.
- A hint behind a gateway prefix, such as `flow://flows/{name}: read it for the steps`, names the
  address the gateway routes back, because the server writes it through the library's form and
  not as plain text.
- A project that ships a plugin and a library registers both, and a skill that names a library's
  address and a tool result that names it carry the same address.
- A client that cannot read resources sets `X-MCP-Resources: off` and reads a library through
  `list_resources` and `read_resource`, as it reads everything else.

## Neighbours

**RES-1.** Delivery of what a library serves, the resource tools and the
listing rules are [delivery](delivery.md)'s (DLV-6, DLV-8). The gateway prefix is
[gateway](gateway.md)'s (GW-4, GW-5, GW-13). Folders and indexes for a skill are
[skills](skills.md)'s (SKL-11 to SKL-18), and a library's are rendered the same way (RES-8). The
reserved plugin schemes are [plugins](plugins.md)'s (PLUG-72). How a pluggable interface and its
entry-point group are declared is [entry points](entrypoints.md)'s (ENT-2, ENT-9). A library that
keeps messages for a reader uses [queue](queue.md)'s `Inbox`. The Resources page is
[docs generation](docgen.md)'s (DOC-6).

## The library

**RES-2.** A **library** is a `Library` subclass that declares one scheme it owns and the tree under
it. Its decorated methods declare the tree and are its hooks:
- `collection(path)`: a folder, such as `a2a://agents`, whose hook lists its entries (its address
  reads as a folder by RES-8; until then it is a miss);
- `item(path)`: a template, such as `a2a://tasks/{task_id}`, whose hook reads one;
- `special(path)`: a `_`-named entry with its own meaning, such as `a2a://inbox/_next`.

A path may hold `{name}`, one segment, and `{+name}`, the rest of the path. An item need not sit in
a declared collection. Of the templates that match an address, the one with more literal
characters (those outside the `{...}` variables) is read, then the one declared first; a node with
no variable wins over any template, so a special beats any item template. A literal `_` segment is a special's alone, and the names `_index.md`,
`_index.json` and `_manifest` are kubed-mcp's in every folder (RES-8): no library declares them. A
scheme follows RFC 3986 in lowercase and has no `+`, which the gateway's prefix uses (GW-13).

**RES-3.** A library's code is a per-request hook, `(self, caller, <each path variable, by its name>)`. It lists a
collection, and reads an item or a special, for a `Caller`, which holds `delivery` (the resolved
delivery inputs, DLV-3), `query` and `headers` (the raw values, empty off HTTP, header names
lowercased, no `header_prefix` alias applied), `client_info` (the raw clientInfo) and `prefix` (the
gateway prefix, GW-2). The resolved client is a field #175 may add. A library filters what it lists
and reads by its own rules, such as a tenant or a selection, and a second request resolved
differently may see a different listing. A hook raises `NotFound`, or returns `None`, for a URI it
has nothing at. Variables are passed by keyword, named exactly as in the path.

**RES-4.** Libraries are the entry-point group `resources.<project>.kubed.io` (ENT-2), where
`<project>` is the server's own name, lowercased, with each run of characters outside `a-z`, `0-9`,
`.`, `_` and `-` made a `-`, and trimmed of `-` and `.` at either end; a name with nothing left has
no group (`resources.hotline.kubed.io` for `Hotline`), so two servers in one environment never load
each other's libraries. An entry's name is
its scheme. Installed libraries load at construction: the class is imported then, and the
container builds it (ENT-1, ENT-10) on its first read, never at start. `mcp.add_library(library)`
takes an instance and returns it, as `add_plugin` adds a plugin folder (APP-12) in code, and the
server uses the instance as given; a class is an entry point's, and `add_library` refuses it with
a `TypeError`.

**RES-5.** A library's scheme is reserved, as the plugin schemes are (PLUG-72):
- once the server has a library, `mcp.resource` refuses a resource or template under its scheme,
  compared in lowercase, with a `ValueError`;
- a server that already has a resource or template of its own under a library's scheme cannot
  add that library: it is refused with a `LibraryError` (a `ValueError`) naming the scheme and the
  resource;
- the schemes `skill`, `prompt`, `agent`, `rule` and `ui` are never a library's (`RESERVED_SCHEMES`).

A library that cannot be added raises a `LibraryError` saying `library <module.Class> is not added:`
and then one of:
- `it declares no scheme`;
- `scheme '<s>' is not a lowercase RFC 3986 scheme without "+": a letter, then letters, digits, "."
  or "-"`;
- `scheme '<s>' belongs to <owner>`, the owner being the plugins (`skill://`, `prompt://`,
  `agent://` and `rule://` are theirs) or MCP Apps (`ui://` is for a host to draw).

**RES-6.** Two libraries cannot share a scheme. A second library on a scheme added in code is a
`LibraryError` that says `<scheme>:// is already served by library <other>`, naming the
distribution when the other came from an entry point. An installed twin is ENT-5's `TypeError`
naming both distributions, because the entry's name is its scheme.

**RES-7.** A server that has a plugin and a library loads both (APP-12, RES-4). They
share the request's delivery and its gateway form, so a skill that names a library's address and a
hint a tool returns name the same address. The two resource tools, `list_resources` and
`read_resource`, are served for a library as for a plugin (DLV-6).

## Folders

**RES-8.** *(proposed)* Every collection is a directory resource, and beside it are
`_index.md`, for a model to read, and `_index.json`, structured. Both are rendered from the
library's hook listing for the request, as a skill folder's are (SKL-15): `_index.md` has one
`<uri>: <description>` line per child, and `_index.json` has the same children as wire resources.
A collection's `_index.md` names its item template, such as `a2a://tasks/{task_id}`, so a
client that reads only through tools learns the pattern. A library's folders are served by
`resources/directory/read` as a skill's are: whichever layer bound the method serves them, and the
library layer binds it when no plugin extension has. A read of a folder's own URI fails as a
missing one and names the index (SKL-18). The names `_index.md`, `_index.json` and `_manifest`
are kubed-mcp's in every folder (RES-2).

## Delivery

**RES-9.** *(proposed)* A library's resources are served and listed by DLV's rules for the
server's own resources (DLV-6, DLV-8): its collections and its listed specials are its rows in
`resources/list`, and in `list_resources` when the request's resources are `off`. Its items are
not listed one by one: they come through the collection's index (RES-8) or its template in
`resources/templates/list`. `X-MCP-Listed`, `X-MCP-Via` and `X-MCP-Max` do not apply to a library.
A read of any of them is `resources/read`, and `read_resource` when the tools stand in. Folders
and indexes are not listed (DLV-8).

**RES-10.** *(proposed)* A special may be marked unlisted: it is reachable by its exact address
and never appears in a listing, a template listing or an index. That is for a read that has an
effect, such as a cursor that hands a reader its next message (`a2a://inbox/_next`). A listing
that consumes nothing reads without taking (QUE-13).

**RES-11.** *(proposed)* A tool result may carry a link to a library address. A helper builds it
from the address with the request's prefix already applied (RES-14), with annotations, and adds
the same address as text so a client that ignores `resource_link` still has it. The prefix is
written once, never twice.

**RES-12.** *(proposed)* A library answers completion of its templates' values
(`completion/complete`) from its hook, for the request's caller (RES-3).

## The gateway

**RES-13.** *(proposed)* A library's scheme is a scheme the plugins serve, for the gateway's two
text rules, and kubed-mcp, not the library's author, writes the prefix:
- incoming: GW-4 takes the request's prefix off a read of a library address, so the hook sees the
  plain address;
- text the plugin layer builds, such as an index of a library's folders: GW-5's rule applies to a
  library's scheme, in the form GW-13 gives.

**RES-14.** *(proposed)* kubed-mcp writes the request's prefix into every library address in what
the server sends, by one rewriter and GW-5's matching rule (an address is rewritten only where its
scheme doesn't follow a letter, digit, `+`, `-` or `.`, and one already prefixed is not prefixed
again, GW-13), because a gateway rewrites no tool result (DLV-6):
- in a tool result's text content, in a `resource_link`'s `uri` and in each `list_resources` row's
  `uri`;
- in a tool's description and in the server's instructions.

A structured address in a protocol result (`resources/list`, `resources/templates/list`,
`resources/read`'s `uri` and `skills/get`) is never prefixed, since the gateway writes it itself
(GW-8). `kubed.mcp.gateway.prefixed`, `unprefixed` and `prefix()` (GW-11) treat a library's
scheme as a plugin scheme.

## Docs

**RES-15.** *(proposed)* `python -m kubed.mcp.docs` writes a `Resources.md` page beside `Tools.md`
for a server that has a library (DOC-6): each library's scheme, its collections, items and
specials, with what each does.
