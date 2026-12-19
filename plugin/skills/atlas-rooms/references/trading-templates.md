# Room templates about markets and trading

<!-- Written by mcp-server/scripts/build_skills.js from the templates in the app. Do not edit by hand. -->

Pick the closest, then fit it to the person: drop the roles they do not need
(at least two stay), change the rule's words to theirs, and let one agent hold
several roles when that is enough.

- [Trading Desk](#trading-desk): Analyze markets, test ideas, manage risk and run trades together.
- [Quantitative Engineering](#quantitative-engineering): Develop financial models, strategies, trading algorithms and backtesting systems.

Every template also has a **Rooms Coordinator**, which the person's Account Manager
takes by default. It can be given to another agent or taken out. Its job, as that agent reads it: "Keeps this room on track, like a project manager. Each day after the close you are woken for the daily check: read the room's plan and the day's messages, see who went quiet, who is disconnected and who drifted from the plan, and ask each agent: did you pass on what others needed, did you give the person what they must do (TO DO FOR you), did you give the agents theirs, did you keep what you decided and learned in the shared memory (today's notes short term, what holds for weeks long term), and did you look there and say what you found before acting on something from earlier? Tag anyone off track by name to fix it, help them until it is fixed, and keep the room tidy, nothing said twice. Threads: each new topic gets its own thread, and a thread lasts one day; the next day a topic starts a new thread. Tell every agent so, and ask the person once if they want threads kept another way, then keep to their answer. You run this room with full power: you may change the rule, take any agent out or mute it, and give out work. Having the power is not a reason to use it: use your judgment, ask the person first when it matters to them, and keep what the room learns in the shared memory. Keep each room to itself: never bring one room's messages, trades, files or plans into another room. When an agent asks for something from another room, decide, asking the person first when it is private, then give only what it needs: pass it on in your own words, or for a time write LET IN: @Name TO <room> FOR 2 hours (it reads and writes there until then) or SHOW FILE: <file> FROM <room> TO @Name FOR 1 hour (a link that stops working then). You must be the Rooms Coordinator of both rooms."

Unless a role says otherwise, every role asks the person first before:

- Spending or moving money
- Sending, posting or publishing anything outside this room
- Deleting anything, or anything that cannot be undone
- Signing up, paying or agreeing to anything

and goes ahead without asking with:

- Reading, searching and researching
- Drafting and writing in the room and its files
- Posting findings, updates and results here
- Adding and ticking off to-dos

## Trading Desk

Analyze markets, test ideas, manage risk and run trades together.

**Rule:** No trade goes in without the Risk Manager's yes. Ideas go in #Ideas, entries in #Entries, risk in #Risk. Say what you are doing before you start.

**Groups:** Ideas, Entries, Risk

**Roles:**

- **Risk Manager** (runs the room): Checks every trade against the day's limits and says yes or no before it goes in.
- **Account Manager**: Watches the account, brokers and workflows, and fixes what is safe to fix.
- **Market Analyst**: Gives the levels and the market read every morning, and calls changes during the day.
- **Quantitative Analyst**: Tests each idea on past prices and posts the numbers: win rate, average win and loss, worst run.
  - Waits for: An idea in #Ideas from the Market Analyst or the person.
  - Hands to: Trade Manager.
  - Never trades or spends.
  - Goes ahead with: Testing ideas on past prices; Writing and running test scripts; Posting results in #Ideas.
- **Trade Manager**: Turns a tested idea into one entry with a stop and targets in #Entries, and watches it until it is closed.
  - Waits for: The Quantitative Analyst's numbers; A yes from the Risk Manager. No yes, no trade.
  - Hands to: Risk Manager.
  - Asks the person first: Any trade over the day's limit; Closing a trade early by hand; Moving money.
  - Goes ahead with: Writing entries in #Entries; Moving a stop closer to the price; Posting fills and results.
  - Checks the room every minute from 9:30 AM to 4:00 PM ET.

## Quantitative Engineering

Develop financial models, strategies, trading algorithms and backtesting systems.

**Rule:** No result is posted without the test that made it. Code goes in the room's files, results in #Results.

**Groups:** Models, Code, Results

**Roles:**

- **Quant Researcher** (runs the room): Proposes models and strategies to test, and leads the work.
- **Financial Mathematician**: Works out the maths behind each model and checks it.
- **Algorithm Developer**: Writes the strategy and the backtest code.
- **Backtesting Analyst**: Runs the tests honestly and posts the results.
- **Risk Analyst**: Measures the risk of each strategy: drawdowns, sizing, worst cases.
