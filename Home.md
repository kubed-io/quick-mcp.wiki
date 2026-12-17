# kubed-mcp

Plugins in, MCP out. kubed-mcp is a Python library for building [MCP][] servers on [FastMCP][]:
hand it a [Claude Code][] plugin folder and its skills, commands, agents and rules reach every MCP
client, with the config, state, probes and telemetry a production server needs around them.

Install it with `pip install kubed-mcp` and import it as `kubed.mcp`. The [README][readme] is the
tour, and this wiki is the manual.

## Where to go

| You want to | Read |
|---|---|
| **Start** | |
| Build a small server from an empty folder and connect a client | [Getting started](Getting-Started) |
| **Do a task** | |
| Serve skills, commands, agents and rules from a plugin folder | [Serving plugins](Serving-Plugins) |
| Serve clients that only call tools, or that take the Skills extension | [Reaching every client](Reaching-Every-Client) |
| Add settings, read them from a file, env vars and flags, and use the CLI | [Configuring a server](Configuring-a-Server) |
| Keep records, send messages and run long tools as tasks, on [Redis][] or in memory | [Keeping state](Keeping-State) |
| Declare routes, generate the [OpenAPI][] document and wiki pages, and probe the server | [HTTP surface guide](HTTP-Surface-Guide) |
| Send profiles to [Pyroscope][] and traces to [OpenTelemetry][], and know what they cost | [Telemetry guide](Telemetry-Guide) |
| **Look something up** | |
| The exact rules, one page per area, each numbered | [Specification](Specification) |
| What changed in each release | [CHANGELOG.md][changelog] |
| **Understand why** | |
| How each part came to be, one dated design or plan per round | [Plans](README) |
| How to change kubed-mcp, run its tests and ship it | [CONTRIBUTING.md][contributing] |

## Built on kubed-mcp

- [selenium-flow][], a browser on your [Selenium Grid][] for agents: its skills plugin, the CLI,
  the store and resource libraries for its flows.
- [mcp-kb][], [Agent Skills][] and prompts from git, [WebDAV][] and plugin marketplaces: plugins,
  loaders and skills.
- [Hotline][], which puts agents in touch over MCP and [A2A][]: the store, the bus, the inbox and
  tasks.

[A2A]: https://a2a-protocol.org/
[Agent Skills]: https://agentskills.io/
[changelog]: https://github.com/kubed-io/quick-mcp/blob/main/CHANGELOG.md
[Claude Code]: https://code.claude.com/docs/en/overview
[contributing]: https://github.com/kubed-io/quick-mcp/blob/main/CONTRIBUTING.md
[FastMCP]: https://gofastmcp.com/
[Hotline]: https://github.com/kubed-io/hotline/wiki
[MCP]: https://modelcontextprotocol.io/
[mcp-kb]: https://github.com/kubed-io/mcp-kb/wiki
[OpenAPI]: https://www.openapis.org/
[OpenTelemetry]: https://opentelemetry.io/
[Pyroscope]: https://grafana.com/oss/pyroscope/
[readme]: https://github.com/kubed-io/quick-mcp#readme
[Redis]: https://redis.io/
[selenium-flow]: https://github.com/kubed-io/selenium-flow/wiki
[Selenium Grid]: https://www.selenium.dev/documentation/grid/
[WebDAV]: https://datatracker.ietf.org/doc/html/rfc4918
