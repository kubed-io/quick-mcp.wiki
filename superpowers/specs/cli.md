# CLI

The one entrypoint every kubed server runs through. quick-mcp owns it: the command word, `--help`
built from the config, loading the config from its file, env vars and flags, setting up logging,
building the server, and the exit codes. A server hands it its sections, its components and a
factory, and points its console script at it. This area covers `kubed.mcp.Cli`.

## Use cases

- `mcp-kb --port 9000` serves on 9000, `mcp-kb schema` prints the config's JSON Schema, and
  `mcp-kb --help` lists every config item with its env var and flag.
- A config error prints one line and exits 2, so a Kubernetes pod's log says exactly what is wrong.
- A component adds a subcommand of its own, and a server replaces a built-in one.
- A server's `job` command takes `start --name a --label k=v` and `stop`, parsed by
  its own `argparse` subparsers, and still loads the server's config from its environment.
- Every server has the same commands, help and exit codes, with no `main.py` logic of its own.

## Neighbours

**CLI-1.** Loading the config and its sources is the [config](config.md)'s (CFG-8,
CFG-14). Running the server is the [app](app.md)'s `run()` (APP-7). Logging is set up by the
[logging](logging.md) built-in. FastMCP's own CLI is cyclopts with no hook for a server's commands,
so this one is stdlib `argparse`, which the config already reads flags with.

## The entrypoint

**CLI-2.** `kubed.mcp.Cli(prog, *, build, sections=(), components=(), hooks=None,
commands=None, distribution=None)` is a callable object. Calling it, with no arguments, reads
`sys.argv[1:]` and `os.environ`, runs one command, and returns its exit code.
`build(loaded) -> QuickMCP` is the server's factory, given the loaded config (CFG-18); the server it
returns must have been built from that config. `distribution` names the distribution `--version`
reads, else the one the console script `prog` belongs to. A server's console script points at the
object: `mcp-kb = "kubed.mcp_kb.main:cli"`, and its `__main__.py` is `raise SystemExit(cli())`, so
the exit code survives `python -m`.

**CLI-3.** The first argument is the command when it names one. Otherwise the command
is `serve`, and every argument is kept for it, so `mcp-kb --port 9000` serves. Everything after the
command is the config's flags (CFG-8), unless the command takes arguments of its own (CLI-10).

## The commands

**CLI-4.** Each command runs at a stage, and only the stages it needs run:

| Stage | What has run | Built-in commands |
|---|---|---|
| `compose` | the config's sections are composed; nothing is loaded and FastMCP isn't imported | `schema`: prints the config's JSON Schema |
| `load` | the config is loaded from its file, env vars and flags | `check`: prints the boot line (CFG-11) and exits 0 |
| `build` | logging is set up and `build(loaded)` has returned | `serve`: runs the server (APP-7) |

A compose-stage command given any argument exits 2: `<prog>: schema takes no arguments`, unless it
takes arguments of its own (CLI-11).

The generated files are written by their own module, `python -m kubed.mcp.generate`
(OAS-12), which takes options of its own and a config file, so it is not a CLI command.

**CLI-5.** A component contributes commands through a fifth optional member,
`commands`, a mapping of a name to `Command(fn, stage, help)`, with an optional `arguments`
(CLI-10). `fn(invocation) -> int | None` gets a `kubed.mcp.cli.Invocation` holding the
`Cli`, the command's name, its argv and environ, its parsed `args` (CLI-10), the loaded
config from the `load` stage on, and from the `build` stage on, whatever `build` returned. None means
exit 0; any other result is an int from 0 to 255, or a `ValueError` naming the command. So a
server whose `run()` needs arguments of its own replaces `serve` with a command that
reads them from what its `build` returned. `commands=` on `Cli` adds a
server's own. The built-ins come first, then each component's in order, then `commands=`, and a
later one of the same name replaces an earlier one, so a server can replace a built-in. Two
components contributing one name is a `ValueError` when `Cli` is built.

## Help and version

**CLI-6.** `-h` and `--help`, anywhere before a `--`, print the commands and every
config item at any depth: its flag, its env var, its default, whether it is sensitive, and its
description. They are read from the composition's own items, never from the schema's `$ref`s, and
exit 0. `--version` prints the server's distribution version and exits 0. Under a command with
arguments, the help prints that command's usage line, and after its command word these words are
the command's own (CLI-12).

## Exit codes

**CLI-7.**

| Code | When |
|---|---|
| 0 | the command finished, `serve` included when the server stopped cleanly: on SIGTERM (Kubernetes' stop) too, every component stops first |
| 1 | the server refused to start (`kubed.mcp.Refused`), or anything unexpected |
| 2 | a usage or config error: a first argument that isn't a flag and names no command (`unknown command 'x'`), a command's own usage error (CLI-12), `kubed.mcp.ConfigError` from the config's load (CFG-14) or from `build`, a section the config refuses with a `TypeError` as it composes the sections (CFG-2, CFG-3, CFG-6, CFG-7) |
| 130 | interrupted (Ctrl-C), with no traceback |
| 3 to 255 | the server's own, through `Refused(message, code=)` |

A config error prints `<prog>: <message>` to stderr, every line of CFG-14's message, with no
traceback and no sensitive value (CFG-13). A refused section prints its one line the same way,
under `--help`, `schema`, `check` and `serve` alike, and a library caller still gets the
`TypeError`. A `Refused` prints its message the same way. Anything else
keeps its traceback. A component's `start` that fails fails `serve` with its own code on stdio and
on HTTP alike, and an error inside an exception group is found by its type.

## The order

**CLI-8.** `serve` runs: help and version; the command word; the config's load; logging's setup
(LOG-2); `build(loaded)`; `run()`. Logging is set up before the build, so the build's own log lines
are kept.

## The default transport

**CLI-9.** `serve` serves on the config's `transport` (CMP-10), which is `stdio`
unless a source sets it. A server run with no config is a local stdio server, and a `--port` alone
sets a port nothing listens on. An image that serves HTTP sets `TRANSPORT=http` in its environment,
so `docker run image check` and a Kubernetes `args:` override the command and never the transport.

## A command's own arguments

**CLI-10.** A `Command` takes arguments and subcommands of its own through an optional
fourth member, `arguments`: a callable given an `argparse.ArgumentParser` whose `prog` is
`<prog> <command>` and whose description is the command's `help`. It adds options, positionals and
subparsers with argparse's own calls; what it returns is ignored. The parser takes no abbreviated
option and writes plain text, never coloured. Every token after the command word goes to that
parser and none to the config, and `fn` gets the parsed `argparse.Namespace` as `Invocation.args`,
while `Invocation.argv` keeps the tokens. A command without `arguments` has `args` None, and its
tokens are the config's flags (CLI-3). `arguments` that is not callable is a `TypeError` when the
`Command` is made, and one that raises fails the command with exit 1 and its traceback.

**CLI-11.** A command with arguments loads the config from its file and its env vars
alone: from the `load` stage on, the load is given no tokens, so `CONFIG_FILE` names the file and
none of the command's flags is read as a config item. Its stage is still its own: a compose-stage
command with arguments takes them and loads nothing, and a build-stage one gets the server `build`
returned, so `fn` can resolve the server's services.

**CLI-12.** The tokens are parsed before any stage runs, so a usage error loads no
config: it prints argparse's usage and `<prog> <command>: error: <message>` to stderr and exits 2.
After the command word, `-h` and `--help` print the command's own help, its options and
subcommands, and exit 0; `--version` there is the command's to define. Before the command word,
`-h`, `--help` and `--version` are the `Cli`'s (CLI-6), and its help prints each such command's
usage line under the command's description.

## Not now

- **Finding servers by entry-point group.** A console script names its `Cli`.
