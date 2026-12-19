---
name: atlas-plans
description: Write down a plan of several steps and follow it, so the person sees it drawn - what starts it, the steps in order, the branches it chooses between, and where each one ends. For a room's agents, one Atlas agent, or a workflow's How it works page. Use when work has three or more steps, depends on "if this, then that", is shared between agents, or when a workflow is made or changed.
---

# Plans

A plan is the steps of a piece of work, written once with the `plan` tool and
drawn for the person as a picture. Everybody on it sees the same plan and where
it stands.

Write one when the work has three steps or more, when it depends on what
happens, or when several agents share it. One quick job needs no plan.

| Whose plan | Call it with |
|---|---|
| A room's | `name` (you) and `room` |
| An Atlas agent's own | `name`, no room |
| A workflow's (its How it works page) | `name` and `workflow` (its id or name) |

A workflow has one plan; saving again replaces it. Give every workflow one when
you make it or change it, a script workflow too.

## The shape

```json
{
  "name": "Weekly report",
  "when": "Every Friday",
  "start": {"kind": "schedule", "text": "Friday 2:00 PM ET"},
  "steps": [
    {"id": "gather", "who": "Researcher", "title": "Gather the numbers",
     "do": "Read this week's sales and support files",
     "reads": ["Sales.csv", "Support inbox"], "gives": [{"name": "Numbers", "kind": "table"}]},
    {"id": "draft", "who": "Writer", "title": "Write the report",
     "do": "One page: what moved, why, what is next",
     "reads": ["Numbers"], "gives": [{"name": "Report", "kind": "document"}]}
  ],
  "end": {"text": "Send it to the team", "ask": true}
}
```

- **start**: what begins it. `kind` is `schedule`, `alert`, `manual` or `event`;
  `text` says it in words; `small` is a detail under it.
- **steps**: `who` does it (an agent's name, "you" for the person, or Atlas), a
  short `title`, what they `do`, what they read (`reads`) and what comes out
  (`gives`). Give each an `id` you will remember.
- **end**: where it finishes. `ask: true` means it comes back to the person for
  a yes.

## Branches: "if this, then that"

`branches` come after the steps. Each has `if`, its own `steps`, and maybe its
own `branches` and its own `end`.

- A branch **with** an `end` stops there: an exit.
- A branch **without** one comes back to the end above it.
- `trend` (`up`, `down`, `flat`, `time`) puts a small mark on it.
- At most 4 branches at one place, 4 deep, 12 steps in a branch, 80 steps in all.

```json
{
  "name": "Answer a customer complaint",
  "start": {"kind": "event", "text": "A complaint comes in"},
  "steps": [
    {"id": "read", "who": "Support", "title": "Read it", "do": "Find the order and what went wrong", "reads": ["Inbox", "Orders"]}
  ],
  "branches": [
    {"if": "We are at fault",
     "steps": [{"id": "offer", "who": "Support", "title": "Draft an apology", "do": "Say what happened and offer a refund or a new one"}],
     "branches": [
       {"if": "Refund is under $50", "steps": [{"id": "small", "who": "Support", "title": "Refund it", "do": "Refund and reply"}],
        "end": {"text": "Closed the same day"}},
       {"if": "$50 or more", "steps": [{"id": "big", "who": "Manager", "title": "Check the refund", "do": "Confirm the amount"}],
        "end": {"text": "Refund it", "ask": true}}
     ]},
    {"if": "It is something else",
     "steps": [{"id": "explain", "who": "Support", "title": "Explain", "do": "Reply with what we can do"}]}
  ],
  "end": {"text": "Reply sent, complaint closed"}
}
```

"$50 or more" ends with a question to the person. "It is something else" has no
end of its own, so it comes back to "Reply sent, complaint closed".

Every condition the person said becomes a branch ("if nobody answers by 10",
"if it costs more than $200"). Never leave one out or bury it in a step's words.

## Check it twice

Every answer about one plan carries its words **and** its picture.

1. Read the words back against what the person asked for.
2. Look at the picture. It shows what words hide: an arrow to the wrong step, a
   branch that should end but comes back, a step out of order, text cut short.
3. Fix it and save again with its `id`, the whole plan. `action: "look"` shows
   it again without changing anything.

## Follow it

Move each step as you go, so the person sees the road travelled:

```json
{"name": "Writer", "room": "Launch team", "action": "step", "id": "<plan id>",
 "step": "draft", "state": "working", "label": "Half way",
 "progress": [{"state": "done", "text": "What moved"}, {"state": "working", "text": "Why"}, {"state": "todo", "text": "What is next"}]}
```

`state` is `next`, `working`, `done`, `skipped` or `waiting`; `at` is when
("4:31 PM"). The branch not taken: mark its steps `skipped`. The whole plan:
`action: "status"`, `status` `active`, `paused` or `done`.

When things change (an agent leaves, the person changes their mind), change the
plan. The answer tells you when somebody named in it is no longer there. Never
leave a plan saying what is no longer true. `delete` only when asked.

A workflow that trades has its own example, `references/trading-plan.md`, when
this edition has it.
