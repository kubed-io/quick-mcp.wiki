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

**CFG-2.** A section is a pydantic model registered under a top-level key with the `config`
decorator, `@config("telemetry")`, and given to `QuickMCP(sections=...)`. `@config()`, with no key,
marks the root section, whose fields sit at the top level of the config. A key is an identifier
that isn't a keyword, doesn't start with `_` or `model_` and isn't an attribute of a pydantic
model; any other key is a `ValueError`. The decorator returns the class unchanged and a subclass
doesn't inherit it. A key that isn't a `str`, `@config` without parentheses, a class that isn't a
pydantic model, and a registered class without its own `@config` are each a `TypeError`.

**CFG-3.** The config is composed from every registered section, one key per section, the
built-ins' first. A key registered by two classes, neither a subclass of the other, is a
`ValueError` at registration naming the key and both classes. A section is extended by subclassing
its class and registering the subclass for its key: the most derived class holds the key, in
either order. A key that's also a root field or a root attribute is a `ValueError`.

**CFG-4.** Every server has a config, `mcp.config`. With no section of the server's own, it holds
only the built-ins' sections (CMP-4), and with none at all it is an empty `Config`.

**CFG-5.** A section's field may be another pydantic model, nested to any depth. A section class
keeps its own properties, methods and validators, and they run on the loaded instance. The config
itself subclasses the root section, so the root's validators run on it as well.

**CFG-6.** An unknown key anywhere in the config is an error that stops the load, naming the key's
dotted path and its source. Every model a section reaches must forbid unknown keys
(`extra="forbid"`, as `Config`, a public base, does). One that doesn't, or a dataclass or
`TypedDict` among them, is refused at registration with a `TypeError` naming the class and the
field's path.

## Items and sources

**CFG-7.** *(proposed)* Each field may declare, beside its type and default:
- `doc`;
- `env`, the env var's full name, prefix included;
- `arg`, the flag's full name;
- `sensitive`.

The spelling is `Field(default, *, doc=None, env=None, arg=None, sensitive=False, ...)`, pydantic's
`Field` with these four.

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

**CFG-11.** The config loads once, in `QuickMCP(...)`, before any component starts (CMP-3) and
before the server's own build code reads it: `mcp.config` holds it from construction on, and
nothing registers after construction. A loaded config doesn't change while the server runs: its
top level is frozen and there's no reload. A section is frozen only if its class says so.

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

**CFG-15.** `config_schema(*sections)` returns the composed config's one JSON Schema, covering every
section given and the built-ins', with no `QuickMCP`. Each field's `doc` is its description, and its
`env` and `arg` are named as written. A sensitive field is marked `sensitive`, and the schema never
writes its default. It also leaves out a default that is a JSON object or sits on a field whose type
reaches another schema (a model or an enum, alone or with `None`), and a sensitive field's examples.
Every section and every model a section reaches has `additionalProperties: false`. Writing it
imports no FastMCP (FAC-11), so a command that never serves can write it.

## Injection and tests

**CFG-16.** A section is injectable by its class: `Inject[Recording]` gets the loaded section, and
so does every class it replaced (CFG-3). The whole config is injectable as `Config`, and as the root
section's class. None is built, entered or torn down.

**CFG-17.** A server can be built from a config given in code, `QuickMCP(config=...)`. It's either a
mapping keyed as the composed config, whose values may be section instances, or one or more section
instances, each at the key its class holds, with a root instance's fields at the top level. It then
reads no file, no env var and no argument. A class, or an object that isn't an instance of a
registered section, is refused with a `TypeError`. Two instances for one key are a `ValueError`.
