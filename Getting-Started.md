# Getting Started

This page takes you from a fresh install to your first tag. Install Tag Team first: see [Installation](Installation).

## 1. Sign the account you're logged in as

```bash
tagteam sign --ring-name work
```

This saves the current Claude Code login to the roster under the ring name `work`. The ring name is optional; without it the partner is shown by the part of the email before the `@`.

## 2. Bring in a partner

1. In Claude Code, run `/login` and log in to your other account.
2. Sign it:

```bash
tagteam sign --ring-name personal
```

Repeat for as many accounts as you hold. The roster has no fixed size.

You can also sign an account by contract: a `claude setup-token` token or an API key, read from stdin or typed hidden:

```bash
tagteam sign --contract
```

Never put a token on a command line. See [Roster](Roster).

## 3. Open the ring

Pick whichever fits where you work:

| Where | How |
|---|---|
| Claude Code | `/tag-team` |
| VS Code, VSCodium, Cursor | click `[IN]` in the status bar, or run **Tag Team: Open the ring** |
| Browser | `tagteam ring` |
| Terminal only | `tagteam` (prints the ring card) |

The **Roster** tab of the ring has a **pre-match checklist** that confirms:

- claude-swap is installed,
- your current login is signed to the roster,
- at least two partners are on the roster (you need two to tag).

## 4. Tag

When the partner in the ring is worn down (90% used by default), TAG ME appears. Press it, or run:

```bash
tagteam tag-out
```

That hands off to the partner with the most stamina left. To pick a partner yourself:

```bash
tagteam tag-in personal
```

A tag changes the login for every Claude Code session on this machine. Running sessions use the new partner from their next request.

## Optional next steps

- Turn on [blind tag](Blind-Tag-and-Corner-Man) to switch automatically: `tagteam blind-tag on`.
- Add the [status line](Claude-Code-Plugin#status-line) to Claude Code.
- Get notices about new releases: `tagteam update --notify on` (see [Updates](Updates)).
- Read the glossary: `tagteam rules`, or the [Glossary](Glossary) page.
