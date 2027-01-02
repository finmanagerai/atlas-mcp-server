# The tools behind this skill (6)

GENERATED from the live server; do not edit by hand. Every field each
tool accepts. Nothing here is required unless the table says so: it is
what is possible.

## `Signal-List`

🟢 reads. Read the signals on the community board, or the private ones.

| Field | Type | Needed | Default |
|---|---|---|---|
| `board` | string | no | `"community"` |
| `group_id` | string | no | `""` |
| `limit` | integer | no | `20` |
| `days` | integer | no | `0` |
| `before` | string | no | `""` |
| `where` | array | no |  |
| `top` | integer | no |  |
| `by` | string | no |  |
| `sort` | string | no |  |
| `next` | string | no |  |
| `fields` | array | no |  |
| `group_by` | array | no |  |
| `all` | boolean | no | `false` |

## `Signal-Show`

🟢 reads. Show ONE signal as a card, the same one the Signals tab renders.

| Field | Type | Needed | Default |
|---|---|---|---|
| `signal_id` | string | yes |  |

## `Signal-Groups`

🟢 reads. List the places you can post a signal to, and the Signals you follow (a Signal is a place signals are posted).

Takes nothing.

## `Signal-Pending`

🟢 reads. The signals sent to you that are waiting for your answer: from the groups you pay for or follow with "manual" chosen.

Takes nothing.

## `Signal-Discover`

🟢 reads. Public Signals other people run, to follow (a Signal is a place signals are posted).

Takes nothing.

## `Signal-Group-Performance`

🟢 reads. Closed-trade performance of ONE Signal (a place signals are posted): a private Signal you own or belong to, a public Signal you follow, or the Community board.

| Field | Type | Needed | Default |
|---|---|---|---|
| `group_id` | string | yes |  |
| `mine` | boolean | no | `false` |
| `platform` | string | no | `"other"` |
| `followers` | boolean | no | `false` |
| `since` | string | no | `""` |
