# Updates

## Update now

```bash
tagteam update
```

installs the newest release: the `tagteam` command, the Claude Code plugin and the editor extension, all at the same version. It downloads that release's installer (`get.sh` or `get.ps1`) from GitHub, which checks the zip against `SHA256SUMS.txt` before installing anything, exactly like the one-liner.

| Option | What it does |
|---|---|
| `--check` | Only say whether a newer release exists |
| `--force` | Reinstall even if you're on the latest |
| `--notify on\|off` | Turn release notices on or off |

On Windows the update finishes in its own window, since `tagteam.exe` can't replace itself while it's running. Open a new terminal when it's done.

## Release notices (opt-in)

```bash
tagteam update --notify on
```

Tag Team then asks GitHub once a day whether a newer release is out. When there is one, the ring, the terminal ring card and the Claude Code pane show *Tag Team vX is out*, and the editor extension offers **Update now**. Turn it off with:

```bash
tagteam update --notify off
```

Notices are off unless you turn them on.

## Auto-update (opt-in)

```bash
tagteam auto-update on
tagteam auto-update status
tagteam auto-update off
```

Once a week, auto-update checks for a newer release and installs it only if there is one.

| System | Scheduled as |
|---|---|
| macOS | LaunchAgent `com.tagteam.update`, Mondays at 12:00, log in `~/Library/Logs/tag-team-update.log` |
| Linux | systemd user timer `tag-team-update.timer` (weekly, with up to an hour of random delay) |
| Windows | Task Scheduler task `tag-team-update`, Mondays at 12:00 |

Auto-update is off unless you turn it on. Uninstalling removes it.

## Cleanup

```bash
tagteam cleanup
```

Every install and update ends with a cleanup. Claude Code keeps a copy of every plugin version it ever installed. Cleanup keeps the newest two (a session started before the update may still be using the previous one) and removes the rest. It also removes update downloads older than an hour and a half-made app copy left by an interrupted install (`~/.tag-team/app.new`). Uninstalling removes all plugin copies.
