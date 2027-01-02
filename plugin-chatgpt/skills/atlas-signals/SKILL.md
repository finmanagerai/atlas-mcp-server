---
name: atlas-signals
description: Read signals on Atlas, where a signal is one trade idea written down in full and shared with a board or a group. Use when the person wants to see what was posted on the community board or in a group they follow, look at one signal, find public groups, or see how a group's signals have done.
---

# Reading signals

A signal is one trade somebody is calling: what to buy, where to get in, where
to take profit, where to get out, and how much. It is posted to the community
board or to a group, and the people who follow it can take it.

From here signals are **read**, and the person's **trade settings** are
changed (below). Posting one, changing one, taking one into an account,
following a group and switching on automatic taking are done in Atlas itself,
on the dashboard. When the person asks for one of those, say so and point
them there.

`references/tools.md` lists every field each of these tools accepts.

## What can be read

| The person asks | Tool |
|---|---|
| What is on the board, or in one group | `Signal-List`: `board` is `community` or `private`, or pass one `group_id`. It reads a page at a time |
| One signal in full | `Signal-Show` |
| Which groups they own, follow or may read | `Signal-Groups` |
| Which signals are waiting on their own answer | `Signal-Pending`. They answer on the dashboard |
| Public groups they could follow | `Signal-Discover` |
| How a group's signals have done | `Signal-Group-Performance` |
| Which of their filters a signal breaks right now | `Signal-Filter-Check` with its `signal_id`. Say which in plain words |

## Reading one well

- A signal's **entry** is where to get in; its **targets** are where to take
  profit, in order; its **stop** is where to get out. On an option, a dollar
  level is the stock's price and a percent is on the option's own price.
- A signal can be one of a **linked pair**: when one side fills, the other is
  cancelled, or the other only starts once the first has filled. The signal
  says which.
- A signal says whether it has been entered and how far it has got. Say what it
  shows; do not guess at what happened after.
- Somebody else's signal is their call, not advice from Atlas. Say what it is
  and what its record shows; the decision is the person's.

## Trade settings: change them with `Signal-Trade-Settings`

Call it with no arguments first: it lists their accounts (`accounts`, each
with its id) and every group they follow, pay for or own,
with what is saved on each. Then send only what they asked for, with that
`group_id`. Here a save changes the settings only: nothing is placed, orders
already waiting stay as they are, and the next signal uses what was saved.
Switching on **Take every signal automatically** (`accept_mode: "auto"`) is
done on the dashboard; say so.

| The person asks | Send |
|---|---|
| "$300 a signal" / "3 contracts" | `max_per_trade: 300` or `contracts: 3` (`0` clears it) |
| "Also put this group on Robinhood at $300, keep my other brokers" | `add_accounts: [{"account_id": "<Robinhood's id>", "budget_dollars": 300}]` (or `"contracts": 2`). It adds that account, or changes its size, and keeps the others. For two groups, one call each |
| "Take Alpaca off that group" | `remove_accounts: ["<its id>"]`. Only that one comes off |
| "Use my other account for this group" | `broker_account_id` (`"default"` goes back to the default) |
| "Stop for the day if I lose $200" | `pause_loss: {"amount": 200, "unit": "usd", "resume": "tomorrow"}` (`pause_profit` the same; `{}` turns one off) |
| "Only SPY, nothing over $3 a contract" | `trade_filters: {"symbols": ["SPY"], "max_contract_cost": 3}` (`{}` clears; `group_id` `"community"` for the board) |
| "Sell everything at TP2" | `take_all_at_tp: 2` (`0` turns it off) |
| "Message me this group's trades" | `dm_trades: true` |

A group they pay for takes only `max_per_trade`, `accept_mode: "manual"`,
`trade_filters` and `dm_trades`; its orders go to their default account
(`broker_account_id` without `group_id`). `Signal-Broker` reads or sets that
default account.

## What each setting does (new on Nov 7, 2026)

| The person asks | What to tell them |
|---|---|
| "Put $250 into each signal" / "3 contracts" | Trade settings: the **Contracts** row. A count, or **Size this trade by an amount of money** and **Most to put into this trade**: Atlas buys as many as fit under it, never more. |
| "Put in less after losses, more after wins" | With money on, the **Auto sizing** row: start from the amount or a % of the account (never over the amount); after N losses in a row put in less by % or $, after N wins more; one step, then back after the opposite result; never under one contract. |
| "Stop taking signals for the day if I lose $200" | **Auto sizing** page, **Circuit breaker**: pause when the day's loss (or profit) reaches a % of the account or $; then **Back tomorrow** (next trading day, 9:30 AM ET), **For a week** or **Until I turn it on**. Automatic taking of that group stops, they are told once, and it comes back by itself. Open trades keep their stops. Back on early: switch **Take every signal automatically** on again. |
| "Only SPY", "nothing over $3 a contract", "not on FOMC days" | **Filter trades** at the bottom of Trade settings: 28 filters (kinds, bid/ask spread, rating, open interest, volume, cost per contract, expiry, entry slip, late entry, earnings, big news days, trades a day, open trades, IV, delta, strike, symbols, time window, days, stock move, gap, day direction, VIX, theta, buying power, pause after a loss, stock price). A filter only skips a signal, never changes it; market filters are judged when the signal would go in and skip only when the number can be read; a skipped signal sends one notice naming the filter. Filters never stop a signal taken by hand: the take shows which filters it breaks and offers **Take anyway**. When the person asks before taking one, call `Signal-Filter-Check` and say which it breaks. |
| "Sell everything at TP2" | Trade settings for that group: the target at which everything still held is sold. Later targets do nothing for them; no target moves. |
| A group they own: their own order on the signals they post | The **Trade settings** button on Signals: the account, the size, auto sizing, the circuit breaker (the signals still post to followers while it is tripped, and they can turn their own orders back on there), and the target at which everything still held is sold. |

Every step, with pictures: https://www.mind-vest.io/atlas/setup-guide/whats-new-nov-7
