# Match History

The match history is a year of your daily Claude Code token use, drawn like a GitHub contribution graph, from cold to hot.

## Where the numbers come from

The life bars and the match history measure different things, so they won't line up if you also use Claude outside Claude Code.

| Number | Source | Covers |
|---|---|---|
| Stamina, endurance, TAG ME | Anthropic's usage API, through claude-swap | **All of Claude** on that account: chat (web, desktop, mobile), Claude Code (terminal, IDE, desktop, web), Claude Design, Cowork and other Claude apps |
| Score, match history, match cards, purse, streaks | Claude Code transcripts on this computer | **Claude Code on this computer only**: the terminal, VS Code / Cursor / JetBrains, and Agent SDK apps. Claude chat, Claude Design, Cowork and Claude Code on the web leave no local log. |

## How tokens are counted

- Tokens come from Claude Code's own transcripts (`~/.claude/projects/**/*.jsonl`). Each assistant message carries its usage.
- Tag Team counts each message once and adds them up by day, partner and model. It reads only new lines on each refresh.
- A token total is input + output + cache writes + cache reads.
- Most of the score is usually **cache reads**: every turn, Claude Code re-sends the conversation so far, and the API serves it from cache. The ring shows that share and the **fresh** tokens (input, output and cache writes) under the score.

Tag Team also reads transcripts in `$CLAUDE_CONFIG_DIR/projects` if that variable is set, and in claude-swap's per-account session profiles.

## Career totals survive cleanup

Claude Code deletes old transcripts. Tag Team keeps a daily ledger in `~/.tag-team/ledger.json`. A fresh scan replaces a day in the ledger only if its total didn't shrink, so deleted transcripts don't lower your history.

## Who was in the ring when

Transcripts don't record the account. Tag Team logs who was in the ring at every refresh and every tag, in `~/.tag-team/timeline.jsonl`, and assigns each message to the partner who was in the ring at that time. On the first run, it uses claude-swap's record of when the current account became active.

Usage from before Tag Team started keeping score is shown as **Before the bell** (if you have only one partner, it goes to that partner). Sessions started with `cswap run N` always count for partner N.

## The heatmap

- 53 weeks, ending this Saturday, one column per week, Sunday first.
- Empty days are the coldest color. Active days are split into four heat levels by quartile of your active days.
- Filter by partner, or **Whole team**.
- Show **all tokens**, **output tokens** or **purse**.
- In the browser ring, click a day to see its card.

## Numbers around the heatmap

| Name | Meaning |
|---|---|
| Score | Career tokens |
| Tonight | Today's tokens and purse |
| This month | This month's tokens and purse |
| Purse | Estimated API price of your tokens |
| Show streak | Consecutive days with token use (today not started yet doesn't break it), and your best streak |
| Main event | Your busiest day |
| Last hour | Tokens in the last 60 minutes |
| High scores | Your months |
| Moveset | Models used in the last 30 days |
| Venues | Projects (folder names) in the last 30 days |

## Match cards

A match card is one Claude Code session from the last 7 days: its title, partner, length, total tokens, fresh tokens and purse. Subagents count toward their session. Running sessions are marked **LIVE**. In Claude Code, the pane also shows **THIS MATCH** for the session it is open in.

## Purse

The purse prices tokens at public API rates. It is an estimate of what the tokens would cost on the API, not what a Pro or Max plan charges.

- Cache writes are priced at 1.25 times the input price (5-minute cache) or 2 times (1-hour cache).
- Cache reads are priced at a per-model fraction of the input price.
- Models Tag Team doesn't know are priced by their family (Opus, Sonnet, Haiku), or at zero if no family matches.

You can set your own prices in `config.json`. See [Configuration](Configuration#pricing).

## Export

```bash
tagteam export --csv -o history.csv
tagteam export -o history.json      # JSON (the default)
tagteam export                      # JSON to stdout
```

Each row is one day, partner and model, with these columns:

`date`, `account`, `model`, `input`, `output`, `cacheWrite`, `cacheRead`, `total`, `cost`, `messages`
