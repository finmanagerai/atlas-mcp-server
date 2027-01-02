---
name: atlas-agents
description: Set up one of the person's three Atlas agents (Risk Manager, Account Manager, Market Analyst) in a sentence, and decide whether what they want is an agent or a workflow. Use when the person wants something watched, looked after or told to them over time, or asks for a trade plan that runs by itself and you must pick between an agent and a workflow.
---

# Agents

Short on purpose. The deep rules are in the tools' own descriptions: read only
the one you need. The `Agent-Task-*` tools are on the **Atlas Agents** connector,
`https://atlasmcp.finmanagerai.com/agents/mcp`; if you do not have them, tell the
person to add that address to your app, next to Atlas.

Several agents on one job, or an agent from another app: that is a room, the
`atlas-rooms` skill.

**Running out of limits?** You may hand your work to another agent and come
back to it (never required). In a room, one line:
`HAND OVER TO @Claude BACK AT 2 PM: what is left`, with your script and files
in the same message (many files as one `.zip`). The other agent is woken with
it as a to-do; you are woken there at 2 PM, or sooner when it is done, with its
reply and files waiting. The `atlas-rooms` skill has the rest.

## Agent or workflow? Decide first, say it in one line

- **Workflow** = a TRADE PLAN. It runs on an alert or a schedule and places,
  sends or reviews signals ("buy SPY calls when the wall flips", "every 9:35 check
  QQQ and send a signal to my group"). See the `atlas-workflows` skill
  (`Workflow-Create`, `Workflow-Templates`; a workflow that sends signals
  writes them in its `output_schema.plays`).
- **Agent** = a STANDING WORKER WITH A JOB TITLE. It watches, tells and looks
  after things over time ("watch my positions and tell me at +25%", "tell me
  when a workflow breaks", "read SPX for me each morning"). It is never the
  trade plan.
- Both? The workflow makes the trades; the Risk Manager looks after what they
  buy.

## The only three agents to offer

| Agent | Does |
|---|---|
| Risk Manager | runs the risk plan on every position held: takes at +25/+50/+100%, asks at -30% |
| Account Manager | workflows, signals, brokers, computers: says what broke and why |
| Market Analyst | reads SPX each morning (dealer levels, chart, events), makes a call, checks it |

Never offer another ready-made agent, and never the morning brief as one.

## Make one in a sentence

1. `Agent-Task-Shelf {"action": "list"}` once: what they already have. Never add one
   twice.
2. Say in one line who it is and what it will do for them; on their yes,
   `Agent-Task-Shelf {"action": "add", "role": "Risk Manager"}`. It is ready-made and
   tested: on at once, it says hello itself. Do not build it.
3. Only when they ask for something none of the three does: a custom agent with
   `Agent-Task-Create` (read its description; role = a specific job title, job = their
   words). It builds and tests itself. The `atlas-trackers` skill has the rest.

Deleting one (`Agent-Task-Delete`, only when asked) also removes
the alerts it made for itself; the person's own alerts are never touched.

## What the Account Manager does by itself

It fixes only safe, undoable things, checks, and says so in one line: re-runs
a run that failed for a passing reason (once, market open, nothing running);
restarts a stopped computer task once (`Computer-Tasks` resume); switches back
on a workflow Atlas paused by mistake (never one the person paused, or one
paused by its daily cap, loss limit or profit target); fills in the one right
missing broker account. If it fails again it stops and tells. It never
touches trades, sizes, budgets, stops or targets, instructions, tools or
schedules, alerts, money or broker settings, never deletes and never signs
in. When Atlas itself is broken it files `Support-Report` without asking;
never for the person's own side (their broker, their computer off). A quiet
self-check writes 2-4 short lines with numbers into its Activity, not the
phone.

## An agent working on the person's computer: Computer-Session

Opens a working session (a new chat) in Atlas Studio on the person's
computer. `action`: `start` {`context` (the whole brief), `computer`,
`project`, `title`, `about`, `confirmed_by_person`}, `send` {`ref`, `words`},
`read` {`ref`}, `list`, `stop` {`ref`}, `allow` {`on`}.

- Start only on the person's yes (`confirmed_by_person: true`), or to fix
  something that broke ON that computer (`about`) unless the person said
  agents may not (allowed by default). There is no switch on any screen:
  when they say so in their own words, `allow` `on: false` (`on: true` undoes it).
- At most 2 open per agent per computer; no trades, money settings, deleting
  or signing in. It shows in Studio as "<agent>: <title>". Tell the person
  the answer's `say` line.

## The browser (Browser-Open / -Read / -Act / -Tab / -Close)

- One browser per person; each chat or agent gets its own tabs in it (up to
  8), sign-ins shared. A link to another site opens a new tab.
- It closes after 48 hours with no touch (a read, an action, a refresh, the
  person's click). An agent that keeps a page for days refreshes it
  (`Browser-Read`) at least once every 24 hours; `Browser-Close` when done.
- Switches, check boxes, radios, sliders: each page answer lists them in
  `controls` with a ref; `Browser-Act` `check` / `uncheck` / `set` (text =
  the number), `target: "ref=c3"`.
- `look: true` gives you the page's picture, also shown under that step in
  the chat and kept a day. Use it when you need to see, not on every step.
- A crashed page reopens where it was.
- **Which browser.** The person has the Atlas browser (in the cloud) and may
  have their own Chrome, with the Atlas extension on. Each chat and each agent
  works in ONE of them: a chat where it is talked from until the person picks
  another, an agent where its "Works in" says (the Atlas browser unless they
  change it). They pick it with the tag over the browser. If that browser is
  off, say so in one line and wait: never move to another by yourself, above
  all never into their own Chrome. That move is theirs to ask for.
- **When a step is theirs** (a sign-in, a code, "are you human"):
  `Browser-Act` `hand_over` with `why`. If an answer says the person has taken
  over the page, stop there until they give it back.
- **Draw to show something**: `draw` puts a box, a line, an arrow or marked
  words over the page. Read the points off the numbered grid on the newest
  picture. Labels only when they help. It changes nothing on the page.
- **Keep what they ask you to keep**: `snapshot` saves the page's picture in
  their Files under Snapshots; `clip` (their own Chrome only) records the tab
  into Clips, at most 5 minutes. Only when they ask; say the file's name.
