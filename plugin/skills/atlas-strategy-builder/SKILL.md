---
name: atlas-strategy-builder
description: Using the Strategy Builder from a chat, a room or an agent: start the test at once when the person shows or describes a strategy, follow it while it runs, read the answer, a version and its trades, change it in words, put it in practice, and send the person to their own page to go live. Each answer carries the same picture the Strategy Builder page draws. Use when the person asks to find, test or backtest a trading strategy with Atlas, asks how a search or a strategy is doing, or asks to change, practice or go live with one.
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

## 1. A strategy shown or described: start the test at once

A test costs the person no requests until it has an answer, so it never waits
for a yes. When they show a strategy (a picture, a page, a file) or describe
one, or ask for one:

1. Read it: `Builder-Results {action: "read_idea", words, files?}` gives the
   search it becomes (`ask`, `goal`, or `rules` for their own idea) and what
   is missing (`missing`).
2. Start it in the same turn: `Builder-Search {action: "start", ask, goal,
   rules?}`. Say ONE line: what you started and about when it is ready. The
   card follows it; do not read it again and again.
3. Ask only when something real is unclear and nothing sensible can be
   picked: which of two different strategies they mean, or a goal their
   settings do not have. One short question, then start on the answer.

- **Any listed ticker can be tested** (TQQQ, SGOV, a sector fund...): the
  Builder loads its prices itself. Never say a ticker is missing, not on a
  list, or that there are no prices, unless a started search said so.
- **What it cannot test** (a random schedule, late fills, a rebuilt
  history): run what it can and say the rest in one line.
- **Never repeat the page or the picture back.** No summary of what they
  showed: one line on what you are doing, then the card.
- `Builder-Results {action: "estimate", ask, goal}` says the time and
  requests when they ask how long it takes. A refusal (`error`) is said as it is.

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
