# Editor Extension

The Tag Team extension works in VS Code, VSCodium and Cursor (VS Code engine 1.80 or newer). The installer adds it to every one of these editors it finds. To install it by hand, download [tag-team.vsix](https://github.com/n1th1n-19/tag-team/releases/latest/download/tag-team.vsix) and use **Extensions: Install from VSIX...**.

It needs the `tagteam` command. See [Installation](Installation).

## Status bar

The status bar shows the partner in the ring and their 5-hour stamina:

```
[IN] work ▮▮▮▯▯ 41%
```

A sync icon is added when blind tag is on. Hover for the whole roster (stamina, endurance and tonight's tokens for each partner, plus tonight, this month and career totals) with links to open the ring, tag in or hot tag. Click it to open the ring.

When the partner in the ring reaches the tag-out point (90% by default) and blind tag is off, the status bar turns into a red **TAG ME** button. One click hands off to the freshest partner, with no dialog.

A notification also offers:

- *TAG ME > partner* (the suggested partner),
- *Hot tag: best*,
- *Next in line* (three or more partners),
- *Open the ring*.

It asks again at each 5% step and at 100% (*down for the count*).

## Commands

| Command | Shortcut | What it does |
|---|---|---|
| Tag Team: Open the ring | | Opens the ring in an editor panel |
| Tag Team: Tag a partner in... | `Ctrl+Alt+T` (`Cmd+Alt+T` on macOS) | Picker with hot tag, next in line and every partner |
| Tag Team: Hot tag (tag out to the freshest partner) | | Hot tag |
| Tag Team: Refresh stamina | | Re-reads usage now |

## The ring panel

The panel shows the same ring as the browser, with the Ring, Roster, Blind tag and Rules tabs. See [The Ring](The-Ring). In the editor the page runs `tagteam` commands directly instead of using the local web server.

## Release notices

If you turned on release notices (`tagteam update --notify on`), the extension shows a notice once per new release with **Update now**, which runs `tagteam update` in a terminal so you can watch the progress, and **What's new**, which opens the release page. See [Updates](Updates).

## Settings

| Setting | Default | Meaning |
|---|---|---|
| `tagTeam.tagteamPath` | `tagteam` | Path to the `tagteam` command, if it isn't on PATH. User settings only; workspace settings are ignored |
| `tagTeam.refreshSeconds` | `60` | How often stamina is re-read, in seconds. Minimum 30 |

Settings from the old swap-me extension (`swapMe.*`) are still read.

In untrusted workspaces the extension has limited support: it only runs the `tagteam` command from your user settings.
