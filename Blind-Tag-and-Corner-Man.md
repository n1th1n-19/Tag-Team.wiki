# Blind Tag and Corner Man

**Blind tag** switches partners for you before the one in the ring is worn down. It uses claude-swap's own auto-switch engine, with cooldowns, hysteresis and no bouncing back. It is off unless you turn it on.

By default it picks the partner with the most stamina left. You can choose the one whose weekly limit resets soonest instead.

## Turn it on or off

```bash
tagteam blind-tag on
tagteam blind-tag off
tagteam blind-tag status
```

From Claude Code: `/blind-tag on|off|preview|status`. In the ring: the **Blind tag** tab.

Turning blind tag off also removes the corner man if it is installed.

## Where it runs

With blind tag on, a check runs while one of these is open:

| Surface | How often |
|---|---|
| Claude Code (plugin) | On every refresh (every 60 seconds by default) |
| Editor extension | On every refresh (every 60 seconds by default) |
| Browser ring (`tagteam ring`) | Every 60 seconds |

When the corner man is installed, these surfaces leave blind tagging to it.

## Corner man

The corner man is a background service that keeps blind-tagging with Claude Code closed.

```bash
tagteam corner-man install
tagteam corner-man status
tagteam corner-man uninstall
```

| System | Installed as |
|---|---|
| macOS | LaunchAgent `com.tagteam.cornerman` (`~/Library/LaunchAgents/com.tagteam.cornerman.plist`), log in `~/Library/Logs/tag-team-corner-man.log` |
| Linux | systemd user service `tag-team-corner-man.service` in `~/.config/systemd/user/` |
| Windows | Task Scheduler task `tag-team-corner-man`, run at logon |

Installing the corner man turns blind tag on. The service runs `tagteam corner-man run`, which runs claude-swap's auto-switch loop and logs switches and errors to `~/.tag-team/auto.jsonl`.

## Preview and one-off checks

```bash
tagteam blind-tag preview   # what would the corner do? (dry run, no switch)
tagteam blind-tag once      # run one check now, and switch if needed
```

## Settings

Blind-tag settings are claude-swap's `autoswitch.*` settings. Set them with:

```bash
tagteam blind-tag set KEY VALUE
```

| Key | Meaning |
|---|---|
| `threshold` | Usage percentage at which blind tag switches |
| `strategy` | `best` (most stamina left) or `consume-first` (soonest weekly reset) |
| `cooldownSeconds` | Breather between tags, in seconds |
| `hysteresisPct` | Only tag if the partner is this much fresher (%) |
| `includeApiKeyAccounts` | Use API-key partners as a last resort (`true` or `false`) |
| `model` | Passed to claude-swap's `autoswitch.model` setting |
| `intervalSeconds` | Passed to claude-swap's `autoswitch.intervalSeconds` setting |

Examples:

```bash
tagteam blind-tag set threshold 85
tagteam blind-tag set strategy consume-first
tagteam blind-tag set cooldownSeconds 600
```

`tagteam blind-tag status` shows the current settings, whether the corner man is installed, and the last 10 blind tags.

The blind-tag `threshold` is separate from the [tag-out point](Life-Bars#the-tag-out-point), which controls when TAG ME appears.

## Recent blind tags

Each blind tag is logged in `~/.tag-team/auto.jsonl`. The ring's Blind tag tab and the Claude Code pane list the recent ones.
