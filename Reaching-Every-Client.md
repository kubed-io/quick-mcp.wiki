# Reaching every client

[MCP][] clients differ in what they read. Some read resources, some only call tools, and some take
skills through the [Skills extension][]. A kubed-mcp server serves its plugins to all of them from
one set of files. A client says what it can take, or your server decides for it, and the server
changes what it lists. This page shows the switches. The exact rules are the
[delivery](delivery) spec area.

Every address reads for every client, whatever it chose. The switches change only what is listed,
so a client that already knows an address can always read it.

## The five inputs

A client sends each input as a header or as a query parameter on the server's URL. Over stdio there
are neither, so your config's defaults answer.

| Header | Query | Values | Default |
|---|---|---|---|
| `X-MCP-Resources` | `resources` | `on`, `off` | `on` |
| `X-MCP-Listed` | `listed` | any of `skills`, `prompts`, `agents`, `rules`, comma-separated, or `none` | from `X-MCP-Via` |
| `X-MCP-Via` | `via` | `mcp`, `extension`, `local` | `mcp` |
| `X-MCP-Max` | `max` | how many skills a listing shows at most, or `all` | `100` |
| `X-MCP-Show` | `show` | tool names to list whatever the client can take | none |

A header wins over the query parameter. The `initialize` result echoes what the server took, under
`_meta["io.kubed/delivery"]`, so a client can check.

## Clients that only call tools

With `resources` off, `tools/list` gains two tools, `list_resources` and `read_resource`, over every
resource the server has. A client that can't read resources, such as a background subagent, gets
the skills through them:

```text
http://127.0.0.1:8000/mcp?resources=off
```

[VS Code][] gets the two tools without asking, from kubed-mcp's table of known clients. With
`resources` on they are left out of the list and still answer a call.

## More than skills in the listing

By default `resources/list` shows the skills. `listed` adds the other kinds as rows, so a client
that browses resources sees the prompts, agents and rules too:

```text
http://127.0.0.1:8000/mcp?listed=skills,prompts,agents,rules
```

## The Skills extension and installed plugins

`via` is a preset for clients that take skills another way:

| `via` | Who sends it | What changes |
|---|---|---|
| `mcp` | the default | skills are rows in `resources/list` |
| `extension` | a client of the Skills extension | `skills/list` lists the skills, with a SHA-256 digest of each file; `resources/list` leaves them out |
| `local` | a client that has the plugins installed already | only `rules/list` shows the plugins' material, so nothing arrives twice |

## Defaults from your config

Each input has a setting in the `delivery` section, read from the config file, an env var or a
flag. They answer when the request carries nothing, which is always the case on stdio:

```sh
DELIVERY_RESOURCES=off DELIVERY_LISTED=skills,prompts python server.py
```

The env vars are `DELIVERY_RESOURCES`, `DELIVERY_LISTED`, `DELIVERY_VIA`, `DELIVERY_MAX` and
`DELIVERY_SHOW`, and the flags `--delivery-resources` and so on. A header or query parameter from
the client still wins over them.

## A default per client

When you know a client better than the table does, set its default from the name in its
`clientInfo`. Return any of the five inputs, and None for the rest:

```python
from types import SimpleNamespace


@mcp.delivery_default
def tools_for_my_agent(client_info):
    if client_info is not None and client_info.name == "my-agent":
        return SimpleNamespace(resources="off")
    return None
```

Replace `my-agent` with the name your client sends in `initialize`. Your default beats kubed-mcp's
table and your config, and a client's own header or query parameter still beats it.

## Instructions that match

The server's instructions can say where the material is for the choice the client made.
`mcp.instructions` takes a function that gets what the request resolved:

```python
@mcp.instructions
def instructions(delivery):
    if delivery.resources == "off":
        return "Call list_resources to find the skills, then read_resource to read one."
    return "Read the skill:// resources this server lists."
```

`delivery` also carries `listed`, `via`, `max`, `show` and the resolved `client`.

## Your own header names

`QuickMCP("kb", header_prefix="Kb")` makes the server answer to `Kb-Resources`, `Kb-Listed` and the
rest as well as the `X-MCP-` names. When a client sends both, the server's own name wins.

---

See also: [Serving plugins](Serving-Plugins) · [Configuring a server](Configuring-a-Server) ·
[delivery](delivery) · [skills](skills)

[MCP]: https://modelcontextprotocol.io/
[Skills extension]: https://modelcontextprotocol.io/extensions/skills/overview
[VS Code]: https://code.visualstudio.com/
