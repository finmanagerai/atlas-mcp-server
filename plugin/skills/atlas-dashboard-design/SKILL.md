---
name: atlas-dashboard-design
description: How a page you build must look - a dashboard, a mini app or a widget, from the Atlas chat, the dashboard tool or Atlas Studio - the rules, and the at- pieces to build it from, as HTML to copy. Read it before you build or change one.
---

# Designing a dashboard that does not look generated

## The look, in short

THE LOOK, THE SAME FOR EVERY PAGE YOU BUILD (a dashboard, a mini app, a widget), wherever you build it: Atlas's font, colours and pieces are already on the page, light and dark. Build from the pieces, the `at-` classes: one centred head (`at-head` with `at-name`, a tag, `at-line`), the result first and big (`at-big` with `at-pct`, `at-big-sub`), facts as label and value rows (`at-rows` > `at-row` with `at-lab` and `at-val`), lists (`at-list` > `at-item`), a switch (`at-seg`), full-width round buttons (`at-btns` > `at-btn`), tags (`at-tag`), tables (`at-table`), tabs (`at-tabs`), an empty state (`at-empty`); charts with `atlas.line`, `atlas.bars`, `atlas.donut`, `atlas.table`. Records (trades, fills, signals, runs) read line by line, one row each, newest first, never as a donut or a ring; keep the page simple and let it run its whole length. Every colour from the theme (`var(--ink)`, `var(--muted)`, `var(--line)`, `var(--accent)`, `var(--ok)`, `var(--bad)`, `var(--chart-1)` to `--chart-6`), never a hex; the accent is blue teal, never green. Write on the background with space between parts: no box in a box, no card round a group, no emoji or icon that only decorates. Centre headings and labels, say each thing once, what matters first, never cut words with "..." (they wrap), show when the numbers are from. Readable on a phone and a computer: nothing wider than the screen, columns that stack under 600px. The pieces as HTML to copy, and the rules behind them: the skill atlas-dashboard-design.

## Where this applies

Every page you build for the person: a dashboard (the `dashboard` tool, a
`Dashboards/<name>.html` file in the Atlas chat, a `dashboard.html` or
`dashboard.js` in an Atlas Studio project), a mini app in a chat answer, and a
widget. They all get the same theme, font and pieces. Where this says
`dashboard.html`, read your own whole page; a `dashboard.js` drawing and a
`widget.js` are Atlas Studio's.

## Start here

**Start here (owner, 2026-11-30: "I want every agent to be building a UI
that's as nice as this ... instead of them building complicated stuff").**
Atlas's own screens are built from a small set of pieces, and every page you
build already has them: the `at-` classes in "The pieces" below. Build a
dashboard, a widget or a mini app FROM THEM, in plain HTML, before you invent
a layout of your own. Read "How a page looks" for the rules, copy the snippets,
and start from the example page at the end of that section. Simple beats
clever.

Owner, 2026-09-03, looking at a real one: *"this is very AI given… right now
it's classic AI. We need the stuff to blend in the background, not container
wrapping all the time. Use containers only when needed."*

That page was not badly built. It was **over-boxed**: a bordered card around
the title block, a bordered pill around each of three counters, a bordered card
around each contract, an inner rule under each. Nine borders to show four
facts. Every one of them was drawn without a reason, because drawing one is the
default instinct — and the result reads as a form, not as an instrument.

Before you draw anything, read the data the page will draw: call the tool
that fills it once (or open its data file) and build on its real fields; then
check the drawn numbers against it.

## HARD RULE: records line by line, never in circles

Owner, 2026-12-21, of a Discord P&L page on his phone: *"it's showing me
some circle stuff instead of showing me line by line, just the way I have it
in the normal dashboard ... keep it simple."* Trades, fills, signals and runs
are rows: `at-rows` for a few facts, `at-list` or `at-table` for the records,
one record a line, newest first, the money at the right. A donut or a ring is
for a share of a whole (how an account is split), never for a list of
records, and never the only way a number is shown. Do not cap the page's
height or put a scroll box inside it: the page runs its whole length and the
app scrolls it.

## HARD RULE: write on the background, never a box in a box

Owner, 2026-10-27: *"One thing I hate is when you're stacking container upon
container instead of writing things on the background. Using AI sloppy icons
... We need everything to look smooth and adhere to the background."*

This is not a preference to weigh. Before a page, a widget, a task's Activity
or anything else you draw is done, check it:

- **No container inside a container.** A section is a heading and its
  content on the page itself. No card holding cards, no bordered box round a
  group of boxes, no panel round a table, no pill round a number.
- **No decorative icons.** No emoji, no icon in front of every heading,
  label or row, no symbol that only fills space. An icon stays only where it
  is the thing you press (a button) or carries meaning a word cannot.
- **Smooth on the background.** The page's own colour behind everything; a
  section is set apart by space and type size, at most one hairline. No
  coloured side strips, no thick outlines, no shadows stacked on shadows.
- **The same for tasks.** A task that writes a dashboard, a report or its
  Activity follows this too.

## The rule

**A container earns its border by separating things that would otherwise be
confused for each other.** If nothing would be misread without it, it is
decoration, and decoration on an instrument is noise.

Ask, for each box you are about to draw: *what would a reader get wrong if this
border were not here?* If you cannot answer, do not draw it.

## What to do instead

**Let it sit on the background.** The page already has a surface. A heading, a
number and a caption in the open read as one thing because they are near each
other — proximity groups more quietly than a rule does, and it costs nothing.

**Space is the separator.** Two facts a line apart are already two facts. A gap
of 18–24px between groups does what a border does, without the border.

**Weight and size say what matters.** A number at 28px next to a label at 12px
in a muted colour is a hierarchy. Wrapping the pair in a box adds nothing to it.

**One line, where a line genuinely helps.** A single hairline between a table's
rows, or above a footer, is worth it: those are places where a reader really can
run two things together. Use `1px solid var(--line)`, not a full outline.

**Right-align numbers, left-align words.** In a column of prices, the decimal
points should line up. That does more for legibility than any container.

## The accent is blue teal. Never green.

Owner, 2026-09-04: *"for local Stop and Run now, let the AI use blue teal, not
green — blue teal is my favourite colour."*

    --teal   #00b4d8 light   #22c3e6 dark    the accent: primary buttons,
                                             progress bars, focus rings, links
    --bad    #ef4444                         Stop, errors, a number that fell
    --ok     #16a34a                         ONLY a number that went up

Green is not a house colour here. It means one thing, a value that rose, and
using it for a button borrows that meaning for something that has nothing to do
with it. `Run now` is the accent, not a gain.

You will not usually type any of them, because the one button everybody used
them for is not yours any more: **Atlas draws Run and Stop itself**, at the top
of the page, correct by construction. Do not draw one. If you want to show the
state some other way, `atlas.running` is the truth about it.

For your OWN buttons, `primary` is the teal and `danger` is the red. A whole
`dashboard.html` gets the same theme tokens as a drawing (they arrive with the
bridge), so write `var(--accent)` and `var(--bad)` there too, never a hex: a
single fixed colour is wrong in one of the two themes.

## THE OUTER ONE IS NEVER YOURS

Owner, 2026-09-04: *"tell the AI agents they should not bother creating an
outside or external container for the objects. Let them write the UI to the
screen or background supplied."*

You are given a page. It already has the background, the padding, the width,
the theme and the fonts, and it is already sized to whatever you draw. So the
first thing in your drawing must never be a wrapper around everything else:

```js
// NO. A page inside the page.
var shell = atlas.el('div', { class: 'card' });      // a border around the lot
shell.style.background = '#0e1116';                   // a second background
shell.style.maxWidth = '1040px';                      // a second column
root.appendChild(shell);
```

That gets you a box drawn inside a box, one background sitting on another,
usually a stripe of the wrong colour down each side, and a page that ignores
the reader's theme.

```js
// YES. Straight onto what you were handed.
root.appendChild(atlas.el('h1', null, data.title));
root.appendChild(atlas.el('p', { class: 'sub' }, data.status));
rows.forEach(function (r) { root.appendChild(rowFor(r)); });
```

The same applies to a whole `dashboard.html`: paint `body` with the theme it is
given, and do not add an outer `<div class="container">` around the document.

Concretely, in your drawing:

- **Never** set a background on a top-level wrapper. The page has one, in both
  themes, and yours will be wrong in one of them.
- **Never** put a border, a shadow or a radius around the whole drawing.
- **Never** set a `max-width` or a fixed width at the top level. The width is
  the window's and it moves (see "Every width" below); a width of yours is
  wrong on every screen but the one you picked.
- Containers **inside** the drawing are still fine where they earn it: the rows
  of a list, a group that would otherwise be misread. Just not around the lot.

## When a container IS right

- **A row you can act on** — clickable, hoverable, selectable. The surface says
  it is a target. Give it a background on hover, not a permanent border.
- **Something genuinely apart** — an error, a warning, one live position among
  a list of closed ones. The box says *this one is different*, and it only
  works if the others are NOT boxed.
- **A real grid of cards**, where each card is a separate subject a reader will
  compare side by side. Then box them all, once, lightly — and nothing inside
  them.

Never nest one. A card inside a card inside a panel is three borders arguing.

## Colour

- Colour means something or it is not used. Green up, red down, teal for what
  is live or interactive. Nothing else gets a colour.
- Muted grey for labels, full contrast for values. Most text on a dashboard is
  a label and should recede.
- Do not tint backgrounds to group things. That is the same mistake as a
  border, with worse contrast.

## Phones, always

This gets opened on a phone. The Atlas app runs on a desktop, but the web shows
the same dashboard and people read it standing up — so a page that only works
at 1000px wide is a page half its readers cannot use.

- **One column under about 640px.** A row of stat cards becomes a stack. A
  table with six columns becomes rows of label-and-value, or drops the columns
  that were only ever nice to have.
- **Never a horizontal scrollbar.** If something must be wide — a long table —
  let that ONE element scroll inside itself, not the page.
- **THE PAGE SCROLLS, YOU DO NOT.** Atlas already gives this dashboard a
  scrolling page, in the app and on the web. Do not make your own: no
  `height:100vh` or `height:100%` on `body` or on a wrapper, no `overflow:auto`
  or `overflow:scroll` on a container that holds the whole page, no
  `position:fixed` shell with a scrolling middle. Two scrollers stacked inside
  each other is not twice as good, it is a page where a finger or a wheel picks
  the wrong one and the thing you were reading stops moving — worst on a phone,
  where the outer scroll is how you get anywhere (owner, 2026-09-05). Let the
  content be as long as it is; the page carries it. The ONE exception is the
  wide element above, which scrolls sideways inside its own box and never
  vertically.

  The mechanism, so the rule makes sense: your dashboard is drawn in a frame
  that MEASURES YOUR CONTENT and grows to fit it, then the page around it
  scrolls. Give the content a fixed viewport height and you have told the frame
  your page is exactly one screen tall — so it stops growing, and everything
  past that first screen is only reachable through a second scrollbar fighting
  the first.

  **THE ONE KIND OF PAGE THAT IS AN EXCEPTION: AN APP.** A chat with its
  composer at the bottom, a console, a live log with an input: the SCREEN is
  the unit, not the content. Build that one against the window: `body` (or one
  wrapper) at `height:100vh`, a flex column, the message list `flex:1;
  overflow-y:auto`, the composer last. Atlas sees a page laid out against the
  window (a box at the window's height, `vh` in its CSS, or a fixed shell) and
  gives it the whole rest of the screen in the app's tab, its window, the web
  and a phone, above a phone's tab bar, exactly as it looks in the app's own
  window (owner, 2026-09-25: a chat came out as a strip on the web until this).
  Everything else on this page, a report, a table, a set of cards, is content:
  let it be as long as it is.
- **Size in relative units.** `max-width:100%` on anything that could overflow;
  avoid fixed pixel widths on containers. `clamp()` for type that should shrink.
- **Targets you can hit with a thumb**: at least 32px tall, with space between
  them. Two buttons a few pixels apart are one button to a thumb.
- **Do not hide the important thing.** If a column has to go, drop the least
  useful one, not the number the person opened the page for.

## Every width, and every width IN BETWEEN

Owner, 2026-09-24: *"when the user sizes the screen up and down, it needs to
react. Right now for large screens it looks different from small."*

The dashboard is exactly as wide as the space it is shown in: the app's tab,
the expanded window, the web page, a side panel, a phone. That is the default,
and it MOVES: drag the window and the width changes under you, on macOS,
Windows and Linux alike (Windows at 125% or 150% scaling simply reports fewer
pixels). There is no fixed width to design for. There is a range, from about
360px to well past 2500px, and the page must be right at every point of it,
including while it is being dragged.

What Atlas does for you, so do not rebuild it:

- **The height follows the content, both ways.** Grow, shrink, open a
  `<details>`, switch a tab: the frame is re-measured. Never set a height on
  the page to help it.
- **A drawing is drawn again when the width changes** (debounced, after the
  drag settles), with typed text, focus and scroll kept, exactly as for new
  data. A drawing with `update(data, root)` gets `update` instead.
- **`atlas.width` and `atlas.size`** say how wide it is now, and `<html>`
  carries `data-size="phone|tablet|desktop|wide"` (under 640, under 1024,
  under 1600, above). `atlas-resize` fires on `window` when it changes, for a
  whole `dashboard.html` that sizes things in code.
- **`atlas.fit(canvas, height)`** sizes a canvas to the width it has now, sharp
  on any screen (it handles the pixel ratio), and hands back `{ctx, width,
  height}`. Call it inside `render`, and the redraw keeps the chart the width
  of the window.

What you do:

- **Lay out with the width, never at a width.** Rows of cards are
  `grid-template-columns: repeat(auto-fit, minmax(220px, 1fr))`: one column on a
  phone, three on a laptop, six on a wide monitor, and every step in between,
  with no breakpoint to get wrong. Two panels side by side are
  `repeat(auto-fit, minmax(420px, 1fr))`, which stacks them when there is no
  room for both.
- **Nothing is fixed in pixels across.** No `width: 900px`, no chart drawn at a
  number you picked. A chart is as wide as its box (`atlas.fit`, an SVG with a
  `viewBox` and `width:100%`, or bars in percent).
- **A chart has a sensible height of its own**, not one derived from the width:
  a line chart stretched to 2500px should stay about 220 to 320px tall, not
  become a poster.
- **Wide is not an invitation to stretch.** On a big screen let more things sit
  side by side (the grid above does it); do not make one table 2500px wide.
  Paragraphs already stop at a readable 80 characters.
- **Where a layout must change shape, use the width you are given**:
  `@media (max-width: 1023px)` inside the page, or `[data-size="tablet"]`,
  refers to the dashboard's own width, not the screen's, so it is right in a
  side panel as well as a window.
- **Never `vh` for a size in a page of content.** The frame follows your
  content, so `100vh` there only says "this page fills the screen", and Atlas
  will take you at your word: an app (above) gets the screen, a report with a
  stray `min-height:100vh` gets empty space under it. `vw` is the frame's
  width, which is fine but `%` says it better.

Check it at more than one width: `atlas dashboard check` (or `dashboard.check()`
from a script) renders the person's full screen, a 1024px window and a phone,
in both themes, and says in words what is wrong. Fix every `broken` finding and
check again.

## Both themes, always: the theme is fixed, everything else is yours

Owner, 2026-09-23: *"make the dashboard dynamic so things can be built on top;
only the theme is what keeps constrained."*

**The theme is the one thing you do not choose.** It arrives as tokens that
already flip between light and dark, in a drawing AND in a whole
`dashboard.html`. Take every colour from them:

    --surface  --surface-2  --hover        cards, raised rows, hover
    --ink  --ink-2  --muted                text, secondary text, labels
    --line  --line-strong                  borders and dividers
    --accent  --accent-ink  --accent-soft  primary, text ON the accent, a tint
    --ok  --bad  --warn  (+ -soft tints)   rose, fell, needs a look
    --chart-1 … --chart-6  --grid          series colours, gridlines
    --radius  --shadow  --font  --mono

(`--teal`, `--card` and the other older names still work.) A hex in your CSS is
a colour that is right in one theme and wrong in the other; a token is right in
both. A page that hardcodes dark is unreadable for half the people who open it.

**Everything else is yours.** Atlas's base styles (buttons, inputs, tables,
headings, `.stat`, `.grid`) and its look (the next section) sit in cascade
layers with no weight at all, so
ANY rule you write wins: your own class, a plain `button{}` rule, an inline
style, in any order. Build your own tab strip, chips, icon buttons, charts or
layout on top; nothing of ours pulls it back to a 34px pill. The only things you
cannot restyle are Atlas's own Run control and the error box, which are keyed
on their ids and not yours to draw.

Do not set `color-scheme` or a background on `html`/`body`: the theme does
both, and a page background of its own is the stripe of the wrong colour down
each side described above.

## Atlas's own look is the default

Owner, 2026-10-15: *"as default use my font, button stylings etc, but the
agents can change this."*

Every page you build here (a `dashboard.js` drawing, a whole
`dashboard.html`, a `widget.js`) already starts in Atlas's own look, in both
themes, with nothing written by you: the app's font (Inter, as `--font`), its
pill buttons, its fields with the teal focus ring, and these classes for the
rest. Use them before writing your own:

    at-btn                   a button: add primary, danger, ghost, sm, icon
                             (icon = round, symbol only, with a title)
    at-field  at-label       an input, select or textarea, and its name
    at-tag                   a small pill: add ok, bad, warn or accent
    at-card                  one card, where a card earns its border
    at-table                 a table; give number cells the class num
    at-tabs                  a row of tabs: the open one is aria-selected="true"
    at-muted                 a quiet line

and, since 2026-11-30, the pieces of Atlas's own screens (the next section):
`at-head`, `at-name`, `at-big`, `at-cap`, `at-rows` / `at-row` / `at-val`,
`at-trade`, `at-seg`, `at-btns`, `at-bar`, `at-list` / `at-item` /
`at-spark`, `at-empty`, `at-cols`.

```js
root.appendChild(atlas.el('div', { class: 'at-tabs' },
  atlas.el('button', { 'aria-selected': 'true' }, 'Today'),
  atlas.el('button', null, 'This week')));
root.appendChild(atlas.el('span', { class: 'at-tag ok' }, 'Filled'));
root.appendChild(atlas.el('button', { class: 'at-btn primary', 'data-action': 'refresh' }, 'Refresh'));
```

**It is a default, not a rule.** When the person asks for another look, give
it to them: every one of these rules is weightless (a cascade layer and
`:where()`), so anything you write wins, in any order. Your own class, a plain
`button{}` rule or an inline style replaces ours. Another font is one line:
`:root{--font:'Georgia',serif}`. Only the theme's tokens stay: keep taking
colours from them so both themes still read.

## How a page looks: the owner's rules (2026-11-29 / 11-30)

These are the rules Atlas's own app was rebuilt to in November 2026, and the
owner wants every page an agent builds to read the same way. Each one is a
thing he asked for, often more than once.

- **One edge, space not boxes.** Everything starts on the same left edge and
  runs to the same right edge. Groups are set apart by space and a centred
  caption, never by a grey box, a card round a card or a line under every
  row. At most one hairline, between two trades in a list. The page stays
  transparent: no background colour of your own on the page or on a piece.
  A side-panel widget's colour is the person's choice in the panel, never
  the agent's.
- **One edge value, one share of the window.** Every margin at the
  window's edge is the same proportion of the window's width, so a page looks
  the same on every screen: `--edge: clamp(10px, 4.1vw, 28px)` (16px on a
  390 phone, 28px from about 680 wide up), plus the device's safe
  area where there is one (`max(var(--edge), env(safe-area-inset-top))` at
  the top, the same on the other sides). The gap from the floating top
  buttons to the first content is that value. Every floating piece (the top
  buttons, a scroll-down arrow, a chat box, a speaker bubble) keeps that
  distance from the window's edges and from each other, and never covers
  text or another piece. A down arrow sits wholly inside its column, above
  the chat box. Never a fixed pixel gap instead.
- **What floats stays put.** The top buttons, a row of tabs, the chat box
  and the arrow stand at the same place on every page and do not move while
  the page scrolls or loads. The same level of tabs has one height, one size
  of words and one place on every page.
- **Say less.** One line where you were going to write three. No subtitle
  that repeats the title or the card ("Your trades", under "Trades"). No
  description a button already says. No value said twice.
- **Nothing unset.** A row only when it has a value: no "Trailing stop: Off",
  no "None", no empty column.
- **Centre headings, labels of sections and big numbers; left only for
  running text.** A page's name, a section caption and the big result sit in
  the middle; paragraphs and list lines stay left.
- **Tags beside titles.** The state of a thing ("On", "Paused", "Needs you",
  "Open", "Stopped out") is a small tag right after its name, never folded
  into the line under it.
- **Values are outline pills.** A label on the left, its value in a rounded
  outline pill on the right, read-only ones too. Never bare words floating.
  A target that sold is a filled green pill, a stop that lost a filled red
  one.
- **The big number is money and %.** "+$308 (+16.2%)", both, every time, a
  loss too ("−$121 (−40.9%)"). People read a % faster than a price.
- **Green for zero or more, red for less than zero.** Green and red belong to
  money and %; teal (the accent) is what you press or what is live; amber is
  "at the limit" or "needs a look". Nothing else gets a colour.
- **No ticker inside a value.** The name already says SPY: "≥ $604.00",
  "Stop to $594.00", "+25%". Keep ≥ / ≤ and say $ or %.
- **Every worded button has an icon,** before the words. Different words never
  share an icon. Main actions are full-width pills.
- **Never "…".** Never cut a name, a line or a value short. Say less and let
  it wrap onto another line.
- **Times in the person's clock,** 12-hour: "9:41 AM", never "09:41".
- **People by alias** ("by ST", "Signals by OGB"), never a full name.
- **Phone first.** Build it at 390px wide first, then let `at-cols` put
  sections side by side on a wide screen. Nothing runs off the side.
- **Use the pieces.** If one of the pieces below does the job, use it as it
  is. Do not draw your own card, table or stat grid for something a piece
  already shows.

## The pieces: copy these, do not invent layouts

Every piece as HTML to copy (the head and its state tag, the big result,
section captions, label and value rows, a trade card, the switch, buttons,
a bar, list rows with a sparkline, the empty state, columns that fold, small
print) and one complete page are on the page
"atlas-dashboard-design/references/pieces.md" (beside this file:
`references/pieces.md`). Read it before you write the HTML, and build from
those pieces only.

## Now make it good

Everything above is the floor: nothing broken, nothing boxed in for no reason.
Clearing it is not the same as designing something, and a page that merely
passes reads as a form (owner, 2026-09-04: "I'm aware we are keeping the UI
basic, but add in the skill that the UI should be creative").

So once it is correct, make it worth looking at. What that means here:

- **Lead with the number that matters.** A dashboard usually has ONE fact the
  person opened it for. Make it big, put it first, and let everything else be
  smaller than it. A grid of eight equal tiles has decided that nothing matters
  more than anything else, which is almost never true.
- **Show shape, not just values.** A column of numbers is a table; the same
  numbers as a bar, a sparkline, a filling ring or a row of coloured cells is a
  glance. You can draw all of those with plain elements and a width in percent —
  no library, no chart framework.
- **Let the data pick the treatment.** Something rising and falling wants a
  direction and a colour. Something with a target wants a bar against that
  target. Something waiting wants to say what it is waiting FOR. Progress that
  never moves is not progress.
- **Say what it means, not only what it is.** "SPY 502.31" is a value.
  "SPY 502.31, 0.4% under the wall it has been rejecting all week" is the
  reason the person opened the page.
- **Use the space you have.** A wide page with everything crammed into a
  300px column is not restraint, it is a phone layout on a desktop. Let the
  grid put more side by side as the window grows.
- **Motion only where something actually changed.** A number that just updated
  can say so for a moment. Nothing should animate on a loop; a dashboard is
  read, not watched.

Still no outer container, still blue teal and never green, still readable on a
phone, still both themes. Creative is what you do INSIDE those, not an argument
against them.

What is left, in both themes, is the design.

