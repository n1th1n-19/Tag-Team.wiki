# Releasing

Releases are cut by the maintainer.

## Steps

1. Bump the version in all four places:
   - `pyproject.toml`
   - `tagteam/__init__.py`
   - `plugin/.claude-plugin/plugin.json`
   - `vscode/package.json`
2. Push a tag such as `v0.4.7`.

## What CI does

The `release` workflow (`.github/workflows/release.yml`) runs on pull requests, on manual dispatch, and on tags that start with `v`.

| Job | What it does |
|---|---|
| `test` | On Ubuntu, macOS and Windows: runs `tests/test_tagteam.py`, installs the package with `uv tool install` and runs `tagteam --version` |
| `build` | Runs `python3 scripts/package.py` with Node 20 and uploads `dist/` |
| `install` | On Ubuntu, macOS and Windows (PowerShell 5.1): serves the built `dist/` locally, runs the one-liner against it with no uv preinstalled, runs `tagteam --version`, uninstalls, and checks that `tagteam` and `~/.tag-team/app` are gone |
| `release` | Only for `v*` tags, after `test` and `install` pass: attests the zips, the vsix, `get.sh` and `get.ps1`, then publishes a GitHub release named "Tag Team Wrestling vX" with generated notes |

The release contains:

- `tag-team-macos.zip`, `tag-team-linux.zip`, `tag-team-windows.zip`
- `tag-team.vsix`
- `get.sh`, `get.ps1`
- `SHA256SUMS.txt`

If any step fails, nothing is published. The files are built once and the same tested build is what gets published.

## Checking a release

```bash
gh release download -R n1th1n-19/Tag-Team -p get.sh
gh attestation verify get.sh -R n1th1n-19/Tag-Team
```

Needs GitHub CLI 2.49 or newer. Attestations exist for releases from v0.2.2 on.
