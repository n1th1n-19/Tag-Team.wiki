# Tag Team Wrestling

Tag Team puts your Claude accounts side by side like a wrestling tag team. If you have more than one Claude account, for example one for work and one personal, one partner is **in the ring** (the account Claude Code is using) and the others wait **on the apron**.

Tag Team shows:

- each account's **stamina** (the 5-hour usage limit) and **endurance** (the weekly limit) as fighting-game life bars,
- a **match history**: a year of your daily Claude Code token use, drawn like a GitHub contribution graph,
- a **TAG ME** button that switches the account Claude Code uses in one click.

It is built on [claude-swap](https://github.com/realiti4/claude-swap) (`cswap`), which does the actual account switching. It runs in the Claude Code terminal, in VS Code, VSCodium and Cursor, and in your browser.

![The ring: TAG ME banner, career score, partners with life bars, match history](https://raw.githubusercontent.com/n1th1n-19/Tag-Team/master/docs/ring.png)

## Start here

| If you want to | Read |
|---|---|
| Install it | [Installation](Installation) |
| Set up your accounts and open the dashboard | [Getting Started](Getting-Started) |
| Learn the wrestling words | [Glossary](Glossary) |
| Look up a command | [Command Line Reference](Command-Line-Reference) |
| Fix a problem | [Troubleshooting](Troubleshooting) |

## Features

- [The Ring](The-Ring): the retro pixel-art dashboard, in the browser, in Claude Code and in your editor.
- [Life Bars](Life-Bars): stamina, endurance, worn down and K.O.
- [TAG ME and Switching](TAG-ME-and-Switching): tag in, tag out, hot tag and next in line.
- [Match History](Match-History): the token heatmap, career score, purse, streaks and match cards.
- [Roster](Roster): signing accounts, ring names, lineup order, bench and release.
- [Blind Tag and Corner Man](Blind-Tag-and-Corner-Man): automatic switching, with or without Claude Code open.
- [Claude Code Plugin](Claude-Code-Plugin): slash commands, the ring pane, the TAG ME band and the status line.
- [Editor Extension](Editor-Extension): the `[IN]` / TAG ME status bar for VS Code, VSCodium and Cursor.
- [Updates](Updates): `tagteam update`, release notices, auto-update and cleanup.

## Reference

- [Configuration](Configuration)
- [Command Line Reference](Command-Line-Reference)
- [Privacy and Security](Privacy-and-Security)
- [FAQ](FAQ)
- [Troubleshooting](Troubleshooting)

## For developers

- [Architecture](Architecture)
- [Contributing](Contributing)
- [Releasing](Releasing)

## Use it within Anthropic's terms

Tag Team is for switching between Claude accounts you legitimately have, like a work account and a personal one. It never shares your login, proxies requests or resells access. It only changes which of your own logins Claude Code uses, on your machine.

Don't sign up for extra accounts to get around usage limits. Anthropic's [Usage Policy](https://www.anthropic.com/legal/aup) restricts using multiple accounts to avoid detection or to get around its guardrails, and its [Consumer Terms](https://www.anthropic.com/legal/consumer-terms) let it suspend accounts it believes break the rules. You are responsible for how your accounts are used.

Tag Team uses generic wrestling words. It isn't affiliated with any wrestling company or with Anthropic.
