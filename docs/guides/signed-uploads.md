---
id: signed-uploads
title: How to publish signed uploads
---

Lux can sign the rockspec it uploads. The signature lets users check that the rockspec
came from the holder of your GPG key and was not changed after signing.

## What gets signed

`lx upload` signs the rockspec content with a detached, armored OpenPGP signature. The
signature is uploaded as `rockspec_sig` alongside the rockspec.

Lux does not sign binary rocks or source archives. The signature covers the rockspec
only. This means it protects the build recipe, not the source code that the recipe
downloads.

## Prepare a key

Use a GPG key that you control and that has a secret key available to the GPG agent:

```sh
gpg --list-secret-keys
```

Lux uses the default key from your GPG configuration. To choose a different key, set
`default-key` in `gpg.conf`:

```text
default-key <KEY_ID>
```

Make sure the GPG agent is running:

```sh
gpgconf --launch gpg-agent
```

## Upload with a signature

Run the normal upload command:

```sh
LUX_API_KEY=your-key lx upload
```

On a build with GPG support, this signs the rockspec with OpenPGP by default.

Select another protocol with `--sign-protocol`:

```sh
lx upload --sign-protocol openpgp
```

The available values are `none`, `assuan`, `cms`, `default`, `g13`, `gpgconf`,
`openpgp`, `spawn`, and `uiserver`. Most users want `openpgp`, which is the default.
Use `none` to skip signing:

```sh
lx upload --sign-protocol none
```

:::note
Signing is only available when Lux is built with the `gpgme` feature. Some builds,
including the Windows build, disable it. In those builds the only protocol is `none`.
:::

## Upload from CI

Import the signing key into an isolated GPG home, start the agent, and run the upload:

```sh
export GNUPGHOME="$PWD/.gnupg"
mkdir -p "$GNUPGHOME"
chmod 700 "$GNUPGHOME"
gpg --batch --import signing-key.asc
gpgconf --launch gpg-agent

LUX_API_KEY="$LUX_API_KEY" lx upload --sign-protocol openpgp
```

Store the private key as a CI secret and write it to a temporary file only for the
import. Do not commit it. If the key has a passphrase, configure the agent or use a
CI-specific key without one.

## Publish the public key

Lux uploads the signature but not your public key. Publish the key where users can find
it:

```sh
gpg --armor --export you@example.com > maintainer.asc
```

Add `maintainer.asc` to the release or project page, or publish the key to a keyserver.
Users can then verify a downloaded rockspec and signature:

```sh
gpg --verify foo-1.0.0-1.rockspec.sig foo-1.0.0-1.rockspec
```

The signature file name on the server is `project.rockspec.sig`. Use the name of the
signature file you downloaded if it differs.

## Specrevs and signatures

If a rockspec with the same version already exists, Lux compares the content. Different
content is published under the next available specrev, and the new rockspec is signed
again. Identical content is rejected. There is no force-upload path.

This means a signature always belongs to one exact rockspec revision. Do not reuse a
signature after editing the rockspec.

:::warning
Signing does not prove that the source archive is safe. It proves that the rockspec was
signed by your key. Review and pin your dependencies separately.
:::
