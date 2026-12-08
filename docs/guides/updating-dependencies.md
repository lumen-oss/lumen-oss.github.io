---
id: updating-dependencies
title: How to update dependencies
---

Lux separates checking for updates, changing version constraints, and applying a
lockfile. This guide shows which command to use.

## Check for updates

`lx outdated` is read-only. It compares installed versions with newer versions available
from the server:

```sh
lx outdated
```

In a project, it checks the project tree. Outside a project, it checks the user tree.
The output shows the old and new versions:

```text
foo
└── 1.0.0 => 1.2.0
```

For scripts, request JSON:

```sh
lx outdated --output-format json
```

`lx outdated` does not edit `lux.toml` or `lux.lock`, and it does not sync the tree.

## Update dependencies

`lx update` upgrades version constraints in `lux.toml`, updates the lockfile, and syncs
the tree:

```sh
lx update
```

Update selected packages:

```sh
lx update foo bar
```

Update build or test dependencies:

```sh
lx update --build busted
lx update --test luassert
```

In a workspace, `lx update` upgrades every member by default. Select one member with
`--package`:

```sh
lx update --package my-app foo
```

Outside a workspace, `lx update` updates the user tree.

If nothing can be updated, Lux prints:

```text
Nothing to update.
```

## Update and integrity checks

`lx update` verifies installed rocks by default. To skip the check while debugging:

```sh
lx update --no-integrity-check
```

Do not use this in CI or on untrusted sources. The integrity check is what catches
changed or corrupted packages.

## Apply the lockfile without changing versions

`lx sync` installs exactly what `lux.lock` records:

```sh
lx sync
```

It runs in frozen mode with integrity checks and does not upgrade anything. Use it after
pulling a lockfile change, or in CI. See
[How to install reproducibly from a lockfile in CI](/guides/reproducible-ci).

## Pinned packages

`lx update` skips pinned packages. Unpin a package before updating it:

```sh
lx unpin foo
lx update foo
```

See [How to pin and unpin packages](/guides/pinning).

## Build versus sync

`lx build` uses open mode. It prefers versions from the lockfile but can rewrite the
lockfile when the manifest requires it. That is convenient during development.

`lx sync` and `lx update` are the explicit operations:

- `lx update` changes constraints and the lockfile.
- `lx sync` applies the lockfile without changing versions.

Commit `lux.lock` after an update so the rest of the team and CI get the same result.
