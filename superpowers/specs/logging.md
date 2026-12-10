# Logging

How every kubed server logs: one handler, one format and one level, set from the config, with the
libraries' loggers brought under it. quick-mcp sets it up once. A server writes through the standard
library's loggers and never configures them. This area covers the `logging` built-in and `Logs`.

## Use cases

- Every server writes the same line format to stderr, uvicorn's access lines included.
- `LOG_LEVEL=DEBUG` shows a server's own detail and its HTTP traffic, and never a tool's arguments
  or a browser's cookies.
- A server holds one of its own loggers above DEBUG because it would write secrets.
- A tool's messages to its MCP client go through FastMCP's client logging, at the level the client
  asked for.

## Neighbours

**LOG-1.** Writing a log line is the standard library's (`logging.getLogger(__name__)`).
Sending a log message to a client is FastMCP's `ctx.log`, filtered by the client's
`logging/setLevel`. Telemetry's record factory and trace ids are TEL-15's and TEL-18's, and they
compose with this setup unchanged.

## The section

**LOG-2.** The built-in section `logging` (`LoggingSettings`) has:

| Field | Type | Default | env | arg |
|---|---|---|---|---|
| `level` | `CRITICAL`, `ERROR`, `WARNING`, `INFO`, `DEBUG` | `INFO` | `LOG_LEVEL` | `--log-level` |
| `format` | `str` | `%(asctime)s %(levelname)s %(name)s: %(message)s`, the time in UTC ISO form | `LOG_FORMAT` | `--log-format` |
| `levels` | `dict[str, level]` | `{}` | `LOG_LEVELS`, a JSON object | `--log-levels` |
| `client_level` | an MCP logging level or None | `None`, FastMCP's | `LOG_CLIENT_LEVEL` | `--log-client-level` |

`level` is read case-insensitively.
`client_level` is passed to FastMCP as `client_log_level`.

## The setup

**LOG-3.** The setup runs once per process, before the server is built (CLI-8); `run()` skips its own
when one already ran:
- **Root:** the first setup in a process replaces root's handlers by one stderr handler in `format`,
  and sets root to `level`. The handler has no level of its own, so `levels` can open a logger below
  root's. A later setup updates that handler and adds none. Logs never go
  to stdout, which stdio uses.
- **The libraries' loggers:** `fastmcp`, `mcp`, `uvicorn`, `uvicorn.error` and `uvicorn.access` lose
  their own handlers and propagate to root, at no level of their own.
- **Uvicorn:** `run()` passes uvicorn `log_config=None`, so uvicorn configures no logger itself and
  never reads `FASTMCP_LOG_LEVEL`.
- **FastMCP:** FastMCP calls its own `configure_logging` when it is imported, so the setup imports
  it first and then takes its Rich handler off. Nothing calls it again.

Without `Cli`, as in a test or when embedded, root's handlers are left as they are, and a handler
is added only to a bare root, as `run()` does (APP-9). Everything else here applies.

**LOG-4.** Traffic loggers (`uvicorn.access`, `httpx`, `httpx2`) are at the higher of `WARNING` and
`level`, unless `level` is `DEBUG`, when they follow it. `levels` sets any logger's level by name,
and wins over every default here.

**LOG-5.** A held logger never goes below `INFO`, whatever `level` and `levels` say, because at
`DEBUG` it would write secrets. A hold covers the logger's children too, so `levels` can't open one
below it. quick-mcp holds `fastmcp.server.mixins.mcp_operations`, which logs a tool's arguments,
`mcp.server.sse`, which logs each JSON-RPC body on the sse transport, and
`fastmcp.server.context.to_client`, which copies every `ctx.log` message into the server's log. A
server holds its own through `Logs.hold(name)`.

## Logs

**LOG-6.** `Logs` is one object per process, since logging is the process's, provided
to every server's container and as `mcp.logs`, with:
- `hold(name, at="INFO")`: holds a logger (LOG-5);
- `traffic(name)`: makes a logger a traffic logger (LOG-4);
- `filter(name, f)`: adds a filter to a logger once;
- `level`: the effective root level, as a name such as `INFO`.

Each call takes effect at once, before or after the setup, so a component may call it in its
`register`.

**LOG-7.** A server's records never reach an MCP client. Only `ctx.log` sends to
clients, because a server record can carry another session's data.

**LOG-8.** No URL's userinfo, nor any credential CFG-22 names, reaches a record of a failed read. On
four loggers, a record's message and traceback are masked as CFG-19 and CFG-22 mask the boot line:
`fastmcp.server.server`, where FastMCP writes its resource errors
(`Error reading resource '<uri>'`), `fastmcp.server.providers.aggregate`, where it writes its
provider errors (`Error during get_resource('<uri>')`), `kubed.mcp.plugins`, where the plugin layer
writes its pin failures, whose traceback can quote the read's address, and `kubed.mcp.resources`,
every record on it: the library layer writes there a hook's failure with its traceback (RES-8,
RES-18, RES-24) and a library that cannot be built with its exception's text, and either can quote a
URL the hook reached. On `fastmcp.server.providers.aggregate` and `kubed.mcp.plugins`, only those
records are masked: a provider error, a record starting `Error during `, and a pin failure, a record
with a traceback. Their other lines name addresses with an `@` of their own, FastMCP's component
keys (`resource:skill://lib/guide/SKILL.md@`) and the plugin layer's (`agent://t/review@beta.md`),
and keep it. The userinfo, ended by `@` or `%40`, and each credential CFG-22 names are written
`***`. A record whose traceback was masked carries it as text only, so no handler renders the
exception again. The filter is on from import, whether or not the setup ran, and it drops no record.
