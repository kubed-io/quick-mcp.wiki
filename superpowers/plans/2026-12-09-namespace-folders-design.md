# Namespace folders and rendered prompt reads: design (2026-12-09)

> **History.** Proposed 2026-12-09, Dr K, from two gaps another session found on Claude Code
> 2.1.332. Built 12-09 for #198, part of Epic 11 (#176): its rows live in the spec,
> [plugins](../specs/plugins.md) PLUG-79 to PLUG-85, [rules](../specs/rules.md) RUL-19,
> [gateway](../specs/gateway.md) GW-14 and [delivery](../specs/delivery.md) DLV-21. It overtakes
> call 9 of [prompts and agents as resources](2026-11-24-prompts-and-agents-as-resources.md) and
> call 12 of the [rules design](2026-12-02-rules-design.md). Read the body as the design; the spec
> has the present. Dr K answered its five open questions
> on 12-09: see *Decided, Dr K, 12-09*.

## Goal

Two fixes, grounded in what MCP expects and in every decision already made:

1. **Discovery.** From a prompt's or an agent's name a client finds its folder. Every leading
   part of a namespace is a folder, as in a file system: `prompt://superpowers/_index.json` lists
   `ultrapowers`.
2. **Rendered read.** A prompt's address reads rendered, its arguments filled in by the server's
   own renderer: `prompt://superpowers/ultrapowers/spec-approved.md?arguments={"topic":"x"}`.

Dr K, 12-09: "be careful and align this with how MCP resources in the MCP protocol expect this to
work … make sure we don't regress anything by making some decision too fast that contradicts a
previous one."

## Found

### What MCP expects

- **Directories are resources, at every level, readable by URI.** SEP-2640 (Final),
  [*Directory resources*](https://modelcontextprotocol.io/seps/2640-skills-extension): "A
  *directory resource* is a resource whose `mimeType` is `inode/directory`. In a skill namespace
  served as individual files, every directory level is a directory resource … Directory URIs are
  written without a trailing slash. Directory resources need not appear in `resources/list`; they
  are addressable whether listed or not."
- **Hierarchy is found by descending.** Same section: "The result contains every direct child of
  the directory … subdirectories listed as directory resources (`mimeType: "inode/directory"`).
  The listing is not recursive; clients descend by calling the method again on a child
  directory." And: "The method itself is not skill-specific: a server MAY support it on any
  directory resource it serves, under any scheme."
- **A skill's prefix is the server's.** SEP-2640, *Resource Mapping*: in
  `skill://acme/billing/refunds/SKILL.md` "the prefix is `acme/billing`" and "Preceding segments,
  if any, are a server-chosen organizational prefix." The SEP shows the skill root and its
  subfolders as directories; it does not say a prefix level is one. The
  [Skills overview](https://modelcontextprotocol.io/extensions/skills/overview) asks a server to
  "Support every directory in the served skill namespaces when declaring `directoryRead: true`."
- **A folder may read.** Core spec, `resources/read`
  ([2026-07-28](https://modelcontextprotocol.io/specification/2026-07-28/server/resources)):
  "Servers MAY return multiple resource contents … a server could return the contents of several
  files when a directory resource is read." MAY: SKL-18's folder miss is allowed.
- **A read may ask for input.** Same page: "Servers MAY also respond to `resources/read` with an
  `InputRequiredResult` to indicate that additional input is needed before the resource can be
  read."
- **A miss is `-32602`.** The
  [draft](https://modelcontextprotocol.io/specification/draft/server/resources): "If the requested
  resource does not exist, servers MUST return a JSON-RPC error with code `-32602` … clients
  SHOULD also accept `-32002`." 2025-11-25 still said `-32002`.
- **Templates are the protocol's parameterized resource.** "Resource templates allow servers to
  expose parameterized resources using URI templates. Arguments may be auto-completed through the
  completion API." Custom schemes "MUST be in accordance with RFC3986". A query is RFC 3986's;
  RFC 6570 spells it `{?name}`, as RES-17 spells `{?wait}`.
- **Prompts are user-controlled templates.**
  [Prompts](https://modelcontextprotocol.io/specification/draft/server/prompts): "Prompts are
  designed to be user-controlled … This refers to who decides when the prompt is used, not who
  authors its content." `prompts/get` takes `name` and `arguments`, a map of strings; "Missing
  required arguments: `-32602` (Invalid params)". Prompt messages "MAY include links to
  Resources". Nothing in MCP says a prompt is also a resource: that is ours (PLUG-66).
- **No SEP serves prompts or agents as resources, or defines namespaces.** SEP-993 (Namespaces) is
  an open proposal. The [roadmap](https://modelcontextprotocol.io/development/roadmap) names
  "filesystem-like resource semantics (range reads, hierarchical listing)" as File Uploads WG work
  and "Progressive discovery" as Core Primitives WG work. Nothing to align with yet beyond
  SEP-2640's directories.

### What quick-mcp does today

Probed on this branch (c8ae217, FastMCP 4.2.7), a plugin under `superpowers` serving skill `tidy`
and one under `superpowers/ultrapowers` serving `commands/spec-approved.md`,
`agents/review/reviewer.md` and `rules/style.md`:

| Read | Answer |
|---|---|
| `prompts/list` | `superpowers_spec-approved` (PLUG-17, PLUG-63) |
| `prompt://superpowers/_index.json`, `…/_index.md` | `Resource not found` |
| `prompt://superpowers` | `Resource not found`, no folder hint |
| `resources/directory/read` `prompt://superpowers` | `Directory not found` |
| `prompt://superpowers/ultrapowers/_index.json` | the prompt's row, `_meta["io.kubed/prompt"]` with its arguments (PLUG-69) |
| `prompt://superpowers/ultrapowers` | miss naming its `_index.md` (SKL-18) |
| `agent://superpowers/_index.json`, `rule://superpowers/_index.json` | `Resource not found` |
| `agent://superpowers/ultrapowers/_index.json` | one folder row, `agent://superpowers/ultrapowers/review` |
| `skill://superpowers/_index.json`, `resources/directory/read` `skill://superpowers` | not found (SKL-11) |
| `…/spec-approved.md` | the raw file, `{{ topic }}` unfilled (PLUG-66) |
| `…/spec-approved.md?arguments=…` | plain `Resource not found`, no reason |
| `kb+prompt://…?arguments=%7B%22p%22%3A%22a%2Fb%22%7D` | not found: GW-4 step 1 refuses `%2F` anywhere in the address |
| `prompts/get` with `{"topic": "x"}` | `Approve x; …`; the result's `_meta` names the server, `t` |
| one plugin under `superpowers` | `prompt://superpowers/_index.md` lists its file |
| a plugin with no namespace on `selenium-flow` | prompt `spec-approved` at `prompt://selenium-flow/spec-approved.md` |

A raw JSON query sent by FastMCP's client arrives partly percent-encoded
(`{%22topic%22:%20%22a/b%20c%22}`): a server must decode once, whatever the client sent.

### The rows that hold it

- PLUG-68: "The top folder is the namespace: for `grafana/loki`, `prompt://grafana/loki` is a
  folder, and `prompt://grafana` is one only when a plugin under `grafana` serves a prompt."
  RUL-10 says the same for rules, "as a folder of prompts is".
- PLUG-17 / PLUG-63: a name's prefix is the namespace's **first** segment. So the name points at
  `prompt://superpowers`, and that folder does not exist: the gap.
- PLUG-69 / PLUG-70: "A reader registers every prompt by walking the namespace's folders from
  `prompt://<namespace>/_index.json`." A reader must know the whole namespace first.
- SKL-11: "The segments of a nested catalogue path above a skill, such as `skill://lib`, are no
  folder."
- RES-25: a library address takes no query except one its item declares (`?wait=`, RES-16 to
  RES-21). It says nothing of plugin addresses: a query there is a plain miss today.
- GW-4 step 1: "An address holding an escaped `/`, `%2F` or `%2f`, resolves to nothing", the
  whole address, query included. Step 3 resolves dots "in its path alone".

### The users

- **mcp-kb** serves a library's main plugin under `<library>` and each other plugin under
  `<library>/<plugin>` (its `namespace_for`). So `superpowers/ultrapowers`,
  `grafana/grafana-prompts` and `grafana/grafana-rules` are two-segment namespaces, and its
  instructions name the deep folders (`prompt://superpowers/ultrapowers/_index.md`). kb serves
  `skill://<library>` and `skill://<library>/<folder>` itself, with its own indexes (kb SKL-8,
  SKL-17 to SKL-19: headings, skill counts, `_files.md`); its provider "answers only what [the
  plugin layer] misses". kb's PRM-63 repeats PLUG-68: "`prompt://<library>` is one only when the
  main plugin serves a prompt". kb renders prompts in three dialects (PRM-13): `mcp-kb`
  `{{ name }}`, `claude` `$ARGUMENTS`, `$N`, `$name`, `copilot` `${input:name}`, through PLUG-62's
  reader, and on a
  2026-07-28 connection with form elicitation its `prompts/get` returns an input-required result
  for a missing argument (PRM-53).
- **selenium-flow** adds one plugin with no namespace: `prompt://selenium-flow/build_flow.md`,
  the prompt `build_flow`, with `{{ task }}`, `{{ url }}`, `{{ name }}`. One segment, so no folder
  gap; it gains the rendered read.
- **The kb-agents hook** (talent-show) reads only through Claude Code's `ListMcpResourcesTool`
  and `ReadMcpResourceTool`. It takes each listed `skill://` URI's first segment and reads
  `agent://<first>/_index.json` (`indexUris`), and keeps only `.md` rows (`indexRows`): it never
  descends into a folder row. So today it misses every agent under `superpowers/ultrapowers`, and
  every agent in a subfolder (`agents/review/reviewer.md`) even under a one-segment namespace.
- **Hotline**'s planned `a2a://agents/{namespace}/{name}` is a library: its folders are the
  collections it declares (RES-8), never derived from a path. Untouched here.
- **Bundles** *(proposed)*: BND-3 already groups by first segment ("`kit` and `kit/tools` are one
  bundle, `kit`"), and BND-6 lays "a namespace's segments after the first as leading folders". A
  bundle's tree is the folder tree this design serves.

## Prior decisions this must not contradict

| Row or decision | What it says | This design |
|---|---|---|
| PLUG-15 | a namespace is `/` segments, each a usable name | kept |
| PLUG-16, SKL-2 | `skill://<namespace>/<name>/SKILL.md` | kept |
| PLUG-17, PLUG-63 | prompt and agent names take the first segment as prefix | kept; the folder at that segment now exists, so the name leads somewhere |
| PLUG-18, PLUG-66 | names and addresses are claims; a clash refuses or skips | kept: a folder claims nothing, and folders merge across plugins (PLUG-76's last sentence) |
| PLUG-22, PLUG-28, PLUG-37 | names from folders and stems | kept |
| PLUG-24 to PLUG-26 | `{{ name }}`, skips, render rules | kept: the rendered read renders through them, never around them |
| PLUG-28 | an agent is never a prompt | kept: no rendered read for an agent; it has no arguments |
| PLUG-54 | a view admits plugins per request | kept: a folder exists only above an admitted plugin's file; a rendered read of an unadmitted prompt is the plain miss |
| PLUG-55, PLUG-56, PLUG-57 | indexes are built and rewritten with the build; `Site` | kept; PLUG-80 says the `Site` of an index above a namespace |
| PLUG-62 | a server's reader returns the `Prompt` served | kept: the rendered read renders that `Prompt`, kb's dialects included |
| PLUG-66 | each prompt, agent, rule file is a resource, raw | kept: the plain read stays raw; rendering is opt-in by query |
| PLUG-67, DLV-8 | prompt and agent files unlisted by default; folders and indexes never listed | kept: the new folders are never listed; a rendered read is never listed |
| **PLUG-68** | the top folder is the namespace; `prompt://grafana` only with a plugin under `grafana` | **changed** by PLUG-79: every leading part, from the first segment, is a folder. Why: names carry only the first segment (PLUG-63), so the deep folder is unreachable from a name; MCP's model is "clients descend", which needs a root to descend from |
| PLUG-69, PLUG-70 | a reader walks from `<scheme>://<namespace>/_index.json` | extended: it walks from the first segment (PLUG-81); `_meta["io.kubed/prompt"]` gains `uriTemplate` (PLUG-84) |
| PLUG-71 | `prompts/get`, `agents/get`, `agents/list` unchanged | kept |
| PLUG-72, PLUG-77, RUL-14 | `prompt://`, `agent://`, `rule://` reserved, singular | kept |
| PLUG-76 | a namespace never sits inside another plugin's skill | kept: skills only, and `skill://` gains no folder; PLUG-80 refuses a file and a folder at one address the same way (Dr K, 12-09) |
| PLUG-30, PLUG-31, PLUG-33 | `agents/list` cards; `agents/get`'s `_meta["io.kubed/agent"]` | extended: the card gains `_meta["io.kubed/agent"].uri`, and `agents/get`'s object gains `uri` (PLUG-85, Dr K, 12-09) |
| prompts-as-resources plan, call 9 | "Without a plugin under `kit` that serves a prompt, `prompts://kit` is no folder." | overtaken by PLUG-79, same reason as PLUG-68 |
| **RUL-10**, rules design call 12 | "`rule://grafana` is one only when a plugin under exactly `grafana` serves a rule"; clients find rules through `rules/list` | **changed** by RUL-19, so RUL-10's "as a folder of prompts is" stays true: one folder rule for the three file schemes. `rules/list` stays the way to find rules |
| SKL-8 to SKL-10 | skills listed, read by URI | kept |
| **SKL-11** | `skill://lib` above a skill is no folder | **kept**, not aligned: see Decided 3 |
| SKL-12 to SKL-16 | children, `Folders`, `resources/directory/read`, the two indexes, normalising | kept: the new folders answer through them |
| SKL-18 | a folder read misses and names its `_index.md` | kept: the new folders get the hint too |
| SKL-19 to SKL-21 | one catalogue load per request; the extension binds the method once | kept |
| DLV-2, DLV-3 | the connection's query (`?via=`, `?prefix=`) | kept: a resource URI's query is not the connection's |
| DLV-6 | `read_resource` returns what `resources/read` returns; a miss is a tool error | kept; DLV-21 names the rendered read |
| DLV-9, DLV-10 | hiding is unlisting; every file reads in every mode | kept: the rendered read answers in every mode, under the view |
| **GW-4** | step 1: `%2F` anywhere resolves to nothing | **changed** by GW-14: in the path only. Why: an argument value with `/` (a path, a URL) is percent-encoded by most clients; the step guards a path, and step 3 is already path-only |
| GW-5, GW-8 | indexes are text and prefixed; directory rows and an agent's `_meta` `skills` structured, never prefixed | kept for the new folders, and for PLUG-85's `uri` in `_meta`: structured in protocol results, prefixed in `_index.json` |
| GW-7 | a prompt's rendered text is prefixed after its arguments | kept: the rendered read is that text |
| GW-10, GW-13, #195 | tool text carries the prefix in GW-13's form | kept: a rendered read through `read_resource` is written as any |
| RES-2, RES-8, RES-22 | a library declares its tree; `_`-names are kubed-mcp's | kept: libraries are not derived from paths |
| RES-16 to RES-21, DLV-20, #192 | `?wait=` on a waiting library item | kept: a prompt never waits; `wait` on a prompt is an unknown query |
| RES-24 | a miss's reason after `: ` | reused for the prompt query miss |
| RES-25, Epic 11 Q6 | a library address takes no query but a declared one | kept, libraries only; PLUG-83 is the same seam on the plugin side: one declared query per kind. Q6 stays Dr K's |
| resource-libraries Decided (12-09) | queries: a miss, except one declared | kept: `arguments` is declared by the plugin layer for prompt files only |
| BND-3, BND-6 *(proposed)* | a bundle per first segment; later segments as folders | aligned: the same tree |
| kb PRM-63, kb INS-19 | `prompt://<library>` only with the main plugin's prompt | downstream text to update; kb's instructions may point at `prompt://<library>/_index.md` |

## Decided

### 1. Which folders exist

- For `prompt://`, `agent://` and `rule://`: every proper leading part of a served file's address,
  from `<scheme>://<first namespace segment>` down, is a folder, when the request's view admits a
  plugin with a file below it (PLUG-79). Under `superpowers/ultrapowers`, `prompt://superpowers`
  and `prompt://superpowers/ultrapowers` are both folders, whether or not a plugin under
  `superpowers` serves a prompt.
- Nothing above the first segment: no `prompt://` root, no scheme-wide index (Alternatives).
- An empty leading part is no folder: with only skills under `superpowers`, `prompt://superpowers`
  is no folder. A folder exists only with a file below it, as today.

### 2. What their indexes hold

- A folder's children, sorted by URI, as today (PLUG-68, SKL-12): the files directly in it, from
  plugins whose namespace or subfolder it is, and each folder directly below it, now including a
  namespace or a leading part (PLUG-80).
- A folder's row: `inode/directory`, `name` its path below the scheme (`superpowers/ultrapowers`),
  description `A folder of prompts in <that path>` (`agents`, `rules`). Today's rows keep their
  wording: a folder inside a namespace still says `in <namespace>`.
- A file's row is unchanged: its MCP name, its description, `text/markdown`, `_meta`
  (`io.kubed/prompt`, PLUG-69; the agent's `_meta`, PLUG-70; `io.kubed/rule`, RUL-10).
  `io.kubed/prompt` gains `uriTemplate`, `<address>{?arguments}` (PLUG-84).
- `_index.md` is `<uri>: <description>` lines (SKL-15): `prompt://superpowers/_index.md` reads
  `prompt://superpowers/ultrapowers: A folder of prompts in superpowers/ultrapowers`.
- A leading part's index is rendered and rewritten with the build (PLUG-56). Its `Site` is the
  first admitted plugin with a file below it, and `path` is that plugin's own namespace folder's
  (PLUG-80). The same plugin owns it for a read's labels (`_Build.owners`).
- A file and a folder never share an address (a namespace segment `x.md` beside a file `x.md`):
  the plugin entering second is refused, as PLUG-76 refuses a namespace inside a skill
  (PLUG-80; Dr K, 12-09). The code keeps the file's row today.

### 3. `skill://` keeps its own rule

SKL-11 stays: `skill://superpowers` is no folder in kubed-mcp. Three reasons:
- **No gap.** A skill's address is listed (`resources/list` under `mcp`, `skills/list` under
  `extension`, DLV-9), whole namespace included; a prompt's or an agent's is not (DLV-8).
- **No shadowing.** kb serves `skill://<library>` and `skill://<library>/<folder>` with richer
  indexes of its own, from a provider that answers what the plugin layer misses. A plugin-layer
  folder there would shadow it: a regression in kb.
- **MCP leaves it open.** SEP-2640 calls the prefix "server-chosen"; it shows the skill root and
  its subfolders as directories, not the prefix.

Dr K, 12-09: kept, for every server, selenium-flow included.

### 4. How a client finds a prompt or an agent

- From a name under an explicit namespace: `<first>_<rest>` → read
  `prompt://<first>/_index.json`, descend each `inode/directory` row, match a row's
  `_meta["io.kubed/prompt"].name`. A first segment may hold `_`, so a client that knows the
  namespaces (from listed `skill://` URIs, as kb-agents does) tries those; a miss costs one read.
- Under the server's own name, a name has no prefix: the namespace is the server's name, which
  every 2026-07-28 result's `_meta["io.modelcontextprotocol/serverInfo"].name` carries.
- Agents: `agent://<first>/_index.json`, descending. kb-agents' `indexUris` already reads the
  first segment; it must descend folder rows (`indexRows` drops them today), which also fixes its
  subfolder miss. Until it does, a new folder row is a row it drops: nothing breaks.
- PLUG-69 and PLUG-70's "walk from `<scheme>://<namespace>`" becomes "from the first segment"
  (PLUG-81).
- A client that lists needs no walk: each `prompts/list` row and each `agents/list` card carries
  its address in `_meta`, `io.kubed/prompt.uri` and `io.kubed/agent.uri`, and so does `agents/get`
  (PLUG-85; Dr K, 12-09). The hook, which reads only resources, still walks.

### 5. Listing and the gateway

- Never listed: the new folders and their indexes (DLV-8), whatever `X-MCP-Listed` says.
- Behind a prefix: `kb+prompt://superpowers/_index.json` reads as `prompt://superpowers/…` (GW-4).
  Its `_index.json` is text, prefixed (GW-5), the folder rows included;
  `resources/directory/read` rows are structured, never prefixed (GW-8). No new rule.

### 6. The rendered read

- **Address and query.** `prompt://<namespace>/<path>?arguments=<JSON>` (PLUG-82). One query name,
  `arguments`, because it is `prompts/get`'s own parameter: same name, same shape, an object of
  strings. `?arguments={}` renders a prompt with no arguments, so the read is explicit even when
  nothing is filled in. A per-argument query (`?topic=x`) was weighed: it is the more natural RFC
  6570 form, but it cannot ask for a no-argument render, and kb's free-text argument is itself
  named `arguments` (PRM-34). Not taken (Alternatives).
- **The value.** Percent-decoded once (RFC 3986: a `+` is a `+`, a space is `%20`), then JSON: an
  object whose values are strings or `null`. `null` and `""` count as not given (PLUG-26, kb
  PRM-45). Of a repeated `arguments` the first is read, as DLV-2 reads a repeated parameter. A raw
  value and an encoded one read alike (PLUG-83).
- **The renderer.** The read renders as `prompts/get` of the file's prompt name with those
  arguments renders in the same request: FastMCP's `render_prompt(name, arguments)`, through the
  server's middleware, under the request's view and pin. So each prompt renders in its own
  dialect: quick-mcp's `{{ name }}` (PLUG-24 to PLUG-26), or whatever `Prompt` a reader returned
  (PLUG-62), kb's `claude` and `copilot` included, with kb's scope applied as `prompts/get` applies
  it. Then the prefix (GW-7).
- **The answer.** One text content, `uri` as sent, `text/markdown`: the result's messages' text,
  in order, joined by a blank line. A result with any content that is not text, or a message that
  is not `user`, does not flatten: the read fails (below).
- **Errors**, each `-32602` with `data` `{"uri": <uri as sent>}`:
  - a value that is not a JSON object of strings or nulls:
    `Cannot render '<uri>': ?arguments= is not a JSON object of strings`;
  - a required argument not given: `Cannot render '<uri>': missing <names>`, checked before the
    render, whatever a dialect's own message. A render that asks for input fails the same way: a
    resource read is not interactive (Dr K, 12-09);
  - anything else `prompts/get` refuses: `Cannot render '<uri>': <its message>`;
  - a result that does not flatten: `Cannot render '<uri>': it renders more than user text: get
    it with prompts/get`;
  - any other query on a prompt file, alone or beside `arguments`, and an empty one:
    `Resource not found: '<uri>': a prompt address takes only ?arguments=` (RES-24's form, RES-25's
    seam).
  Any other exception is `-32603` `Internal server error`, as `prompts/get` answers.
- **Unchanged.** A query on a folder, an index, an agent, a rule or a skill address is the plain
  miss it is today. An agent has no rendered read. A plain read stays the raw file.
- **Gateway.** GW-4 takes the prefix off; the query rides as sent. GW-14 narrows step 1 to the
  path, so `%2F` in an argument value reads. The text is prefixed after the arguments (GW-7);
  through `read_resource` it is a tool result (DLV-6, DLV-21), prefixed already.
- **`?wait=` and RES-25.** The same seam: a kind declares the one query it takes. Libraries:
  `wait` on a waiting item (RES-17). Prompt files: `arguments`. A prompt never waits.
- **Template or not.** Not a resource template: a prompt is a fixed resource with a declared
  query, as a waiting item is a fixed address with `{?wait}`. Its RFC 6570 spelling,
  `<address>{?arguments}`, is in its row's `_meta["io.kubed/prompt"].uriTemplate` (PLUG-84), not
  in `resources/templates/list`, which would list every prompt (DLV-8 leaves them unlisted).
  Argument completion stays `completion/complete` on `ref/prompt`.
- **Cost.** Rendered per read, never kept in the build: arguments are per request.

### 7. Implementation notes (for the plan)

- `plugins._folders_in`: folders from the first segment, not from `namespace`; `_folder_rows`
  takes the leading parts' rows; the `Site` and owner of a leading part.
- `_Files._get_resource`: split the query off a `prompt://` file's address; validate; call
  `server.render_prompt`; flatten. Folders, indexes and other schemes keep missing on a query.
- `plugins._enter` (or `_carry`): the file-and-folder refusal, beside PLUG-76's check.
- The prompts provider and the agents extension: `uri` in `prompts/list`, `agents/list` and
  `agents/get` `_meta`.
- `gateway`: the `%2F` check on the path alone.
- Tests through `add_plugin` and a `Client`: the probe's table, a two-segment and a three-segment
  namespace, a view that admits one of two plugins below a leading part, a gateway prefix, a kb-
  style reader `Prompt`, and `read_resource`.

## Alternatives

- **A scheme-wide root index** (`prompt:///_index.json` or a `prompt://` root folder). A
  namespace's authority is its first segment; a root has no authority, and `kb+prompt:///…` is a
  form no gateway rule names (GW-13). It would also be a second listing of every namespace beside
  `resources/list`, which DLV-8 governs. Not taken.
- **`_meta` on `prompts/list` rows** (`io.kubed/prompt.uri`) instead of folders. Solves discovery
  for a client that calls `prompts/list`, but not for the hook, which reads only resources. Taken
  beside the folders, not instead of them (PLUG-85; Dr K, 12-09).
- **Relying on `prompts/get`.** It renders, but the hook cannot call it, and a model behind
  `X-MCP-Resources: off` has only `read_resource`. The rendered read is that same call by address.
- **Per-argument queries** (`?topic=x`, `{?topic,url}`). RFC 6570-native and completable, but no
  no-argument render, and a clash with kb's free-text `arguments`. Not taken.
- **A resource template per prompt** in `resources/templates/list`. A listing of every prompt,
  against DLV-8's default. Not taken.
- **Elicitation on the read.** MCP allows an `InputRequiredResult` on `resources/read`, and kb
  elicits on `prompts/get` (PRM-53). Not taken: a resource read is not interactive (Dr K, 12-09).
- **Namespace folders for `skill://` too.** Shadows kb's own library indexes (Decided 3). Not
  taken (Dr K, 12-09).
- **A file's row winning over a folder at one address**, as the code does today. Not taken: the
  plugin is refused (Dr K, 12-09).

## Decided, Dr K, 12-09

The five open questions, answered:

1. **`skill://` namespace folders: no.** SKL-11 stays, on every server (Decided 3).
2. **The address in `_meta`: yes.** Each `prompts/list` row has `_meta["io.kubed/prompt"]` with
   `uri` and `uriTemplate`; each `agents/list` card has `_meta["io.kubed/agent"]` with `uri`, and
   `agents/get`'s object gains it, so the rows of PLUG-69 and PLUG-70 carry it too. Structured,
   never prefixed in a protocol result, as an agent's `skills` are (GW-8); prefixed in
   `_index.json` (GW-5) (PLUG-85).
3. **A missing required argument fails the read:** `-32602`,
   `Cannot render '<uri>': missing <names>`. Never input-required: a resource read is not
   interactive (PLUG-83).
4. **A file and a folder at one address refuse the plugin**, as PLUG-76 refuses a namespace inside
   a skill: `folder <uri> is a file of plugin <name>`, `file <uri> is a folder of plugin <name>`
   (PLUG-80).
5. **`rule://` gets the same folders** (RUL-19). Call 12 of the rules design is overtaken; its
   History says so.
