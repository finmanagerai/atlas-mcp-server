---
name: atlas-signals
description: Post, read, take and manage signals on Atlas, where a signal is one trade idea written down in full and shared with a board or a group. Use when the person wants to post a trade call, read what was posted, take a signal into their own account, follow a group, or change how signals are handled for them.
---

# Signals

A signal is one trade somebody is calling: what to buy, where to get in, where
to take profit, where to get out, and how much. It is posted to the community
board or to a group, and the people who follow it can take it.

This page says what is possible. Almost every field is optional: a signal can be
as little as a contract and "take it now".

- `references/play.json`: every field of a signal, the rule about units, and
  worked examples. `Signal-Schema` answers with the same thing live.
- `references/tools.md`: every field each signal tool accepts.

## Posting one

1. `Signal-Groups` for where the person can post: the community board, and
   the groups they own or may post in. Use an id from it as `group_id`; leave
   `group_id` out for the board.
2. `Signal-Post` with what the person said, and nothing they did not say.
3. To change one that is up, `Signal-Update`, not a second post: posting again
   leaves both on the board. `Signal-Delete` takes one down.

Posting is a real action. The signal is visible to other people at once, people
who chose automatic taking get an order placed for them, and with
`trade_for_me` the person's own order goes in too. Post only what they said.

### What a signal can carry

| Part | Fields | Notes |
|---|---|---|
| The contract | `symbol`, `asset_class` (`option` or `stock`), `side`, `option_type`, `strike`, `expiration_date` | Only `symbol` is required |
| Getting in | `entries` (`[{ "price": 2.10 }]`) or `entry`, with `entry_unit` | Leave empty for "take it now, at market" |
| Taking profit | `tps` (`[{ "target": 50, "quantity": "50%" }, ...]`) with `tp_unit` | `quantity` is `"50%"`, a count, or `"remaining"`; the last takes what is left |
| Getting out | `stop` with `stop_unit` | Written as a positive number |
| How much | `contracts` or `quantity`, **or** `trade_budget` in dollars | One or the other |
| When | `enter_at`, `exit_at` | Optional times to get in by, or be out by |
| Its last day | `enter_by`, `close_by` | Optional. An entry not filled by `enter_by` ends; what is held is sold at market by `close_by`. `"today"`, `"HH:MM"` (New York), a date, or a date and time. Every taker's order carries them |
| Why, and how sure | `reason`, `score` (1 to 10) | A signal with no score counts as 10 |
| Where | `group_id` | Empty for the community board |
| In it yourself | `trade_for_me`, `broker_account_id` | Places the author's own order |
| Two trades, one idea | `second_leg`, `link_mode` | `"oco"`: whichever fills first cancels the other. `"oeo"`: the second starts only once the first fills |
| A spread (several legs, one trade) | `spread` | Vertical, iron condor, butterfly, iron butterfly, straddle or strangle as ONE signal: every taker gets every leg as one order. Leave `strike`, `option_type`, `entries`, `tps` and `stop` out; the fields are in Signal-Schema's `spread_plays` |

### The one thing that goes wrong: units

Every number has a unit field saying what it is measured in. On a 780 call:

- `2.10` is the option's own price: `"contract"`
- `773` is the stock's price: `"price"`
- `50` is a percentage: `"pct"`

`entry_unit` is `contract` or `price`. `tp_unit` is `pct`, `contract` or
`price`. `stop_unit` is those three or `trail` (a stop that follows the best
price). When what the person said does not settle it, ask them. A wrong unit
is a different trade.

### Templates

**Buy the calls at a price, two targets, a stop:**

```json
{
  "symbol": "SPY", "option_type": "call", "strike": 780, "expiration_date": "2026-11-20",
  "entries": [{ "price": 2.10 }], "entry_unit": "contract",
  "tps": [{ "target": 50, "quantity": "50%" }, { "target": 100, "quantity": "remaining" }],
  "tp_unit": "pct",
  "stop": 30, "stop_unit": "pct",
  "reason": "Holding above yesterday's high with call buying on the tape.",
  "score": 7
}
```

**Wait for the stock to pull back, then buy:**

```json
{
  "symbol": "SPY", "option_type": "call", "strike": 780, "expiration_date": "2026-11-20",
  "entries": [{ "price": 773 }], "entry_unit": "price", "entry_operator": "lte",
  "tps": [{ "target": 50, "quantity": "remaining" }], "tp_unit": "pct",
  "trade_budget": 500
}
```

**Take it now, the author will call the exit:**

```json
{ "symbol": "SPY", "option_type": "put", "strike": 772, "expiration_date": "2026-11-20", "entries": [], "tps": [] }
```

**A call and a put on the same level, whichever fills first:**

```json
{
  "symbol": "SPY", "option_type": "call", "strike": 780, "expiration_date": "2026-11-20",
  "entries": [{ "price": 781 }], "entry_unit": "price", "entry_operator": "gte",
  "second_leg": {
    "symbol": "SPY", "option_type": "put", "strike": 778, "expiration_date": "2026-11-20",
    "entries": [{ "price": 777 }], "entry_unit": "price", "entry_operator": "lte"
  },
  "link_mode": "oco"
}
```

## Reading and taking

- `Signal-List` reads a board a page at a time: `board` is `community` or
  `private`, or pass one `group_id`. `Signal-Show` shows one signal.
- `Signal-Take` takes a signal into the person's own account. It can carry
  their own size (`contracts`), their own limit for the trade
  (`max_per_trade`), and the account. Taking places a real order.
- Before you take a signal by hand for them, call `Signal-Filter-Check` with its
  `signal_id`. If it breaks any of their filters, say which in plain words
  and take it only if they still want it ("take anyway"). Filters never stop
  a hand take.
- `Signal-My-Order` changes or pulls the person's own order on a signal.
- `Signal-Pending` and `Signal-Answer` are for signals waiting on the person's
  yes or no. Ask "are you sure?" first, as the app does. Send the `revision`
  of the signal they saw: if the author changed it since, nothing is placed and
  the answer is code `changed` with `changes` (what, was, now). Tell them what
  changed and ask again. `reason` is optional: why, in their own words, kept
  with their answer. Never make one up.
- An answer nobody gave ends by itself when its time is up. Then there is
  nothing to take from the waiting list.

## Sizing, the breaker and filters for a follower

| The person says | Do |
|---|---|
| "Post it, $500 of it" | `Signal-Post` `trade_budget: 500` (never with `contracts`/`quantity`). A spread: `trade_budget` sizes by what one spread can lose |
| "Size my own order from my account" (author) | `Signal-Post` `auto_size` beside `trade_budget`: `{"start": "account", "account_pct": 40}`. It sizes the poster's own order only |
| "Never more than $300 a signal for me" | `Signal-Trade-Settings` `max_per_trade: 300` (with `group_id` for one group) |
| "Stop taking this group's signals if I lose $200 today" | `Signal-Trade-Settings` `group_id`, `pause_loss: {"amount": 200, "unit": "usd", "resume": "tomorrow"}` (`pause_profit` the same; `{}` turns one off) |
| "Turn it back on" | `Signal-Trade-Settings` `group_id`, `accept_mode: "auto"` |
| "Only puts, rated 7+, tight spreads" | `Signal-Trade-Settings` `group_id` (`"community"` for the board), `trade_filters: {"kinds": ["puts"], "min_score": 7, "max_spread_pct": 10}` |
| "Sell everything at TP2" (a group they follow or own) | `Signal-Trade-Settings` `group_id`, `take_all_at_tp: 2`. Later targets do nothing for them; no target moves. `0` turns it off |
| "Also put this group's signals on Robinhood, $300 each" (a group they follow or own) | `Signal-Trade-Settings` `group_id`, `add_accounts: [{"account_id": "<from the read>", "budget_dollars": 300}]` (or `"contracts": 2`). It adds that account, or changes its size, and keeps the others. For two groups, one call each |
| "Take Alpaca off that group" | `Signal-Trade-Settings` `group_id`, `remove_accounts: ["<its account_id>"]`. Only that one comes off |

Account ids come from `Signal-Trade-Settings` with no arguments (`accounts`);
each group's extra accounts are in its `trade_settings.accounts`. `accounts`
replaces the whole list: send it only when the person names every account.
A group they pay for takes only `accept_mode` and `max_per_trade`.

## Trade settings for a group the person owns

On the website a group owner has a **Trade settings** button on Signals. It
sets the owner's OWN order on the signals they post there, with
`Signal-Trade-Settings` and that `group_id`:

| When the person asks | Do |
|---|---|
| "Put my own signals in my other account" | `broker_account_id` |
| "$400 of each of my signals" / "2 contracts" | `max_per_trade: 400` or `contracts: 2` (0 goes back to what each signal says) |
| "Size mine up and down with my record" | `auto_size`, only with `max_per_trade` |
| "Stop my own orders if I lose $300 today" | `pause_loss: {"amount": 300, "unit": "usd"}` (`pause_profit` the same). The signals still post to followers |
| "Turn my own orders back on" (after the breaker) | `resume_own_orders: true` |
| "Sell everything at TP2" | `take_all_at_tp: 2` |

- A breaker trip switches that group to taking by hand (`accept_mode
  manual`) until it comes back (`resume` `"tomorrow"`, `"week"` or
  `"manual"`); Atlas tells the person once, in their own zone.
- `trade_filters` only SKIP a trade, never change it. The whole set replaces
  what was saved, `{}` clears it. Never on an author's own row; the author is
  never filtered. Filters never stop a hand take: the website shows which
  filters it breaks and offers "Take anyway", and you call
  `Signal-Filter-Check` first and say which it breaks (above). A skipped signal
  sends ONE notice naming the filter.
- The keys: `kinds` (calls/puts/shares/spreads), `max_spread_pct`,
  `min_score` (1-10), `min_open_interest`, `min_volume`,
  `max_contract_cost` / `min_contract_cost` ($), `expiry {from_days, to_days,
  mode: only|block}`, `max_entry_slip_pct`, `max_age_minutes`,
  `earnings_days`, `skip_news_days: true` (FOMC, CPI, jobs days), `max_trades_per_day`,
  `max_open_trades`, `iv {min, max}` (%), `delta {min, max}`, `strike {from,
  to, mode}`, `symbols []`, `window {from, to}` (the person's zone), `days`
  (mon..fri), `max_day_move_pct`, `max_gap_pct`, `day_direction`
  (with|against), `vix {min, max}`, `max_theta` ($/day),
  `max_buying_power_pct`, `loss_pause_minutes`, `stock_price {min, max}`.
- Open interest, expiry, strike, IV, delta and theta are options only (a
  spread: each leg, net delta and theta). Market filters are checked at the
  entry and skip only when the number is readable; `max_contract_cost` skips
  a signal whose price cannot be known.

## Groups and following

- `Signal-Discover` finds public groups. `Signal-Follow` follows one or stops,
  and sets how its signals are handled: `accept_mode` is `manual` (the default:
  nothing is placed, each signal is taken by hand) or `auto` (each new signal is
  placed for the person, sized from their budget).
- `Signal-Trade-Settings` reads and saves the person's defaults: which
  account, the budget for one trade (`max_per_trade`), and per group the
  breaker and `trade_filters` (above).
- **Pause instead of leaving or deleting**: `Signal-Trade-Settings` with
  `group_id` and `paused: true`, sent by itself; `paused: false` resumes. A
  group they follow or pay for: nothing new is taken for them and they are not
  messaged about new signals; every setting is kept. A group they own: nobody can
  post to it until they resume, so ask first, it reaches every follower. Either
  way an order still waiting for its entry is held and comes back on resume,
  and open trades keep their stop and targets. Offer it when they say "stop
  these for a while". The list says `paused`, and `owner_paused` when it is the
  owner's. An agent is paused with `Agent-Task-Manage` (stop, resume), a
  workflow with `Workflow-Operate`.
- `Signal-Group-Create`, `Signal-Group-Change` and `Signal-Group-Performance`
  are for a group the person runs.
  Making a Signal public or private, or deleting one, waits for the person's
  Yes in Atlas: give them the link and say it is waiting. A name, tags and
  trade settings change at once.

## Once a signal is a trade

Only the author steers it: `Trade-Take-Profit` and `Trade-Edit-Exit` are the
author's. Somebody who took a signal can close their own position with
`Trade-Close`. See the `atlas-triggers-and-trades` skill.

## What to keep in mind

- Ask for targets. A signal with none is allowed, and is rarely what was meant.
- Never send a size and a budget together.
- Switch a follow to `auto` only when the person asks for it: from then on
  orders are placed for them without a question each time.
