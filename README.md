# Paddy's personal brain

What Paddy's personal agents remember between sessions. They read it when a session starts and add to it when one ends. The code that runs them lives in `personal-agents`; this repo holds only memory, so nothing written here can change how an agent behaves without a reviewed PR there. Same layout and rules as `vindara-brain`, private on Paddy's personal GitHub.

## What goes where

| Folder | Holds | Who writes |
|---|---|---|
| `paddy/rules.md` | How Paddy wants things done across all his personal agents, dated, in his words | An agent, only after Paddy says yes |
| `sources.md` | Where each kind of personal knowledge lives: pointers, never copies | Paddy, or an agent on his yes |
| `guard.json` | Paddy's own mail addresses, the only ones an agent may email | Paddy |
| `departments/<agent>/facts.md` | Stable facts that agent needs, each with its source and date | The agent, when a source confirms it |
| `departments/<agent>/lessons.md` | Rules learned from Paddy's corrections, newest first | Only after Paddy's yes |
| `departments/<agent>/log/YYYY-MM.md` | One line per session that made or changed something | The agent, at the end of the session |

**Health is not here.** Personal health keeps the same three files in Dropbox, `paddy-private/health/brain/`, so nothing about Paddy's health is ever in Git.

## Rules
- **Pointers, not copies.** The knowledge stays in Dropbox `paddy-private/` (`me/`, `finance/`, `health/`), `Personal Admin/`, the Life admin doc and the personal Asana. Link to it; don't paste it in.
- **No figures that change.** No balances, spending, prices paid or rule values: say which file holds the number.
- **No health details, secrets, bank details or ID numbers.** The helper refuses money figures, doses, keys, bank details and PPS numbers.
- **Lessons are earned.** An agent asks "Want me to remember...?" and writes the lesson only on Paddy's yes, with the date and his words.
- **A fact carries its source and date**, or it stays out.
- **Written through the helper,** from the personal-agents repo: `python3 scripts/agents/brain.py read|log|lesson|check|save`. `save` checks, commits and pushes.
