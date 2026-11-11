# Privacy and Security

## What Tag Team reads

| What | Where | Why |
|---|---|---|
| Claude Code transcripts | `~/.claude/projects/**/*.jsonl`, `$CLAUDE_CONFIG_DIR/projects`, and claude-swap's session profiles | Token usage, session titles and project folder names for the match history |
| Current login | `oauthAccount` in Claude Code's `.claude.json` | The email and organization of the account in the ring |
| Account list and usage | claude-swap (`cswap list --json`) | The roster, life bars and login expiry |
| Running Claude Code processes | claude-swap's process detection | Matches in progress and LIVE match cards |

## What Tag Team stores

Everything stays on your machine, in `~/.tag-team`. See [Configuration](Configuration#files-in-tag-team) for the list of files. Files are written owner-only (0600).

Login tokens are stored by claude-swap, not by Tag Team.

## Network

- Tag Team's only network call is to GitHub's releases API, and only when you run `tagteam update`, turn on auto-update, or turn on release notices (`tagteam update --notify on`, once a day). It sends nothing about you or your usage.
- Downloads must use HTTPS.
- claude-swap calls Anthropic's usage endpoint as it always does.

## Security measures

- **Contracts (tokens)** go to claude-swap on stdin, never on a command line.
- **The browser ring** listens on 127.0.0.1 only. Every API call needs a random per-run token, carried in the URL fragment (never sent as part of a URL), plus a localhost Host header. The page is served with a strict Content Security Policy.
- **The ring's token never appears on the browser's command line**: Tag Team opens a private temporary file that redirects to the tokened URL, and deletes it after 30 seconds.
- **Programs are run by absolute path** from PATH, never from the current folder, so a `cswap.bat` or `tagteam.exe` planted in a project can't be picked up.
- **The editor extension** only takes the `tagteam` path from your user settings, not from a workspace.
- **Downloads are checked before anything runs**: the one-liners check the release zip against `SHA256SUMS.txt`, the installers check uv against pinned SHA-256 hashes, and every release file carries a GitHub build attestation (`gh attestation verify`).
- **Each release** is built once in CI, installed and uninstalled for real on macOS, Linux and Windows, and only that tested build is published.

## Sharing output safely

`tagteam state` and `cswap list` output contain emails, organization names and account UUIDs. Leave them out of issues and screenshots.

## Reporting a vulnerability

Don't open a public issue. Report it privately through [GitHub's private vulnerability reporting](https://github.com/n1th1n-19/Tag-Team/security/advisories/new). Include what you found, how to reproduce it, and what an attacker could do with it. You'll get a reply within a week. Fixes ship as a new release, and the advisory is published once people can update.

Only the latest release gets fixes.

In scope:

- the `tagteam` CLI and the local ring server (`tagteam ring`),
- the Claude Code plugin and the VS Code / VSCodium extension,
- the installers (`install.sh`, `install.ps1`, `get.sh`, `get.ps1`) and the release pipeline.

Bugs in claude-swap itself belong upstream at [realiti4/claude-swap](https://github.com/realiti4/claude-swap).
