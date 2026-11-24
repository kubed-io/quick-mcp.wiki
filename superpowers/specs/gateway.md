# Gateway

How a server serves through a gateway that multiplexes several servers on one connection, as
agentgateway does. Such a gateway puts a target prefix in front of every address in the structured
fields it passes through, `skill://x` becoming `kb+skill://x`, and refuses a read without it. It
never rewrites text. So the server learns the prefix from the route, takes it off every address a
client sends, and writes it into every address in the text it serves, and a link a model copies
out of a served file reads through the gateway. This area covers the prefix input, the incoming
addresses and the outgoing text.

## Use cases

- A model reads `kb+skill://grafana/loki/SKILL.md` through a gateway route, follows a link in its
  body, and the link is `kb+skill://grafana/loki/references/logql.md`, which the gateway routes back
  to the same server.
- A folder's `_index.md`, a prompt's text, an agent's instructions and the server's instructions all
  carry the prefix, so nothing a model reads names an address the gateway refuses.
- The same server on a direct connection, with no prefix, serves the same text without one, and a
  client that sends a prefixed address to it, or another server's prefix, finds nothing.
- `skills/list`, the `_manifest` and reads agree on every digest, prefix or not, because the
  prefixed text is what the build holds.

## Neighbours

**GW-1.** *(proposed)* Rewriters, the build and its key are the [plugin layer](plugins.md)'s
(PLUG-55 to PLUG-59). The other inputs and how they resolve are [delivery](delivery.md)'s (DLV-2,
DLV-3), and the resource tools are DLV-6. Which route injects which prefix belongs to the
deployment.

## The input

**GW-2.** *(proposed)* A request may name its prefix as `X-MCP-Resource-Prefix` or the query
parameter `prefix`, the header first (DLV-3). A route injects it as a header. A space in the query
value reads as `+`, since a URL's `+` decodes to a space. With neither, the request has no prefix.

**GW-3.** *(proposed)* A valid prefix is a letter, then letters, digits, `+`, `-` or `.`, ending in
`+`: `kb+`. An invalid one is dropped with a warning, once per connection, and the request has no
prefix.

## Incoming addresses

**GW-4.** *(proposed)* An address in `resources/read`, `skills/get`, `resources/directory/read` and
the `read_resource` tool (DLV-6) may carry the request's own prefix. It is taken off, and the
address's dot segments resolved, before any provider is asked, so every provider sees the plain
address. An address with any other prefix resolves to nothing and fails as a missing one does. A
read answers with the URI the client sent.

## Outgoing text

**GW-5.** *(proposed)* With a prefix, every address of a scheme the plugins serve (`skill://`,
`prompts://`, `agents://`) in text a client reads is written `<prefix><address>`, except where the
scheme follows a letter, digit, `+`, `-` or `.`, so `kb+skill://` and `myskill://` stay as they are.
It is the last rewriter of every build (PLUG-56), so it runs after the server's own and sees their
addresses. It runs over skill files, command and agent files and folder indexes alike.

**GW-6.** *(proposed)* The prefix is part of a build's key, beside the generation and the view's key
(PLUG-55): each (generation, view key, prefix) is built once, and a request with no prefix reuses no
prefixed build.

**GW-7.** *(proposed)* The instructions (DLV-11) are written with the prefix as the build's text is,
after `fn(delivery)` returns them, and `delivery` carries the prefix too. So do the resource tools'
results (DLV-6) and every rendered prompt.

**GW-8.** *(proposed)* A structured address is never prefixed, since the gateway prefixes it itself:
a listing row's `uri` and `name`, a template's `uriTemplate`, a Skills entry's `uri` and each file
`uri`, a folder child's `uri`, and an agent's `_meta["io.kubed/agent"]` skills. A Skills entry's
`frontmatter` is text and is prefixed, the same text its `SKILL.md` holds.

**GW-9.** *(proposed)* The resolved prefix is in `_meta["io.kubed/delivery"]` (DLV-12) as `prefix`,
null without one.

**GW-10.** *(proposed)* The server's own resources and tools, those no plugin serves, are not
rewritten. A server whose own text names its own addresses behind a gateway prefixes them itself.
