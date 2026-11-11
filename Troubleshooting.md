# Troubleshooting

## `tagteam: command not found` after installing

The installer puts `tagteam` in `~/.local/bin` (`%USERPROFILE%\.local\bin` on Windows). A terminal opened before the install may not have it on PATH. Open a new terminal.

## The plugin says "Can't find "tagteam" on PATH"

Install Tag Team, or set the path in `/config` under tag-team > tagteam command. On Windows that is usually:

```
%USERPROFILE%\.local\bin\tagteam.exe
```

The plugin only uses absolute directories on PATH, never the current folder.

## The editor extension can't find tagteam

Set `tagTeam.tagteamPath` in your **user** settings. Workspace settings for this path are ignored on purpose. Then run **Tag Team: Refresh stamina**.

## "cswap is not installed"

Tag Team needs claude-swap. Install it:

```bash
uv tool install claude-swap
```

or run the Tag Team installer again.

## The pre-match checklist isn't complete

The Roster tab lists what's missing:

| Item | Fix |
|---|---|
| claude-swap not installed | `uv tool install claude-swap` |
| Your current login isn't signed yet | `tagteam sign --ring-name NAME` |
| Only one partner signed | `/login` to another account in Claude Code, then `tagteam sign` |

## "That contract doesn't look like a Claude token"

A contract must start with `sk-ant-`. Use a token from `claude setup-token` or an API key.

## A partner is "injured" or their contract runs out

"Injured" means the saved login no longer works. "Contract runs out" means the login expires within three days. Log in to that account again with `/login` and sign it again with `tagteam sign`.

## The life bars and the match history don't agree

They measure different things. Life bars count all of Claude on the account, from Anthropic. The match history counts Claude Code on this computer only. See [Match History](Match-History#where-the-numbers-come-from).

## Tokens show as "Before the bell"

That is usage from before Tag Team started recording who was in the ring. With more than one partner, Tag Team can't tell whose it was.

## The purse doesn't match my bill

The purse is an API-price estimate, not a bill. Pro and Max plans aren't charged per token. To change prices, see [Configuration](Configuration#pricing).

## TAG ME doesn't show up

- Check the tag-out point: `tagteam tag-out-point`.
- With blind tag on, the editor status bar and the Claude Code band don't show TAG ME; blind tag switches for you.
- In the Claude Code band, **Hide** keeps the band away until usage rises another 5%.

## "Nobody on the apron has stamina left"

Every other partner is benched, has no usage data, or is past the tag-out point. Wait for a reset, or tag a partner in by hand with `tagteam tag-in`.

## The browser ring says "Open the ring with `tagteam ring`."

The page needs the token from the URL that `tagteam ring` prints. Open that URL, not a bookmarked one; the token changes every run.

## The installer stops at "No pinned uv build"

Your OS or CPU has no pinned uv build. Install uv yourself from https://docs.astral.sh/uv/, then run the installer again.

## The installer failed

The installer shows the last lines of its log. A download that fails its checksum stops the install before anything runs; try again.

## On Windows, `tagteam update` opened a new window

That is expected. `tagteam.exe` can't replace itself while running, so the update finishes in its own window. Open a new terminal when it's done.

## Reporting a bug

Open an [issue](https://github.com/n1th1n-19/Tag-Team/issues) with your OS, `tagteam --version`, `cswap --version`, what you ran and what happened. Leave out emails, organization names, account UUIDs and tokens; `tagteam state` and `cswap list` show them. Security problems go to [private reporting](https://github.com/n1th1n-19/Tag-Team/security/advisories/new).
