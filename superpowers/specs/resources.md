# Resource libraries

A server's own resources, declared as a library: one scheme, the folders under it, the items in
them and a few special entries, answered by code that sees the request. kubed-mcp registers a
library, lists it, serves it, renders its folders, writes its addresses in the gateway's form and
documents it, as it does for a plugin's skills. This area covers the library interface, its
entry-point group, `mcp.add_library`, the folders and indexes, the listing, `resource_link`,
completion and the generated Resources page.

## Use cases

- A server serves `notes://` as a library: its shelves, its entries and its queue are collections,
  and `notes://queue/_next` is a special that hands a reader its next note. A model reads the
  listings and the cards and acts only through the one tool that sends.
- A server serves several libraries, `notes://` and `files://` among them, each a collection and an
  item template, and the hints a tool returns name addresses that carry the request's gateway
  prefix.
- A hint behind a gateway prefix, such as `notes://shelves/{name}: read it for the steps`, names the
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
- `collection(path)`: a folder, such as `notes://shelves`, whose hook lists its entries (its address
  is a folder, RES-8);
- `item(path)`: a template, such as `notes://entries/{entry_id}`, whose hook reads one;
- `special(path)`: a `_`-named entry with its own meaning, such as `notes://queue/_next`.

A path may hold `{name}`, one segment, and `{+name}`, the rest of the path. An item need not sit in
a declared collection. Of the templates that match an address, the one with more literal
characters (those outside the `{...}` variables) is read, then the one declared first; a node with
no variable wins over any template, so a special beats any item template. That order covers every
node, a collection's included. A literal `_` segment is a special's alone, and the names
`_index.md`, `_index.json` and `_manifest` are kubed-mcp's in every folder (RES-8): no library
declares them, and none is ever a template's value; any other `_x` value reaches the hook, which
answers `NotFound` for one it does not know. A
scheme follows RFC 3986 in lowercase and has no `+`, which the gateway's prefix uses (GW-13).

A declaration that is wrong is a `LibraryError`: an empty path, or one with a scheme, a leading
or trailing `/`, an empty segment, a query or a fragment; a segment that mixes literal text with a
variable (`id-{n}`); a variable used twice in one path; a `_`-led segment in a collection or an item, or a special whose last segment is
not `_`-led; two nodes of one shape (`{a}` and `{b}` in the same place); and a hook that is not
`(self, caller, <the path's variables, in path order>)`.

**RES-3.** A library's code is a per-request hook, `(self, caller, <each path variable, by its name>)`. It lists a
collection, and reads an item or a special, for a `Caller`, which holds `delivery` (the resolved
delivery inputs, DLV-3), `query` and `headers` (the raw values, empty off HTTP, header names
lowercased, no `header_prefix` alias applied), `client_info` (the raw clientInfo) and `prefix` (the
gateway prefix, GW-2). The resolved client is a field #175 may add. A library filters what it lists
and reads by its own rules, such as the caller's own header, and a second request resolved
differently may see a different listing. A hook raises `NotFound`, or returns `None`, for a URI it
has nothing at, and `NotFound("reason")` says why (RES-24). Variables are passed by keyword, named exactly as in the path.

**RES-4.** Libraries are the entry-point group `resources.<project>.kubed.io` (ENT-2), where
`<project>` is the server's own name, lowercased, with each run of characters outside `a-z`, `0-9`,
`.`, `_` and `-` made a `-`, and trimmed of `-` and `.` at either end; a name with nothing left has
no group (`resources.notes.kubed.io` for `Notes`), so two servers in one environment never load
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
- the schemes `skill`, `prompt`, `agent`, `rule` and `ui` are never a library's
  (`RESERVED_SCHEMES`);
- a library whose `resources/directory/read` cannot be bound, before serving starts, is refused
  with a `LibraryError` and adds nothing: it is not recorded and serves no provider.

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

**RES-8.** Every collection is a directory resource, and beside it are `_index.md`, for a model to
read, and `_index.json`, structured. Both are rendered from the collection hook's listing for the
request, as a skill folder's are (SKL-15), and the hook runs when an index or the folder is read,
never at a lookup, and nothing is kept between reads.
- A folder's rows are the hook's entries in the hook's order (a queue is oldest first), a repeated
  address dropped, then the collection's own nodes with no variable left once the folder's
  variables are filled in from its address (a listed special, a fixed item, a sub-collection), in
  declaration order. An unlisted special is never a row (RES-10).
- `_index.md` has one `<uri>: <description>` line per row, then one line per template of the
  collection's nodes that keep a variable, such as `notes://entries/{entry_id}` or
  `notes://{path*}` (a rest-of-path variable is spelled `{path*}`), so a client that reads only
  through tools learns the pattern. `_index.json` has the rows as wire resources, and no templates.
- A node belongs to the collection whose path is the longest proper prefix of its own, segment by
  segment as written; a node under no collection belongs to none.
- An `Entry`'s path is relative to the scheme: it is not empty, has no `://`, no leading or
  trailing `/`, no empty segment, and its last segment is not `_index.md`, `_index.json` or
  `_manifest`. A hook that returns one fails its read.
- A hook that raises anything but `NotFound` is logged at error, masked as LOG-8 says, and the read
  answers `Internal server error`, never the hook's text. A hook that raises `NotFound` or returns
  `None` has no folder there, its reason in the miss when it gave one (RES-24), and a library's
  miss, an index's included, is logged at debug.

A library's folders are served by `resources/directory/read` as a skill's are. With its first
library the server registers the extension `io.kubed/resources`, whose setting is `directoryRead:
true`, and it binds the method unless an extension registered before it has (SKL-20, PLUG-68). A
library added after serving starts is still served, its indexes and folder miss too. It warns,
`resources/directory/read is not bound for library <module.Class>: it was added after serving
started`, only when no extension holds the method; one that does (a plugin's) already answers the
library's folders, and the method stays as it was. A read of a folder's own URI fails as a missing
one, names its `_index.md`, and runs the collection hook once (SKL-18). The names `_index.md`,
`_index.json` and `_manifest` are kubed-mcp's in every folder (RES-2).

## Delivery

**RES-9.** A library's resources are served and listed by DLV's rules for the server's own
resources (DLV-6, DLV-8). Every listed node with no variable is a row of `resources/list`, and so
of `list_resources`: each collection, each listed special, and each item with no variable
(`notes://schema`), under a collection or not, so that it is findable. A collection's row is
spelled as a folder's child row is in a folder read or index (SKL-18): the folder's URI with no
trailing slash, `notes://queue`, with `inode/directory`; a plugin folder is never a row of its own,
and a read of a collection's bare address is the folder miss that names its `_index.md`. A row's
media type is the one its node declares, and a node that declares none lists none. Every listed
node with a variable is a row of `resources/templates/list`, in FastMCP's spelling of its address
(`{path*}` for `{+path}`), a collection with a variable (`notes://{owner}/files`) included, with
`inode/directory`. Items are not listed one by one: they come through the collection's index
(RES-8) or their template. Rows and templates are made from the declarations alone, in the order
the libraries were added and then declared: no hook runs for a listing. `X-MCP-Listed`,
`X-MCP-Via` and `X-MCP-Max` do not apply to a library, and the cap never counts a library row. A
collection's indexes are not listed (DLV-8). A read of any of them is `resources/read`, and
`read_resource` when the tools stand in.

**RES-10.** A special may be marked unlisted, `special(path, ..., listed=False)`: it is reachable
by its exact address and never appears in a listing, a template listing or an index; a collection
and an item are always listed. That is for a read that has an effect, such as a cursor that hands
a reader its next message (`notes://queue/_next`). A listing that consumes nothing reads without
taking (QUE-13).

**RES-11.** A tool result may carry a link to a library address.
`kubed.mcp.resources.resource_link(uri, *, name, title, description, mime_type, annotations)`
builds it as two blocks: a `ResourceLink` whose `uri` has the request's prefix applied, in every
served scheme and, for a skill, in the `skill://<target>/` form (GW-13), and a text line
`<uri>[: <description>]` so a client that ignores `resource_link` still has the address. `name`
defaults to the plain address less its `<scheme>://`; `annotations` is a mapping or an
`Annotations`. The prefix is written once, never twice, and off a request `uri` is as given. The
function imports the MCP SDK when it is called (FAC-11).

**RES-12.** A library answers completion of its templates' values (`completion/complete`) for
the request's caller (RES-3). A template's values come from the folder of its nearest collection
(RES-8), the rows that match the template, read for the caller, with the template's other
variables filled in from the request's other values and each value kept only when it starts with
what is typed so far, in the folder's order, none repeated, at most 100 of them with `total` and
`hasMore` when there are more. Only that collection's hook runs: no
item or special hook does, so completion consumes nothing, and it shows nothing the listing hides: a template FastMCP's
visibility hides for the caller completes nothing, as in FastMCP's own handler. An
unlisted special, a template under no collection (`notes://entries/{entry_id}`), an argument the
template does not have, and a collection whose own variables are not all given complete nothing:
the answer is empty. A `ref.uri` carrying a gateway prefix is taken as GW-4 takes an address. A
reference that is not a library's template goes to the server's own completion handler, which
keeps every other reference, set before or after the first library. The answer is a dict, as the
SDK's runner returns FastMCP's own, so an `AuthMiddleware` added before the first library can empty
it; middleware added after the first library does not see a library's completions.

**RES-26.** A folder's rows (`resources/directory/read`) and a completion's values
(`completion/complete`, RES-12) are answered from the collection hook's listing for the caller.
Neither is a `resources/read`, so a server's `on_read_resource` middleware never sees them. A
folder's `_index.md` and `_index.json` are reads, and it does see them. A server that scrubs or
refuses what a read returns therefore does one of two things. It does the same in `on_request` for
those two methods, added before the first library so that it sees completion (RES-12). Or the
library scrubs its rows in its collection hook, which every one of the three runs.

## The gateway

**RES-13.** A library's scheme is a scheme the plugins serve, for the gateway's two text rules,
and kubed-mcp, not the library's author, writes the prefix:
- incoming: GW-4 takes the request's prefix off a read of a library address, in any case of its
  scheme (GW-15), so the hook sees the plain address;
- text the library layer serves: a hook's text (a `str`, a text content it returns (RES-23), or the
  JSON of a value, never bytes) and both indexes of a folder are written by GW-5's rule, in the form GW-13 gives, in every served
  scheme, the plugins' included.

**RES-14.** kubed-mcp writes the request's prefix into every library address in what the server
sends, by GW-5's matching rule (an address is rewritten only where its scheme doesn't follow a
letter, digit, `+`, `-` or `.`, and one already prefixed is not prefixed again, GW-13), because a
gateway rewrites no tool result (DLV-6). In what the tools send it writes every served scheme, the
plugins' too (GW-10), in GW-13's form:
- in a tool result's text content and in the `uri` of a `ResourceLink` block a tool builds itself
  (the `resource_link` helper writes the same, RES-11);
- in a tool's description, on the copy `tools/list` serves.

`list_resources` rows and the server's instructions are written by DLV-6 and DLV-11. A result's
`structured_content` is not written, and neither is the server's own `mcp.prompt` and
`mcp.resource` text as `prompts/get` and `resources/read` serve it (through the `read_resource`
tool it is a tool result, and is written, DLV-6). A `task=True` tool's result, when it runs as a
task, is not written either: it returns through the tasks extension and not through the tool
middleware, so its text stays plain under a prefix. A structured address in a protocol result
(`resources/list`, `resources/templates/list`, `resources/read`'s `uri`, `skills/get` and the rows
of `resources/directory/read`) is never prefixed, since the gateway writes it itself (GW-8).
`kubed.mcp.gateway.prefixed`, `unprefixed` and `prefix()` (GW-11) treat a library's scheme as a
plugin scheme.

## Waiting reads

**RES-16.** An item may declare that its read can wait, `item(path, waits="<method>")`, naming a
method of the library with the item hook's shape, `(self, caller, <the path's variables, in path
order>)`, run for the same caller. It returns `None`, when the value is not in a waiting state, or
an awaitable that finishes when the value changes. An `async def` hook is awaited once for that
value; a plain one's return value is taken as it is, so a hook may return the coroutine itself. A
coroutine is run for the read and cancelled when the wait ends; a Future or Task the library returns
is only no longer waited on, never cancelled, so readers may share one and the library may still
resolve it. What counts as a change is the library's alone; kubed-mcp never polls the value or
compares two reads. A `waits` name that is not a method, or a method of the wrong shape, is a
`LibraryError` when the library is added. `collection()` and `special()` take no `waits`: passing
one is Python's `TypeError` where the node is declared. An item with no `waits` never waits.

**RES-17.** A read of a waiting item takes `?wait=<duration>`, a whole number of at most 10 ASCII
digits followed by `ms`, `s` or `m`, or a bare number of seconds: `30s`, `1500ms`, `2m`, `30`. `0`
is no wait. Nothing else is a duration: no fraction, sign, space, other unit, other script's
digits or longer number. The template row of a waiting item is spelled with the query,
`notes://entries/{entry_id}{?wait}` (RFC 6570), written by kubed-mcp and not declared by the
library, in `resources/templates/list` and in an `_index.md`. A fixed waiting item keeps its
resource row and has a template row beside it, `notes://current{?wait}`. Completion answers the
listed spelling and gives nothing for `wait`. The template a read is matched against is the path
alone, so `wait` never reaches a hook as a variable.

**RES-18.** A read with a wait calls the waits hook. On `None` it answers at once, as a read with no
wait does. Otherwise it waits for the awaitable, the end of the wait or the server's stop, whichever
is first, then runs the item's read for the same caller and answers with what that read returns, the
value as it is after the wait. The one wait covers the hook as well: an `async def` hook that awaits
the change itself, rather than returning it, ends at the same end of the wait or stop. The answer
does not say whether the wait ended. A `NotFound` from the waits hook or its awaitable is the miss
with its reason (RES-24) at once, and the read does not run; one from the read after the wait is
that read's miss. Any other exception from the waits hook or its awaitable, or a hook that returns
anything but `None` or an awaitable (a bound `event.wait` rather than `event.wait()`), or an
awaitable that ends in another awaitable (an `async def` hook behind a plain decorator, taken as a
plain one), is logged at error with its traceback and answers `-32603`, and the read does not run: a
library's fault is never hidden behind a stale value.

**RES-19.** A wait is cut to a cap, in seconds, and the read is still answered. The cap is the
library's `wait_cap`, 30 unless the library sets another, read from the class: an `int` or a
`float`, not a `bool`, finite and above 0, fractions allowed. Any other is refused when the library
is added: `library <who> is not added: wait_cap is a number of seconds above 0, not <repr>`. A cut
is not an error and is not logged.

**RES-20.** A value of `wait` that is not a duration is ignored: the read answers at once, as one
with no wait, and no waits hook runs. It is logged once per session at warning on
`kubed.mcp.resources`, as DLV-5 logs an input's invalid value:
`query parameter wait '<value>' is ignored: the read answers at once`, the value cut to 64
characters. The query is `wait=` alone: a repeated `wait` takes the first, and an empty `wait=` is
a bad value. `?wait` with no `=`, or any other parameter beside it, is RES-25's miss, and so is
`wait` on an item with no `waits`. Nothing is percent-decoded: `30%73` is a bad value, and
`w%61it=1s` is the miss.

**RES-21.** A wait holds its one request and nothing else. A cancelled request stops waiting at
once. A server that stops over HTTP answers every wait at once, with the value as it then is, before
it drains, at the stop that ends APP-15's listen streams, and a wait asked after the stop runs no
waits hook. stdio has no drain: a session that ends cancels its reads. However a wait ends, on a
change, at its end, on a cancel or on the stop, a coroutine still running is cancelled and the
library's `finally` has run before the request is answered or cancelled, so a long-lived server
keeps no waiter for an abandoned read. A Future or Task the library returned is never cancelled: one
reader's end leaves it to the library and to every other reader waiting on it. The prefix is taken
off first (RES-13), so a waiting read behaves the same under a gateway prefix, and the answer's text
is written as any library's is.

**RES-27.** *(proposed)* `kubed.mcp.resources.duration(value)` is RES-17's grammar, for a server
that takes `?wait=` on a route of its own, such as `GET /status?wait=30s`, and means by it what a
library read means: the seconds `value` names as a `float`, `0.0` for `0`, and None for anything
that is not a duration. It is the function a library read parses its wait with, so the two never
drift. Finding the value in a route's query is the route's: RES-20's rule that any other parameter
is a miss is a library address's, and a route's query has parameters of its own. Importing it loads
no FastMCP, MCP SDK or anyio module (FAC-11).

## Library gaps

**RES-22.** An `Entry` takes `meta`, a dict of extra data for its row:
`Entry(path, ..., meta={...})`. A row in `_index.json` and in `resources/directory/read` carries it
as the resource's `_meta`; `_index.md` never does (RES-8), and an empty `meta` is none. Each key is
in the library's own namespace: `<prefix>/<name>`, MCP's `_meta` key form, with a reverse-domain
prefix of two labels or more, such as `com.example.notes/pinned`. Refused, with a `ValueError`
`Entry '<path>' meta: <why>` when the `Entry` is made:
- a key with no prefix or a one-label one (`pinned`, `notes/pinned`), or not MCP's key form;
- a key under `io.kubed/`, kubed-mcp's own (`io.kubed/agent`), compared in lowercase;
- a key whose prefix has a label `mcp` or `modelcontextprotocol`, in any place: MCP's;
- a `meta` that is not a dict, or not JSON (a set, `NaN`).

A hook that makes such an `Entry` fails its read as one with a bad path does (RES-8). Under a
gateway prefix `_index.json` is written as every index is (RES-13), its `_meta` values included;
the rows of `resources/directory/read` are not (RES-14).

**RES-23.** An item or special hook may return a `ResourceContent` or a `ResourceResult` (from
`fastmcp.resources`), and kubed-mcp serves it as given: its own media type, not the node's declared
one, and its `_meta`, every content of a result. Any other value is served as before, with the
node's type. A text content has its addresses prefixed as every library's text does (RES-13), on a
copy: what the hook returned is never changed, so a library may return one it keeps.

**RES-24.** `NotFound("reason")` raised by a hook, a collection's, an item's or a special's, answers
the read as a miss that carries the reason after `: `:
- `Resource not found: '<uri>': <reason>` for `resources/read` of an item, a special, a
  collection's own address or one of its indexes, and so for the `read_resource` tool (DLV-6);
- `Directory not found: <reason>` for `resources/directory/read` (SKL-14).

`NotFound()` and `NotFound("")` answer the plain miss as before: their `reason` is None. The miss
is still `-32602`, with `data` `{"uri": <uri>}` on a read, and is logged at debug. Behind a gateway
it names the address as sent (GW-4). A reason is a clause after `: `, and a folder's hint (SKL-18) a
sentence after `. `: the two never meet, since a collection that gives a reason has no folder there.
A reason is written for the caller, who reads it as given, unprefixed in `resources/read`; the
`read_resource` tool's miss is a tool error, and its reason is written there (GW-17). Any other exception a hook
raises is logged at error with its traceback, masked as LOG-8 says, and answers
`-32603` `Internal server error`, never its text (RES-8), an item's and a special's as a
collection's, whatever `mask_error_details` is.

**RES-25.** A read of a library address that carries a query, `?` and what follows it, an empty one
included, is a miss naming the address, and no hook runs:
`Resource not found: '<uri>': a library address takes no query`. That holds for an item, a
special, a fixed item, a collection's own address and its indexes, and for the `read_resource`
tool; `resources/directory/read` of a folder with a query answers
`Directory not found: a library address takes no query`. A fragment is not a query,
nor is a `?` inside one, though a `?` inside a fragment on an item with a path variable is FastMCP's
to parse (its template read re-spells it as a query, a known gap). A query on another scheme, the
server's own resource's included, is that resource's. The check is made after the prefix is taken
off (RES-13), so a prefixed address and a plain one answer alike, each named as sent. A query the
item declares, `?wait=` alone on a waiting item, is read as RES-16 to RES-21 say and is no miss; a
directory read with any query is still the miss.

## Docs

**RES-15.** `python -m kubed.mcp.docs` writes a `Resources.md` page beside `Tools.md` for a server
that has a library (DOC-6): a table of each library's scheme, class and first docstring line, then
a section per scheme with the class's own docstring, never a base's, and a table of every node, an
unlisted special included and marked so, with its address in the listing's spelling (a waiting
item's ends in `{?wait}`, RES-17), its kind, its media type and what it does. Library completion is answered by kubed-mcp's middleware, with the
request's caller, before FastMCP's one completion handler (RES-12). Middleware added after the
first library does not see its completions.
