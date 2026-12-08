---
id: wally-packages
title: How to consume Wally packages
---

[Wally](https://wally.run) is a package manager for Luau and Roblox. Lux can read Wally
registries and resolve Wally packages alongside LuaRocks packages.

## Declare a Wally dependency

Add a named dependency table to `lux.toml` and use the `wally` key:

```toml title="lux.toml"
[dependencies.roact]
wally = "jsdotperf/roact@^1.4.0"
```

The table name is the name your project uses:

```toml title="lux.toml"
[dependencies.my-roact]
wally = "jsdotperf/roact@^1.4.0"
```

The Wally requirement has the form `SCOPE/NAME@VERSION`. A bare version is treated as
a caret requirement, so `1.4.0` becomes `^1.4.0`.

:::warning
Do not combine `wally` with `version`, `git`, `rev`, or `path` in the same dependency.
The fields describe different sources, and Lux rejects the combination.
:::

`lx add` does not have Wally-specific syntax. Add the dependency to `lux.toml` by hand,
then run `lx build` or `lx sync`.

## Install and build

Wally dependencies are resolved like any other dependency:

```sh
lx build
```

Lux downloads the Wally package, converts its manifest into a rockspec, and installs it
into the workspace tree. Transitive Wally dependencies are converted too.

Wally packages target Luau and Roblox. Use a Luau project and the Rojo layout when the
packages need to be exposed to Roblox tooling:

```toml title="lux.toml"
lua = "luau"
```

See [How to use Luau with Lux](/guides/luau) and
[How to use Lux packages in a Roblox project](/guides/rojo).

## Use a custom registry

Lux reads the official [Wally index](https://github.com/UpliftGames/wally-index) by
default. Add more registries in your global config or in `.lux/config.toml`:

```toml title=".lux/config.toml"
extra_wally_registries = [
    "https://github.com/my-org/my-wally-index",
]
```

Each entry must be a Git URL for a Wally registry index. Lux appends custom registries
before the official index and caches them under the Lux cache directory.

If a package cannot be found, check the registry URL and make sure the registry is
listed in `extra_wally_registries`. Lux's error message includes the same hint.

## Limitations

- Wally support is aimed at Luau and Roblox packages. Lua packages should use
  luarocks.org dependencies.
- Wally registries are Git indexes. Lux does not read a local Wally lockfile.
- A Wally package name does not need to match its dependency table name. The table name
  is the alias used by your project.
