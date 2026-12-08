---
id: nix
title: How to use Lux with Nix
---

Lux is available in nixpkgs, and the [Lux repository](https://github.com/lumen-oss/lux)
provides a flake with packages and Nix helpers for building Lux projects.

## Install from nixpkgs

Install `lux-cli` and a `lux-lua` package for your Lua version:

```nix title="configuration.nix"
environment.systemPackages = with pkgs; [
  lux-cli
  lua5_4
  lux-lua54
];
```

The available `lux-lua` packages are `lux-lua51`, `lux-lua52`, `lux-lua53`,
`lux-lua54`, `lux-lua55`, and `lux-luajit`.

`lux-lua` provides `require('lux').loader()`. Add `pkg-config` to your build
dependencies if you compile C rocks that use `pkg-config` to find Lua or `lux-lua`:

```nix
buildInputs = [ pkgs.pkg-config pkgs.lua5_4 pkgs.lux-lua54 ];
```

## Use the flake

Run the latest release directly:

```sh
nix run github:lumen-oss/lux -- --version
nix develop github:lumen-oss/lux#lua54
```

The flake exposes these packages:

- `lux-cli`
- `lux-lsp`
- `lux-lua51`, `lux-lua52`, `lux-lua53`, `lux-lua54`, `lux-lua55`, `lux-luajit`

It also exposes dev shells named `lua51`, `lua52`, `lua53`, `lua54`, `lua55`, and
`luajit`, plus an `overlays.default` overlay.

A project flake can import the overlay:

```nix title="flake.nix"
{
  inputs = {
    nixpkgs.url = "github:NixOS/nixpkgs/nixos-unstable";
    lux.url = "github:lumen-oss/lux";
  };

  outputs = { self, nixpkgs, lux }:
    let
      system = "x86_64-linux";
      pkgs = import nixpkgs {
        inherit system;
        overlays = [ lux.overlays.default ];
      };
    in {
      devShells.${system}.default = pkgs.mkShell {
        buildInputs = [
          pkgs.lux-cli
          pkgs.lua5_4
          pkgs.lux-lua54
          pkgs.pkg-config
        ];
      };
    };
}
```

## Build a Lux package

The overlay provides `buildLuxPackage`. It builds a project with a `lux.toml` and
installs it into a Lux tree at `$out/share/lux`:

```nix
pkgs.buildLuxPackage {
  lua = pkgs.lua5_4;
} {
  pname = "my-package";
  version = "1.0.0";

  src = ./.;

  luxHash = pkgs.lib.fakeHash;

  meta = {
    description = "My Lua package";
    license = pkgs.lib.licenses.mit;
  };
}
```

Set `luxHash` to `pkgs.lib.fakeHash`, build once, and copy the real hash from the error
message. The hash covers the vendored dependencies.

If your project commits `lux.lock`, import it instead:

```nix
luxDeps = pkgs.importLuxLock {
  lockFile = ./lux.lock;
};
```

`buildLuxPackage` also accepts:

- `luxRoot`: a subdirectory of `src` that contains `lux.toml`.
- `buildAndTestSubdir`: a subdirectory in which to build and run tests.
- `nvim`: build with the Neovim layout.
- `rustSupport`: enable the `rust-mlua` build backend.

`buildLuxApplication` wraps `buildLuxPackage` and creates an executable from the
project's `[run]` table:

```nix
pkgs.buildLuxApplication {
  lua = pkgs.lua5_4;
} {
  pname = "my-app";
  version = "1.0.0";
  src = ./.;
  luxHash = pkgs.lib.fakeHash;
}
```

For an existing rockspec, use `buildLuxRockspec`. It takes the same dependency
arguments and a `knownRockspec` if the rockspec is not in the source archive.

## Build a Neovim plugin

Use `toLuxNeovimPlugin` to expose a package as a Neovim plugin:

```nix
let
  plugin = pkgs.buildLuxPackage {
    lua = pkgs.luajit;
  } {
    pname = "my-plugin.nvim";
    version = "1.0.0";
    src = ./.;
    luxHash = pkgs.lib.fakeHash;
  };
in
pkgs.toLuxNeovimPlugin plugin
```

Add the result to `neovim.override { plugins = [ ... ]; }` or `vimPlugins`. The overlay's
Lua and Neovim overrides activate the Lux loader for packages built this way.

## Build offline

`buildLuxPackage` builds without network access, so it needs the dependencies ahead of
time. Pass one of `luxHash`, `luxDeps`, `luxLock`, or `luxVendorDir`.

To create a vendor directory with the CLI:

```sh
lx vendor vendor/
```

Then pass it to the Nix build:

```nix
luxVendorDir = ./vendor;
```

You can also use the directory with Lux directly:

```sh
lx --vendor-dir vendor/ build
```

See [How to vendor dependencies for offline builds](/guides/vendoring) for the vendor
directory layout.

:::warning
The Nix helper functions are unstable. Their arguments and output layout may change
between Lux releases.
:::
