---
id: removing-packages
title: How to remove or uninstall packages
---

Lux separates removing a dependency from a project manifest from uninstalling a package
from the user tree. Use the command that matches what you want to remove.

## Remove a project dependency

From a project, `lx remove` edits `lux.toml`:

```sh
lx remove foo
```

Lux removes the dependency and syncs the workspace if a lockfile exists. The package
files in the workspace tree are cleaned up during the sync.

Remove build or test dependencies with the matching flag:

```sh
lx remove --build busted
lx remove --test luassert
```

Select a workspace member with `--package`:

```sh
lx remove --package my-app foo
```

`lx remove` does not uninstall arbitrary packages from the user tree.

## Uninstall from the user tree

Use `lx uninstall` for packages installed with `lx install`:

```sh
lx uninstall foo
```

Lux refuses to uninstall a package that another installed package depends on. If
several versions match, specify one:

```sh
lx uninstall foo@1.0.0
```

If the package is both an entrypoint and a dependency, Lux asks whether to remove the
entrypoint and reinstall it as a dependency. Use `--no-prompt` to fail instead of
prompting.

After removal, Lux cleans up rocks that are no longer reachable.

## Find removable packages

List packages that no other package depends on:

```sh
lx list --removable
```

List packages that are not reachable from an entrypoint:

```sh
lx list --orphans
```

These filters help you decide what is safe to uninstall. A package can be removable but
still used directly by you, so check before removing it.

## Remove everything from the user tree

`lx purge` deletes the entire user tree:

```sh
lx purge
```

Lux asks for confirmation first. In automation, `--no-prompt` skips the prompt:

```sh
lx purge --no-prompt
```

:::warning
`lx purge` removes every package in the user tree. It cannot be undone. It does not
touch a project's workspace tree or your `lux.toml` files.
:::

## Which command should I use?

| Goal | Command |
|---|---|
| Remove a dependency from this project | `lx remove foo` |
| Remove a globally installed package | `lx uninstall foo` |
| Remove every globally installed package | `lx purge` |
| Find unused global packages | `lx list --orphans` or `lx list --removable` |

To remove a workspace tree, delete or rebuild the project's `.lux` directory. Note that
`.lux/config.toml` also lives there, so back up workspace config first. A normal
`lx sync` or `lx build` recreates the dependency tree.
