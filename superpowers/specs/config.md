# Config

The one config every `QuickMCP` server has. It's composed from the sections that the server, its
components and quick-mcp's own built-ins register, and it's loaded from defaults, one file, env vars
and arguments. A config is a schema written as a class: its fields are the items, a field may nest
another class, and the class may carry computed properties and methods of its own. The design is
[2026-11-25-config-design](../plans/2026-11-25-config-design.md).

## Use cases

- A server author writes a pydantic class for their settings, registers it, and gets loading,
  validation, provenance and a JSON Schema without writing a loader.
- An operator sets any item the schema allows from the file, an env var or an argument, and sees
  in one boot line where each value came from, with secrets never shown.
- A component (quick-mcp's telemetry, or a server's own) brings its own section. Its keys and env
  names are the same in every server that uses it.
- A test builds a server from a dict or an instance, with no env and no argv read.

## Neighbours

**CFG-1.** The components that register sections and receive them at start are
[components](components.md)' (CMP). Injection and lifetimes are the [container](container.md)'s (DI).
Serving the server is the [app](app.md)'s (APP). Telemetry's own keys are [telemetry](telemetry.md)'s
(TEL). Delivery's are [delivery](delivery.md)'s (DLV).

## Sections

**CFG-2.** *(proposed)* A section is a pydantic model registered under a top-level key with the
`config` decorator: `@config("telemetry")`. A registration with no key is the root section, and
its fields sit at the top level of the config.

**CFG-3.** *(proposed)* The config is composed from every registered section, one key per section.
Registering a key that's already registered is an error at registration, naming both registrants.
A section is extended by subclassing its class and registering the subclass for its key, in place of
the original.

**CFG-4.** *(proposed)* Every server has a config. With no section of the server's own, it holds
only the built-ins' sections (CMP-4).

**CFG-5.** *(proposed)* A section's field may be another section class, nested to any depth. A
section class keeps its own properties, methods and validators, and they run on the loaded instance.

**CFG-6.** *(proposed)* An unknown key anywhere in the config is an error that stops the load. The
error names the key's path and its source.

## Items and sources

**CFG-7.** *(proposed)* Each field may declare, beside its type and default:
- `doc`;
- `env`, the env var's full name, prefix included;
- `arg`, the flag's full name;
- `sensitive`.

quick-mcp never derives an env name or a flag and never adds a prefix. A field with no `env` has no
env var, and one with no `arg` has no flag.

**CFG-8.** *(proposed)* The sources, lowest priority to highest, are:
1. the field's default;
2. the config file;
3. env vars;
4. arguments.

Higher sources override lower ones with a deep merge.

**CFG-9.** *(proposed)* The config file is one YAML file for the whole config, keyed as the
composed config is. It's named by `CONFIG_FILE` or `--config-file`. A server with no file loads
from the other sources alone. A file that's named but missing or unreadable is an error.

**CFG-10.** *(proposed)* A blank value counts as unset in every source: an empty env var, an empty
flag, or an empty or null file entry. It never overrides a lower source.

**CFG-11.** *(proposed)* The config loads once, before any component starts (CMP-3) and before the
server's own build code reads it. A loaded config doesn't change while the server runs.

## Provenance and errors

**CFG-12.** *(proposed)* Each item of the loaded config records the source that set it: `default`,
`file`, `env` with the variable's name, `arg` with the flag, or `hook` (CMP-6). A server reads the
record through a public call.

**CFG-13.** *(proposed)* A sensitive item's value never appears in a log line, an error, the
provenance record or a dump of the config. A validation error on a sensitive item names the item
and its source, never the value.

**CFG-14.** *(proposed)* A validation error names the item's path, its source and what was
expected. One load reports every error it finds, not just the first.

## Schema

**CFG-15.** *(proposed)* The composed config has one JSON Schema covering every registered section,
with each field's `doc` as its description and its `env` and `arg` named. Writing it imports no
FastMCP (FAC's import rule), so a command that never serves can write it.

## Injection and tests

**CFG-16.** *(proposed)* A section is injectable by its class: `Inject[TelemetryConfig]` gets the
loaded section. The whole config is injectable too. It replaces APP-3's `type(config)` key.

**CFG-17.** *(proposed)* A server can be built from a config given in code, a dict or an instance
of its sections. It then reads no file, no env var and no argument.
