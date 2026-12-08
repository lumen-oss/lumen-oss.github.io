---
id: pinning
title: How to pin and unpin packages
---

Pinning keeps a dependency at its current version when you update the project or the
user tree. Lux records pin state in the project manifest or in the tree lockfile.

## Pin a project dependency

From a project, pin a regular dependency by name:

```sh
lx pin foo
```

Lux writes `pin = true` to the dependency in `lux.toml`:

```toml title="lux.toml"
[dependencies]
foo = { version = "1.0.0", pin = true }
```

It then syncs the workspace with the lockfile in frozen mode.

Pin build or test dependencies with the matching flag:

```sh
lx pin --build busted
lx pin --test luassert
```

`--build` is also called `--dev` and has the short aliases `-b` and `-d`.

You can select a workspace member with `--package`:

```sh
lx pin --package my-app foo
```

Project pins accept package names only. A version constraint is rejected:

```sh
# Error: cannot pin project dependencies using version constraints
lx pin foo@1.0.0
```

## Unpin a project dependency

Use `lx unpin` with the same flags:

```sh
lx unpin foo
lx unpin --build busted
```

Lux sets `pin = false` and syncs again. The dependency keeps its current version until
the next update.

## Pin a user-tree package

Outside a project, `lx pin` marks an installed rock in the user tree:

```sh
lx pin foo
```

If several versions match, narrow the requirement:

```sh
lx pin foo@1.0.0
```

Unpin it the same way:

```sh
lx unpin foo@1.0.0
```

The next `lx update` can move it to a newer version.

## Check pin state

`lx list` marks pinned packages:

```text
foo
└── 1.0.0 (pinned)
```

Use `lx list --output-format json` for scripts.

## What pinning affects

- `lx update` skips pinned packages.
- `lx sync` still installs the locked version.
- Pinning does not change the version by itself.
- Pinning a project dependency edits `lux.toml`, so commit that change.
- Pinning a user-tree package edits the tree lockfile, not your project.

Unpin before updating a dependency that should move to a new release.
