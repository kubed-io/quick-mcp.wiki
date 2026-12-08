# kubed-mcp

An opinionated platform on top of FastMCP, shared by
[Hotline](https://github.com/kubed-io/hotline),
[selenium-flow](https://github.com/kubed-io/selenium-flow) and
[mcp-kb](https://github.com/kubed-io/mcp-kb). On PyPI as `kubed-mcp`, imported as `kubed.mcp`.

As of 0.11.0 it ships:

- plugins (skills, agents, commands and rules), delivery to every client, and the gateway form;
- config from a file, env vars and flags, with components, entry points and the container;
- a CLI, one logging format, and telemetry (profiles, OpenTelemetry, call metrics);
- probes, an OpenAPI document from `mcp.route`, and generated reference pages;
- the store, the bus, the inbox and tasks, on Redis or in memory.

The [README](https://github.com/kubed-io/quick-mcp) is the tour. The exact rules are in
[the spec](https://github.com/kubed-io/quick-mcp/wiki/Specification).

## Where to go

| You want to | Read |
|---|---|
| Install it | `pip install kubed-mcp`, then `import kubed.mcp` |
| Know what the package promises | [the spec](https://github.com/kubed-io/quick-mcp/wiki/Specification) |
| Know what telemetry costs, lower it, and link profiles to their source | [the Telemetry Guide](https://github.com/kubed-io/quick-mcp/wiki/Telemetry-Guide) |
| Declare a route, and generate, check and release the files that describe a server | [the HTTP Surface Guide](https://github.com/kubed-io/quick-mcp/wiki/HTTP-Surface-Guide) |
| Work on it | [CONTRIBUTING.md](https://github.com/kubed-io/quick-mcp/blob/main/CONTRIBUTING.md) |
| Know why something is the way it is | [Plans](https://github.com/kubed-io/quick-mcp/wiki/README), the history of each round |
| See what changed | [CHANGELOG.md](https://github.com/kubed-io/quick-mcp/blob/main/CHANGELOG.md) |

## Built on kubed-mcp

- [Hotline](https://github.com/kubed-io/hotline/wiki): the store, bus, inbox and tasks
- [selenium-flow](https://github.com/kubed-io/selenium-flow/wiki): resources in place of list and get tools, flows, delivery
- [mcp-kb](https://github.com/kubed-io/mcp-kb/wiki): plugins, skills and the gateway form
