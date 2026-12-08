---
id: system-wide-installation
title: How to install packages system-wide
---

Lux installs packages into a user tree by default. That tree is global to your user
account and shared by all of your projects, but it is not a system directory. This guide
explains the default, how to inspect it, and how to use a shared tree.

## Install for the current user

Install a package:

```sh
lx install foo
```

Lux writes it to the user tree under the data directory. On Linux that is:

```text
~/.local/share/lux/tree/<lua-version>/
```

You do not need `sudo`. Install several packages at once:

```sh
lx install foo bar "baz>=2.0.0"
```

Reinstall an existing package with `--force`:

```sh
lx install --force foo
```

Pin it at the same time with `--pin`:

```sh
lx install --pin foo
```

## List installed packages

`lx list` shows the user tree:

```sh
lx list
```

Useful filters:

```sh
lx list --orphans    # not reachable from an entrypoint
lx list --removable  # not a dependency of another rock
```

JSON output is available for scripts:

```sh
lx list --output-format json
```

## Install a local project

Install the current project into the user tree:

```sh
lx install --path .
```

Select a member of a multi-project workspace:

```sh
lx install --path . --package my-app
```

Install a rockspec directly:

```sh
lx install-rockspec ./foo-1.0.0-1.rockspec
```

## Use a shared tree

Lux has one user tree per configuration. Point it at a shared location by setting
`user_tree` in config:

```toml title="~/.config/lux/config.toml"
user_tree = "/opt/lux"
```

The directory must be writable by the user running `lx`. Create it with the right owner
instead of running Lux as root:

```sh
sudo install -d -o "$USER" /opt/lux
lx install foo
```

You can also pass a tree for one command:

```sh
lx --tree /opt/lux install foo
```

`--tree` sets both the user tree and the workspace tree. Avoid it inside a project unless
you also want the project dependencies in that location.

## Running as root

Lux refuses to run as root or Administrator unless it detects CI or you pass
`--allow-root`. Installing rocks as root lets build scripts write outside the tree with
elevated permissions. Prefer a user-owned shared tree.

If you must run as root in a controlled environment:

```sh
lx --allow-root install foo
```

Use this only when you understand the build scripts involved.

## System package managers

For a true system installation, use your operating system's package manager or Nix.
Lux packages are available as `lux-cli` and `lux-lua*` in nixpkgs and in several
distribution repositories. See [How to install Lux](/guides/installation).

## Paths

Print the user tree paths for your shell:

```sh
lx path full
```

Or print one kind of path:

```sh
lx path lua
lx path c
lx path bin
lx path init
```

`lx shell` and `lx exec` set these paths for you. See
[How to run commands in a project environment](/guides/project-environment).
