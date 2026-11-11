# TAG ME and Switching

A **tag** switches the Claude account Claude Code uses. All tags go through claude-swap, which handles locking, the keychain or credentials file, and token refresh.

A tag changes the login for every Claude Code session on this machine. Running sessions use the new partner from their next request.

![TAG!](https://raw.githubusercontent.com/n1th1n-19/Tag-Team/master/docs/media/tag-team.jpg)

## Kinds of tag

| Tag | Picks | Command |
|---|---|---|
| **Hot tag** | The partner with the most stamina left | `tagteam tag-out` |
| **Next in line** | The next partner in the lineup order, skipping anyone at their limit | `tagteam tag-out --next` |
| **Tag in** | A partner you name | `tagteam tag-in <partner>` |

`<partner>` can be a number, a ring name, an email, `best` (same as a hot tag) or `next` (same as next in line). With no partner, `tag-in` uses `best`.

```bash
tagteam tag-in work
tagteam tag-in 2
tagteam tag-in next
```

To change the lineup order, see [Roster](Roster#lineup-order).

## TAG ME, wherever you are

TAG ME appears when the partner in the ring reaches the [tag-out point](Life-Bars#the-tag-out-point).

| Where | What you see |
|---|---|
| Editors (VS Code, VSCodium, Cursor) | The status bar `[IN] work ▮▮▮▯▯ 41%` turns into a red **TAG ME** button. One click hands off to the freshest partner. A notification offers *TAG ME > partner*, *Hot tag: best*, *Next in line* (three or more partners) and *Open the ring*. It asks again at each 5% step and at 100%. |
| Claude Code terminal | A **REACH FOR THE TAG!** band above the prompt (or **DOWN FOR THE COUNT!** at 100%) with a **TAG ME > partner** button, a **Ring** button and **Hide**. A toast and a desktop notification also appear. |
| Claude Code chat in editors | `/tag-team` replies with the roster and the `/tag-out` hint. The TAG ME button is in the extension's status bar. |
| The ring (browser and editor panel) | An alert with **TAG ME > partner**, **Hot tag: best** and, with three or more partners, **Next in line**. |
| Terminal | The ring card ends with a line such as `TAG ME → tagteam tag-out`. |
| Status line | `TAG ME!` at the end of the line. |

When blind tag is on, the editor status bar and the Claude Code band don't show TAG ME, because blind tag switches for you.

## From Claude Code

| Command | What it does |
|---|---|
| `/tag-out` | Hot tag |
| `/tag-out next` | Next in line |
| `/tag-in [N\|ring name\|best]` | Tag a partner in |

You can also ask Claude ("tag me out", "who's got the most stamina?"). The bundled skill knows the moves.

## From the editor

- **Tag Team: Tag a partner in...** (`Ctrl+Alt+T`, `Cmd+Alt+T` on macOS) opens a picker with *Hot tag*, *Next in line* (three or more partners) and every partner with their stamina and endurance.
- **Tag Team: Hot tag (tag out to the freshest partner)**.

## Sessions started with `cswap run`

Sessions started with `cswap run N` always count for partner N in the match history.
