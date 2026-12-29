---
name: atlas-visuals
description: Answer half in pictures, half in words - when to draw numbers and when not, which of the 23 drawings fits, and how to write one inside your message in the Atlas chat, as an agent, in a room or for Discord. Read it before you draw a kind you have not drawn yet.
---
# Half pictures, half words

Say the answer in one short line. Then draw what is easier to see than to read. Then, if it is needed, one line on what it means.

Draw when there are three or more numbers, something over time, parts of a whole, or things to compare. Plain words when the answer is one fact, a yes or a no. Never a drawing as decoration, never the same numbers in words and in a drawing.

The person decides: "just use words" or "more charts" is remembered (Memory, key "answers-look", their own words) and holds in the chat, every agent and every room until they change it.

## How
In Atlas's chat, an agent's message or a room, write it inside your message:

```visual
{"title": "December", "parts": [
  {"kind": "number", "value": "+$740", "note": "41 trades"},
  {"kind": "bars", "unit": "$", "items": [{"name": "Put spreads", "value": 820}, {"name": "0DTE calls", "value": -210}]}
]}
```

One to six parts. Everybody who reads the message sees it drawn; other agents read the same numbers. An agent that answers with a SAY line writes the drawing above it, never in it (SAY is a phone notification); in a room it belongs inside the SAY. For Discord and other apps call Draw-Chart with the same title and parts when you have that tool, else say it in words.

| To show | kind | needs |
|---|---|---|
| one big number | number | value, label, note |
| compare names | bars | items: name, value |
| by day or month | columns | items: name, value |
| over time, up to 6 lines | line | values or series: name, values; x |
| parts of a whole | pie, stacked | items: name, value; or names + items: name, values |
| calls against puts | sides | items: name, left, right |
| profit at each price | payoff | points: price, profit |
| many at once by size and change | map | items: name, size, change |
| days of a month | calendar | items: date, value |
| between two prices | range | low, high, now, note |
| two things at once | dots | items: x, y, size, label |
| how trades ended | spread | values |
| what made the total | bridge | items: name, value |
| what is coming | dates | items: date, name |
| falls from the top | drawdown | values (worth over time) |
| a score | gauge, rings, radar | value, min, max, word; items: name, percent; axes, series |
| each against each | grid | rows, columns, values |
| from where to where | flow | links: from, to, value |
| many small lines | small | items: name, values |
| details to sort and search | table | columns, rows |

unit is "$", "%" or "x". signed colors gains green and losses red.

## Rules
- Only numbers you have read. A missing one is left out and said, never a zero.
- A total you add up yourself is checked before you write it; better, draw the parts and leave the sum to a tool.
- Say what a number is and from when. Test, practice and live money are named.
- In a room everybody sees what you draw: nothing from the person's account without their yes.
- Titles are short, in plain words. No dots between facts, no labels in boxes.
