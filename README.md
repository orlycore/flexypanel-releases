# Flexypanel releases

This repository contains the signed releases of [Flexypanel](https://github.com/orlycore/flexypanel). Flexypanel is a web hosting control panel for one administrator. Each site runs in its own Podman containers behind nginx on the host.

## Install

On a new AlmaLinux 10 (x86_64) server, run this command as root:

```sh
curl -fsSL https://github.com/orlycore/flexypanel-releases/releases/latest/download/install.sh | sudo bash
```

Put the options after `-s --`. For example, to set the hostname of the panel:

```sh
curl -fsSL https://github.com/orlycore/flexypanel-releases/releases/latest/download/install.sh | sudo bash -s -- --hostname panel.example.com
```

These commands install the newest release that passed the full test (marked "Latest"). Newer pre-releases are under Releases. To install a specific version, download the installer of that tag and give the same version:

```sh
curl -fsSL https://github.com/orlycore/flexypanel-releases/releases/download/vX.Y.Z/install.sh | sudo bash -s -- --version X.Y.Z
```

## Update

Run `flexypanelctl self-update`, or click the Update button in the panel.

- The panel checks each update.
- It makes a backup of the panel database and the configuration first.
- If an update fails, the panel rolls it back automatically.
- The sites continue to run.
- The update channel is `stable` (tested releases, the default) or `beta` (also pre-releases).

## Contents of a release

- `flexypanel_<version>_linux_amd64.tar.gz`: the agent, the CLI and the panel, the systemd units, the version list and the installer (x86_64 only).
- `manifest.json`: the version, its channel, the commit and the SHA-256 of each bundle.
- `manifest.json.sig`: the Ed25519 signature of the manifest.
- `install.sh`: the installer. It downloads a release, checks the signature with the key below, checks the bundle against the manifest, and then installs it.

The release key:

```
-----BEGIN PUBLIC KEY-----
MCowBQYDK2VwAyEA8uTKypJvX+l7XZHMz7Y78zf7NamR/ovpUeSsGcQLI1Q=
-----END PUBLIC KEY-----
```

To check a release manually:

```sh
openssl pkeyutl -verify -pubin -inkey release.pub -rawin -in manifest.json -sigfile manifest.json.sig
sha256sum flexypanel_*_linux_amd64.tar.gz
```

Compare the output of `sha256sum` with `manifest.json`.

The tags `vX.Y.Z-alpha.N` and `vX.Y.Z-beta.N` are pre-releases (the beta channel). After a full test, they become final releases (the stable channel). Each `vX.Y.Z` tag is a final release.
