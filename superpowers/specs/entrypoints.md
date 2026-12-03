# Entry points

Interfaces that installed distributions implement. A distribution names an implementation in an
entry-point group of its `pyproject.toml`, and the server picks one by name, from a URL's scheme
or a config entry's `kind`. The container builds it as it builds anything else. This area covers
`kubed.mcp.entrypoints`: `Group`, `Implementations` and `QuickMCP.add_group`.

## Use cases

- A server's config lists agents of several kinds, each validated as its kind's own model, and a
  distribution installed beside the server adds a kind without the server changing.
- A store URL's scheme picks the engine, and installing a distribution adds a scheme.
- A test adds a fake implementation under a name, or replaces an installed one, and removes it
  again when the test ends.
- An operator who names a kind that isn't installed is told which ones are.
- A server that never asks for an interface imports none of its implementations.

## Neighbours

**ENT-1.** An implementation's `__init__` takes what it needs by annotation, and the
[container](container.md) builds it (DI-3), with the group's lifetime (DI-5 to DI-8). Nothing wraps
an implementation's `__init__` or sets attributes on it. A loader is built before serving, with no
event loop, so it takes less than the rest (ENT-11). Installing the command a server runs is
`[project.scripts]`, the [CLI](cli.md)'s, and not a group.

## Groups

**ENT-2.** `Group(name, *, base=None, name_attr=None, scheme_attr=None, lifetime="singleton",
required=False, distribution=None)` declares a group. `name` is the entry-point group, named
`<what>.<project>.kubed.io`, such as `backends.hotline.kubed.io` or `stores.mcp.kubed.io`.
- `base`, when given, is the class each implementation subclasses; with None, an implementation
  is any callable.
- `name_attr`, when given, names a class attribute that equals the entry's name, such as `kind`.
- `scheme_attr`, when given, names a class attribute that lists the URL schemes the class
  answers, for a scheme an entry's name can't spell (`git+https`).
- `lifetime` is `"singleton"` or `"transient"`.
- With `required`, an empty group is an error that says to install the group's `distribution`, or
  the server's when it has none (`pip install -e .` in a checkout), because entry points exist
  only once it is installed.

Constructing a `Group` reads nothing and imports nothing.

**ENT-3.** `group.names` is the sorted set of the names installed and added. It is read from the
distributions' metadata, once per `Group`, and imports no implementation. `group.schemes` is those
names and every scheme an implementation's `scheme_attr` lists, sorted; it imports the
implementations and leaves out one that fails to import.

**ENT-4.** `group.get(name)` imports and checks one implementation and returns it.
Each implementation is imported once per process. `group.discover()` does the same for every
name and returns a mapping of name to implementation, in name order. `group.for_url(url)` is
`get` of the URL's scheme, or of the implementation whose `scheme_attr` lists it. The search for a
listed scheme goes past an implementation that fails to import, and is an error only when nothing
matches (ENT-5).

**ENT-5.** A name, a scheme or an implementation that can't be used is an error naming the group,
the name and the distribution that registered it, never a config value. It also lists the names that
are installed. These cases are errors:
- the name isn't installed or added: `LookupError`;
- the entry fails to import: `ImportError`, with the import's error as its cause;
- the loaded object isn't a subclass of `base`, or its `name_attr` doesn't equal the entry's name:
  `TypeError`;
- two distributions register one name: `TypeError` naming both distributions.

A search by scheme that matches nothing is a `LookupError` that also names the implementations that
failed to import, chained to the error when there is one. Nothing is skipped with a warning. A
server whose config names an implementation that is broken doesn't start.

**ENT-6.** `group.union(attr, *, discriminator)` is the type a config field takes
when each entry picks its implementation: the models each implementation names in its `attr`
class attribute, as a union discriminated on `discriminator`. With one implementation it is
that model alone. Each model narrows `discriminator` to `Literal["<its name>"]`, or the call is a
`TypeError` naming the model. It imports every implementation, so a config typed by it imports
them when its module is imported. The union is fixed when it is taken.

## Tests

**ENT-7.** `group.add(name, implementation, *, replace=False)` adds an
implementation under `name` without a distribution, checked as an installed one is (ENT-5). A
name that is installed or already added is refused unless `replace=True`, which shadows it. It
returns a handle whose `remove()` takes the addition away, and which is a context manager that
removes it on exit. An addition made after `union` was taken changes `names`, `get` and
`discover`, but not what a config typed by that union validates. A test that needs a fake in the
config adds it before the config's module is imported, or builds what it tests without the
config.

**ENT-8.** Replacing one implementation in a test is the container's override
(DI-11), keyed by the implementation's class: `mcp.override(OpenAIResponsesBackend, fake)`.

## In the container

**ENT-9.** `mcp.add_group(group)` registers `Implementations[Base]` for the group's
`base`, with the group's lifetime, so a parameter annotated `Implementations[Backend]` is
injected (DI-13). A group with no `base` can't be added: that is a `TypeError`. Adding a group
once serving has started is a `RuntimeError`: the groups are fixed before the first call.
Adding two groups with one `base` is a `ValueError`.

**ENT-10.** `await implementations.load(name)` returns the implementation registered as `name`,
built by the container with the implementation's class as its key. A singleton is built once and
kept until shutdown; a transient is built once per call, as DI-8 says. `name` is data, from a config
entry or a URL, and only names in the group are answered (ENT-5). `await
implementations.load_url(url)` does the same for the implementation the URL's scheme names (ENT-4).
`implementations.names` is the group's names. An implementation the container can't build is a
`TypeError` naming the group, the implementation and the distribution that registered it. A depender
is checked by DI-9 against the group's lifetime, so a singleton can't take `Implementations` of a
transient group.

## Inside kubed-mcp

**ENT-11.** The store's engines are the group `stores.mcp.kubed.io`, and kubed-mcp registers
`memory`, `redis` and `rediss` in it; an unknown `store.url` scheme lists the installed schemes.
*(proposed)* ENT-13 overtakes the schemes. The
server's `Store` and `Bus` get their engine from `Implementations[Engine]`, so an engine takes what
it needs by annotation (ENT-1). Plugin loaders are the group `loaders.mcp.kubed.io`, beside
`mcp.add_loader` (PLUG-9), and kubed-mcp registers `file` in it. The group has no `base`, because
`PluginLoader` is a protocol. A loader is built when an address first needs it, with no event loop,
so its parameters are values, singletons already built, or sync factories; a parameter that needs
the loop, such as `Store`, is refused with the group and the distribution named.
The inbox's engines are not a group yet (QUE-7).

## Not here

**ENT-12.** Installing a distribution never adds a component, a tool or a route to a
server: a server names its components. Telemetry exporters are OpenTelemetry's own entry-point
groups, read by OpenTelemetry. A filesystem picked by URL is fsspec's (`fsspec.specs`), and
kubed-mcp defines no filesystem interface of its own.

**ENT-13.** *(proposed)* The group `stores.mcp.kubed.io` is picked by name, from `store.engine`
(STO-16), and kubed-mcp registers `memory` and `redis` in it: `rediss` is no entry, TLS being
`redis.ssl` (RDS-2), and the group has no `scheme_attr`. The server's `Store`, `Bus` and inbox
get their engine from `await implementations.load(name)` on `Implementations[Engine]` (ENT-10),
and the `redis` engine takes the `Redis` resource by annotation (ENT-1), so it builds with the
event loop. An unknown name lists the installed names (ENT-5). It overtakes ENT-11's three
entries, the scheme lookup and the use case of a store URL's scheme choosing the engine.
