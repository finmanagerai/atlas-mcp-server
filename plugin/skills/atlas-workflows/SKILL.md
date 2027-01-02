---
name: atlas-workflows
description: Build, change, run and review an Atlas workflow, a plan Atlas carries out for the person on a schedule or when an alert goes off. Use when the person wants something done automatically (a morning brief, a setup that trades when a level breaks, signals sent to a group), or asks what a workflow did, how it performed, or to pause, change or delete one.
---

# Atlas workflows

A workflow is the person's plan, written once: what Atlas should read, what it
should decide, and what it should do about it. Atlas then runs it for them, on
a schedule, when an alert goes off, or when they press Run.

This page says what is possible. Nothing below is required unless it says so,
and a workflow with three fields set is a fine workflow.

- `references/tools.md`: every field each workflow tool accepts, with
  `Workflow-Create`'s own field-by-field description in full.
- `references/trade-card-fields.md`: every field of a trade a workflow can
  place, by group, with its allowed values, what it applies to, what happens
  when it is left out, and worked examples (a stock bracket; an option with a
  limit entry, a 50% target, a stop and a close time; a ladder sized by a
  budget; an iron condor; a credit put vertical with a stop on the stock; a
  debit call vertical; an OCO pair).
- `references/trade-card.json`: the same, as `Trigger-Workflow-Schema`
  answers it live (plus the person's own alerts).

## The order that works

1. `Trigger-Workflow-Schema` when the workflow will place a trade or send a
   signal, to see the trade's fields.
2. `Workflow-Preview` with what you intend, so the person sees it as a form
   before anything is saved.
3. `Workflow-Create`. A new workflow is saved **paused**.
4. `Workflow-Open` on the id that comes back, and check it reads the way you
   meant, the trade above all.
5. `Workflow-Update` with `status: "active"` when the person says to turn it
   on. `Workflow-Run` runs it once now, to try it.
   Orders are placed by Atlas's own cloud when the workflow runs, in the
   broker account the person chose, never by you; a run can be held for their
   approval (`preview_before_place`).
6. `Workflow-Logs` for what each run decided and why; `Workflow-Performance`
   for the closed trades and the totals.

Do not have the id? `Workflow-List` has it. Never ask the person to paste one.

## What a workflow is made of

| Part | Field | What it can be |
|---|---|---|
| A name | `name` | Any label |
| What it is for | `purpose` | `analysis` reads and writes up, no broker. `trading` may place orders in the person's account. `draft` works out the trade and tells the person, who places it by hand. `alert_creator` sets up alerts each run, which other workflows can run on |
| What it does | `instruction` | Plain words: what to look at, what to decide, when to do nothing |
| What it reads | `tools` | Tool names, exactly as listed, e.g. `Stock-Quote`. A name that does not exist is dropped without an error |
| A note per tool | `tool_params` | `{ "Stock-Quote": { "notes": "SPY. Is it above yesterday's close?" } }`. One or two sentences on what to ask that tool for in this workflow |
| What it does at the end | `output_tools` | Analysis workflows only: tools to call once it has decided, e.g. `Phone-Notify` |
| The trade | `output_schema` | Optional. `{ "triggers": [ ... ] }`, each entry one trade. See below |
| What starts it | `trigger_source` | `cron` (a schedule), `alert`, `both`, or `manual` (only Run now) |
| When | `schedule`, `timezone` | One line per time. `30 9 * * 1-5` repeats; `once 2026-11-03 09:35` runs that once. Eastern unless `timezone` says otherwise. `run_once_at` takes a list of dates and times and writes the lines for you |
| Which alert | `alert_id`, `alert_ids` | From `List-Alerts`. `alert_max_runs_per_day` caps how often an alert may run it |
| Where it trades | `broker_account_id` | The broker account, from `Broker-Connections`. Needed to turn on a trading workflow |
| On or off | `status` | `paused` (the default) or `active` |
| Who can see it | `visibility` | `private` (the default), `unlisted`, `Atlas-public` |
| Told when it runs | `notify_discord_dm` | `true` (the default) sends the result as a Discord message |
| Check before it acts | `ui_schema.preview_before_place` | `true` holds each run for the person to approve, edit or throw away (`Workflow-Review`) |
| Questions before a manual run | `ui_schema.run_form` | Up to 20 questions the person answers when they press Run now |
| A journal | `journal_enabled`, `journal_instruction`, `journal_cadences` | Notes Atlas writes after trades or runs and reads back on later ones |

## The trade a workflow places

Each entry of `output_schema.triggers` is one trade, a **trade card**: the
same fields the trigger tools take as parameters and a script passes to
`atlas.trade`. Every card needs a what (`symbol`, `asset_class`, and an
option's `option_type`, `strike`, `expiry`), a size (`contracts`, `quantity`,
`spreads` or `bracket_trade_budget`) and an entry (`enter_side`,
`enter_order_type`); on a workflow card `order_strategy` is required too
(`"bracket"` for a stop and/or a target). What it can carry:

- **What**: `symbol`, `asset_class` (`stock` or `option`), and for an option
  `option_type`, `strike`, `expiry`.
- **How much**: `contracts` (options) or `quantity` (shares), **or**
  `bracket_trade_budget`, the most to spend in dollars. One or the other.
  With a budget Atlas counts how many fit at the price actually paid.
- **Getting in**: `enter_side`, `enter_order_type` (`market` or `limit` with
  `enter_limit_price`), and optionally a price to wait for
  (`enter_trigger_operator`, `enter_trigger_value`) or a time (`enter_at_time`).
- **Getting out**: with `order_strategy: "bracket"`, a stop-loss and a
  take-profit, in dollars or percent. The stop is exactly one of
  `bracket_stop_loss_stop_price`, `bracket_stop_loss_stop_pct` or
  `bracket_stop_loss_trailing_pct` (follows the best price and only tightens).
- **Taking profit in steps**: `bracket_take_profit_levels`, a list such as
  `[{"pct": 30, "quantity": "50%"}, {"pct": 70, "quantity": "remaining"}]`.
  All levels in percent or all in dollars, never mixed. The last one takes
  whatever is left.
- **A time to be out by**: `exit_at_time`.
- **Enter by and Close by** (optional): `bracket_enter_by` ends an entry that
  has not filled by then (a part fill keeps what it bought, and that is
  managed); `bracket_close_by` sells whatever is held at market by then. Each
  is `"today"`, `"HH:MM"` (New York, today), a date (`"2026-12-24"`: that
  day's close, and Close by sells shortly before it) or a date and time. Not
  after the contract's last day. Left out, the entry waits
  until it fills, is cancelled or the workflow's day ends. The author's choice:
  a run never makes one up. A fixed date that has passed stops the run with a
  clear message, so prefer `"today"` or a time for a workflow that repeats.
- **Either/or**: give two trades a `label` each and list the other's label in
  `cancels_labels`, and whichever fills first cancels the other (a call and a
  put on the same level).
- **Let Atlas pick the tickers**: `output_schema.trades_mode: "auto"` with
  exactly one entry as a template and its `symbol` left empty. Whatever is
  fixed on that entry (a stop, a size, a budget) applies to every trade a run
  makes.

Leave a value out, or set it to null, where the run should decide it. Never
invent a size, a budget or a stop the person did not ask for.

## Sizing by money, auto sizing and the circuit breaker

Only what the person asked for; never invent a size, a budget or a step.

| The person says | Do |
|---|---|
| "Up to $500 a trade" | Card `bracket_trade_budget: 500`, and leave `contracts` / `quantity` out |
| "Start at 40% of my account, never over $1,000, after 2 losses put in 25% less" | `bracket_trade_budget: 1000`, `bracket_auto_size: {"start": "account", "account_pct": 40, "down_after": 2, "down_by": 25, "down_unit": "pct"}` |
| "Stop for the day if I lose $300" | `bracket_auto_size.pause_loss: {"amount": 300, "unit": "usd", "resume": "tomorrow"}` |
| "Stop when I am up 2%, for a week" | `bracket_auto_size.pause_profit: {"amount": 2, "unit": "pct", "resume": "week"}` |
| "Turn it back on" (after a pause) | `Workflow-Update` `patch: {"status": "active"}` |

- `bracket_auto_size` goes only beside `bracket_trade_budget` (Workflow-Create
  / Workflow-Update). `start` is `"amount"` (the amount typed) or `"account"`
  (`account_pct`, 1-100, of the account's value at entry, never over the
  amount typed). `down_after` / `up_after` N losses / wins in a row, then
  `down_by` / `up_by` in `down_unit` / `up_unit` (`"pct"` or `"usd"`): one
  step, back to the start after the opposite result, never under one
  contract. Worked out when the order enters.
- The breaker: `pause_loss` / `pause_profit` `{amount, unit: "usd"|"pct",
  resume: "tomorrow"|"week"|"manual"}` (`manual`, the default, waits to be
  turned back on). When today's closed P&L (Eastern day) reaches it the
  workflow pauses; open trades keep their stops and targets. With followers,
  it stays on for them and only the owner's own entries are skipped. Atlas
  tells the person once, in their own zone ("until tomorrow's open (8:30 AM
  CT)"), and again when it comes back.
- **On a copy of somebody's workflow** the person's own size lives in
  `Workflow-Update` `execution_overrides`: `{"budget_cents": 50000}` ($500,
  in cents) and beside it their own `auto_size` (same object). Their own
  conditions go in top-level `trade_filters` (the `atlas-signals` skill lists
  them); `{}` clears, and they only skip a trade, never change it. Neither
  stops the copy following its author.
- Schedule lines must be at least 2 minutes apart; a closer one is refused at
  save.

## Trade settings

`Workflow-Trade-Settings` is the website's **Trade settings** (the first line
of a workflow row's More menu: one sheet, one Save). It works for the
workflow's author and for a follower's copy, live or paused. It reads and
writes the workflow's own values, so it always matches the workflow editor.
Call it with only `workflow_id` first: the answer says whether they wrote it
or follow it, and lists the trade cards (label, kind, OCO / OEO group, size
now). Then send only what they asked for.

| When the person asks | Do with `Workflow-Trade-Settings` |
|---|---|
| "3 contracts on every trade" / "$500 a trade" | `size: {"scope": "all", "mode": "count", "count": 3}` or `{"scope": "all", "mode": "budget", "budget_dollars": 500}` |
| "More on the call leg than the put leg" | `size: {"scope": "per_card", "cards": [{"label": "Call leg", "mode": "budget", "budget_dollars": 500}, {"label": "Put leg", "mode": "budget", "budget_dollars": 200}]}`, labels from the read |
| "Sell everything at TP2" | `take_all_at_tp: 2`. Later targets then do nothing for them; no target moves. `0` turns it off |
| "Message me its trades" | `notify: {"dm": true}` |
| "Use my other account" | `broker_account_id` |
| "Also trade it on Robinhood at $300" | `add_accounts: [{"account_id": "...", "budget_dollars": 300}]` (or `"contracts": 2`): adds that account or changes its size, keeps the others. Each extra account is its own order beside the main one |
| "Take Alpaca off it" | `remove_accounts: ["<its account_id>"]`: only that one comes off. `accounts` replaces the whole list |
| "No more than 3 trades a day" | `max_trades_per_day: 3` (`0` = no limit). Only a workflow that places trades |
| "Only SPY and QQQ" | `trade_filters` (the Filter trades keys in the `atlas-signals` skill); `{}` clears |
| "Put in less after losses" / "stop for the day if I lose $300" | `auto_size` with `pause_loss` / `pause_profit`, only beside a budget; `{}` turns it off |
| "Don't let the author close mine" (a follower) | `allow_owner_close: false` |

It moves where real orders go and how big they are: change it only when the
person asks, and read it back after.

**A script workflow has no trade card.** When `Workflow-Open` says
`decided_by: "script"`, its trades are `atlas.trade(...)` calls in its
`main.py`, and `output_schema` is usually empty. To say what it does or what
it trades, read the script (`Workflow-Files`, `action: "read"`,
`path: "main.py"`); to see what it traded, `Workflow-Logs` (each run's
`ai_decision.script`) and `List-Trading-Triggers` with its `workflow_id`
(`made_by: "workflow_script"`). Never write a trade card for one. The skill
atlas-script-workflows has the rest, including copying a script's trade.

## Templates

These are shapes to start from, not rules. Change anything.

**A brief every weekday morning (reads only):**

```json
{
  "name": "Morning market brief",
  "purpose": "analysis",
  "trigger_source": "cron",
  "schedule": "30 9 * * 1-5",
  "tools": ["Multi-Timeframe-Price-Overview", "Stock-Quote", "Earnings-Calendar", "Web-Search"],
  "tool_params": {
    "Multi-Timeframe-Price-Overview": { "notes": "SPY. The trend and the levels that matter today." },
    "Stock-Quote": { "notes": "Each name on my list. What moved overnight." },
    "Earnings-Calendar": { "notes": "Today. Who reports." },
    "Web-Search": { "notes": "This morning's market headlines and what is moving each name." }
  },
  "instruction": "Write a short brief: the index trend, then one line per name on my list (AAPL, NVDA, MSFT) with what changed and why it matters."
}
```

**A trade when an alert goes off (the person approves each one first):**

```json
{
  "name": "SPY call on the breakout",
  "purpose": "trading",
  "trigger_source": "alert",
  "alert_id": "<an alert's id, from List-Alerts>",
  "alert_max_runs_per_day": 1,
  "broker_account_id": "<the account, from Broker-Connections>",
  "tools": ["Stock-Quote", "Options-Chain"],
  "tool_params": {
    "Stock-Quote": { "notes": "SPY. Confirm it is still above the level the alert watched." },
    "Options-Chain": { "notes": "SPY, the nearest expiry. The call closest to the price." }
  },
  "instruction": "When the alert goes off and SPY is still above the level, buy the call nearest the price. If it has fallen back under, do nothing and say why.",
  "output_schema": {
    "triggers": [
      {
        "symbol": "SPY",
        "asset_class": "option",
        "option_type": "call",
        "strike": null,
        "expiry": null,
        "bracket_trade_budget": 500,
        "enter_side": "buy_to_open",
        "enter_order_type": "market",
        "order_strategy": "bracket",
        "bracket_stop_loss_stop_pct": -30,
        "bracket_take_profit_levels": [
          { "pct": 30, "quantity": "50%" },
          { "pct": 70, "quantity": "remaining" }
        ]
      }
    ]
  },
  "ui_schema": { "preview_before_place": true }
}
```

**A workflow that asks before it runs (pressed by hand):**

```json
{
  "name": "Size up a stock",
  "purpose": "analysis",
  "trigger_source": "manual",
  "tools": ["Stock-Quote", "Multi-Timeframe-Price-Overview", "Options-Flow", "Earnings-Dates"],
  "instruction": "For the stock I name: the trend, where the options money is going, and when it next reports. End with what would change the picture.",
  "ui_schema": {
    "run_form": {
      "enabled": true,
      "fields": [
        { "id": "sym", "label": "What stock are you looking at?", "type": "text", "required": true, "options": [] }
      ]
    }
  }
}
```

## Changing, pausing and removing

- `Workflow-Update` takes a `patch` with only what is changing. Everything
  left out stays as it is.
- A paused workflow is turned back on with `Workflow-Restore`.
- `Workflow-Review` shows a run that is waiting for approval, and places it,
  edits it or throws it away. `reason` (optional) is why, in the person's own
  words: the workflow reads it at its next run, and it is in the journal.
- `Workflow-Abort` stops a run in progress.
- `Workflow-Journal` reads and edits the journal; `Workflow-History` shows
  earlier versions and puts one back.
- `Workflow-Discover` and `Workflow-Import` find a public workflow and make
  the person a copy that follows its author. `Workflow-Follow` makes that copy
  their own, or follows the author again.
- **A follower does not run it.** The author's runs bring the trades, so
  `Workflow-Run` on a copy that follows is refused (`follows_author`). To stop
  getting them, the person unsubscribes; to run it themselves, they make the
  copy their own. Changing what it trades (a target, a stop) makes it their
  own too; their broker, size, budget and filters do not.
- `Workflow-Delete` removes one for good. Only when the person asks.

## What to keep in mind

- A trading workflow that is on places real orders in the person's account by
  itself. Turn one on only when they say so, and tell them what it will do.
- Changing an active workflow changes what its next run does. Say what you
  changed.
- If other people follow the person's workflow, their copies take the change
  too.
