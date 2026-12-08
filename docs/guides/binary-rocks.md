---
id: binary-rocks
title: How to pack and upload binary rocks
---

Lux can pack an installed package into a binary rock. This guide explains what `lx pack`
produces and what `lx upload` currently does with it.

## Rock formats

A rockspec describes how to build a package. LuaRocks and Lux also know two archive
formats:

| Format | Typical name | Contents |
|---|---|---|
| Rockspec | `<name>-<version>.rockspec` | Build recipe. |
| Source rock | `<name>-<version>.src.rock` | Source archive. |
| Binary rock | `<name>-<version>.all.rock` or `<name>-<version>.<platform>.rock` | Prebuilt files. |

A binary rock contains a `rock_manifest`, the package's Lua sources, native libraries,
documentation, configuration files, binaries, and a copy of the rockspec.

## Pack a package

Run `lx pack` from a project:

```sh
lx pack
```

Lux builds the project and writes a binary rock to the current directory. The package
name and version come from `lux.toml`.

Pack a specific package from the workspace or the user tree:

```sh
lx pack foo
lx pack foo@1.0.0
lx pack "foo>=1.0.0"
```

Pack from a rockspec:

```sh
lx pack /path/to/foo-1.0.0-1.rockspec
```

The output is either portable or platform-specific:

```text
foo-1.0.0-1.all.rock
foo-1.0.0-1.linux-x86_64.rock
```

Lux uses `all.rock` when the package contains only portable files. It uses the current
LuaRocks platform identifier when the package contains native libraries, binaries, or
platform-specific overrides.

Lux prints the path when it finishes:

```text
packed rock created at /home/me/project/foo-1.0.0-1.all.rock
```

When packing several workspace members, it prints one path per line.

:::note
`lx pack` packs the installed package, so the package must have a generated rockspec in
its tree. For local projects, Lux generates the rockspec and builds the package first.
:::

## Inspect a packed rock

A binary rock is a zip archive:

```sh
unzip -l foo-1.0.0-1.all.rock
```

The archive has `lua/`, `lib/`, `doc/`, `conf/`, `bin/`, and root entries described by
`rock_manifest`. Lux uses stored compression for binary rocks.

## Upload a package

`lx upload` publishes a rockspec to a LuaRocks server:

```sh
lx upload
```

The server builds the package from the source URL in the rockspec. Lux also signs the
rockspec by default when it is built with GPG support.

Current releases do not upload a packed binary rock. There is also no `lx upload <file.rock>`
or force-upload option. If a version already exists, Lux compares the rockspec content
and publishes a new specrev when the content differs. See
[How to publish signed uploads](/guides/signed-uploads) for signing details.

To distribute a binary rock today, attach the `.rock` file to a release or another
artifact host. State the platform in the file name or release notes. Consumers need a
LuaRocks-compatible tool that can install a binary rock; plain rockspec uploads remain
the portable option for luarocks.org.

:::warning
Binary rocks are platform-specific when they contain native code. Build and publish a
separate rock for each platform and Lua version you support.
:::
