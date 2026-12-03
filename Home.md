# kubed-mcp

An opinionated platform on top of FastMCP, shared by
[mcp-kb](https://github.com/kubed-io/mcp-kb) and
[selenium-flow](https://github.com/kubed-io/selenium-flow). It will own how a server serves plugins
(skills, agents, commands), the MCP protocol details that come with them, and extension points
loaded through Python entry points.

It is pre-release, on PyPI as `kubed-mcp` and imported as `kubed.mcp`. It holds `QuickMCP`, the
container beside it, `Inject[T]`, and the facade its servers import FastMCP through. Serving
plugins comes next.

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
| See what changed | [CHANGELOG.md](https://github.com/kubed-io/quick-mcp/blob/main/CHANGELOG.md) |
