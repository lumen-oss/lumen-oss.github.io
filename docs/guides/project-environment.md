---
id: project-environment
title: How to run commands in a project environment
---

Lux can put a project's dependencies on the path for a shell, a single command, or a
script. This guide covers `lx shell`, `lx exec`, `lx which`, and `lx run`.

## Open a shell with project dependencies

Run `lx shell` from a project or workspace:

```sh
lx shell
```

Inside the shell, `PATH`, `LUA_PATH`, and `LUA_CPATH` point at the project tree. For Lua
projects, `LUA_INIT` loads the Lux loader, which resolves transitive dependencies that
would otherwise collide on `LUA_PATH`:

```sh
lx shell
lua -e "print(require('my-dependency'))"
```

`lx shell` uses the user tree when you run it outside a project.

### Include build or test dependencies

By default, the shell includes regular dependencies. Add test dependencies with
`--test`:

```sh
lx shell --test
```

To use only build dependencies, run:

```sh
lx shell --build
```

`--build` and `--test` cannot be combined.

### Disable the loader

The loader fixes module resolution when packages share transitive dependencies. If you
need the raw `LUA_PATH`, pass `--no-loader`:

```sh
lx shell --no-loader
```

Without the loader, a module may resolve to the wrong version when two dependencies
require different versions of the same package.

:::note
Lux does not support nested shells. If `LUX_SHELL=1` is already set, `lx shell` exits
with an error. Leave the current shell before opening another.
:::

## Run one command

`lx exec` runs a command with the same environment as `lx shell`:

```sh
lx exec lua -e "print(require('my-dependency'))"
```

The command and all following arguments are passed through. Flags such as `--help` go
to the command, not to Lux:

```sh
lx exec my-tool --help
```

In a project, `lx exec` builds the workspace dependencies first. Outside a project, it
uses the user tree. If the command is not on `PATH`, Lux installs a package with the
same name into the user tree, then runs it:

```sh
lx exec busted
```

Pass `--no-loader` before the command to disable the loader:

```sh
lx exec --no-loader lua script.lua
```

## Find a module

`lx which` prints the file that provides a module:

```sh
lx which my-dependency
```

Limit the search to specific packages:

```sh
lx which my-dependency my-package
```

`lx which` searches the user tree. To inspect modules from a workspace, open
`lx shell` and use Lua's `package.searchpath`, or look in
`.lux/<lua-version>/`.

## Run the project entry point

If `lux.toml` declares a `[run]` table, `lx run` starts the project:

```toml title="lux.toml"
[run]
args = ["src/main.lua"]
```

```sh
lx run
```

`lx run` is the shortest path for an application entry point. Use `lx exec` when you
need to run a different command in the same environment.

## Environment summary

`lx shell` and `lx exec` set:

- `PATH`, with package binaries first.
- `LUA_PATH` and `LUA_CPATH` for Lua projects.
- `LUA_INIT` to `require('lux').loader()` unless the loader is disabled.
- `LUX_SHELL=1` inside `lx shell`.

Luau projects skip the `LUA_*` variables. Lux resolves Luau dependencies through the
generated `.luaurc` instead.
