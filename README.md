# Tinkerer CLI

The command-line client for [Tinkerer Analytics](https://analytics.tinkererlabs.co), currently in closed beta.

It manages your sites over the same account and permissions as the web panel: list and edit sites, issue site tokens, read the audit log, and fetch generated client specs. It is built for terminals and for AI agents: non-interactive, `--json` on every command, stable exit codes, and a machine-readable contract via `tinkerer schema`.

This repository hosts the official beta builds. The product itself is developed privately during the beta.

## Download

Go to [Releases](https://github.com/tinkererlabs/tinkerer-cli/releases) and pick the file for your computer:

- macOS, Apple silicon: `tinkerer-cli_<version>_darwin_arm64.tar.gz`
- macOS, Intel: `tinkerer-cli_<version>_darwin_amd64.tar.gz`
- Linux: `tinkerer-cli_<version>_linux_amd64.tar.gz` (or `linux_arm64`)
- Windows: `tinkerer-cli_<version>_windows_amd64.zip` (or `windows_arm64`)

A `SHA256SUMS` file is published with every release if you want to verify your download.

## Install

macOS and Linux:

```sh
tar -xzf tinkerer-cli_<version>_<os>_<arch>.tar.gz
mkdir -p ~/.local/bin
mv tinkerer ~/.local/bin/
```

Make sure `~/.local/bin` is on your `PATH`. The beta builds are unsigned: on macOS, if Gatekeeper objects the first time, right-click the file and choose Open, or run `xattr -d com.apple.quarantine ~/.local/bin/tinkerer`. On Windows, unzip and put `tinkerer.exe` in a folder on your `PATH`; SmartScreen may ask you to confirm the first run.

Check it works:

```sh
tinkerer version
tinkerer help
```

## Connect it to your account

1. Sign in to the [panel](https://panel.tinkererlabs.co) and open **CLI access**.
2. Issue a credential. It is shown once: copy it then.
3. Set it in your shell:

```sh
export TINKERER_API_TOKEN="tac_..."   # macOS and Linux
```

```powershell
$env:TINKERER_API_TOKEN = "tac_..."   # Windows PowerShell
```

4. Try it:

```sh
tinkerer sites list
```

A credential gives the CLI the same access to your account as the panel. Treat it like a password, and revoke it from the same **CLI access** page if it ever leaks. New credentials can only be issued from that signed-in page, never from the CLI itself.

## Support

Beta support: support@tinkererlabs.co
