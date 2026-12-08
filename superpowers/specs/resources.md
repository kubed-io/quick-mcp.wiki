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

**RES-1.** *(proposed)* Delivery of what a library serves, the resource tools and the
listing rules are [delivery](delivery.md)'s (DLV-6, DLV-8). The gateway prefix is
[gateway](gateway.md)'s (GW-4, GW-5, GW-13). Folders and indexes for a skill are
[skills](skills.md)'s (SKL-11 to SKL-18), and a library's are rendered the same way (RES-8). The
reserved plugin schemes are [plugins](plugins.md)'s (PLUG-72). How a pluggable interface and its
entry-point group are declared is [entry points](entrypoints.md)'s (ENT-2, ENT-9). A library that
keeps messages for a reader uses [queue](queue.md)'s `Inbox`. The Resources page is
[docs generation](docgen.md)'s (DOC-6).

## The library

**RES-2.** *(proposed)* A **library** declares one scheme it owns and the tree under it:
- **collections**: folders, each a directory resource;
- **items**: templates under a collection, such as `a2a://tasks/{task_id}`;
- **specials**: `_`-named entries with their own meaning, such as `a2a://inbox/_next`. The names
  `_index.md`, `_index.json` and `_manifest` are kubed-mcp's in every folder (RES-8), and no
  library declares them.

A scheme follows RFC 3986.

**RES-3.** *(proposed)* A library's code is a per-request hook. It lists a collection, and reads
an item or a special, for the request's resolved caller: the delivery inputs (DLV-3), the gateway
prefix (GW-2), and the client once the server resolves one. A library filters what it lists and
reads by its own rules, such as a tenant or a selection, and a second request resolved differently
may see a different listing.

**RES-4.** *(proposed)* Libraries are the entry-point group `resources.<project>.kubed.io`
(ENT-2), and a server's built-in libraries register in it as an installed one does. A library is
built by the container (ENT-1, ENT-10). `mcp.add_library(library)` adds one in code, as
`add_plugin` adds a plugin folder (APP-12), and returns it.

**RES-5.** *(proposed)* A library's scheme is reserved, as the plugin schemes are (PLUG-72):
- once the server has a library, `mcp.resource` refuses a resource or template under its scheme,
  compared in lowercase, with a `ValueError`;
- a server that already has a resource or template of its own under a library's scheme cannot
  add that library, and says so;
- the plugin schemes, `skill://`, `prompt://`, `agent://` and `rule://`, are no library's.

**RES-6.** *(proposed)* Two libraries cannot share a scheme: adding the second is a `ValueError`
naming both, whether they come from an entry point or from `mcp.add_library`.

**RES-7.** *(proposed)* A server that has a plugin and a library loads both (APP-12, RES-4). They
share the request's delivery and its gateway form, so a skill that names a library's address and a
hint a tool returns name the same address.

## Folders

**RES-8.** *(proposed)* Every collection is a directory resource, and beside it are
`_index.md`, for a model to read, and `_index.json`, structured. Both are rendered from the
library's hook listing for the request, as a skill folder's are (SKL-15): `_index.md` has one
`<uri>: <description>` line per child, and `_index.json` has the same children as wire resources.
A read of a folder's own URI fails as a missing one and names the index (SKL-18). The names
`_index.md`, `_index.json` and `_manifest` are kubed-mcp's in every folder (RES-2).

## Delivery

**RES-9.** *(proposed)* A library's resources are served and listed by DLV's rules for the
server's own resources (DLV-6, DLV-8): its rows appear in `resources/list`, its item templates in
`resources/templates/list`, and its rows in `list_resources` when the request's resources are
`off`. A read of any of them is `resources/read`, and `read_resource` when the tools stand in.
Folders and indexes are not listed (DLV-8).

**RES-10.** *(proposed)* A special may be marked unlisted: it is reachable by its exact address
and never appears in a listing, a template listing or an index. That is for a read that has an
effect, such as a cursor that hands a reader its next message (`a2a://inbox/_next`). A listing
that consumes nothing reads without taking (QUE-13).

**RES-11.** *(proposed)* A tool result may carry a link to a library address. A helper builds it
from the address, prefixed for the request (RES-14), with annotations, and adds the same address
as text so a client that ignores `resource_link` still has it.

**RES-12.** *(proposed)* A library answers completion of its templates' values
(`completion/complete`) from its hook, for the request's caller (RES-3).

## The gateway

**RES-13.** *(proposed)* A library's scheme is a scheme the plugins serve, for the gateway's two
rules: GW-4 takes the request's prefix off an incoming address of it before the library is asked,
so the hook sees the plain address, and GW-5 writes the prefix into every address of it in the
text the server serves, in the form GW-13 gives.

**RES-14.** *(proposed)* Every address a library writes carries the request's prefix: in a tool
result, a hint, the instructions, an index and a `resource_link`. A structured address, a
listing row's `uri` and a template's `uriTemplate`, is never prefixed, since the gateway writes it
itself (GW-8). `kubed.mcp.gateway.prefixed`, `unprefixed` and `prefix()` (GW-11) treat a library's
scheme as a plugin scheme.

## Docs

**RES-15.** *(proposed)* `python -m kubed.mcp.docs` writes a `Resources.md` page beside `Tools.md`
for a server that has a library (DOC-6): each library's scheme, its collections, items and
specials, with what each does.
