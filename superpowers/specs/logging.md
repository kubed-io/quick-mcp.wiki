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

**LOG-1.** *(proposed)* Writing a log line is the standard library's (`logging.getLogger(__name__)`).
Sending a log message to a client is FastMCP's `ctx.log`, filtered by the client's
`logging/setLevel`. Telemetry's record factory and trace ids are TEL-15's and TEL-18's, and they
compose with this setup unchanged.

## The section

**LOG-2.** *(proposed)* The built-in section `logging` (`LoggingSettings`) has:

| Field | Type | Default | env | arg |
|---|---|---|---|---|
| `level` | `CRITICAL`, `ERROR`, `WARNING`, `INFO`, `DEBUG` | `INFO` | `LOG_LEVEL` | `--log-level` |
| `format` | `str` | `%(asctime)s %(levelname)s %(name)s: %(message)s`, the time in UTC ISO form | `LOG_FORMAT` | `--log-format` |
| `levels` | `dict[str, level]` | `{}` | `LOG_LEVELS`, a JSON object | `--log-levels` |
| `client_level` | an MCP logging level or None | `None`, FastMCP's | `LOG_CLIENT_LEVEL` | `--log-client-level` |

`level` replaces `serving.log_level`, keeping `LOG_LEVEL` and `--log-level`, read case-insensitively.
`client_level` is passed to FastMCP as `client_log_level`.

## The setup

**LOG-3.** *(proposed)* The setup runs once per process, before the server is built (CLI-8):
- **Root:** root's handlers are replaced by one stderr handler in `format`, at `level`. Logs never go
  to stdout, which stdio uses.
- **The libraries' loggers:** `fastmcp`, `mcp`, `uvicorn`, `uvicorn.error` and `uvicorn.access` lose
  their own handlers and propagate to root, at no level of their own.
- **Uvicorn:** `run()` passes uvicorn `log_config=None`, so uvicorn configures no logger itself and
  never reads `FASTMCP_LOG_LEVEL`.
- **FastMCP:** its own `configure_logging` is never called, and its Rich handlers never run.

Without `Cli`, as in a test or when embedded, the setup only adds a handler to a bare root, as
`run()` does today (APP-9).

**LOG-4.** *(proposed)* Traffic loggers (`uvicorn.access`, `httpx`, `httpx2`) are at `WARNING` unless
`level` is `DEBUG`. `levels` sets any logger's level by name, and wins over every default here.

**LOG-5.** *(proposed)* A held logger never goes below `INFO`, whatever `level` and `levels` say,
because at `DEBUG` it would write secrets. quick-mcp holds `fastmcp.server.mixins.mcp_operations`,
which logs a tool's arguments. A server holds its own through `Logs.hold(name)`.

## Logs

**LOG-6.** *(proposed)* `Logs` is a container singleton, also `mcp.logs`, with:
- `hold(name, at="INFO")`: holds a logger (LOG-5);
- `traffic(name)`: makes a logger a traffic logger (LOG-4);
- `filter(name, f)`: adds a filter to a logger once;
- `level`: the effective root level.

A server calls them in a component's `register`, so they apply before the setup runs.

**LOG-7.** *(proposed)* A server's records never reach an MCP client. Only `ctx.log` sends to
clients, because a server record can carry another session's data.
