# Installation

You need [Claude Code](https://claude.com/claude-code). The installer sets up everything else:

- uv and Python 3.12,
- claude-swap (`cswap`),
- the `tagteam` command,
- the Claude Code plugin,
- the editor extension, for every VS Code (`code`), VSCodium (`codium`) or Cursor (`cursor`) it finds on PATH.

## One-line install (recommended)

The one-liner downloads the latest release, checks it against the release's `SHA256SUMS.txt`, then runs the installer.

macOS and Linux:

```bash
curl -fsSL https://github.com/n1th1n-19/tag-team/releases/latest/download/get.sh | bash
```

Windows (PowerShell):

```powershell
irm https://github.com/n1th1n-19/tag-team/releases/latest/download/get.ps1 | iex
```

### Install a specific version

Set `TAGTEAM_VERSION` before running the one-liner:

```bash
curl -fsSL https://github.com/n1th1n-19/tag-team/releases/latest/download/get.sh | TAGTEAM_VERSION=v0.4.6 bash
```

```powershell
$env:TAGTEAM_VERSION="v0.4.6"; irm https://github.com/n1th1n-19/tag-team/releases/latest/download/get.ps1 | iex
```

### Read before you run

Download `get.sh` or `get.ps1` from the [latest release](https://github.com/n1th1n-19/Tag-Team/releases/latest), read it, then run it.

### Verify that a file was built by this repo

`SHA256SUMS.txt` catches a broken or swapped download, but it lives in the same release. To check that a file was built by this repo's GitHub Actions and not uploaded by hand, use [GitHub CLI](https://cli.github.com) 2.49 or newer (releases from v0.2.2 on):

```bash
gh release download -R n1th1n-19/Tag-Team -p get.sh
gh attestation verify get.sh -R n1th1n-19/Tag-Team && bash get.sh
```

## Install from a zip

| System | Download | Install |
|---|---|---|
| macOS | [tag-team-macos.zip](https://github.com/n1th1n-19/tag-team/releases/latest/download/tag-team-macos.zip) | unzip, then `./install/install.sh` |
| Linux | [tag-team-linux.zip](https://github.com/n1th1n-19/tag-team/releases/latest/download/tag-team-linux.zip) | unzip, then `./install/install.sh` |
| Windows | [tag-team-windows.zip](https://github.com/n1th1n-19/tag-team/releases/latest/download/tag-team-windows.zip) | unzip, then `powershell -ExecutionPolicy Bypass -File install\install.ps1` |

Each zip contains an `INSTALL.txt` with the same instructions.

## Install from source

```bash
git clone https://github.com/n1th1n-19/tag-team && cd tag-team && ./install/install.sh
```

On macOS and Linux the installer builds the editor extension with `npx` if no `dist/tag-team.vsix` exists yet and Node.js is installed. On Windows the extension is only installed when `dist\tag-team.vsix` is already there; build it first with `python scripts/package.py` (see [Contributing](Contributing)).

## Claude Code plugin only

At a Claude Code prompt:

```
/plugin install tag-team --marketplace n1th1n-19/tag-team
```

The plugin runs the `tagteam` command, so `tagteam` must also be installed. See [Claude Code Plugin](Claude-Code-Plugin).

## Editor extension only

Download [tag-team.vsix](https://github.com/n1th1n-19/tag-team/releases/latest/download/tag-team.vsix) and install it with **Extensions: Install from VSIX...** in VS Code, VSCodium or Cursor. It needs `tagteam` installed. See [Editor Extension](Editor-Extension).

## What the installer does

1. If uv is missing, downloads a pinned uv release (0.12.13) for your OS and CPU and checks it against its SHA-256 before running anything. On a mismatch it stops and installs nothing. Pinned builds exist for macOS and Linux (x86_64 and aarch64, glibc and musl) and Windows (AMD64 and ARM64). On anything else, install uv yourself from https://docs.astral.sh/uv/ and run the installer again.
2. Removes swap-me, the old name of this project, if it is installed.
3. Copies the app to `~/.tag-team/app` (or `$TAGTEAM_HOME/app`), so deleting the downloaded folder doesn't break the plugin.
4. Installs claude-swap and `tagteam` with `uv tool install`, using Python 3.12, and runs `uv tool update-shell`.
5. If the `claude` command is found, adds the plugin marketplace from the app folder and installs the `tag-team` plugin.
6. Installs the editor extension into each editor it finds.
7. Runs `tagteam cleanup` (see [Updates](Updates)).

Every step shows a progress bar with the overall percentage. The download step fills by bytes received.

If Claude Code is not found, the installer prints the commands to add the plugin later:

```bash
claude plugin marketplace add "$HOME/.tag-team/app" && claude plugin install tag-team@tag-team
```

At the end it prints a short summary of commands. Open a new terminal if `tagteam` is not found: the installer puts it in `~/.local/bin`, which a shell opened before the install may not have on PATH.

## Coming from swap-me

The installer removes swap-me (command, plugin, extension and background service). Your history in `~/.swap-me` moves to `~/.tag-team` the first time `tagteam` runs. The `swapme` command still works for this version and points you to `tagteam`.

## Uninstall

macOS and Linux:

```bash
curl -fsSL https://github.com/n1th1n-19/tag-team/releases/latest/download/get.sh | bash -s -- --uninstall
```

or, from an unpacked zip or clone:

```bash
./install/install.sh --uninstall
```

Windows:

```powershell
$env:TAGTEAM_UNINSTALL=1; irm https://github.com/n1th1n-19/tag-team/releases/latest/download/get.ps1 | iex
```

or:

```powershell
powershell -ExecutionPolicy Bypass -File install\install.ps1 -Uninstall
```

Uninstalling removes:

- the corner man and the auto-update job,
- the Claude Code plugin and every cached copy of it,
- the editor extension,
- the `tagteam` command,
- the app folder.

claude-swap (`cswap`) stays installed. Your match history in `~/.tag-team` is kept; delete that folder to remove it too.

## Next

[Getting Started](Getting-Started)
