---
id: vendoring
title: How to vendor dependencies for offline builds
---

Vendoring copies a project's dependency sources and rockspecs into a directory. Builds
can then use that directory instead of contacting a package server, which is useful for
offline machines, reproducible archives, and Nix builds.

## Create a vendor directory

Run `lx vendor` from a workspace or project:

```sh
lx vendor vendor/
```

The directory argument is optional if you set `vendor_dir` in config. Lux removes the
directory before writing, unless you pass `--no-delete`:

```sh
lx vendor vendor/ --no-delete
```

Vendor the dependencies of a specific rockspec:

```sh
lx vendor vendor/ --rockspec ./my-package-1.0.0-1.rockspec
```

By default, Lux uses the project lockfile. Pass `--no-lock` to resolve dependencies
without it.

## Vendor directory layout

Lux writes one rockspec and one source entry per dependency:

```text
vendor/
├── foo-1.0.0-1.rockspec
├── foo@1.0.0-1/
│   └── ...
├── bar-2.0.0-1.rockspec
├── bar@2.0.0-1.rock
└── cargo/
    └── ...
```

A dependency is stored as an unpacked directory or as an archive, depending on its
source. Rust dependencies for `rust-mlua` and `rust-binary` builds are vendored under
`cargo/`.

## Build from the vendor directory

Pass the directory with the global `--vendor-dir` option:

```sh
lx --vendor-dir vendor/ build
```

Or set it in config:

```toml title=".lux/config.toml"
vendor_dir = "vendor"
```

Lux looks up rockspecs and sources in the vendor directory before contacting a server.
This lets the build run without network access.

## Commit or archive the directory

A vendor directory is portable input for a build. Commit it when the project needs to
build offline, or attach it to a release archive. It can be large, so check whether your
repository policy allows storing dependency sources.

Build the vendor directory on the platform and Lua version you plan to target. Native
dependencies and platform-specific archives may not work across platforms. For
multi-platform projects, create a separate vendor directory per platform.

## Nix

The Lux flake accepts a vendor directory in `buildLuxPackage`:

```nix
luxVendorDir = ./vendor;
```

It also accepts `luxDeps` from `importLuxLock`, which fetches each locked dependency as
a separate fixed-output derivation. See [How to use Lux with Nix](/guides/nix).

## Related commands

- `lx --vendor-dir vendor/ sync` installs from the vendor directory using the lockfile.
- `lx vendor --help` lists all options.
- `lx build --help` and `lx sync --help` show the global options they accept.
