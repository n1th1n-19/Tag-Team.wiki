# The Ring

The ring is Tag Team's retro pixel-art dashboard. The same page is used in three places:

| Where | How to open it | How it talks to Tag Team |
|---|---|---|
| Browser | `tagteam ring` | A local web server on 127.0.0.1 |
| VS Code, VSCodium, Cursor | Click `[IN]` in the status bar, or **Tag Team: Open the ring** | The extension runs the `tagteam` command |
| Claude Code | `/tag-team` | The plugin draws its own version of the ring in a pane |

![The ring](https://raw.githubusercontent.com/n1th1n-19/Tag-Team/master/docs/ring.png)

## Tabs

The browser and editor ring have four tabs.

### Ring

- **Score**: your career tokens as an arcade score, with how much of it is cache reads and how many tokens are fresh.
- **Tonight, This month, Purse, Show streak, Main event, Last hour** (tokens in the last 60 minutes).
- **Select your partner**: every partner as a character-select card with stamina and endurance life bars, a K.O. stamp and their own trunk color. Partners on the apron have a **Tag in** button.
- **Match history**: the year heatmap. Filter it by partner (including *Before the bell*) and show all tokens, output tokens or purse. Click a day to see its card.
- **Match cards**: sessions from the last 7 days. Running sessions are marked **LIVE**.
- **High scores**: your top months.
- **Moveset**: models used in the last 30 days.
- **Venues**: projects in the last 30 days.
- **Matches in progress**: Claude Code processes running right now.

### Roster

- Pre-match checklist.
- **Sign a partner**: sign the current login, with an optional ring name.
- **Sign by contract**: a token or API key, with an optional label email.
- **The roster**: set ring names, bench, unbench and release partners. **Release** asks *Sure? Release* before it acts.

See [Roster](Roster).

### Blind tag

Turn blind tag on or off, ask *What would the corner do?* (a dry run), install or remove the corner man, change blind-tag settings, and see recent blind tags. See [Blind Tag and Corner Man](Blind-Tag-and-Corner-Man).

### Rules

The [Glossary](Glossary).

## Buttons in the header

- **Refresh** fetches fresh stamina.
- **CRT** turns scanlines on or off. The choice is remembered in that browser.

The page follows your system's light or dark setting. It refreshes itself every 60 seconds.

## The browser ring

```bash
tagteam ring
```

It prints the URL, opens your browser and keeps serving until you press Ctrl+C.

| Option | What it does |
|---|---|
| `--port N` | Listen on port N (default: any free port) |
| `--no-open` | Don't open a browser; just print the URL |

The server listens on 127.0.0.1 only. Every API call needs a random token that is created each run and passed in the URL fragment. See [Privacy and Security](Privacy-and-Security).

While the browser ring is open and blind tag is on (and no corner man is installed), it runs a blind-tag check every 60 seconds.

From Claude Code, the `/tag-team:ring` command runs `tagteam ring` in the background and gives you the URL. It closes when that session ends.

## The ring in Claude Code

`/tag-team` opens the ring in a pane. It has three tabs, **Ring**, **Roster** and **Blind tag**, plus **Refresh**. In the terminal the mascot and heatmap are drawn in character cells. The Ring tab also shows **THIS MATCH**: tokens, fresh tokens, purse and turns for the session the pane is open in.

In Claude Code chat inside an editor, `/tag-team` replies in the chat with the roster and the `/tag-out` hint. Editor chat panels can't show plugin buttons, so the TAG ME button lives in the [editor extension](Editor-Extension)'s status bar. See [Claude Code Plugin](Claude-Code-Plugin).

## The ring card (terminal)

Run `tagteam` with no arguments (or `tagteam ring-card`) for a text version: the mascot, score, purse, tonight, this month, show streak, main event, last hour, the match history heatmap, the five latest match cards, the roster with life bars, and any alerts.

```bash
tagteam ring-card --account 2   # one partner's numbers and history
```

Colors are used when the output is a terminal and `NO_COLOR` is not set.
