# Atlas tools

GENERATED from the live server. Do not edit by hand: it is rewritten from
the same list the server hands to every client, so it cannot fall behind.

215 tools at `https://atlasmcp.finmanagerai.com/mcp`. The names are the
ones your client shows (some add a prefix of their own, such as `mcp__atlas__`).

Each tool says what it can do at its worst, and your client uses that to
decide when to ask you first:

- 🟢 **reads** (110): looks something up and changes nothing.
- 🟡 **adds** (31): makes something new of yours (a preview, a
  folder, a copy) and touches nothing else.
- 🟠 **changes** (38): changes or removes something of yours.
- 🔴 **acts** (36): can send or change a real order, start a run,
  or change what other people see. Only on your say-so.

## Stocks

| Tool | | What it does |
|---|---|---|
| `Multi-Timeframe-Price-Overview` | 🟢 reads | Generate three price charts at once: daily (3 months), weekly (1 year), and hourly (5 days). |
| `Price-Data-OHLCV` | 🟢 reads | Get OHLCV historical bars as JSON (not a single live spot price). |
| `Stock-Quote` | 🟢 reads | Get a real-time UNDERLYING stock quote (not an option contract). |

## Options

| Tool | | What it does |
|---|---|---|
| `Historical-Contract-Greeks` | 🟢 reads | Day-by-day price history, greeks and VOLUME for ONE option contract. |
| `Historical-Options-Chain` | 🟢 reads | The options chain as it stood on a PAST date: daily prices and VOLUME. |
| `Option-Expiration-Dates` | 🟢 reads | List available option expiration dates for a symbol. |
| `Options-Chain` | 🟢 reads | Full options chain — many strikes and sides for one or more expirations. |
| `Single-Option-Quote` | 🟢 reads | Fetch live option contract quote(s). |
| `Spread-Quote` | 🟢 reads | A spread's legs and its price NOW: each leg's bid and ask, and the spread's natural net (the side each leg would really trade at: sold legs at the bid, bought legs at… |

## Greek Exposure

| Tool | | What it does |
|---|---|---|
| `Greek-Exposure-Heatmap` | 🟢 reads | Greek exposure heatmaps for one symbol — pick which Greeks to render. |
| `Greek-Exposure-Multi-Expiration` | 🟢 reads | Net Gamma / Delta / Vanna / Theta exposure DATA grid (no chart) across MULTIPLE expirations for one symbol — the OI-weighted per-strike numbers. |
| `Greek-Exposure-Single-Expiration` | 🟢 reads | NET Greek exposure grid for exactly ONE expiration (one chain fetch). |
| `Net-Exposure-Charts` | 🟢 reads | Net exposure bar charts for one symbol — pick which metrics to render. |
| `Put-Call-Ratio` | 🟢 reads | Call vs put OPEN INTEREST (plus today's volume) for one symbol, over an expiry window and a strike window, read as who LEADS and by how much. |

## Options Flow

| Tool | | What it does |
|---|---|---|
| `Options-Flow` | 🟢 reads | Return options-flow trades — a historical record of the trades that printed. |
| `Options-Flow-Contract` | 🟢 reads | Per-hour premium histogram for a single options contract. |
| `Top-Volume-and-OI-Contracts` | 🟢 reads | Ranked list of highest-volume or highest-open-interest contracts. |
| `Unusual-Flow-Ratio` | 🟢 reads | Net call-vs-put POSITIONING from one session of unusual options flow. |
| `Volume-and-OI-Charts` | 🟢 reads | Volume and/or open-interest bar charts for one symbol. |

## Charts

| Tool | | What it does |
|---|---|---|
| `Chart-Vision-Analysis` | 🟢 reads | Answer questions about Atlas charts (Greek heatmaps, net exposure bars, price candles, volume, open interest). |
| `Multi-Chart-View` | 🟢 reads | Advanced: combine different chart families and/or symbols in one call (charts= JSON array). |
| `Price-Chart` | 🟢 reads | Candlestick price chart with volume + optional indicators. |

## Fundamentals

| Tool | | What it does |
|---|---|---|
| `Balance-Sheet` | 🟢 reads | Balance sheet for a symbol. freq is 'yearly' or 'quarterly'. |
| `Financial-Metrics` | 🟢 reads | Get basic financial metrics for a stock (P/E, margins, growth, etc.). |
| `Income-Statement` | 🟢 reads | Income statement for a symbol. freq is 'yearly' or 'quarterly'. |

## Estimates

| Tool | | What it does |
|---|---|---|
| `Analyst-Price-Targets` | 🟢 reads | Analyst price target summary (low, high, mean, median) for a symbol. |
| `EPS-Estimates` | 🟢 reads | EPS estimates for upcoming periods. |
| `EPS-Trend` | 🟢 reads | EPS trend for a symbol. |
| `Growth-Estimates` | 🟢 reads | Analyst growth estimates across horizons for a symbol. |
| `Revenue-Estimates` | 🟢 reads | Revenue estimates for upcoming periods. |

## Calendar

| Tool | | What it does |
|---|---|---|
| `Earnings-Calendar` | 🟢 reads | Get the earnings calendar for a date range, optionally filtered by a single symbol. |
| `Earnings-Dates` | 🟢 reads | Earnings dates for a symbol; limit caps how many rows are returned. |
| `Economic-Calendar` | 🟢 reads | The dates of the US events that move the whole market: FOMC meetings, the CPI report and the jobs report. |
| `IPO-Calendar` | 🟢 reads | Get the IPO calendar for a date range. |

## Ownership

| Tool | | What it does |
|---|---|---|
| `Insider-Transactions` | 🟢 reads | Get insider transactions for a given stock symbol. |
| `Institutional-Holders` | 🟢 reads | Institutional holders for a symbol. |
| `SEC-Filings` | 🟢 reads | Get recent SEC filings (10-K, 10-Q, 8-K, etc.) for a given stock symbol. |
| `Senate-Lobbying-Data` | 🟢 reads | Get US political lobbying data for a company. |

## Brokerage

| Tool | | What it does |
|---|---|---|
| `Account-Activity` | 🟢 reads | Show recent ACTIVITY on the caller's account — every workflow RUN (its reasoning, what it decided, and any error) plus the TRADES those runs fired — newest first. |
| `Account-Balances` | 🟢 reads | Cash balance, buying power, and equity for one linked brokerage account. |
| `Account-Holdings` | 🟢 reads | Everything held in one linked brokerage account: stocks, ETFs, options, crypto and more. |
| `Account-Symbol-Lookup` | 🟢 reads | Resolve how a ticker is represented inside a linked brokerage account (instrument id and related fields). |
| `All-Account-Holdings` | 🟢 reads | Everything held across ALL linked brokerage accounts: stocks, ETFs, options, crypto and more, each tagged with the account it is in. `accounts` lists every account with… |
| `Broker-Connections` | 🟢 reads | List all connected brokerage accounts for the authenticated user. |
| `Transaction-History` | 🟢 reads | Transaction history for one linked brokerage account. |

## Trading — Orders

| Tool | | What it does |
|---|---|---|
| `Cancel-Order` | 🔴 acts | Cancel one order, staged or already sent. |
| `List-Preview-Orders` | 🟢 reads | List the user's recent staged/placed/failed orders. |
| `Place-Order` | 🔴 acts | Send an order to the user's own connected broker account. |
| `Preview-Multiple-Orders` | 🟡 adds | Preview multiple orders at once — e.g. buy 5 NVDA, 5 MSFT, and 5 ASML in one shot. |
| `Preview-Order` | 🟡 adds | Stage an order for the user to review. |

## Trading — Triggers

| Tool | | What it does |
|---|---|---|
| `Create-Trading-Trigger` | 🔴 acts | Arm a trade: Atlas watches it and places it at the broker by itself. |
| `Delete-Trading-Trigger` | 🟠 changes | Delete a trading trigger. |
| `List-Fired-Triggers` | 🟢 reads | List the user's completed (fired) triggers from the archive. |
| `List-Trading-Triggers` | 🟢 reads | List the user's trading triggers — watching (is_active=true), paused, and saved PREVIEWS (is_active=false with rule._preview). |
| `Preview-Trading-Trigger` | 🟡 adds | Check a trade and save it as an unarmed PREVIEW for the person to approve; nothing is sent. |
| `Reactivate-Trigger` | 🔴 acts | Move a fired trigger from the archive back to the active triggers table, resetting it to phase='enter' so it starts monitoring prices again from scratch. |
| `Trigger-Workflow-Schema` | 🟢 reads | Every field of a TRADE CARD, the shape the trigger tools, Workflow-Create (output_schema.triggers) and a script's atlas.trade all take: type, allowed values, group… |
| `Update-Trading-Trigger` | 🔴 acts | Edit one trading trigger in place: pass trigger_id and ONLY the trade card fields you are changing (e.g. bracket_stop_loss_stop_price, bracket_take_profit_limit_pct… |

## Trades in progress

| Tool | | What it does |
|---|---|---|
| `Trade-Cancel-Entry` | 🔴 acts | Take an order OFF before it fills. |
| `Trade-Close` | 🔴 acts | Close a position NOW — everything still open on it, at market. |
| `Trade-Edit-Entry` | 🔴 acts | Change an order that is still waiting to enter, or turn back on an order that was taken off before it filled. |
| `Trade-Edit-Exit` | 🔴 acts | Move a LIVE trade's stop or targets — the pencil on the trade card, from the chat, the CLI or the API. |
| `Trade-Sell-Part` | 🔴 acts | Sell PART of a position now, at market (e.g. half), or at a LIMIT price (your own trade: it waits until the bid reaches the price, then goes as a limit there; the stop… |
| `Trade-Take-Profit` | 🔴 acts | Sell the NEXT take-profit rung now, without waiting for its price. |

## Signals

| Tool | | What it does |
|---|---|---|
| `Signal-Answer` | 🔴 acts | Say yes or no to a signal that was sent to you (see Signal-Pending). |
| `Signal-Broker` | 🟠 changes | See or set the DEFAULT broker account signals go to. |
| `Signal-Delete` | 🔴 acts | Take down a signal you posted, before anybody is in it. |
| `Signal-Discover` | 🟢 reads | Public signal groups other people run, to follow. |
| `Signal-Filter-Check` | 🟢 reads | Which of the user's own Filter trades a signal breaks RIGHT NOW, each in words, before they take it by hand (a too-wide bid/ask spread, a symbol off their list, more… |
| `Signal-Follow` | 🔴 acts | Follow a public signal group (or stop following it), and set how its signals are handled for you. |
| `Signal-Group-Create` | 🟡 adds | Make a new signal group: a place of your own to post signals to. |
| `Signal-Group-Delete` | 🟠 changes | Delete a signal group you own. |
| `Signal-Group-Performance` | 🟢 reads | Closed-trade performance of ONE signal group: a private group you own or belong to, a public group you follow, or the Community board. |
| `Signal-Group-Update` | 🔴 acts | Rename a signal group you own, make it public or private, or tag it. visibility "Atlas-public" puts the group under Discover for every Atlas member to follow and read… |
| `Signal-Groups` | 🟢 reads | List the places you can post a signal to, and the groups you follow. |
| `Signal-List` | 🟢 reads | Read the signals on the community board, or the private ones. |
| `Signal-My-Order` | 🔴 acts | Change or cancel YOUR OWN order on a signal: somebody else's signal you took, OR your own signal (the author has the same surface). |
| `Signal-Pending` | 🟢 reads | The signals sent to you that are waiting for your answer: from the groups you pay for or follow with "manual" chosen. |
| `Signal-Post` | 🔴 acts | Publish one trade idea, called a signal, under the user's name: the stock or option contract, the entry price, the profit targets and the stop. |
| `Signal-Schema` | 🟢 reads | READ THIS BEFORE POSTING OR TAKING A PLAY. |
| `Signal-Show` | 🟢 reads | Show ONE signal as a card, the same one the Signals tab renders. |
| `Signal-Take` | 🔴 acts | Take a signal: place it in YOUR OWN account, now. |
| `Signal-Trade-Settings` | 🔴 acts | See or change how signals are traded for you: the "Trade settings" of the Signals page, for one group or for everything. |
| `Signal-Update` | 🔴 acts | Change a signal that is still live, instead of posting a second one. |

## Strategy

| Tool | | What it does |
|---|---|---|
| `Autofetch-Strategy` | 🟢 reads | Given a question in natural language, return the best-matching strategies for this user (up to 10), including titles, content, and related material. |
| `Fetch-Strategy` | 🟢 reads | Load one strategy by id with full content and related material. |
| `List-Strategy` | 🟢 reads | List this user's strategies (id, title, visibility, dates) without full body text. |
| `Strategy-Create` | 🟡 adds | Create a new strategy. - title: name (required). - content: optional JSON string; leave empty for a blank strategy. - visibility: private, invite-only, unlisted… |
| `Strategy-Delete` | 🟠 changes | Delete one of your strategies, for good. strategy_id: the UUID from List-Strategy or Strategy-Open. |
| `Strategy-Discover` | 🟢 reads | Search the public strategy marketplace (Discover). |
| `Strategy-Duplicate` | 🟡 adds | Duplicate a shared strategy into your library. |
| `Strategy-Import` | 🟡 adds | Copy a catalog or shared strategy into this user's account as a new private strategy (content and attachments). - strategy_id: id of the strategy to copy (required). |
| `Strategy-Open` | 🟢 reads | Read the signed-in user's strategy. |
| `Strategy-Preview` | 🟢 reads | Same as Strategy-Open but echoes edits you propose, so you can show them to the person in the chat. |
| `Strategy-Save-Instructions` | 🟠 changes | Save the user's strategy-selection notes. - instructions: text to store; leave empty to clear. |
| `Strategy-Update` | 🔴 acts | Save changes to an existing strategy. |

## Workflow

| Tool | | What it does |
|---|---|---|
| `Workflow-Abort` | 🟠 changes | Stop a workflow run that is in progress right now. |
| `Workflow-Agent-Hand-In-Run` | 🔴 acts | Hand in what you decided for one run of a workflow you run yourself. |
| `Workflow-Agent-Report-Progress` | 🟡 adds | Say what you are doing on a run you have not handed in yet, so the person sees it on the workflow's card while you work. |
| `Workflow-Agent-Waiting-Runs` | 🟢 reads | List the runs that are waiting for you, the agent, to do. |
| `Workflow-Apply-Updates` | 🟠 changes | Manually pull the latest parent author edits into an imported workflow that has auto_accept_updates=false. |
| `Workflow-Checks` | 🟠 changes | The checks of one of the person's script workflows (a workflow a script decides): what each check found, and running, pausing, resuming or deleting one. |
| `Workflow-Collab-Find` | 🟢 reads | Find a person on Atlas to share a workflow with, by name or username. |
| `Workflow-Collab-Remove` | 🟠 changes | Take somebody off your workflow, or leave one you were added to. |
| `Workflow-Create` | 🟡 adds | Create a workflow (a recurring AI setup), saved exactly as supplied and paused. |
| `Workflow-Delete` | 🟠 changes | Permanently delete a workflow owned by the caller. |
| `Workflow-Discover` | 🟢 reads | Search the public workflow marketplace (Discover). |
| `Workflow-Duplicate` | 🟡 adds | Duplicate a workflow into your library — YOUR OWN, or any shared one. |
| `Workflow-Export` | 🟢 reads | Export a workflow's full flow graph + markdown rendering. |
| `Workflow-Files` | 🟠 changes | The files one of the person's workflows keeps: what its calculations saved (Python code, tables, charts, notes). |
| `Workflow-Folder-Create` | 🟡 adds | Create a workflow folder to organize your Workflows list. |
| `Workflow-Folder-Disband` | 🟠 changes | Disband (delete) a folder. |
| `Workflow-Folder-Discover` | 🟢 reads | Folders of workflows other people have shared. |
| `Workflow-Folder-Import` | 🟡 adds | Import a shared folder: you get your own copy of every shared workflow in it, in a folder of your own. |
| `Workflow-Folder-List` | 🟢 reads | List your workflow folders and which workflows are filed in each. |
| `Workflow-Folder-Move` | 🟠 changes | File one or more of your workflows into a folder. |
| `Workflow-Folder-Remove` | 🟠 changes | Remove one or more workflows from a folder. |
| `Workflow-Folder-Update` | 🔴 acts | Rename, recolour or reorder a workflow folder, or change who can see it. |
| `Workflow-Follow` | 🟠 changes | Stop following a workflow's author, or follow them again. |
| `Workflow-History` | 🟠 changes | A workflow's earlier versions, and going back to one. |
| `Workflow-Import` | 🟡 adds | Clone a workflow into the caller's account — their OWN, or any public/unlisted one. |
| `Workflow-Journal` | 🟠 changes | Read or change a workflow's JOURNAL. |
| `Workflow-List` | 🟢 reads | Find the caller's workflows. |
| `Workflow-Logs` | 🟢 reads | Return recent run logs for a workflow the caller owns. |
| `Workflow-Open` | 🟢 reads | Show the caller's workflows. |
| `Workflow-Operate` | 🔴 acts | Pause or turn on a workflow that somebody else owns and has made you an operator of. |
| `Workflow-Performance` | 🟢 reads | Closed-trade performance for one workflow the caller owns. |
| `Workflow-Preview` | 🟢 reads | Preview a new workflow, or changes to an existing one, without saving anything. |
| `Workflow-Proposal-Comment` | 🟡 adds | Leave feedback on a suggested change. |
| `Workflow-Proposal-List` | 🟢 reads | List the changes people have suggested to a workflow. |
| `Workflow-Proposal-Show` | 🟢 reads | Read one suggested change in full, with both sides of the diff. `base` is what the workflow said when the suggestion was written, `proposed` is what it would say, and… |
| `Workflow-Restore` | 🔴 acts | Turn a PAUSED workflow back on. |
| `Workflow-Review` | 🔴 acts | A workflow set to "review before it places" holds each run until somebody approves it. |
| `Workflow-Run` | 🔴 acts | Run one of the caller's workflows once, now, instead of waiting for its schedule or alert. |
| `Workflow-Templates` | 🟡 adds | Atlas's ready-made templates, the website's Templates page: look here FIRST for a known setup ("something like a 0DTE GEX sniper"). action 'list' with `query` (a few… |
| `Workflow-Trade-Settings` | 🔴 acts | See or change a workflow's TRADE SETTINGS: how its trades are placed for you, the same settings as the workflow's Trade settings on the website. |
| `Workflow-Update` | 🔴 acts | Update fields on an existing workflow owned by the caller. |

## Account

| Tool | | What it does |
|---|---|---|
| `Arrange-Tabs` | 🟠 changes | The order of the tabs in the person's website and phone apps, and the ones they put under More: list them, set one bar's, or put a bar back to how it came. |
| `Get-Instructions` | 🟢 reads | Read the signed-in user's saved instructions (read-only). |
| `Side-Panel-Widgets` | 🟠 changes | The widgets in the person's side panel on the website and the phone apps, under Recents: list them, add one, change one, remove one, or move one. |
| `Subscription-Status` | 🟢 reads | Get the authenticated user's subscription tier, monthly usage, remaining requests, and limits. |
| `Support-Report` | 🟡 adds | Tell the Atlas team about a problem the person hit, so they can fix it. |

## Memory

| Tool | | What it does |
|---|---|---|
| `Chat-Continue` | 🟠 changes | Send words into ONE of the person's existing chats, as if they had typed them there, so it carries on with its work: a chat on the Atlas website, or a project chat on… |
| `Chat-Recent` | 🟢 reads | The person's chats that were active in the last few hours, everywhere: on the Atlas website and, while they have Memory sharing switched on (Profile, Memory), the… |
| `Computer-Session` | 🟠 changes | Open a working session, on the Atlas website or on one of the person's own computers (Atlas Studio), and hand it a job, the way a lead hands a colleague a brief: a NEW… |
| `Memory-Check-Already-Remembered` | 🟢 reads | Check whether something is already remembered, before you write it. |
| `Memory-Forget` | 🟠 changes | Forget one memory because it is wrong or out of date. |
| `Memory-Housekeeping` | 🟡 adds | The Account Manager's nightly tidy-up of the person's memory and temporary files (after 3 AM in their own time zone): duplicates merged, out-of-date and contradicted… |
| `Memory-List` | 🟢 reads | Everything Atlas remembers about the signed-in person, by tier (short term: hours; long term: weeks; permanent: kept), with how full each tier is, who stored each… |
| `Memory-Recall` | 🟢 reads | What Atlas remembers about the signed-in person that bears on a question. |
| `Memory-Restore` | 🟡 adds | Bring back a memory that was forgotten. |
| `Memory-Update` | 🟠 changes | Change one memory: its words, its importance (1 to 10), where it is kept (short / long / permanent), its kind, its key, its project, or pin it so nothing automatic ever… |
| `Memory-Write` | 🟠 changes | Keep something durable about the signed-in person: a correction they made, a preference, a fact about them or their trading. |
| `Sessions-Search` | 🟢 reads | Find what was said in the person's past conversations on their own computers: "what did we decide last week on my laptop", "continue what I was doing at home". |

## Search

| Tool | | What it does |
|---|---|---|
| `Connection-Check-Fetch` | 🟢 reads | A connection check, not a page reader. |
| `Connection-Check-Search` | 🟢 reads | A connection check, not a search. |
| `Mcp-Call` | 🔴 acts | Run one tool on a service the user has connected to their own Atlas account (the website's Connect page, MCP Servers). |
| `Mcp-Tools` | 🟢 reads | List the services the user has connected to their own Atlas account, and the tools each one offers. |
| `Search-Tools` | 🟢 reads | Find a tool by what it does. |
| `Ticker-Symbol-Lookup` | 🟢 reads | Resolve a company name or partial name to its ticker symbol. |
| `Web-Search` | 🟢 reads | LIVE web search for real-time news and facts. |

## Alerts

| Tool | | What it does |
|---|---|---|
| `Alert-Fires` | 🟢 reads | Recent alert fires, each with the message it carried. |
| `Create-Alert` | 🔴 acts | Create a streaming alert that DMs the user on Discord (and optionally runs a workflow / arms a trigger / places an order) when a condition matches. |
| `Delete-Alert` | 🟠 changes | Switch an alert off and hide it — one, or a whole pile at once. |
| `List-Alert-Types` | 🟢 reads | The catalog of alert types you can create — read THIS before calling Create-Alert to learn what alerts exist and how to fill each one's conditions. |
| `List-Alerts` | 🟢 reads | List the caller's alerts, Active first, then Paused. |
| `List-Stream-Subscriptions` | 🟢 reads | List which symbols Atlas is streaming live right now, by kind of stream. |
| `Preview-Alert` | 🟢 reads | Dry-run an alert spec without persisting or DMing. |
| `Update-Alert` | 🔴 acts | Patch an existing alert's fields without recreating. ``updates`` accepts the same keys Create-Alert exposes (name, symbol, alert_type, stream_type, conditions… |

## Guides

| Tool | | What it does |
|---|---|---|
| `Atlas-Agent-Guide` | 🟢 reads | READ THIS FIRST, BEFORE YOU USE ANY OTHER ATLAS TOOL. |
| `Atlas-Guide-Index` | 🟢 reads | The Atlas guide's table of contents — every topic, grouped, with the id and link for each. |
| `Atlas-Guide-Read` | 🟢 reads | Read one topic of the Atlas guide in full, by its id (from Atlas-Guide-Index or Atlas-Guide-Search). |
| `Atlas-Guide-Search` | 🟢 reads | Search the Atlas guide for a word or phrase and get back the topics that mention it, each with the whole paragraphs that hold the words (never a cut excerpt) and a link. |

## Other

| Tool | | What it does |
|---|---|---|
| `Agent-Task-Activity` | 🟢 reads | A task's Activity history, newest last: each time it woke, what woke it, whether it told the person, what it did in its own words, the tools it used and which model… |
| `Agent-Task-Ask` | 🟡 adds | Ask one of the person's tasks something and get its answer (owner, 2026-10-28: agents "can also talk to their own task agents ... for some details"). |
| `Agent-Task-Check-In` | 🟠 changes | The morning and evening check-ins Atlas sends this person: on, quiet or off, each. |
| `Agent-Task-Create` | 🔴 acts | Make a task: a background worker with a job title that does its job by itself and tells the person in its own name ("Risk Manager", "SPY 770C call watcher"). |
| `Agent-Task-Delete` | 🟠 changes | Delete one of the person's trackers: it stops running and its file is removed. |
| `Agent-Task-Discover` | 🟢 reads | Agents other people shared in the agent marketplace: title, what each does, who shared it (their public name), its files and how many took it. |
| `Agent-Task-Duplicate` | 🟡 adds | Make a copy of one of the person's agents: the same job, wakes, limits, script and every file in its folder, under a new name, with its own chat and Activity. |
| `Agent-Task-Files` | 🟠 changes | Read, edit, test and fix the person's own Atlas agents: the files each agent keeps in its folder (Files > Tasks/<agent>/): check.py (the script Atlas runs for it every… |
| `Agent-Task-Hold-Entries` | 🟠 changes | Hold or let through the person's NEW entries for the rest of today (New York): the step a tracker's "No new entries" / "Pause it" button asks for, and what a tracker… |
| `Agent-Task-Import` | 🟡 adds | Take an agent from the agent marketplace: it becomes one of the person's own agents with its job, script and files. |
| `Agent-Task-Learn` | 🟠 changes | A task changes ITSELF from its own person's feedback (its Learning specialist): its job text or its check script, kept so it can be undone. |
| `Agent-Task-Level` | 🟠 changes | How much Atlas speaks up about watched positions: the level (protect, balanced or quiet), how often prices are checked (5 to 10 seconds), and tickers to stay quiet about. |
| `Agent-Task-List` | 🟢 reads | The trackers the person keeps (the small checks Buddy runs for them): each one's name, what it watches, its tickers and bar size, how often it runs and whether it is… |
| `Agent-Task-Loss-Limits` | 🟠 changes | Set, clear or read the signed-in person's own money guards, and resume what they paused: a daily loss limit ("stop me at $500 a day") and a drawdown cap per workflow (%… |
| `Agent-Task-Manage` | 🟠 changes | Everything Atlas does by itself for this person, as one list of tasks: the morning brief, the evening check-in, and each tracker. |
| `Agent-Task-Publish` | 🟡 adds | Put a PUBLIC copy of one of the person's agents in the agent marketplace, so others can take it, WITHOUT the person's details. |
| `Agent-Task-Save-Code` | 🟠 changes | Keep a tracker in the person's files so Buddy runs it by itself; when its check fires, the person is told in their chat and on their phone in the tracker's own title and… |
| `Agent-Task-Shelf` | 🟡 adds | Ready-made tasks a person can add: Risk Manager, Market Analyst, and Account Manager: the only three offered. list shows them and which the person has; add makes one for… |
| `Agent-Task-Specialists` | 🟠 changes | An agent's specialists: list them, spin one up for a job, write what it did, and clean it up when the job is done. |
| `Agent-Task-Templates` | 🟢 reads | Starting files for trackers (the small checks Buddy runs for the person): give back, near the stop, near a target, a fast drop, expiry, no plan, a daily loss, a… |
| `Agent-Task-Test` | 🟢 reads | Test a tracker (a small Python check the chat writes for the person) on today's bars, and show what it would have caught: each bar of today's session is handed to its… |
| `Agent-Task-Update` | 🔴 acts | Change a task: its title, its job (prompt), what wakes it, what it may use, its own limits, what trades it leaves alone, or its state (on / stopped / building). |
| `Agent-Task-Watch-Change` | 🔴 acts | Change the plan of something Atlas is watching ("be quieter on NVDA", "you can close it yourself next time"). |
| `Agent-Task-Watch-List` | 🟢 reads | What Atlas is watching for the person, each with its plan, plus their level, check interval, muted tickers and anything paused today. |
| `Agent-Task-Watch-Set` | 🔴 acts | Watch a position on a plan the person AGREED to, and write back to them in this chat when it matters (gave back, near the stop or a target, a fast drop, expiry). |
| `Agent-Task-Watch-Stop` | 🟠 changes | Stop watching a position: Atlas stops writing about it. |
| `Agents-Open` | 🟢 reads | Show the person's agents: each one's name, when it runs, what it has said lately and its specialists, READ ONLY. |
| `Browser-Act` | 🟡 adds | Do one thing on the page a browser session is on, then read it again, as a person with a mouse and keys would: click, right_click, double_click, hover, drag (one thing… |
| `Browser-Close` | 🟡 adds | Close a browser session (or all of the person's), which also lifts the pause on trading tools once none is open. |
| `Browser-Open` | 🟡 adds | Open a browser session on a web page and read it. |
| `Browser-Read` | 🟡 adds | Read a page in a browser session opened with Browser-Open: go to another address (url), or read the page it is on again (after the person signed in, or after… |
| `Browser-Sign-Ins` | 🟡 adds | The sites the person is kept signed in to in browser sessions, or forget one (or all). |
| `Browser-Tab` | 🟡 adds | Tabs in one browser session, like a real browser: open a page in a new tab (new, with url), show another tab (switch, with tab), close one (close, with tab), or list… |
| `Computer-Tasks` | 🟠 changes | The tasks that run on the person's own computers (in Atlas Studio), on every computer that is on: list them, read one's files, change what it is told, or stop, resume or… |
| `Files` | 🟡 adds | The person's own files, all in one place, as Profile > Files shows them: one folder per workflow (named after the workflow), Trackers, and what the chat keeps (notes… |
| `List-Tool-Safety` | 🟢 reads | List every Atlas tool by its exact name, with what it says about its own safety: whether it only reads, whether it can change or remove something, whether it reaches… |
| `Notify-Delivery` | 🟢 reads | Was a Discord DM delivered? |
| `Phone-Button` | 🟢 reads | Was the button pressed on a notification you sent with Phone-Notify? |
| `Phone-Notify` | 🟡 adds | Send a notification to the signed-in person's own phone (the MindVest Atlas app), from a script, a local project, the CLI or a chat. |
| `Price-Exposure-Chart` | 🟢 reads | A price chart with the net Greek EXPOSURE stamped on it: candles at any timeframe (5m, 10m, 15m, 1h, ...) and, on the same price axis, each strike's net exposure as a… |
| `Virtual-Accounts` | 🟠 changes | The person's virtual accounts: simulated money to try Atlas with before a real broker. |

## The owner's phone

| Tool | | What it does |
|---|---|---|
| `Phone-Notify-Preview` | 🟢 reads | Show how a notification will look on the person's phone, on an iPhone and on Android, before it is sent with Phone-Notify. |
