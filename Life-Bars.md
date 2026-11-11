# Life Bars

Every partner has two life bars, like a fighting game. They start full and drain as the limit is used.

| Bar | Limit |
|---|---|
| **Stamina** | The 5-hour usage limit |
| **Endurance** | The weekly usage limit |

The percentage next to each bar is how much of that limit is used.

## Where the numbers come from

Stamina and endurance come from Anthropic's usage API, through claude-swap. They cover **all of Claude** on that account: chat (web, desktop, mobile), Claude Code (terminal, IDE, desktop, web), Claude Design, Cowork and other Claude apps.

This is different from the [match history](Match-History), which only counts Claude Code on this computer.

## States

| State | When |
|---|---|
| Fresh | Plenty left |
| **Worn down** | The partner's usage has reached the **tag-out point** (90% by default) |
| **Down for the count / K.O.** | A limit is used up (100%) |
| **Injured** | The saved login no longer works. Log in again and re-sign the partner |

Tag Team decides "worn down" from the higher of the partner's usage percentages (5-hour, weekly, and any other limit windows claude-swap reports).

In the terminal ring card, a bar is green while more than half is left, orange while more than 10% is left, and red after that. A K.O. stamp appears when either limit reaches 100%.

## The tag-out point

The tag-out point is when TAG ME appears. Show it, or set it:

```bash
tagteam tag-out-point        # show it
tagteam tag-out-point 85     # TAG ME at 85% used
```

This is Tag Team's own setting. Blind tag has its own threshold in claude-swap; see [Blind Tag and Corner Man](Blind-Tag-and-Corner-Man).

## Alerts

When the partner in the ring is worn down, every surface raises an alert with a suggested partner: the one on the apron (not benched, with working usage data) with the lowest usage that is still under the tag-out point. See [TAG ME and Switching](TAG-ME-and-Switching).

Tag Team also warns you when:

- a partner's login runs out within three days ("contract runs out in Nh"),
- a partner's saved login is dead ("injured").

In both cases, log in to that account again and sign it again.

## Reset countdowns

Where the usage data includes it, the Claude Code ring shows when stamina comes back ("stamina back in ...") and the browser ring shows it in the bar's tooltip.
