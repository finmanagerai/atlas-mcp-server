# The pieces: copy these, do not invent layouts

Every page you build has these classes already (they are in Atlas's own look,
with the theme's colours, light and dark, and anything you write still wins).
Plain HTML: no script needed. In a `dashboard.js` drawing, set the same markup
with `root.innerHTML = ...` or build it with `atlas.el`. Write a real `−`
(minus sign) for a loss.

**Head: the name with its state tag beside it, the big result, one line.**

```html
<div class="at-head">
  <h1 class="at-name">SPY breakout <span class="at-tag ok">On</span></h1>
  <div class="at-big up">+$308 <span class="at-pct">(+16.2%)</span></div>
  <div class="at-big-sub">Today, 3 trades</div>
</div>
```

`at-big up` is green, `at-big down` red, plain `at-big` ink. `at-line` is a
muted line under a name that says what it is (only when it adds something).

**State tag.** `at-tag` with `ok` (green: On, Open, Filled, Trailed with a
gain), `warn` (amber: Needs you, Limit reached), `bad` (red: Stopped out,
Error), `off` (outlined, muted: Paused, Off, Closed), `quiet` (outlined: a
kind, "Workflow"), `accent` (teal).

```html
<span class="at-tag ok">Open</span> <span class="at-tag warn">Needs you</span>
<span class="at-tag bad">Stopped out</span> <span class="at-tag off">Paused</span>
```

**Section caption, centred small capitals.** The only heading a section needs.

```html
<h2 class="at-cap">Open trade</h2>
```

**Rows: label left, value pill right.** `at-row two` takes two pills. A value
you can change is a `<button class="at-val" data-action="...">`.

```html
<div class="at-rows">
  <div class="at-row"><span class="at-lab">Entry</span><span class="at-val">$2.35 (SPY 604.12)</span></div>
  <div class="at-row two"><span class="at-lab"><b>TP1</b></span><span class="at-val done">+25%</span><span class="at-val done">Sold 6 ($354)</span></div>
  <div class="at-row two"><span class="at-lab">Current: <b>TP2</b></span><button class="at-val" data-action="edit-tp2">+90%</button><span class="at-val">6 contracts</span></div>
  <div class="at-row"><span class="at-lab">Stop</span><button class="at-val bad" data-action="edit-stop">Trail 25%</button></div>
</div>
```

`at-val` modifiers: `ok` (green words), `bad` (red words), `done` (filled
green: a target that sold, a close that made money), `stopped` (filled red: a
stop that lost), `plain` (no outline), `sm` (a small pill that fits its words,
for a list of sales). `at-vals` holds several small pills in a line that
wraps; `at-when` is a time beside them.

**A trade card: the name with its count, the state, the result, Entry and
Sold with their times.** Stack several; a hairline falls between them by
itself.

```html
<div class="at-trade">
  <div class="at-trade-top">
    <div>
      <div class="at-trade-name">QQQ $647 CALL 11/27 <span class="at-count">(37 contracts)</span></div>
      <div class="at-from">Workflow: Morning gap</div>
    </div>
    <span class="at-tag ok">Trailed</span>
  </div>
  <div class="at-money up">+$576 (+62.9%)</div>
  <div class="at-row"><span class="at-lab">Entry</span><span class="at-vals"><span class="at-val sm">$2.10</span><span class="at-when">9:41 AM</span></span></div>
  <div class="at-row"><span class="at-lab">Sold</span><span class="at-vals"><span class="at-val sm">20 at $3.20</span><span class="at-val sm">17 at $3.55</span><span class="at-when">11:02 AM</span></span></div>
</div>
```

The sales are what really happened (count at price), not the planned targets.
`at-from` is left out when it is obvious where the trade came from.

**Segmented switch.** The picked one is `aria-pressed="true"` (or `.on`).

```html
<div class="at-seg" role="group">
  <button aria-pressed="true" data-action="range" data-range="day">Today</button>
  <button data-action="range" data-range="week">Week</button>
  <button data-action="range" data-range="month">Month</button>
</div>
```

**Full-width pill buttons with an icon.** One main action: `at-btn primary
full`. A pair or more: inside `at-btns`, they share the width.

```html
<button class="at-btn primary full" data-action="take-profit">
  <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M12 5v14"/><path d="m19 12-7 7-7-7"/></svg>
  Take profit now
</button>
<div class="at-btns">
  <button class="at-btn" data-action="refresh"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M21 12a9 9 0 1 1-2.64-6.36"/><path d="M21 3v6h-6"/></svg>Refresh</button>
  <button class="at-btn danger" data-action="close-all"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M18 6 6 18"/><path d="m6 6 12 12"/></svg>Close all</button>
</div>
```

`at-btn soft` is a teal tint instead of the solid teal. Icons to copy (each
goes inside `<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">`):

    refresh   <path d="M21 12a9 9 0 1 1-2.64-6.36"/><path d="M21 3v6h-6"/>
    pause     <rect x="6" y="5" width="4" height="14" rx="1"/><rect x="14" y="5" width="4" height="14" rx="1"/>
    play      <path d="M7 4v16l13-8z"/>
    sell      <path d="M12 5v14"/><path d="m19 12-7 7-7-7"/>
    close     <path d="M18 6 6 18"/><path d="m6 6 12 12"/>
    add       <path d="M12 5v14"/><path d="M5 12h14"/>
    check     <path d="M20 6 9 17l-5-5"/>
    chart     <path d="M3 3v18h18"/><path d="m7 15 4-4 3 3 5-6"/>
    edit      <path d="M12 20h9"/><path d="M16.5 3.5a2.1 2.1 0 0 1 3 3L7 19l-4 1 1-4z"/>
    open      <path d="m9 18 6-6-6-6"/>

**A bar.** Teal; `warn` turns it amber at a limit (`ok`, `bad` also exist).
The count goes on its own line under it.

```html
<div class="at-bar warn"><i style="width:100%"></i></div>
<div class="at-bar-line">2/2</div>
```

**A list row with a sparkline.** The name with its tags, one muted line, the
record at the right with its line under it, a chevron. Draw the line only
from real numbers; no series, no line.

```html
<div class="at-list">
  <button class="at-item" data-action="open" data-id="nvda">
    <span class="at-item-words">
      <span class="at-item-name">NVDA earnings run <span class="at-tag quiet">Workflow</span></span>
      <span class="at-item-line">Workflow by ST</span>
    </span>
    <span class="at-item-end">
      <span class="at-item-val up">+$2.5K (61% WR)</span>
      <svg class="at-spark up" viewBox="0 0 64 22" aria-hidden="true"><polyline points="0,18 10,16 20,17 30,11 40,12 50,6 64,3"/></svg>
    </span>
    <svg class="at-chev" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="m9 18 6-6-6-6"/></svg>
  </button>
</div>
```

The sparkline's points from a list of numbers:

```js
function sparkPoints(values) {
  var lo = Math.min.apply(null, values), hi = Math.max.apply(null, values), n = values.length - 1 || 1;
  return values.map(function (v, i) {
    return (i * 64 / n).toFixed(1) + ',' + (20 - (hi === lo ? 9 : (v - lo) / (hi - lo) * 18)).toFixed(1);
  }).join(' ');
}
```

**Empty state.** One short sentence and the one button that fixes it.

```html
<div class="at-empty">
  <div class="at-empty-h">No alerts yet.</div>
  <button class="at-btn" data-action="add-alert"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M12 5v14"/><path d="M5 12h14"/></svg>Add an alert</button>
</div>
```

**Columns that fold.** `at-cols` puts its children side by side when there is
room (each at least 320px) and in one column on a phone. Use it for the
sections of a page, not inside a row.

**Small print.** `at-note` is a centred muted line at the end of a section
("Prices as of 3:58 PM"). `at-muted` is any quiet text.

### One complete page

A whole `dashboard.html` built only from the pieces: the result first, a
switch, the open trade, the runs bar, the trade history, a list, an empty
state, and the page's own buttons. No outer container, no colour of its own,
no Run button (Atlas draws that). It reads right at 390px and at 1280px, in
both themes.

```html
<!doctype html>
<html>
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>SPY breakout</title>
</head>
<body>

<div class="at-head">
  <h1 class="at-name">SPY breakout <span class="at-tag ok">On</span></h1>
  <div class="at-big up">+$308 <span class="at-pct">(+16.2%)</span></div>
  <div class="at-big-sub">Today, 3 trades</div>
</div>

<div class="at-seg" role="group">
  <button aria-pressed="true" data-action="range" data-range="day">Today</button>
  <button data-action="range" data-range="week">Week</button>
  <button data-action="range" data-range="month">Month</button>
</div>

<div class="at-cols">
  <section>
    <h2 class="at-cap">Open trade</h2>
    <div class="at-head">
      <div class="at-name">SPY 604 Call <span class="at-tag ok">Open</span></div>
      <div class="at-big up">+$348 <span class="at-pct">(+24.7%)</span></div>
      <div class="at-big-sub">6 left</div>
    </div>
    <div class="at-rows">
      <div class="at-row"><span class="at-lab">Entry</span><span class="at-val">$2.35 (SPY 604.12)</span></div>
      <div class="at-row two"><span class="at-lab"><b>TP1</b></span><span class="at-val done">+25%</span><span class="at-val done">Sold 6 ($354)</span></div>
      <div class="at-row two"><span class="at-lab">Current: <b>TP2</b></span><button class="at-val" data-action="edit-tp2">+90%</button><span class="at-val">6 contracts</span></div>
      <div class="at-row"><span class="at-lab">Stop</span><button class="at-val bad" data-action="edit-stop">Trail 25%</button></div>
    </div>
    <div class="at-btns">
      <button class="at-btn primary" data-action="take-profit">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M12 5v14"/><path d="m19 12-7 7-7-7"/></svg>
        Take profit now
      </button>
    </div>

    <h2 class="at-cap">Runs today</h2>
    <div class="at-bar warn"><i style="width:100%"></i></div>
    <div class="at-bar-line">2/2</div>
  </section>

  <section>
    <h2 class="at-cap">Trades</h2>
    <div class="at-trade">
      <div class="at-trade-top">
        <div>
          <div class="at-trade-name">QQQ $647 CALL 11/27 <span class="at-count">(37 contracts)</span></div>
          <div class="at-from">Workflow: Morning gap</div>
        </div>
        <span class="at-tag ok">Trailed</span>
      </div>
      <div class="at-money up">+$576 (+62.9%)</div>
      <div class="at-row"><span class="at-lab">Entry</span><span class="at-vals"><span class="at-val sm">$2.10</span><span class="at-when">9:41 AM</span></span></div>
      <div class="at-row"><span class="at-lab">Sold</span><span class="at-vals"><span class="at-val sm">20 at $3.20</span><span class="at-val sm">17 at $3.55</span><span class="at-when">11:02 AM</span></span></div>
    </div>
    <div class="at-trade">
      <div class="at-trade-top">
        <div class="at-trade-name">SPY $600 PUT 11/26 <span class="at-count">(10 contracts)</span></div>
        <span class="at-tag bad">Stopped out</span>
      </div>
      <div class="at-money down">−$121 (−40.9%)</div>
      <div class="at-row"><span class="at-lab">Entry</span><span class="at-vals"><span class="at-val sm">$2.96</span><span class="at-when">10:15 AM</span></span></div>
      <div class="at-row"><span class="at-lab">Sold</span><span class="at-vals"><span class="at-val sm">10 at $1.75</span><span class="at-when">1:30 PM</span></span></div>
    </div>
  </section>

  <section>
    <h2 class="at-cap">Watching</h2>
    <div class="at-list">
      <button class="at-item" data-action="open" data-id="nvda">
        <span class="at-item-words">
          <span class="at-item-name">NVDA earnings run <span class="at-tag quiet">Workflow</span></span>
          <span class="at-item-line">Workflow by ST</span>
        </span>
        <span class="at-item-end">
          <span class="at-item-val up">+$2.5K (61% WR)</span>
          <svg class="at-spark up" viewBox="0 0 64 22" aria-hidden="true"><polyline points="0,18 10,16 20,17 30,11 40,12 50,6 64,3"/></svg>
        </span>
        <svg class="at-chev" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="m9 18 6-6-6-6"/></svg>
      </button>
      <button class="at-item" data-action="open" data-id="tsla">
        <span class="at-item-words">
          <span class="at-item-name">TSLA fades <span class="at-tag warn">Needs you</span></span>
          <span class="at-item-line">Signals by OGB</span>
        </span>
        <span class="at-item-end">
          <span class="at-item-val down">−$840 (38% WR)</span>
          <svg class="at-spark down" viewBox="0 0 64 22" aria-hidden="true"><polyline points="0,5 10,7 20,6 30,12 40,11 50,16 64,18"/></svg>
        </span>
        <svg class="at-chev" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="m9 18 6-6-6-6"/></svg>
      </button>
    </div>

    <h2 class="at-cap">Alerts</h2>
    <div class="at-empty">
      <div class="at-empty-h">No alerts yet.</div>
      <button class="at-btn" data-action="add-alert">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M12 5v14"/><path d="M5 12h14"/></svg>
        Add an alert
      </button>
    </div>
  </section>
</div>

<div class="at-btns">
  <button class="at-btn" data-action="refresh">
    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M21 12a9 9 0 1 1-2.64-6.36"/><path d="M21 3v6h-6"/></svg>
    Refresh
  </button>
  <button class="at-btn" data-action="pause">
    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><rect x="6" y="5" width="4" height="14" rx="1"/><rect x="14" y="5" width="4" height="14" rx="1"/></svg>
    Pause
  </button>
</div>

</body>
</html>
```
