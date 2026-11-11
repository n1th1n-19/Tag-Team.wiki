# Claude Code Plugin

The `tag-team` plugin brings the ring, TAG ME and the roster into Claude Code. The installer adds it for you. To add only the plugin:

```
/plugin install tag-team --marketplace n1th1n-19/tag-team
```

The plugin runs the `tagteam` command, which must be installed. See [Installation](Installation).

## Slash commands

| Command | What it does |
|---|---|
| `/tag-team` | Open the ring |
| `/tag-in [N\|ring name\|best]` | Tag a partner in (no argument: `best`) |
| `/tag-out` | Hot tag to the partner with the most stamina left |
| `/tag-out next` | Tag the next partner in line |
| `/roster` | The ring card in the chat |
| `/blind-tag on\|off\|preview\|status` | Control blind tag |

Fallbacks for older Claude Code:

| Command | What it does |
|---|---|
| `/tag-team:ring-card` | Shows the ring card and points out anything that needs action |
| `/tag-team:tag-in` | Tag a partner in |
| `/tag-team:ring` | Runs `tagteam ring` in the background and gives you the URL |
| `/tag-team:sign` | Manage the roster (see [Roster](Roster#from-claude-code)) |

You can also just ask Claude, for example "who's got the most stamina?" or "tag me out". The bundled `wrestling-tag-team` skill knows the commands.

## The ring pane

`/tag-team` opens the ring in a pane with three tabs:

- **Ring**: alerts, every partner's life bars with a **Tag in** button, the match history heatmap (tokens, output or purse; whole team or one partner), the score, **THIS MATCH** for the current session, high scores by month, models and matches in progress.
- **Roster**: the pre-match checklist, **Sign current login**, **Bring in a new partner (/login)**, sign by contract, and bench, release and ring names for each partner.
- **Blind tag**: on/off, *What would the corner do?*, the corner man, and settings for strategy, tag-out point (70 to 98%) and breather between tags (1, 5, 10 or 30 minutes).

The pane closes with Esc.

## The TAG ME band

When the partner in the ring is worn down, a band appears above the prompt: **REACH FOR THE TAG!** (or **DOWN FOR THE COUNT!** at 100%), with **TAG ME > partner**, **Ring** and **Hide**. Hide keeps it away until usage rises another 5%. The band doesn't appear while blind tag is on.

A toast and a desktop notification also appear, once per 5% step.

## Status line

The plugin sets a status message such as:

```
[IN] work · ▮▮▮▯▯ stamina 41% · endurance 79% · tonight 236M
```

It adds `blind tag` when blind tag is on and `TAG ME!` when you're worn down.

You can also use Tag Team as Claude Code's status line command. Add this to `~/.claude/settings.json`:

```json
"statusLine": {"type": "command", "command": "tagteam statusline"}
```

## Plugin settings

Set these in `/config` under tag-team.

| Setting | Default | Meaning |
|---|---|---|
| `tagteamPath` (tagteam command) | `tagteam` | Path to the `tagteam` executable, if it isn't on PATH |
| `refreshSeconds` (Refresh every) | `60` | How often usage is re-read, in seconds. Minimum 30 |

The plugin also refreshes after a turn if the last refresh was more than 20 seconds ago.

The plugin only runs `tagteam` from an absolute directory on PATH (or the absolute path you set), and runs it from your home folder. On Windows, if the plugin can't find `tagteam`, set the path to `%USERPROFILE%\.local\bin\tagteam.exe`.
