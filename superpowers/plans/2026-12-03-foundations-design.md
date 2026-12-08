# Foundations: the CLI and logging: design

> **History.** Designed for Epic 10 (#121). Shipped in 0.9.0 (PR #128). Its requirements are built
> and live in [cli](../specs/cli.md) (CLI-1 onward), [logging](../specs/logging.md) (LOG-1 onward),
> [components](../specs/components.md) (CMP-8), [app](../specs/app.md) (APP-16),
> [config](../specs/config.md) (CFG-19) and [facade](../specs/facade.md) (FAC-13).
> Since then: `serving` is `server`, `store.url` is `store.engine` beside the `redis` section, and
> the `tasks`, `openapi` and `health` sections are code arguments or `server.openapi` (0.10.0,
> CFG-21). Read the body as history; the spec has the present.

A general epic: two independent parts that every server inherits and that share the config
machinery, released together so each server upgrades once.

## Why

Every server writes its own entrypoint and its own logging:
- **selenium-flow's `main.py`:** its own `--help`, `SystemExit` on a config error, and a
  `configure_logging` that holds its wire loggers above DEBUG.
- **mcp-kb's `main.py`:** `split_command` (`serve | schema`), exit 2 on a config error, and a
  `configure_logging` that opens everything at DEBUG.
- **hotline:** an argparse that duplicates `ServingSettings` from env vars. It calls
  `app.server.run` directly, which shows FastMCP's banner (and its PyPI check).
- **Both help builders read the schema one `$ref` deep,** so a nested item gets no help line.
- **The DEBUG policies are opposite,** and selenium-flow's uvicorn lines skip its format, go to
  stdout and follow `FASTMCP_LOG_LEVEL`, not `LOG_LEVEL`.

## What exists to build on (checked 2026-12-03)

- **FastMCP's CLI** is a cyclopts `App` with fixed subcommands and no plugin hook. `fastmcp run`
  takes only a FastMCP instance, so a `QuickMCP` is refused. quick-mcp's config already reads flags
  with argparse, so the CLI does too.
- **FastMCP's logging:** `get_logger` only prefixes `fastmcp.`; `configure_logging` installs Rich
  handlers with `propagate=False`; uvicorn gets its own `LOGGING_CONFIG` and FastMCP's level unless
  `log_config` is passed. The parts to build on are the stdlib logger names, `client_log_level`,
  `uvicorn_config`, and never calling `configure_logging`.
- **duploctl** (`cli.py`, `args.py`, `argtype.py`, `commander.py`): one declaration per argument
  carrying its flag and env var, which quick-mcp's `Field(env=, arg=)` already does, with the file
  layer and provenance besides. Borrowed:
  - commands registered by decorator and found through the class's MRO, so a subclass overrides one;
  - two stages, the command word first;
  - an error that carries its exit code.

  Not borrowed: global registries, reading `sys.argv` in the library, HTTP codes as exit codes, and
  `print` for errors.

## Decisions

Dr K's calls (2026-12-03):
1. **quick-mcp owns the entrypoint.** Each server injects its parts and points its console script
   at it.
2. **Config is one thing.** Its args, env vars and file values follow the ts-convict model the
   config already has, and each field says which sources it takes.
3. **Logging is a built-in interface in the container.** It builds on FastMCP's, controlled from
   the config, with one point of control.

My calls, for Dr K to check:
4. **A `Cli` object per server, named by its console script** (`mcp-kb = "kubed.mcp_kb.main:cli"`).
   It has no entry-point group, which keeps the app design's ruling D11.
5. **Commands run at stages,** so `schema` imports no FastMCP and loads nothing.
6. **`logging.level` replaces `serving.log_level`,** keeping `LOG_LEVEL`.
7. **`DEBUG` opens the traffic loggers, never a held one.** quick-mcp holds FastMCP's tool-argument
   logger, and a server holds its own (selenium-flow's wire loggers).
8. **The boot line masks a URL's userinfo in every item (CFG-19).** It's a leak today, and
   selenium-flow filters it by hand. It's fixed here rather than waiting for the security epic.

## The epic's parts, in order

| # | Part | Requirements |
|---|---|---|
| 1 | Logging: the section, the one-time setup, traffic and held loggers, `Logs`, uvicorn's `log_config=None`, and the boot line's userinfo | LOG-1 to LOG-7, APP-16, CFG-19 |
| 2 | The CLI: `Cli`, the stages, `schema`, `check` and `serve`, commands from components with `Invocation`, help, version and exit codes | CLI-1 to CLI-8, CMP-8's `commands` |

Logging comes first, because the CLI sets it up before the build.
