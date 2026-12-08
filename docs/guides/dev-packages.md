---
id: dev-packages
title: How to use dev/scm packages and namespaces
---

Development packages and LuaRocks namespaces change where Lux looks for a package. This
guide shows how to enable both.

## Development packages

LuaRocks hosts development packages under a `dev/` subdirectory of a server. The default
is [https://luarocks.org/dev/](https://luarocks.org/dev/). Lux only searches these
repositories when development packages are enabled.

Enable them for one command with the global `--dev` flag:

```sh
lx --dev install foo
```

The flag goes before the subcommand. Or enable development packages in config:

```toml title="~/.config/lux/config.toml"
enable_development_packages = true
```

With the config option set, every command searches the main server's `dev/` repository
and the `dev/` repository of each server in `extra_servers`.

### SCM and dev versions

Development packages use `scm` or `dev` versions, such as `scm-1` or `dev-1`. Reference
them in a requirement:

```sh
lx --dev install foo@scm
lx --dev install foo@dev
```

Development versions sort above release versions, but they are built from a moving
source. Pin the package or record the resolved version in `lux.lock` when you need a
stable build.

### Build dependencies

`lx add`, `lx remove`, `lx update`, and `lx pin` use `--build` (also `--dev`) to select
build dependencies, not development packages:

```sh
lx add --build busted
```

This writes to `[build_dependencies]`. The global `--dev` flag and the subcommand
`--dev` flag are different options. Put the global flag before the subcommand.

## LuaRocks namespaces

A namespace is a separate manifest on a LuaRocks server, for example
`https://luarocks.org/manifests/my-org/`. Use it for organization-scoped packages.

Select a namespace for one command:

```sh
lx --namespace my-org install foo
```

Or set it in config:

```toml title="~/.config/lux/config.toml"
namespace = "my-org"
```

Lux builds the manifest URL as `server/manifests/<namespace>/manifest-<lua-version>.zip`.
Package names do not include the namespace; the namespace only selects the manifest.

You can combine a namespace with development packages:

```sh
lx --namespace my-org --dev install foo
```

## Workspace overrides

Both settings can be scoped to a workspace with `.lux/config.toml`:

```toml title=".lux/config.toml"
namespace = "my-org"
enable_development_packages = true
```

The workspace config overrides the global config for commands run in that workspace.
See [How to declare a workspace with multiple projects](/guides/multi-project-workspaces#workspace-local-configuration).
