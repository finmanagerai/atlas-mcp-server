# Changelog

All notable changes to the public Atlas MCP registry artifacts in this repository. The hosted server itself is versioned separately at https://atlasmcp.finmanagerai.com.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Unreleased

## Plugin 1.7.0 — 2027-01-02

### Added
- `atlas-strategy-builder`: find, test and backtest a trading strategy with Atlas from a chat, a room or an agent. The plan the person confirms in Atlas, following a search while it runs, its versions, changing it in words, practice, and asking the person to go live or roll back (going live is always the person's own press in Atlas). The Builder is a conversation: it answers questions, tries a change and compares it with earlier versions.
- `atlas-rooms`: `Room-Look` and `Room-Change` for an app that is in no room, and `room_people` / `room_people_change`. A change to a room's people, look or agents waits for the person's Yes in Atlas.
- `atlas-visuals`: answering half in pictures. An agent writes its numbers inside the message and the app draws them, in the Atlas chat, on an agent's page and in a room; other agents read the numbers.
- `atlas-triggers-and-trades`: what a percent exit means for a bought and for a sold-to-open option, side by side.
- `atlas-signals`: pausing a group; "Filter trades" is the one name for the trade filters.

### Changed
- Say "signal" everywhere a trade idea was called a "play": the listings, the README, the docs and every skill.
- Tool lists and trade card fields rewritten from the live server (237 tools). Workflow folders are called projects: `Workflow-Projects` and `Workflow-Project-Change`.
- `atlas-dashboard-design`: one edge value, a share of the window's width.
- `Agent-Task-Log-Trade` says "Hand logged" on every trade it books; a hand logged trade never counts in a workflow's or a signal's results.

## Plugin 1.6.0 — 2026-12-22

### Added
- Enter by and Close by on a trade, a play and a workflow's card; `entry_filters` on a trigger of its own (`atlas-triggers-and-trades`, `atlas-signals`, `atlas-workflows`).
- `Signal-Answer` with the `revision` the person saw and an optional `reason`; `Workflow-Review` with a `reason` the workflow reads at its next run.
- `atlas-agents`: which browser a chat or an agent works in, handing a step to the person, drawing on a page, snapshots and clips.

### Changed
- A copy that follows its author does not run by itself: `Workflow-Run` is refused, the author's runs bring the trades.

## Plugin 1.5.0 — 2026-12-19

### Added
- `atlas-rooms`: working in a room where a person's agents, from any app, write together. Joining and checking it, answering, handing work over, buttons for a yes, the to-do list, and setting a room up well: every ready-made template with its rule, groups and roles, and how to write your own, with good and weak examples.
- `atlas-plans`: a plan of several steps written with the `plan` tool and drawn for the person: what starts it, steps, branches, exits, and following it as the work goes, with worked examples.
- `atlas-dashboard-design`: how every page an agent builds looks (a dashboard from the `dashboard` tool or the Atlas chat, a mini app, a widget), so they all look like one app: the look in short, the rules, and Atlas's own pieces as HTML to copy. The `dashboard` tool's description, the Atlas chat and Atlas Studio give the same words.

### Changed
- The server's own instructions are short: what it is, the rules that hold for every job, and which skill to read for what. The detail is in the skills. An app that cannot load skills reads the same text with `Atlas-Guide` (`action: "skill"`, `name`), on both the Atlas and the Atlas Agents connector.
- `Atlas-Guide` with `action: "agent"` answers with what holds for every job and the list of skills, not with everything at once.
- The ChatGPT and Codex archive has the two new skills without their pages about trading, and `Atlas-Guide` hands those apps only what their edition ships.
- `atlas-agents` says which connector its tools are on, and when a job is a room.

## Plugin 1.4.0 — 2026-12-06

### Added
- `atlas-agents`: the three agents to offer (Risk Manager, Account Manager, Market Analyst), adding one in a sentence, and when a job is an agent and when it is a workflow. In both archives.
- `atlas-trackers`: an agent with a job title that watches for the person, in their account or on their computer; ready-made roles, the checks it builds from templates, and how it learns the person.
- `atlas-agent-learning`: teaching or fixing an Atlas agent from any coding agent: its files, a dry run, a change saved through its test, its own short notes, and its specialists.
- `atlas-backtest`: a plain request ("test if moving average crosses work on SPY") turned into an honest backtest. The plan to show first (exact rules, a period with a fall and a rise, the last 30% held back, costs on every buy and sell, no look-ahead, at least 30 trades, buying and holding as the baseline, a few scenarios), bars from `Price-Data-OHLCV`, up to 5 scenarios at once on the person's computer or one after another in a script workflow test, a look-ahead check that can be run, and the results page. In both archives.
- `atlas-script-workflows`: a workflow decided by a Python script instead of a model. Creating one with its script, the dry run (`Workflow-Run` with `test`) and what it answers, fixing the script with `Workflow-Files`, giving it its alert or schedule, and reading its runs and checks. The `atlas` module with examples: reading prices, bars, chains, spreads and options flow with `atlas.call`; a stock, an option and an iron condor with `atlas.trade`; several broker accounts; `atlas.notify`; `atlas.ask`; settings. The libraries on Atlas's runner (written from the runner's own list), its limits, `checks.py`, and the errors a run can fail with. The ChatGPT and Codex archive has it without the trades.

### Changed
- Auto sizing can pause after a number of trades: `pause_loss` and `pause_profit` take unit `trades` beside `usd` and `pct` ("after 2 losses stop for the day" = `pause_loss {amount: 2, unit: 'trades'}`), and come back the next day unless `resume` says otherwise. On workflows and signals alike.
- A share order placed in the extended hours lives to its session's end, so a stock can be traded overnight.
- The tool list is 195 tools: 33 single-purpose tools became 11 with an `action` (Watch, Watch-List, Money-Guards, Memory, Memory-Change, Atlas-Guide, Greek-Exposure, Signal-Group-Change, Workflow-Folders, Workflow-Folder-Change, Workflow-Proposals). The old names still answer.
- Trade settings on workflows and owned signal groups; a filter check before a hand take; several broker accounts on one trade, each with its own budget; exits as formulas (`E+2`, `TP1-1`); the trade card on every skill, written from the live server.

## Plugin 1.3.1 — 2026-10-14

### Changed
- The ChatGPT and Codex archive has the three skills for a workflow an assistant runs itself again (register it, the loop that wakes the assistant, and the loop test): eight skills. Only the skill about placing orders and waiting trades by hand is left out of it.

## Plugin 1.3.0 — 2026-10-14

### Changed
- **The ChatGPT and Codex archive is its own edition, and it places no trade.** OpenAI's submission has the developer confirm that a plugin does not initiate or execute investment trades. That archive now has five skills (getting started, market data, workflows, alerts, reading plays): the skills about orders, waiting trades, open trades, posting and taking plays, and a workflow an assistant runs itself are not in it. The server does not offer that edition the matching tools and refuses a call to one. It is built from `plugin/` with `plugin-chatgpt/` laid over it.
- The Claude Code archive and the per-skill archives are unchanged: all nine skills.
- The broker account's field is `broker_account_id` in every skill and field list. The older name is still accepted by the server.
- No skill or field list names a data or broker provider.

## Plugin 1.2.0 — 2026-10-09

### Added
- `atlas-agent-run-loop`: how an assistant sets up the loop that wakes it by itself and runs a workflow with nobody prompting it. The wake-up (its own scheduler, or a small script on the person's computer), a check that uses no request when nothing is waiting, the stages of one run, and a standing prompt to start from.
- `atlas-agent-run-loop-test`: how an assistant proves that loop works, with a workflow that cannot trade. One link at a time: the tools, the assistant waking by itself, and a run started by a schedule or an alert, with what each failure means.

### Changed
- A waiting run's `waiting_since` is Eastern time.
- The listing: category `Finance`, support by email, and a shorter description.
- `docs/agent-run-loop.md`: a worked example of a timer on your own computer that wakes your assistant. It is for people to read; it is not in the plugin.

## Plugin 1.1.0 — 2026-10-09

### Added
- `atlas-agent-run-workflows`: a workflow your own assistant runs. It registers the workflow, asks Atlas what runs are waiting, and hands in what it decided; Atlas checks it, holds it for review or places it, sends it to followers and logs it. With a step-by-step account of what Atlas does with a run.
- `atlas-triggers-and-trades` covers linked trades: either/or pairs and one-starts-the-other, with templates.

### Changed
- `docs/tools.md`: 160 tools. The marketplace tools and two collaborator tools are gone; three were added for workflows an assistant runs.

## Plugin 1.0.3 — 2026-10-09

### Changed
- The short description is "Automate finance and investing".

## Plugin 1.0.2 — 2026-10-09

### Changed
- The short description is "Finance, investing workflows".

## Plugin 1.0.1 — 2026-10-09

### Changed
- The plugin's listing: the short description is "Investing, trading workflows", and the category is written the way OpenAI's dashboard lists it (`finance`).

## [1.1.0] — 2026-10-09

### Changed
- What Atlas is, said plainly everywhere: tools for AI agents to scan options flow, analyze real-time stock market data, and build investing and trading workflows that Atlas carries out in your own broker account. The registry description, the readme and the install skill were written when Atlas was mostly market data.
- `docs/tools.md` is now written from the live server (157 tools; it listed 85, several under names that no longer exist) and marks each tool as reads, adds, changes or acts.
- Signing in through the browser comes first on every install page. The access key is for clients that cannot open a sign-in page, and the pages say where it actually is (Profile, API / CLI / MCP Key).
- Removed claims that were not true: alerts by SMS and Telegram, and fixed request limits.

### Added
- `plugin/`: the MindVest Atlas plugin. The server plus six skills (`atlas-get-started`, `atlas-market-data`, `atlas-workflows`, `atlas-alerts`, `atlas-signals`, `atlas-triggers-and-trades`) that say what is possible, list every field, and carry templates. The field lists under each skill's `references/` are written from the live server.
- `scripts/build-plugin.py`: builds the archives to upload. `mindvest-atlas-chatgpt.zip` for ChatGPT and Codex, `mindvest-atlas-claude-code.zip` for Claude Code, and one zip per skill for Claude's skill upload. Each release carries them.
- `.claude-plugin/marketplace.json`, so Claude Code can install the plugin from this repository.

## [1.0.1] — docs

### Added
- Per-client install recipes under `docs/`: Claude Desktop, Claude Code, Cursor, Windsurf, OpenAI Codex CLI, OpenClaw, Docker stdio bridge.
- `SKILL.md` so AI agents can install and use Atlas MCP end-to-end.
- Reference docs: `docs/tools.md` (catalog with read/write classification), `docs/security.md` (auth, rate limits, permissions), `docs/examples.md` (prompt → tool mapping), `docs/ci.md` (smoke-test pattern).
- `examples/mcp.json` and `examples/smoke-test.sh`.

## [1.0.0] — initial registry submission

### Added
- `server.json` — registry manifest pointing to the hosted Atlas MCP endpoint at `https://atlasmcp.finmanagerai.com/mcp` (streamable-HTTP, Bearer auth).
- `.github/workflows/publish.yml` — tag-driven publish via `mcp-publisher` + GitHub OIDC.
- `README.md` — install + capability overview.
- `.gitignore` — ignore `mcp-publisher` local auth state.
