# Architecture

Tag Team is a Python command (`tagteam`) with three front ends that all call it: the browser ring, the Claude Code plugin and the editor extension. claude-swap does the account switching.

```
             +---------------------+   +---------------------+   +----------------------+
             | Claude Code plugin  |   | Editor extension    |   | Browser ring         |
             | plugin/hooks/       |   | vscode/extension.js |   | tagteam/web/         |
             | register.tsx        |   | + ring webview      |   | index.html           |
             +----------+----------+   +----------+----------+   +----------+-----------+
                        |  runs tagteam ... --json  |                        | HTTP on 127.0.0.1
                        v                           v                        v
             +---------------------------------------------------------------------------+
             | tagteam (Python, stdlib only)                                             |
             |  cli.py     commands            server.py  the ring server (tagteam ring) |
             |  state.py   the snapshot        tokens.py  transcripts, ledger, views     |
             |  accounts.py  all cswap calls   store.py   files in ~/.tag-team           |
             |  updater.py   updates           art.py     mascot PNG and banner          |
             +-------------+-------------------------------------+-----------------------+
                           |                                     |
                           v                                     v
             +--------------------------+          +-------------------------------+
             | claude-swap (cswap)      |          | Claude Code transcripts       |
             | list / switch / auto ... |          | ~/.claude/projects/**/*.jsonl |
             +--------------------------+          +-------------------------------+
```

## The Python package

| Module | Role |
|---|---|
| `tagteam/cli.py` | Command-line parser and commands; the ring card and status line |
| `tagteam/state.py` | Builds the snapshot every surface draws (`tagteam state`) |
| `tagteam/accounts.py` | Every call to claude-swap: list, switch, move, sign, ring names, bench, release, blind tag, corner man service |
| `tagteam/tokens.py` | Scans transcripts, keeps the ledger, builds totals, heatmaps, months, models, projects and match cards; prices the purse |
| `tagteam/store.py` | Files in `~/.tag-team`: config, timeline, logs, atomic owner-only writes, swap-me migration |
| `tagteam/server.py` | The browser ring: serves the page and the `/api/*` endpoints on 127.0.0.1 |
| `tagteam/updater.py` | Release checks, `update`, `cleanup`, auto-update jobs |
| `tagteam/art.py` | The mascot as PNG and as a terminal banner, from `web/mascot.js` |
| `tagteam/rules.py` | The glossary text |
| `tagteam/web/` | The ring page (one HTML file), `mascot.js` and the pixel fonts |

The package uses only the Python standard library. claude-swap is its one dependency.

## The snapshot

`tagteam state` prints one JSON snapshot (with a `schemaVersion`) that contains the roster with usage, the active partner, the best candidate, live sessions, token views, alerts, the pre-match checklist, the glossary, the mascot and blind-tag state. It is the contract between the Python side and both UIs. Its TypeScript types are in `plugin/types/index.d.ts`.

## Talking to claude-swap

All account changes go through claude-swap's CLI so its locks and token handling apply. Tag Team uses its JSON interface (`cswap list --json`, `cswap switch --json`, `cswap auto --once --json`, `cswap config list --json`) and its plain commands (`add`, `add-token`, `alias`, `enable`, `disable`, `remove`, `move`, `config set`). Tokens are passed on stdin.

## The front ends

- **Browser ring**: `tagteam ring` starts `server.py`, which serves `index.html` with the fonts and mascot inlined. Buttons POST to `/api/switch`, `/api/account`, `/api/auto` and `/api/config`.
- **Editor extension**: shows the same page in a webview. Instead of HTTP, it maps each `/api/*` call to a `tagteam ... --json` command.
- **Claude Code plugin**: `register.tsx` registers the slash commands, refreshes the snapshot on a timer, draws the ring pane, the TAG ME band and the status message, and runs `tagteam` for every action. The `commands/` folder has the fallback commands and `skills/` the `wrestling-tag-team` skill.

## Artwork

The mascot was drawn in Figma; `tagteam/web/mascot.js` is the export (one character per pixel) and the only copy the code uses. The ring page, the editor extension icon, the terminal banner and the plugin all read it. The fonts, Press Start 2P and VT323, are bundled under the SIL Open Font License so the ring works offline.

## Repository layout

```
tagteam/           Python package: scanner, ledger, cswap wrapper, CLI, art, the ring server
tagteam/web/       the ring (one HTML file), mascot.js, pixel fonts
plugin/            Claude Code plugin: ring pane, TAG ME band, status line, commands, skill
vscode/            VS Code / VSCodium extension
install/           installers (install.sh, install.ps1) and one-line bootstraps (get.sh, get.ps1)
scripts/package.py builds tag-team.vsix, the three release zips and SHA256SUMS.txt
.github/workflows/ release.yml: tests, build, real install/uninstall on 3 OSes, attest, publish
docs/              the download page
tests/             Python tests; plugin/tests: plugin tests
```
