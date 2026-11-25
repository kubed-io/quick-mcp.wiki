# Components

The parts of a server that join its lifecycle. A component contributes a config section, registers
its objects in the container, and starts and stops with the server. quick-mcp's own features (serving,
telemetry, delivery) are components, and a server adds its own the same way. The container provides
everything common, and a server adds itself by implementing the interface that gets injected. The
design is [2026-11-25-config-design](../plans/2026-11-25-config-design.md).

## Use cases

- A server gets serving, telemetry and delivery without wiring them. Each is in its config whether
  the server uses it or not, and switching one off is a config value.
- A server adds a component of its own, such as a backend client. The component gets its own
  section and its own place in startup and shutdown.
- A server that already holds its own run settings hands them to a built-in in code, so the
  built-in's env vars and file keys aren't read.

## Neighbours

**CMP-1.** The config sections a component registers are [config](config.md)'s (CFG). The
container's recipes and lifetimes are the [container](container.md)'s (DI). The lifespan components
start and stop in is the [app](app.md)'s (APP-5).

## The interface

**CMP-2.** *(proposed)* A component is an object that implements the component interface. It may:
- name a config section class and its key (CFG-2);
- register objects in the container;
- implement `start`, which gets its own loaded section;
- implement `stop`.

A server registers a component with the `QuickMCP` it builds.

**CMP-3.** *(proposed)* Components start in the order they're registered, with the built-ins
first, after the config loads (CFG-11) and before the server takes a request. They stop in reverse
order at shutdown, and each one stops even when another one's stop fails. A component's start
decides from its section whether it does anything.

## Built-ins

**CMP-4.** *(proposed)* `QuickMCP` always registers its built-ins, before any component of the
server's:
- **serving** at the key `serving`: transport, host, port and log level, with the env names `TRANSPORT`, `HOST`, `PORT` and `LOG_LEVEL`. It replaces APP-7's `Serving` protocol and APP-8's reading of it.
- **telemetry** at the key `telemetry`: TEL's settings and signals. It replaces TEL-2's attribute read.
- **delivery** at the key `delivery`: the config default DLV's resolver reads.

A built-in that's switched off is still registered, and its section is still in the config and the
schema.

**CMP-5.** *(proposed)* `QuickMCP` never finds a section by attribute name on a server's object.
Every section it reads, it reads through registration (CFG-3).

## The escape hatch

**CMP-6.** *(proposed)* A server may supply a built-in's section in code, through a hook given
when it builds its `QuickMCP`. The hook gets the server's own loaded config and returns an instance
of the built-in's section class, which is validated as the class requires. A hooked section's file
entries, env vars and arguments aren't read, and the provenance record names `hook` for its items
(CFG-12). Every built-in takes a hook. Without one, the built-in's registered section is used.
