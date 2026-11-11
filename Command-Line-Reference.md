# Command Line Reference

```
tagteam [--version] [COMMAND] [options]
```

With no command, `tagteam` prints the ring card. Every command accepts `--json` for machine-readable output. `tagteam --version` prints the version.

## Summary

| Command | What it does |
|---|---|
| `ring-card` | The report: who's in the ring, roster, match history (the default) |
| `tag-in` | Tag a partner into the ring |
| `tag-out` | Hot tag, or `--next` for the next in line |
| `move` | Move a partner to another spot in the lineup |
| `roster` | List your partners and their stamina |
| `sign` | Sign a partner |
| `ring-name` | Give a partner a ring name, or clear it |
| `bench` / `unbench` | Leave a partner out of blind tags, or put them back |
| `release` | Remove a partner from the roster |
| `blind-tag` | Automatic tagging |
| `corner-man` | Keep blind-tagging with Claude Code closed |
| `ring` | Open the ring in your browser |
| `rules` | The glossary |
| `export` | Export the match history |
| `tag-out-point` | Show or set the % used that raises TAG ME |
| `state` | Everything as JSON (what the ring draws) |
| `statusline` | One line for Claude Code's statusLine setting |
| `record` | Note who's in the ring (hook helper) |
| `update` | Install the newest release |
| `cleanup` | Remove old plugin copies and leftover downloads |
| `auto-update` | Weekly automatic updates |

## Commands

### ring-card

```
tagteam ring-card [--account ACCOUNT]
```

`--account` shows one partner's numbers and history by partner number (default `all`).

### tag-in

```
tagteam tag-in [PARTNER]
```

`PARTNER` is a number, ring name, email, `best` or `next`. Default: `best`.

### tag-out

```
tagteam tag-out [--next]
```

Hot tag to the partner with the most stamina left. `--next` tags the next partner in line instead, skipping anyone at their limit.

### move

```
tagteam move PARTNER SLOT
```

`PARTNER` is a number, ring name or email. Moving onto an occupied spot swaps the two. Match history follows each partner.

### roster

```
tagteam roster
```

### sign

```
tagteam sign [--ring-name NAME] [--slot N] [--contract] [--email EMAIL]
```

| Option | Meaning |
|---|---|
| `--ring-name NAME` | Ring name for the partner |
| `--slot N` | Partner number to use |
| `--contract` | Sign by contract: a setup-token or API key read from stdin (hidden prompt on a terminal) |
| `--email EMAIL` | With `--contract`: a label email |

### ring-name

```
tagteam ring-name PARTNER [NAME]
```

Without `NAME`, the ring name is cleared.

### bench, unbench

```
tagteam bench PARTNER
tagteam unbench PARTNER
```

### release

```
tagteam release PARTNER [--yes]
```

Asks for confirmation unless `--yes` (or `--json`) is given.

### blind-tag

```
tagteam blind-tag [on|off|status|preview|once|set] [KEY] [VALUE]
```

| Action | What it does |
|---|---|
| `status` (default) | Settings, corner man state and the last 10 blind tags |
| `on` | Turn blind tag on |
| `off` | Turn blind tag off (and remove the corner man) |
| `preview` | Dry run: what would the corner do? |
| `once` | Run one check now |
| `set KEY VALUE` | Change a setting: `threshold`, `cooldownSeconds`, `hysteresisPct`, `strategy`, `includeApiKeyAccounts`, `model`, `intervalSeconds` |

### corner-man

```
tagteam corner-man install|uninstall|status|run
```

`run` is what the installed service executes. See [Blind Tag and Corner Man](Blind-Tag-and-Corner-Man#corner-man).

### ring

```
tagteam ring [--port N] [--no-open]
```

`--port` defaults to any free port. `--no-open` prints the URL without opening a browser.

### rules

```
tagteam rules
```

### export

```
tagteam export [--csv] [-o FILE]
```

JSON by default; `--csv` for CSV. `-o` / `--output` writes to a file instead of stdout.

### tag-out-point

```
tagteam tag-out-point [PERCENT]
```

Without a number, shows the current value.

### state

```
tagteam state
```

Prints the full snapshot as JSON. It contains emails, organization names and account IDs; don't paste it in public.

### statusline

```
tagteam statusline
```

Reads and ignores the session JSON Claude Code pipes in, and prints one line.

### record

```
tagteam record
```

Notes which partner is in the ring now in the timeline.

### update

```
tagteam update [--check] [--force] [--notify on|off]
```

See [Updates](Updates).

### cleanup

```
tagteam cleanup
```

### auto-update

```
tagteam auto-update [on|off|status]
```

Default: `status`.

## swapme

`swapme` is the old command name. It prints a note pointing you to `tagteam` and then runs the same command.

## Installer options

| Script | Options |
|---|---|
| `install/install.sh` | `--uninstall` |
| `install/install.ps1` | `-Uninstall` |
| `get.sh` | `--uninstall` (pass with `bash -s -- --uninstall`) |
| `get.ps1` | set `TAGTEAM_UNINSTALL=1` to uninstall |
