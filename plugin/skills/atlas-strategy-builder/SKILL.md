---
name: atlas-strategy-builder
description: Using the Strategy Builder from a chat, a room or an agent: make the plan and send it at once when the person shows or describes a strategy (they confirm it in Atlas), follow it while it runs, read the answer, its versions and trades, change it in words, put it in practice, ask the person to go live or roll back, or run it yourself from its template. Each answer carries the same picture the Strategy Builder page draws. Use when the person asks to find, test or backtest a trading strategy with Atlas, asks how a search or a strategy is doing, or asks to change, practice or go live with one.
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

## 1. A strategy shown or described: the plan, then the person confirms

Nothing runs until the person confirms the plan in Atlas. Never ask "should I
start" and never confirm for them. When they show a strategy (a picture, a
page, a file) or describe one, or ask for one:

1. Make the plan: `Builder-Results {action: "plan", words, files?, ask?,
   goal?, run?, visuals?}`. It has their words and a short version
   (`prompt`), every option and where it came from (`items`: chosen, typed
   or guessed), the run settings (`run`), the pictures (`visuals`), and the
   team (`team`: each explorer's name and prompt, the steps, the Skeptic and
   its five tests, the Judge and its rules). Show it in a few lines.
2. Start it in the same turn: `Builder-Search {action: "start", ask, goal,
   rules?, run?, visuals?}`. The answer is `waiting` with `request.link`:
   Atlas shows them the same plan and it starts when they confirm. Say ONE
   line: what you sent, and that it starts once they confirm it.
3. They change something ("only Mondays", "two explorers"): `plan` again
   with `change: <their words>` (or the new `run`), show the new plan and
   start that one. Every change makes a new plan they confirm.
4. `Builder-Results {action: "request", request}` says if they confirmed.
5. Ask only when something real is unclear and nothing sensible can be
   picked: which of two different strategies they mean, or a goal their
   settings do not have. One short question, then go on with the answer.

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
own settings are used. `run` is `{"explorers": 1-3, "rounds": 1-5,
"versions_per_explorer": 1-5, "search_limit": 10-60}`; Atlas keeps it inside
those bounds whatever is sent. `visuals` are ids from the plan's `visuals`.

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

## 3b. A conversation, never starting over

After a search is done, keep talking about the same strategy:

- **A question** ("why did it lose in March?"): answer from what is stored,
  no run. `Builder-Results {action: "log", strategy}` has the team's notes,
  its explorers and how many versions there are.
- **A what-if** ("what if the stop were 30%?"): `Builder-Search {action:
  "try", strategy, words, version?}`. One test in seconds, no confirm. It is
  saved as a new version, and `compare` sets it beside the version it came
  from and the best so far, on the eight measures. Show the card; say its
  `said`.
- **"Find something better"**: `Builder-Search {action: "better", strategy,
  words?, explorer?}`. One of its explorers runs one more round in the
  background, no confirm. Its answer comes to the thread and the bell.
- **A new idea** (another symbol, asset or hold) or the full team: the answer
  has `new_idea` and `next`. Make that `start`; the person confirms it, as in 1.

Quick tries are measured on the build years only: say so once. After many
tries, say how many and suggest the Judge (`said` does). Never give a number
that is not in the answer.

## 4. Versions, change, practice, go live

- `Builder-Search {action: "tweak", strategy, words}`: changes it in words.
  The person confirms its plan in Atlas, and the new version lands in Test,
  in the same strategy (also from one that runs live or in practice).
- `Builder-Results {action: "versions", strategy}`: every version, numbered,
  with its measures and which one runs. `{action: "pushes", strategy}`: what
  went live, newest first.
- `Builder-Search {action: "practice", strategy, start?}`: practice money, no
  order. It gives the strategy a Strategy Manager of its own.
- `pause` / `resume`: its practice.
- **Going live is the person's own press, never a tool's.**
  `Builder-Results {action: "accounts"}` lists what may be picked: practice
  and their connected brokers. `Builder-Search {action: "go_live", strategy,
  account_id, search?}` (search: the version) asks them: Atlas shows the
  account and, when a version runs already, the script it runs now and the
  new one; they confirm or decline. The answer is `waiting` with `request`;
  read it with `request`. An account that is not theirs, or none connected:
  a `connect` card with a link. Pass it on; never connect a broker yourself.
  Without `account_id`, `go_live` says if it is time (or how many more days
  and trades of practice it needs) and gives `open`, the page where they
  press Go live. Never say it went live before the answer says so.
- `Builder-Search {action: "rollback", strategy, push}`: back to an earlier
  push; it asks the person the same way.
- `{action: "delete", strategy}`, `{action: "delete_version", strategy,
  search}` and `{action: "delete_push", strategy, push}` ask the person the
  same way: they confirm or decline in Atlas. Never the one that runs.
- `rename` (name) and `share` (on) are done at once. `Builder-Results
  {action: "script", strategy}` opens the script it runs now.
- `{action: "watcher", strategy, on}`: with the Watcher off it says nothing in
  the thread; when the strategy goes off track, the Strategy Builder makes a
  re-tweak and asks the person to confirm its plan; the new version lands in
  Test, and going live still waits for the person.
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

## 6. Running it yourself (an outside agent)

`Builder-Results {action: "template", ...the same as plan}` gives the plan as
one JSON: the breakdown, the team's prompts, the run settings, the steps and
limits, how to spin up that many sub-agents at once, and `choices:
["atlas_runs_it", "i_run_it"]`.

- `atlas_runs_it`: `Builder-Search start`, as in 1 (the person confirms).
- `i_run_it`: your own sub-agents are the explorers, with Builder-Lab
  `brief`, `try`, `check` and `finish`. A `brief` with no search asks the
  person first; once they confirm, `request` has its `got.search_id`. Rules become trades only in Atlas's
  lab, and `finish` runs the chosen ones again there. The finished search
  lands in Test, shown as made outside until that re-run matches.
- The CLI: `atlas strategy plan`, `atlas strategy template ... --save
  plan.json`, `atlas strategy start ... --atlas`, `atlas strategy request`.
