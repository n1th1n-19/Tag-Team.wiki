# Configuration

Tag Team keeps its own files in `~/.tag-team` (`%USERPROFILE%\.tag-team` on Windows). Set `TAGTEAM_HOME` to use another folder.

## config.json

`~/.tag-team/config.json` holds Tag Team's settings. Use the commands below to change them; only `pricing` has no command.

| Key | Default | Set with | Meaning |
|---|---|---|---|
| `threshold` | `90` | `tagteam tag-out-point N` | The tag-out point: % used that raises TAG ME |
| `auto.enabled` | `false` | `tagteam blind-tag on\|off` | Blind tag on or off |
| `auto.mode` | `session` | `tagteam corner-man install\|uninstall` | `session` (blind tag while Claude Code or the ring is open) or `always` (corner man installed) |
| `pricing` | `{}` | edit the file | Your own model prices for the purse |
| `updateCheck` | `false` | `tagteam update --notify on\|off` | Daily check for a new release |

### Pricing

`pricing` maps a model-name prefix to `[input $ per million tokens, output $ per million tokens, cache-read multiplier]`. The longest matching prefix wins, and your entries override the built-in ones. Example:

```json
{
  "pricing": {
    "claude-opus-4": [5.0, 25.0, 0.1]
  }
}
```

Cache writes are priced from the input price (1.25 times for the 5-minute cache, 2 times for the 1-hour cache).

## Blind-tag settings

Blind-tag settings live in claude-swap, as its `autoswitch.*` settings. Set them with `tagteam blind-tag set KEY VALUE`. See [Blind Tag and Corner Man](Blind-Tag-and-Corner-Man#settings).

## Files in ~/.tag-team

| File | Contents |
|---|---|
| `config.json` | Settings (above) |
| `ledger.json` | Daily token totals by partner and model; survives Claude Code's transcript cleanup |
| `timeline.jsonl` | Who was in the ring when |
| `trunks.json` | Each account's trunk color |
| `auto.jsonl` | Blind-tag log |
| `update.jsonl` | Update log |
| `cache/scan.json` | Transcript scan cache, so only new lines are read |
| `cache/update-check.json` | Last release check (when notices are on) |
| `app/` | The installed copy of Tag Team (created by the installer) |

Files are written owner-only (0600).

## Environment variables

| Variable | Used by | Meaning |
|---|---|---|
| `TAGTEAM_HOME` | `tagteam`, installers | Folder for Tag Team's files instead of `~/.tag-team` |
| `SWAPME_HOME` | `tagteam` | Old name of `TAGTEAM_HOME`, still read |
| `TAGTEAM_CSWAP` | `tagteam` | Path to the `cswap` executable |
| `SWAPME_CSWAP` | `tagteam` | Old name of `TAGTEAM_CSWAP`, still read |
| `CLAUDE_CONFIG_DIR` | `tagteam`, installers | Claude Code's config folder; Tag Team reads transcripts and plugin copies from it |
| `NO_COLOR` | `tagteam` | Turn off colors in terminal output |
| `TAGTEAM_VERSION` | `get.sh`, `get.ps1` | Install this release tag (for example `v0.4.6`) instead of the latest |
| `TAGTEAM_BASE_URL` | `get.sh`, `get.ps1` | Download from this URL instead of GitHub releases (used by CI) |
| `TAGTEAM_UNINSTALL` | `get.ps1` | Set to `1` to uninstall |

If claude-swap can't be imported, Tag Team looks for claude-swap's data in `$XDG_DATA_HOME/claude-swap` (or `~/.local/share/claude-swap`) on Linux and `~/.claude-swap-backup` elsewhere.

## Plugin and extension settings

- Claude Code plugin: `tagteamPath` and `refreshSeconds` in `/config`. See [Claude Code Plugin](Claude-Code-Plugin#plugin-settings).
- Editor extension: `tagTeam.tagteamPath` and `tagTeam.refreshSeconds`. See [Editor Extension](Editor-Extension#settings).

## Status line

To use Tag Team as Claude Code's status line, add this to `~/.claude/settings.json`:

```json
"statusLine": {"type": "command", "command": "tagteam statusline"}
```
