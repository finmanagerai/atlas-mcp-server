---
name: atlas-strategy-builder
description: Using the Strategy Builder from a chat, a room or an agent: tell the time and requests of a search before it starts, start it on a yes, follow it while it runs, read the answer, a version and its trades, change it in words, put it in practice, and send the person to their own page to go live. Each answer carries the same picture the Strategy Builder page draws. Use when the person asks to find, test or backtest a trading strategy with Atlas, asks how a search or a strategy is doing, or asks to change, practice or go live with one.
---

# The Strategy Builder from a chat, a room or an agent

The Strategy Builder searches past prices for a trading strategy, tests each
version honestly, and gives one answer: what an amount became, against the
market, with every trade. Two tools do everything its page does, with the
same numbers:

- **Builder-Results** reads (changes nothing).
- **Builder-Search** starts, steers, practices.

They are on only for the people the Strategy Builder is on for. For anybody
else a call answers "Not found.": say plainly that the Strategy Builder is not
open for them yet, and nothing more.

Say only numbers that are in an answer. Never round a loss away, never guess
a result that is not there yet.

## 1. A new search: the time first, then start on a yes

1. If the person gave their idea in words or a file, read it first:
   `Builder-Results {action: "read_idea", words, files?}` gives the idea as
   one sentence (`sentence`), the search it becomes (`ask`, `goal`) and what
   is missing (`missing`). Ask only for what is missing.
2. `Builder-Results {action: "estimate", ask, goal}` says how long it takes
   and how many requests it uses (`said`: "About 25 minutes: ready by 2:40 PM
   New York time, 3 requests when it has an answer."). A refusal (`error`) is
   said as it is.
3. Tell them that sentence and ask if it should start. Only on their yes:
   `Builder-Search {action: "start", ask, goal}`. A search costs its requests
   only when it has an answer; one that is stopped or fails costs nothing.

`ask` is `{"symbols": ["SPY"], "asset": "options" or "stock", "hold": "hours",
"days" or "weeks", "words"?: their sentence, "places"?: from Builder-Results
choices}`. `goal` is `{"aims"?, "max_fall_pct"?, "start"?}`; left out, their
own settings are used.

## 2. While it runs

`Builder-Results {action: "progress", search}` gives a sentence of where it is
(`said`), its newest steps (`steps`) and the number of the last one (`last`).
Ask again with `after: last` to get only what is new. In the Atlas chat the card
follows the search by itself: do not read it again and again; tell the
person it is running and when it will be ready.

- `Builder-Search {action: "idea", search, words}` gives the search an idea
  while it runs.
- `Builder-Search {action: "stop", search}` stops it (nothing is charged).

## 3. The answer

- `Builder-Results {action: "list"}`: their strategies, each with what its
  amount became. `{action: "searches"}`: every search, running or done.
- `Builder-Results {action: "read", search or strategy}`: the answer: what the
  amount became, against the market (their own settings' market, SPX when
  none), trades, wins, per trade, worst drawdown, Sharpe ratio, the newest
  trades, and the verdict with why. While it still runs, `read` gives its
  progress instead.
- `{action: "version", search, version?}`: one tested version (its key from
  the answer, the best when left out) and its trades.
- `{action: "trades", search or strategy, version?, limit?, before?}`: every
  trade, newest first, page by page (`next`).
- `{action: "compare", strategies, markets?}`: several side by side.

Each of these answers has `said`, a sentence with the main numbers: use it.

## 4. Change, practice, go live

- `Builder-Search {action: "tweak", strategy, words}`: changes it in words
  and tests the new version (a new search; follow it as in 2).
- `Builder-Search {action: "practice", strategy, start?}`: practice money, no
  order. It gives the strategy a Strategy Manager of its own.
- `pause` / `resume`: its practice.
- **Going live is the person's own press, never a tool's.** `Builder-Search
  {action: "go_live", strategy}` says if it is time (or how many more days and
  trades of practice it needs) and gives `open`, the manager's page where they
  press Go live and choose the account and amounts. When `can_press` is false
  the Go live button is not on that page yet: say so, and that the page shows
  how practice goes. Give them that link. Never say it went live.
- Starting a practice over (another amount or version) can be done 5 times a
  day from a chat; after that, on its page.

A Strategy Manager agent reaches only its own strategy: `agent` is filled in
for it.

## 5. The pictures

Every answer has the same shape: `said` (a sentence to pass on) and the
numbers beside it. The card itself is for the screen only; you never see it.

- **Atlas chat and an agent's page:** each answer with a card is drawn by
  itself, in the Strategy Builder page's look: the growth line against the
  market, the numbers, the newest trades, the live steps while it runs. Do
  not draw it again and do not repeat every number in words: one or two
  sentences, the rest is on the card.
- **Claude, ChatGPT and other apps with widgets:** the same card shows in the
  answer. In code mode, `atlas.show("Builder-Results", {...})` puts it on the
  screen.
- **A room:** a room does not draw cards. An answer's `visual` is the picture
  for it: put it in your message whole, as a ```visual block (the same object
  as JSON), with one sentence above it. Never change its numbers.
- Everywhere, `link` (and `all_trades`) opens the same search on the Strategy
  Builder page in Atlas.
