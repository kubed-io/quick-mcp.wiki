# Resource libraries design (2026-12-08)

> **History.** A design talk with Dr K on 2026-12-08, held while Hotline's #15 was being finished.
> It started from Hotline's tools and grew into how every kubed-mcp server should serve what it
> serves. It is Epic 11, kubed-io/quick-mcp#176. Its requirements go into the spec as *(proposed)*:
> the new [Resources](../specs/resources.md) area (RES-1 to RES-15), GW-4, GW-5, GW-10 and GW-11,
> DLV-6 to DLV-8, PLUG-72's pointer, QUE-13 and QUE-14 (`peek` and `pending`), and DOC-2 and
> DOC-6. A review the same day settled who writes the prefix (kubed-mcp: RES-13, RES-14), the two
> delivery tools for a library-only server (DLV-6, DLV-7), the reserved schemes (RES-5), what a
> library lists (RES-9) and how its folders are read (RES-8).
> Epic 11 is built (#177 to #181). It left a `task=True` tool's result text under a prefix, the
> server's own `mcp.prompt` and `mcp.resource` text under a prefix, the plugin layer's half-added
> `add_extension`, resource subscriptions (§5), and `a2a://tasks/{task_id}` completing nothing.
> Hotline's side is its own design, `2026-12-08-resources-first-design` in Hotline's wiki.

## 1. Intent

Dr K's words, condensed:

- In the end the most important tool is the action (Hotline's `send_message`, selenium-flow's
  browser actions). Everything a model reads is a resource: listings, cards, tasks, an inbox.
- mcp-kb and selenium-flow already follow this. Neither defines its own list or get tools, and
  both lean on kubed-mcp's `list_resources` and `read_resource` (DLV-6).
- A server should only have to register "resources". kubed-mcp does the bulk of the work, as it
  already does for plugins: registering, delivering, and showing or hiding the two resource tools
  by header, parameter, client and config. That is the resources mode and the two delivery tools
  (DLV-6, DLV-7); what a library lists is its own (RES-9).
- The "server part" of an address, which took real effort to get right for mcp-kb and
  selenium-flow, must hold for these resources too.
- One clear alignment across all four projects: each handles resources the same way.

## 2. What exists (researched 2026-12-08)

- **Delivery (DLV).** `list_resources()` and `read_resource(uri)` serve every resource the
  server has (DLV-6). They are listed only when the request's resources mode is `off`, and are
  callable by name either way. The mode is resolved once per request (DLV-13), in this order:
  1. the prefixed header, then `X-MCP-Resources`, then `?resources=`;
  2. `delivery_default(fn)`, given `clientInfo` (DLV-14);
  3. the config's `delivery` section;
  4. the known-clients table (DLV-15), then the default.
  `Listed`, `Via` and `Max` shape plugin listings (DLV-8, DLV-9, DLV-18).
- **Plugins.** They own `skill://`, `prompt://`, `agent://` and `rule://`, and `mcp.resource`
  refuses those schemes once a plugin is loaded (PLUG-72). Every folder is a directory resource,
  with `_index.md`, `_index.json` and `_manifest` beside its files (SKL-11 to SKL-18, PLUG-68).
- **The gateway (GW).** agentgateway puts its target into every address it passes:
  `skill://x` becomes `skill://kb/x`, and any other scheme becomes `kb+prompt://x` (GW-13).
  kubed-mcp takes the prefix off incoming reads (GW-4) and writes it into outgoing text (GW-5),
  for the plugin schemes only. "The server's own resources, tools and prompts … are not
  rewritten" (GW-10). A server that writes its own addresses prefixes them itself, with
  `gateway.prefixed` (GW-11).
- **The servers today:**
  - **mcp-kb** subclasses a provider for `skill://{library}/{+path}`, and prefixes its own text.
  - **selenium-flow** registers `workspace://`, `session://`, `flow://` and `secret://` with plain
    `mcp.resource`: a collection plus an item template, such as `flow://flows` and
    `flow://flows/{name}`. Its hints name URIs as plain text (`flow://flows/{name}: read it for
    the steps`), and it does not prefix them, so on a multiplexed route they name addresses the
    gateway doesn't route back.
  - **Hotline** has `task://` and `card://`, both by hand.
- **MCP itself (2025-11-25).**
  - A tool result may carry a `resource_link`, with the same annotations as a resource.
  - Custom schemes must follow RFC 3986.
  - Subscriptions exist (`resources/subscribe`, `notifications/resources/updated`), but no
    kubed-mcp server implements them.
  - The spec says nothing about reads having side effects. The client chooses when to read.

## 3. Decisions

### 3.1 A resource library is an interface beside plugins (Dr K)

- A **library** declares one scheme it owns and the tree under it:
  - **collections**: folders, each a directory resource;
  - **items**: templates under a collection, such as `a2a://tasks/{task_id}`;
  - **specials**: `_`-named entries with their own meaning, such as Hotline's `a2a://inbox/_next`.
    The names `_index.md`, `_index.json` and `_manifest` are kubed-mcp's in every folder.
- Its code is a **per-request hook**: it lists a collection and reads an item or a special for the
  request's resolved caller (the delivery inputs, the gateway prefix, and the client of #175 once
  that exists). A library filters by its own rules, such as Hotline's tenant and selection.
- Libraries are found through the entry-point group `resources.<project>.kubed.io` (the house
  rule for pluggable interfaces), and built-ins register the same way. `mcp.add_library(...)` is
  the in-code form, the way `add_plugin` is for folders.
- A library's scheme is reserved as the plugin schemes are: `mcp.resource` refuses it, and two
  libraries can't share a scheme. A library may not take `skill`, `prompt`, `agent`, `rule` or
  `ui` (RES-5, PLUG-72).
- `mcp.add_library(library)` takes an instance; one found through the group is a class that the
  container builds (RES-4).

### 3.2 kubed-mcp does the heavy lifting (Dr K)

For a library, kubed-mcp provides:
- **Folders:** a collection's `_index.md` (for a model to read) and `_index.json` (structured),
  rendered from the hook's listing, as SKL-11 to SKL-18 render a skill folder's.
- **Delivery:** the same resources mode and the same two delivery tools as plugins (DLV-6,
  DLV-7), so a client that cannot read resources still reads a library. A library lists its
  collections and its listed specials in `resources/list`, and in `list_resources` when resources
  are `off`. Its items are not listed one by one: they come through a collection's index, which
  names the item template (`a2a://tasks/{task_id}`), or `resources/templates/list`. `Listed`,
  `Via` and `Max` do not apply to a library (RES-9). A special may be marked unlisted: reachable,
  never listed. That's for a read with an effect, such as a cursor.
- **Directory reads:** a library's folders answer `resources/directory/read`, bound by the
  library layer when no plugin extension has bound it (RES-8).
- **The gateway:** kubed-mcp writes the prefix, not the library's author. GW-4 takes it off a read
  (RES-13), GW-5's rule covers the text the plugin layer builds, and one rewriter writes it into
  every library address in a tool result's text, a `resource_link`'s `uri`, a `list_resources`
  row, a tool's description and the instructions, because a gateway rewrites no tool result
  (RES-14, DLV-6). A structured address in a protocol result is the gateway's own (GW-8).
- **`resource_link`:** a helper that builds a tool-result link from a library address, prefixed
  for the request, with annotations, and the same address as text for clients that ignore links.
- **Completion** of template values (`completion/complete`) from the hook.
- **Docs:** a generated Resources page, beside Tools.md (DOC).

### 3.3 Plugins and libraries load together (Dr K)

A project that ships a plugin and a library, such as Hotline's `hotline` skill and its `a2a://`
library, registers both. They share the request's delivery and gateway form, so a skill that names
`a2a://inbox/_next` and the hint a tool returns name the same address.

### 3.4 What the four projects do with it

- **Hotline:** its `a2a://` library (agents, tasks, the inbox). Its tools shrink to
  `send_message`. See its own design.
- **selenium-flow:** `workspace://`, `session://`, `flow://` and `secret://` move onto libraries,
  which also fixes its unprefixed hints.
- **mcp-kb:** its `skill://{library}/{+path}` provider is a plugin-layer concern, and stays one.
  Any non-skill resources it adds use a library.
- **kubed-mcp itself:** nothing changes for plugins.

### 3.5 The Inbox gains `peek` and `pending` (for Hotline's cursor)

- `Inbox.peek(box, count)` reads messages without taking them, for a listing that consumes nothing.
- `Inbox.pending(box, reader)` returns the ids a reader holds, taken and not yet acknowledged.
  Hotline's `_next` uses it to acknowledge what it last gave a reader before taking the next one.

## 4. Build order

1. The interface, the entry-point group and `add_library`, with reserved schemes.
2. Folders, indexes and specials.
3. The gateway for library schemes, and the `resource_link` helper.
4. Delivery: listing, unlisted specials, completion and the docs page.
5. `Inbox.peek` and `Inbox.pending` (independent; it can come first).
6. Downstream: Hotline, then selenium-flow.

Prove the use case first: Hotline builds its library against step 1 as it lands, so the
interface comes from real use.

## 5. Not in this design

- Resource subscriptions. They pair with Hotline's wakes, and come after both.
- Writes through resources. A change is always a tool.

## Decided (Dr K, 12-09)

Epic 11 is built. A second caller that serves images (selenium-flow, #280) wanted four more
things of it. Spec rows: RES-22 to RES-25, *(proposed)*; issue: see Epic 11 (#176). Built in #194:
the rows say what was settled, the `_meta` key rule, the miss texts and where a declared query
will be let through.

- **Rich folder rows.** `Entry` gains extra data, `meta`, that lands in each `_index.json` row's
  `_meta` (and in `resources/directory/read`), not in `_index.md`, so a row carries detail beyond
  its description: a flow's parameters, a file's size and link. Two users: selenium-flow's folders,
  and Hotline's planned `a2a://agents` folder. The keys are namespaced by the library's own key,
  as `io.kubed/agent` is for agents (RES-22).
- **A per-read media type.** An item hook may return a `ResourceContent` or `ResourceResult`,
  passed through as given, so a library that serves images reads as `image/png` and not
  `application/octet-stream`. Its text is still prefixed by RES-13 (RES-23).
- **A reason in the miss.** `NotFound("reason")` from a collection or item hook carries its message
  into the miss, in place of `Internal server error` (RES-24).
- **A query on a library address.** A miss naming the address, for every library, except a query
  the item declares, as `?wait=` (RES-16 to RES-21, #192) (RES-25).

### The 2-user rule, by feature

Which of Epic 11's features have two callers. Hotline is the first caller of the library
interface, and selenium-flow is adopting it. The trim question (single-user features) was not
answered on 12-09: the table stays as the record.

| Feature | Used by |
|---|---|
| the library interface, `add_library`, the reserved schemes | Hotline, selenium-flow |
| folders and `_index.md` / `_index.json` | Hotline, selenium-flow (its six listings) |
| rich folder rows, `Entry` `meta` into `_meta` | Hotline (`a2a://agents`), selenium-flow |
| the listing, templates and completion | Hotline, selenium-flow |
| the gateway prefix (GW-4, GW-5, tool-text prefix), `unprefixed` and `prefix()` | Hotline, selenium-flow |
| `special(listed=False)`, unlisted specials | Hotline only |
| `resource_link` | Hotline only |
| `Inbox.peek` and `Inbox.pending` | Hotline only |
| the entry-point group `resources.<project>.kubed.io` | Hotline only (selenium-flow uses `add_library`) |
| the generated Resources page (RES-15) | neither (both write their own docs) |
