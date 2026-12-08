---
id: migrating-from-luarocks
title: How to migrate a project from LuaRocks
---

Lux reads LuaRocks rockspecs and installs packages from luarocks.org. You can move a
project over without rewriting its build rules.

## Keep your rockspec

Lux uses rockspec data over `lux.toml` data. A rockspec can supply the build rules,
dependencies, and source while `lux.toml` supplies project metadata and dependency
constraints.

Create a Lux project in the existing directory:

```sh
lx new .
```

Place the existing rockspec in the project root as `extra.rockspec`:

```sh
cp my-project-1.0.0-1.rockspec extra.rockspec
```

You can remove fields from `extra.rockspec` that `lux.toml` already covers. Lux falls
back to the TOML for anything missing. See
[How to use Lux with a rockspec file](/guides/rockspec).

If you only need to install a rockspec once, without creating a project, use:

```sh
lx install-rockspec ./my-project-1.0.0-1.rockspec
```

## Move dependencies

For a project, declare dependencies in `lux.toml` and let Lux create a lockfile:

```toml title="lux.toml"
[dependencies]
say = "1.0.0"

[build_dependencies]
busted = "2.2.0"
```

Dependencies already declared in `extra.rockspec` still apply. Remove duplicates from
the rockspec as you move them to TOML.

LuaRocks dependencies that use CVS, Mercurial, or SVN sources cannot be migrated
directly. Lux supports Git and release archives. See the
[comparison with LuaRocks](/explanations/lux-vs-luarocks).

## Command equivalents

| LuaRocks | Lux |
|---|---|
| `luarocks init` | `lx new` |
| `luarocks install foo` | `lx install foo` |
| `luarocks install --local foo` | `lx add foo`, then `lx build` |
| `luarocks make` | `lx build` |
| `luarocks build` | `lx build` |
| `luarocks remove foo` | `lx uninstall foo`, or `lx remove foo` in a project |
| `luarocks list` | `lx list` |
| `luarocks show foo` | `lx info foo` |
| `luarocks search foo` | `lx search foo` |
| `luarocks test` | `lx test` |
| `luarocks upload` | `lx upload` |
| `luarocks pack` | `lx pack` |
| `luarocks path` | `lx path full` or `lx shell` |
| `luarocks config` | `lx config show` |

`lx install` installs into the user tree, similar to a LuaRocks user tree. Project
dependencies belong in `lux.toml`; `lx build` installs them into the workspace tree.

## Build and test

Build the project:

```sh
lx build
```

Run the test suite:

```sh
lx test
```

Lux detects common test layouts and can run busted or tiniest. If your project uses a
custom test command, declare it in `lux.toml` or run it through `lx exec`.

## Commit the lockfile

The first build writes `lux.lock`:

```sh
git add lux.lock
git commit -m "Add Lux lockfile"
```

The lockfile records exact versions and content hashes. Commit it so CI and other
developers get the same dependency versions.

## Configuration differences

Lux does not read LuaRocks configuration. Move settings you need to
`~/.config/lux/config.toml` or `.lux/config.toml`:

- Lua version: `lua_version = "5.4"`
- Custom server: `server = "https://luarocks.org/"`
- Extra servers: `extra_servers = ["https://example.com/"]`
- Namespace: `namespace = "my-org"`

Your existing `~/.luarocks` tree is left alone. Lux uses its own user tree under the
data directory. See the [filesystem layout reference](/reference/filesystem).

## Differences to expect

- Lux enforces SemVer. Rockspecs with arbitrary version strings may need a version
  change before they can be resolved or uploaded.
- Lux refuses to run as root unless it detects CI or you pass `--allow-root`.
- Uploads do not have a force option. Existing versions get a new specrev when the
  content differs.
- Lux does not load packages from multiple install trees.
- CVS, Mercurial, and SVN sources are not supported.

If a rockspec relies on a LuaRocks-specific build step, Lux can use LuaRocks as a
compatibility backend for custom build types. Most `builtin`, `make`, `cmake`, and
`rust-mlua` projects build without changes.
