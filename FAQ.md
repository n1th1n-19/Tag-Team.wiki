# FAQ

### What does Tag Team actually change?

Only which of your own Claude logins Claude Code uses, on your machine. The switching is done by claude-swap. Tag Team never shares your login, proxies requests or resells access.

### Does a tag affect sessions that are already running?

A tag changes the login for every Claude Code session on this machine. Running sessions use the new partner from their next request.

### How many accounts can I add?

The roster has no fixed size. Each account gets its own card, life bars and trunk color.

### Should I make extra accounts to get more usage?

No. Anthropic's [Usage Policy](https://www.anthropic.com/legal/aup) restricts using multiple accounts to avoid detection or to get around its guardrails, and its [Consumer Terms](https://www.anthropic.com/legal/consumer-terms) let it suspend accounts it believes break the rules. Tag Team is for accounts you legitimately have, like a work account and a personal one.

### Why don't my life bars match my match history?

Life bars count all of Claude on the account (chat, Claude Code, Claude Design, Cowork and other apps). The match history counts only Claude Code on this computer.

### Is the purse what I pay?

No. It prices tokens at public API rates. Pro and Max plans aren't charged per token.

### Why is most of my score cache reads?

Every turn, Claude Code re-sends the conversation so far, and the API serves it from cache. The ring shows the cache-read share and the fresh tokens under the score.

### Does Tag Team send my usage anywhere?

No. Its only network call is to GitHub's releases API, and only when you update or turn on auto-update or release notices. See [Privacy and Security](Privacy-and-Security).

### Is automatic switching on by default?

No. Blind tag, the corner man, auto-update and release notices are all off unless you turn them on.

### What happens to my history when I uninstall?

It stays in `~/.tag-team`. Delete that folder to remove it.

### I used swap-me. Do I lose my history?

No. The installer removes swap-me, and your history in `~/.swap-me` moves to `~/.tag-team` the first time `tagteam` runs.

### Which editors are supported?

VS Code, VSCodium and Cursor. The match history also counts Claude Code in JetBrains IDEs and Agent SDK apps, because it reads Claude Code's transcripts.

### Is Tag Team connected to Anthropic or a wrestling company?

No. It uses generic wrestling words and isn't affiliated with any wrestling company or with Anthropic.
