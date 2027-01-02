# The tools behind this skill (7)

GENERATED from the live server; do not edit by hand. Every field each
tool accepts. Nothing here is required unless the table says so: it is
what is possible.

## `List-Alert-Types`

🟢 reads. The catalog of alert types you can create — read THIS before calling Create-Alert to learn what alerts exist and how to fill each one's conditions.

Takes nothing.

## `Preview-Alert`

🟢 reads. Dry-run an alert spec without persisting or DMing.

| Field | Type | Needed | Default |
|---|---|---|---|
| `name` | string | no | `"preview"` |
| `symbol` | string | no |  |
| `alert_type` | string | no | `"flow"` |
| `stream_type` | string | no | `"flow_trades"` |
| `conditions` | object | no |  |
| `sample_limit` | integer | no | `200` |

## `Create-Alert`

🔴 acts. Create a streaming alert that DMs the user on Discord (and optionally runs a workflow / arms a trigger / places an order) when a condition matches.

| Field | Type | Needed | Default |
|---|---|---|---|
| `name` | string | yes |  |
| `symbol` | string | no |  |
| `alert_type` | string | no | `"flow"` |
| `stream_type` | string | no | `"flow_trades"` |
| `conditions` | object | no |  |
| `notify_discord` | boolean | no | `true` |
| `workflow_id` | string | no |  |
| `cooldown_seconds` | integer | no | `60` |
| `expires_at` | string | no |  |
| `on_fire` | object | no |  |
| `is_active` | boolean | no | `true` |
| `notes` | string | no |  |
| `created_by_workflow_id` | string | no |  |
| `discord_message` | string | no |  |

The tool's own description, in full:

````text
Create a streaming alert that DMs the user on Discord (and optionally
        runs a workflow / arms a trigger / places an order) when a condition
        matches.

        IT WORKS AT ONCE: an alert made during (or before) the session can fire
        that same day, from the next reading after it is made: it never fires on
        what the market was already doing when it was made (a level must be
        CROSSED after it). One made after the close starts at the next session.
        conditions.fire_same_day: false keeps the old wait for the next day.

        REAL-TIME WATCHING: price and contract_price alerts are judged on Atlas's
        live feed every few seconds. When the person asks to be TOLD about a
        price ("tell me when NVDA drops 3% in 15 minutes", "alert me when SPY
        770C hits 1.20", "let me know if QQQ gets to 600"), this is the tool,
        not a timed tracker: add on_fire.buddy: true and the fire is written
        into their chat and sent to their phone within seconds (on_fire.buddy
        may also be {"text": "their own words", "title": "a short headline"}).
        A level is {"alert_type": "price", "conditions": {"level": 600,
        "direction": "above"}}; a MOVE is {"alert_type": "price", "conditions":
        {"move_pct": -3, "window_min": 15}} (signed: -3 = down 3% from the high
        of the last 15 minutes; fires again only after a new move); one option
        contract is contract_price with strike, expiration_date, cp, level,
        direction. When the check needs more than the price, on_fire.tracker
        {"name": "<tracker>"} wakes a saved tracker once at the fire.

        ⚠️ FIRST call **List-Alert-Types** — it returns the live JSON catalog of
        every alert_type, its conditions, and a worked example. That catalog
        (not this docstring) is the source of truth, so it stays correct as
        alerts are added. Map the user's request to a catalog entry, copy its
        example shape, and fill `conditions`. You may leave `stream_type` unset
        (defaulted from alert_type). Friendly flip aliases (gex/dex/vex/tex
        flip) and `expiration_date` scoping are documented in the catalog.

        on_fire — optional action block run on fire, beyond the DM (each key
        optional): {"trigger": {...arm a trading trigger...},
        "reactivate_trigger_id": "...", "order": {...place a LIVE order...},
        "buddy": true | {"text", "title", "chat_id"} (tell them in the chat
        and on the phone), "tracker": {"name": "..."} (run that saved
        tracker once, with the fire; a webhook's body exactly as it came),
        "room": {"id": "<one of their own rooms>", "say": "body" | "line"}
        (post in that room: a webhook's body exactly as it came, any other
        alert its message, or one line that it went off)}.
        ⚠️ on_fire.order places a REAL broker order automatically — double-gated
        (needs "live": true AND the server ALERT_LIVE_ORDERS_ENABLED switch);
        otherwise skipped and the user is DM'd it was not armed. Prefer
        on_fire.trigger unless the user explicitly wants an immediate order.
        workflow_id runs a workflow (and that workflow can itself arm a
        trigger). If the connected workflow DMs, the alert's own DM is
        auto-suppressed to avoid duplicates.
        Fan-out: one alert can run MANY workflows and re-arm MANY
        triggers — on_fire.workflow_ids: ["<wf>", ...],
        on_fire.reactivate_trigger_ids: ["<trig>", ...] (the
        legacy singular keys still work and are de-duped in). A workflow
        is named by its id or its exact name (the name is stored as its
        id); a made-up word is refused. See List-Alert-Types for shapes.
        on_fire.channel: true also posts the fire (its name and what changed)
        in the server channel where the person posts their own signals,
        besides the DM. Only when they ask for it.

        Args:
            name:        Free-text label (shown in the DM and on the dashboard).
            symbol:      Ticker. Required for all types EXCEPT flow_rank.
            alert_type:  flow | king_node | volume_spike | volume_shift | price |
                         contract_price | level_approach | flow_rank | top_flow |
                         technicals | trigger_event | options_ratio | webhook.
                         webhook = fired by a POST to its own secret address
                         (a charting site, a bank, a payment service, a
                         script: anything), no symbol needed. The
                         address is never given to you: the person makes and
                         copies it on the alert's page (the answer's `open`
                         link). What was posted rides the fire exactly as it
                         came, never parsed (trigger_payload.body, the text
                         as sent; trigger_payload.content_type). No cooldown:
                         every call within 30 a minute may fire.
                         Optional conditions.match_words (every word must be
                         in the body) and match_field + match_value (that
                         JSON field equals it).
                         options_ratio = who LEADS, calls or puts: conditions.
                         ratio_source "open_interest" (checked daily) or
                         "unusual_flow" (premium, checked hourly);
                         ratio_trigger "flip" (the leader changes) or "lead"
                         with lead_side + lead_x (e.g. puts, 2 = "puts lead 2x
                         or more"); optional min_dte / max_dte /
                         strikes_around_spot (default 100) / strike_range.
                         There is NO greek/gamma
                         "flip" TYPE — every Greek / dealer-exposure alert is
                         king_node (conditions.metric picks the Greek), and
                         conditions.move_mode picks what counts as a move: the
                         wall MOVING to a new strike ("node", default) or the
                         PRICE crossing a flip level, a strike where the Greek's
                         exposure changes sign ("flip_positive" /
                         "flip_negative" / "flip"), or either ("any").
                         Call List-Alert-Types for the live catalog + each type's
                         conditions.
            stream_type: Usually omit — defaulted from alert_type.
            conditions:  Condition object (see per-type notes above). Three
                         knobs worth knowing, all optional and all defaulting to
                         the long-standing behaviour:
                         • king_node conditions.move_mode — what counts as a
                           move. "node" (default) the wall shifts to a new
                           strike; "node_positive"/"node_negative" only the
                           purple (biggest positive) or yellow (biggest
                           negative) wall shifts; "flip_positive"/
                           "flip_negative"/"flip" the PRICE crosses a flip
                           level (going up the strikes, a strike whose net
                           exposure has the other sign to the one below it)
                           into positive / into negative / either way: the
                           gamma flip, never the chain's total changing sign;
                           "any" either.
                         • level_approach conditions.region_mode — "near"
                           (default) the price comes close to the level;
                           "flip_positive"/"flip_negative"/"flip" the price
                           CROSSES it. Above the level is the positive side. A
                           crossing follows a Greek wall, so set conditions.
                           metric; to watch a fixed price cross instead, use the
                           "price" type. THIS MEASURES PRICE, NOT EXPOSURE: a
                           ticker deep in negative gamma "crosses to positive"
                           the moment price steps over the wall. A user asking
                           for a "gamma flip" / "GEX flip" wants king_node with
                           move_mode, not this.
                         • conditions.intraday_only (bool, default false) — by
                           default a move that happened while the market was
                           shut still counts, and is reported on the first check
                           after the open. Set true to count only moves during
                           one session. Works on king_node, level_approach,
                           volume_spike, volume_shift, flow_rank, top_flow,
                           price and contract_price.
                         • flow conditions.trade_type — "sweep" fires on a
                           sweep OR a block (a large swept order is labelled
                           a block by its size); "block" on blocks only.
                           conditions.action "buy" / "sell" / "buy,sell"
                           match only trades known to be bought or sold.
                         A flip never goes off just because it starts on that
                         side: it needs a real crossing between two checks. And
                         when no expiration_date is pinned the alert follows the
                         front expiry, which becomes a new contract each day —
                         that roll is never reported as a move.
            notify_discord: When true the bot DMs the user on fire.
            workflow_id: Optional — fires the given workflow's run on match
                         (the fire payload is passed as trigger_payload).
            cooldown_seconds: Minimum gap between fires (floor 30, default 60).
            expires_at:  When the alert is DELETED (on or paused): a date
                         ("2026-11-20" = that day's 4:00 PM New York close), a
                         date and time ("2026-11-20T15:30", New York time, or
                         with an offset), or "never". Left out, a price alert
                         lives 3 weeks and a contract_price alert until its
                         contract's expiry day closes; other kinds have none.
                         Set it on every alert made for one task or one watch,
                         and delete an alert as soon as it is no longer needed
                         (Delete-Alert): alerts must not pile up.
            on_fire:     Optional action block (trigger / reactivate / live
                         order) — see notes above.
            is_active:   true (default) arms the alert now; false creates it
                         pre-disabled (arm later with Update-Alert is_active=true).
            notes:       Optional free-text note (max ~2000 chars). Attach any
                         context or a directive for the workflow this alert
                         triggers — when the alert fires, the note is forwarded
                         to the triggered workflow's agent AND shown in the
                         alert DM. Optional; omit for none.
            created_by_workflow_id: Internal — the alert_creator workflow that
                         authored this alert (set automatically when a workflow makes it).
                         Leave unset for a stand-alone alert.

            discord_message: Optional — the person's OWN Discord message for
                         the fire instead of Atlas's normal one. Stored as
                         on_fire.discord (Update-Alert changes it there;
                         "atlas" puts the normal message back). Your own words as a string = plain
                         text; or {"content": "text", "embed": {"title",
                         "description", "color" (int or "#RRGGBB"), "fields":
                         [{"name", "value", "inline"}], "footer", "url",
                         "image", "thumbnail", "author"}}. Placeholders
                         {name} {symbol} {message} (what fired) {note} {id}.
                         An embed with no description gets {message}.
                         Discord's limits apply (title 256, description 4096,
                         25 fields, field 256/1024, 6000 in all, text 2000);
                         @everyone/@here and other pings never ping.
````

## `Update-Alert`

🔴 acts. Patch an existing alert's fields without recreating. ``updates`` accepts the same keys Create-Alert exposes (name, symbol, alert_type, stream_type, conditions, notify_discord, workflow_id, cooldown_seconds, expires_at, is_active, notes; the person's own Discord message is on_fire.discord, replaced whole when sent, "atlas" or null for the normal one).

| Field | Type | Needed | Default |
|---|---|---|---|
| `alert_id` | string | yes |  |
| `updates` | object | yes |  |

The tool's own description, in full:

````text
Patch an existing alert's fields without recreating.

        ``updates`` accepts the same keys Create-Alert exposes
        (name, symbol, alert_type, stream_type, conditions,
        notify_discord, workflow_id, cooldown_seconds, expires_at,
        is_active, notes; the person's own Discord message is
        on_fire.discord, replaced whole when sent, "atlas" or null for the
        normal one). Any other key is rejected so a typo never
        silently lands in the database. ``expires_at`` is when the alert is
        DELETED (a date = that day's 4:00 PM New York close, a date and time,
        or null / "never" to keep it); changing only that (or the note)
        leaves a paused alert paused. The merged row is re-validated, so
        an update that would make the alert un-evaluatable (e.g. removing
        symbol from a flow alert) fails loudly. Set notes to "" to clear it.

        SEND ONLY WHAT YOU ARE CHANGING. Anything you leave out keeps its
        current value, inside `conditions` and `on_fire` as well as at the
        top level: {"conditions": {"min_premium": 50000}} changes that one
        threshold and leaves the symbol, the active window, fire_on_start and
        every other condition exactly as they were. Set a key to null to
        remove it; a LIST you send (e.g. on_fire.workflow_ids) replaces the
        stored list whole. Do NOT read the alert and send its whole
        conditions block back: restating fields you did not mean to change
        is how an edit to one threshold silently drops another.

        The one exception: if you change `alert_type`, conditions are
        REPLACED rather than merged, because each alert kind has its own
        condition keys and the old kind's must not linger. Send the complete
        conditions for the new kind in that call.
````

## `Delete-Alert`

🟠 changes. Switch an alert off and hide it — one, or a whole pile at once.

| Field | Type | Needed | Default |
|---|---|---|---|
| `alert_id` | string | no | `""` |
| `alert_ids` | array | no |  |
| `purge` | boolean | no | `false` |

## `List-Alerts`

🟢 reads. List the caller's alerts, Active first, then Paused.

| Field | Type | Needed | Default |
|---|---|---|---|
| `active_only` | boolean | no | `true` |
| `platform` | string | no | `"other"` |
| `name` | string | no | `""` |
| `since` | string | no | `""` |
| `until` | string | no | `""` |
| `newest` | integer | no | `0` |
| `offset` | integer | no | `0` |
| `where` | array | no |  |
| `top` | integer | no |  |
| `by` | string | no |  |
| `sort` | string | no |  |
| `limit` | integer | no |  |
| `next` | string | no |  |
| `fields` | array | no |  |
| `group_by` | array | no |  |
| `all` | boolean | no | `false` |

## `Alert-Fires`

🟢 reads. Recent alert fires, each with the message it carried.

| Field | Type | Needed | Default |
|---|---|---|---|
| `alert_id` | string | no | `""` |
| `limit` | integer | no | `20` |
| `name` | string | no | `""` |
| `since` | string | no | `""` |
| `until` | string | no | `""` |
| `newest` | integer | no | `0` |
| `offset` | integer | no | `0` |
| `where` | array | no |  |
| `top` | integer | no |  |
| `by` | string | no |  |
| `sort` | string | no |  |
| `next` | string | no |  |
| `fields` | array | no |  |
| `group_by` | array | no |  |
| `all` | boolean | no | `false` |
