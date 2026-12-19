# A trading workflow's plan

Saved with `workflow`, it is drawn on that workflow's How it works page. It
describes the workflow; it never places, changes or closes anything. The
numbers below are an example: use the workflow's own.

```json
{
  "name": "Morning breakout",
  "when": "Weekdays",
  "start": {"kind": "schedule", "text": "9:35 AM ET", "reads": ["SPY"]},
  "steps": [
    {"id": "range", "who": "Atlas", "title": "Mark the range", "do": "High and low of the first 5 minutes", "reads": ["SPY 1-minute bars"], "gives": [{"name": "High and low", "kind": "levels"}]}
  ],
  "branches": [
    {"if": "Price breaks above the high", "trend": "up",
     "steps": [{"id": "call", "who": "Atlas", "title": "Buy the call", "do": "Same day, $500", "icon": "call"}],
     "branches": [
       {"if": "+50% is reached", "trend": "up", "steps": [{"id": "tp", "who": "Atlas", "title": "Sell half", "do": "The rest moves its stop to the entry"}], "end": {"text": "Rest sold at +100% or at the entry"}},
       {"if": "-30% is reached", "trend": "down", "steps": [{"id": "stop", "who": "Atlas", "title": "Stop", "do": "Sell everything", "icon": "stop"}], "end": {"text": "Done for the day"}}
     ]},
    {"if": "Price breaks below the low", "trend": "down",
     "steps": [{"id": "put", "who": "Atlas", "title": "Buy the put", "do": "Same size, same stop and targets", "icon": "put"}]},
    {"if": "Neither by 10:30 AM", "trend": "time",
     "steps": [{"id": "none", "who": "Atlas", "title": "Cancel both", "do": "No trade today"}], "end": {"text": "No trade"}}
  ],
  "end": {"text": "Everything is closed by 3:55 PM ET"}
}
```

- The plan must say what the workflow really does. Read the workflow first
  (`Workflow-Open`), and save the plan again whenever its entry, stop, targets
  or times change.
- Put every way out on it: each target, the stop, the time limit, and "no
  trade".
