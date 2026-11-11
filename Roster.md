# Roster

The roster is your signed Claude accounts. Each partner has a number, an email, an optional ring name and its own trunk color. Every roster change goes through claude-swap.

```bash
tagteam roster
```

lists every partner with `[IN]`, `[APRON]` or `[BENCH]`, its number, label, stamina and email.

## Sign a partner

Sign the account you're logged in to now:

```bash
tagteam sign --ring-name work
```

To add another account, run `/login` in Claude Code, log in, then run `tagteam sign` again.

| Option | What it does |
|---|---|
| `--ring-name NAME` | Give the partner a ring name |
| `--slot N` | Put the partner at number N (overwrites whoever is there) |
| `--contract` | Sign by contract instead of the current login (see below) |
| `--email EMAIL` | With `--contract`: a label email for the partner |

### Sign by contract

A contract is a `claude setup-token` token or an API key. It must start with `sk-ant-`.

```bash
tagteam sign --contract
```

On a terminal it asks for the token without echoing it. Otherwise it reads one line from stdin. The token goes to claude-swap on stdin, never on a command line. The ring's **Sign by contract** form does the same.

Don't paste a token into a Claude Code chat. The `/tag-team:sign` command tells you to run `tagteam sign --contract` in your own terminal instead.

## Ring names

```bash
tagteam ring-name 2 work     # set
tagteam ring-name 2          # clear
```

Without a ring name, a partner is labelled by the part of its email before the `@`.

## Lineup order

The lineup is the partner numbers. **Next in line** follows it.

```bash
tagteam move side-project 1
```

puts a partner first. Moving onto a taken spot swaps the two. Each partner's match history moves with them.

## Bench

```bash
tagteam bench 3
tagteam unbench 3
```

A benched partner stays on the roster but is left out of blind tags.

## Release

```bash
tagteam release 3
```

removes a partner from the roster. It asks `Release partner 3 from the roster? [y/N]` first; `--yes` skips the question.

## Trunks

Every account you sign gets its own color of shorts on its mascot: twelve hand-picked colors, then generated ones, so no two partners match. The color belongs to the account, not its number:

- it stays through `tagteam move`,
- a released partner's color isn't given to a newcomer,
- signing the same account again brings its old color back.

The same color marks the partner in the terminal ring card and the Claude Code pane. Colors are stored in `~/.tag-team/trunks.json`.

## Three or more partners

The roster has no fixed size. With three or more partners you also get **Next in line** buttons next to TAG ME in the ring, the Claude Code pane and the editor.

## From Claude Code

`/tag-team:sign` manages the roster from the chat:

```
/tag-team:sign
/tag-team:sign sign work
/tag-team:sign ring-name 2 work
/tag-team:sign bench 2
/tag-team:sign unbench 2
/tag-team:sign release 2
```

With no arguments it shows the ring card and walks you through the pre-match checklist. Claude confirms with you before a release.
