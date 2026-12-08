---
id: filesystem
title: Filesystem layout reference
---

Lux writes files in three places: your project, an install tree, and the user-level
config, cache, and data directories. This page lists each path and what it contains.

## Project and workspace

A project root contains `lux.toml`. A workspace root contains a `lux.toml` with a
`[workspace]` table and a `lux.lock` lockfile shared by its members.

| Path | Contents |
|---|---|
| `lux.toml` | Project or workspace manifest. |
| `lux.lock` | Workspace lockfile. Commit this file. |
| `.lux/` | Default workspace tree. |
| `.lux/config.toml` | Optional workspace-local config. |
| `.luarc.json` | Generated Lua language server config. |

Lux generates `.luarc.json` at the workspace root. If `.emmyrc.json` already exists,
Lux updates that file instead. The file name is controlled by `luarc_file_name`.

## Workspace tree

The default workspace tree is `.lux` in the workspace root. The tree contains one
directory per Lua version:

```text
.lux/
├── .gitignore
├── config.toml
└── 5.4/
    ├── bin/
    │   └── unwrapped/
    ├── build_dependencies/
    │   └── 5.4/
    ├── test_dependencies/
    │   └── 5.4/
    ├── <id>-<name>@<version>/
    │   ├── etc/
    │   │   ├── conf/
    │   │   └── doc/
    │   ├── lib/
    │   ├── src/
    │   └── package.rockspec
    └── lux.lock
```

Each installed package gets a directory named `<id>-<name>@<version>`. The `id` is an
internal lockfile identifier. Do not depend on its value.

`bin/` holds binaries produced by packages. Wrapped binaries are in `bin/`, and their
unwrapped versions are in `bin/unwrapped/`.

Build and test dependencies use nested trees:

```text
.lux/<lua-version>/build_dependencies/<lua-version>/
.lux/<lua-version>/test_dependencies/<lua-version>/
```

The lockfile inside the tree is separate from the project `lux.lock`. The tree lockfile
is internal state used by commands such as `lx list`.

Set `workspace_tree` in config or pass `--tree <path>` to use a different workspace tree.

## User tree

`lx install` installs packages into the user tree. This is the default global tree for
the current user. It lives under the data directory:

```text
<data-dir>/tree/<lua-version>/
```

The user tree has the same package layout as the workspace tree. Its lockfile is
`<data-dir>/tree/<lua-version>/lux.lock`.

`lx list` reads this tree. `lx uninstall`, `lx pin`, and `lx purge` operate on it when
you run them outside a project.

## Config, cache, and data directories

Lux uses the platform directories from the `directories` crate:

| Platform | Config | Cache | Data |
|---|---|---|---|
| Linux | `~/.config/lux/config.toml` | `~/.cache/lux` | `~/.local/share/lux` |
| macOS | `~/Library/Application Support/org.lumenlabs.lux/config.toml` | `~/Library/Caches/org.lumenlabs.lux` | `~/Library/Application Support/org.lumenlabs.lux` |
| Windows | `%APPDATA%\lumenlabs\lux\config\config.toml` | `%LOCALAPPDATA%\lumenlabs\lux\cache` | `%LOCALAPPDATA%\lumenlabs\lux\data` |

The config directory holds the global `config.toml`. The data directory holds the user
tree. The cache directory holds downloaded manifests, rocks, and the Wally index.

If Lux cannot find a home directory, it falls back to `$TMPDIR/lux/cache` and
`$TMPDIR/lux/data` and prints a warning.

Override the directories with the global options `--cache-dir`, `--data-dir`, and
`--tree`. The `--tree` option sets both the user tree and the workspace tree.

## External tool layouts

Lux can arrange installed packages for external tools in addition to the standard tree
layout.

### Neovim

With the Neovim layout, packages are exposed under:

```text
<tree>/<lua-version>/site/pack/lux/start/<package>/
<tree>/<lua-version>/site/pack/lux/opt/<package>/
```

The plugin directory links to the package's `lua`, `lib`, and `etc` contents. Required
packages go in `start/`; optional packages go in `opt/`.

### Rojo

For Luau projects with the Rojo layout, packages are copied to the workspace:

```text
<workspace>/Packages/_Index/<name>@<version>/<name>/
<workspace>/Packages/<name>.lua
```

Rojo does not follow symlinks, so Lux hard links package sources into `_Index`. The
`Packages/<name>.lua` file is a stub that requires the indexed package.
