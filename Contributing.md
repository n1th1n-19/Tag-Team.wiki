# Contributing

Bug reports, fixes, new features and better pixel art are welcome. By taking part you agree to the [Code of Conduct](https://github.com/n1th1n-19/Tag-Team/blob/master/CODE_OF_CONDUCT.md). Security problems go to [private reporting](https://github.com/n1th1n-19/Tag-Team/security/advisories/new), not issues.

## Before you start

- **Bugs**: open an issue with your OS, `tagteam --version`, `cswap --version`, what you ran and what happened. Leave out emails, org names, account UUIDs and tokens.
- **Features**: open an issue first so the shape is agreed before you build it.
- **Small fixes** (typos, docs, an obvious bug): send the PR.

## Set up

You need [uv](https://docs.astral.sh/uv/), [Claude Code](https://claude.com/claude-code), and Node.js 20 if you're building the editor extension.

```bash
git clone https://github.com/n1th1n-19/Tag-Team && cd Tag-Team
uv run --python 3.12 --with claude-swap python tests/test_tagteam.py   # Python tests
claude plugin validate plugin && claude plugin test plugin             # plugin checks
claude --plugin-dir plugin                                             # Claude Code with your working copy
uv run --python 3.12 --with claude-swap python -m tagteam ring        # the ring in your browser
python scripts/package.py                                              # zips + tag-team.vsix (needs Node)
```

To try the editor extension, install `dist/tag-team.vsix` with **Extensions: Install from VSIX...**.

## Building

`python scripts/package.py` writes to `dist/`:

- `tag-team.vsix` (skipped if `npx` isn't found; built with `@vscode/vsce`),
- `tag-team-macos.zip`, `tag-team-linux.zip`, `tag-team-windows.zip`,
- copies of `get.sh` and `get.ps1`,
- `SHA256SUMS.txt` for all of them.

It also refreshes the download page's assets in `docs/assets`.

## Where things live

| Change | Files |
|---|---|
| Token counting, ledger, history | `tagteam/tokens.py`, `tagteam/store.py` |
| Switching, roster, blind tag, corner man | `tagteam/accounts.py` (all calls to claude-swap go through here) |
| Terminal commands | `tagteam/cli.py` |
| The ring page | `tagteam/web/index.html`, served by `tagteam/server.py` |
| Claude Code plugin | `plugin/hooks/register.tsx`, `plugin/commands/`, `plugin/skills/` |
| Editor extension | `vscode/extension.js`, `vscode/package.json` |
| Installers | `install/` |
| Releases | `scripts/package.py`, `.github/workflows/release.yml` |

The snapshot from `tagteam state` is the contract between the Python side and both UIs. If you change its shape, update `plugin/types/index.d.ts` and the extension too. See [Architecture](Architecture).

## House rules

- **Stdlib only** in the `tagteam` package. claude-swap is the one dependency.
- **Comments**: one line, and only where the code can't say it itself.
- **Wrestling words, not trademarks.** Use the generic vocabulary in `tagteam/rules.py`. No promotion, show or wrestler names, and no lookalike logos.
- **Pixel art comes from Figma.** `tagteam/web/mascot.js` is an export; don't hand-edit the frames.
- **No personal data** in tests, fixtures or screenshots: no real emails, org names, UUIDs or tokens.
- **Security**: tokens go to claude-swap on stdin, never in argv. Programs run by absolute path, never from the current folder. The ring server stays on 127.0.0.1 behind its token. Add a test when you touch any of it.
- **Cross-platform**: anything touching paths, processes or services must work on macOS, Linux and Windows.

## Changing the mascot

Edit it in Figma ([Tag Team Wrestling: mascot](https://www.figma.com/design/R7exq8p1eMzkr0end2nxf1), page *Mascot v2*). Every pixel is a 1x1 rectangle on a 32x32 grid. The frames are `mascot/icon`, `mascot/slap-1..4` (the tag animation), `mascot/red` and `mascot/blue` (portraits), `ring` and `belt`. Re-run the export, a read-only script that walks each frame's rectangles and returns `{palette, frames}`, and paste the result into `tagteam/web/mascot.js`.

## Pull requests

1. Branch from `master` and keep the PR to one change.
2. Add or update a test for any behavior change (`tests/test_tagteam.py` or `plugin/tests/`).
3. Use [Conventional Commits](https://www.conventionalcommits.org) titles: `fix:`, `feat:`, `docs:`, `ci:`, `test:`, `chore:`.
4. Update the README if a command, setting or install step changes.

`master` is protected. A PR merges once all 7 checks pass: tests and a real install-and-uninstall on macOS, Linux and Windows, plus the build. PRs are squash-merged.
