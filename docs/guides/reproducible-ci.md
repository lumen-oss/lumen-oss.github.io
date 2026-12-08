---
id: reproducible-ci
title: How to install reproducibly from a lockfile in CI
---

A committed `lux.lock` lets CI install the exact dependency versions and content that
you tested locally. This guide shows the commands and the CI settings that matter.

## Commit the lockfile

Generate the lockfile locally:

```sh
lx generate-lockfile
```

Or let a build create it:

```sh
lx build
git add lux.lock
```

Commit `lux.lock` with the project. Treat changes to it like dependency changes and
review them.

## Install from the lockfile

In CI, use `lx sync`:

```sh
lx sync
```

`lx sync` runs in frozen mode. It reads `lux.lock`, installs exactly those packages, and
checks the recorded integrity hashes. It does not upgrade versions or rewrite the
lockfile. The output lists added and removed packages, or prints:

```text
Already in sync.
```

`lx build` uses open mode. It prefers locked versions but can update the lockfile when
the manifest changes. That is useful locally; use `lx sync` when you need a guaranteed
install.

## GitHub Actions example

```yaml title=".github/workflows/ci.yml"
name: CI

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: lumen-oss/gh-actions-lux@v1
        with:
          version: 0.55.4

      - name: Install locked dependencies
        run: lx sync

      - name: Run tests
        run: lx test
```

Pass the Lua version when the project does not pin one:

```sh
lx --lua-version 5.4 sync
lx --lua-version 5.4 test
```

## Integrity checks

`lx sync` verifies the content hashes in the lockfile. Leave this enabled in CI. The
`--no-integrity-check` flag exists for debugging and for trusted local caches. It
defeats the main reason to use a lockfile.

If a hash mismatch appears, do not disable the check. Regenerate the lockfile from a
clean checkout and review the dependency change.

## Running as root

Lux refuses to run as root or Administrator unless it detects a CI environment or you
pass `--allow-root`. Common CI providers are detected automatically. If you use a
self-hosted runner that is not detected, run the job as a normal user or pass
`--allow-root` on the command that needs it.

## Cache directories

Lux stores downloads and manifests in its cache directory. On Linux this is
`~/.cache/lux`. Caching it between CI runs speeds up installs. Do not cache the
workspace tree `.lux`; let `lx sync` recreate it.

## Offline builds

If the CI runner cannot reach luarocks.org, vendor the dependencies and point Lux at the
vendor directory:

```sh
lx vendor vendor/
lx --vendor-dir vendor/ sync
```

See [How to vendor dependencies for offline builds](/guides/vendoring).

## Related commands

- `lx outdated` shows newer versions but does not change the lockfile.
- `lx update` changes constraints and updates the lockfile.
- `lx sync` applies the lockfile without changing versions.
