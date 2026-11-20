# kubed-mcp

An opinionated platform on top of FastMCP, shared by
[mcp-kb](https://github.com/kubed-io/mcp-kb) and
[selenium-flow](https://github.com/kubed-io/selenium-flow). It will own how a server serves plugins
(skills, agents, commands), the MCP protocol details that come with them, and extension points
loaded through Python entry points.

It is pre-release. Version 0.0.1 is on PyPI as `kubed-mcp` and imports as `kubed.mcp`, and it holds
no logic yet: only the package, its pipeline and these pages.

The [README](https://github.com/kubed-io/quick-mcp) is the tour. The exact rules are in
[the spec](https://github.com/kubed-io/quick-mcp/wiki/Specification).

## Where to go

| You want to | Read |
|---|---|
| Install it | `pip install kubed-mcp`, then `import kubed.mcp` |
| Know what the package promises | [the spec](https://github.com/kubed-io/quick-mcp/wiki/Specification) |
| Work on it | [CONTRIBUTING.md](https://github.com/kubed-io/quick-mcp/blob/main/CONTRIBUTING.md) |
| See what changed | [CHANGELOG.md](https://github.com/kubed-io/quick-mcp/blob/main/CHANGELOG.md) |
