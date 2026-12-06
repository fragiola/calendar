# @fragiola/calendar

## 0.1.1

### Patch Changes

- [#40](https://github.com/fragiola/calendar/pull/40) [`801d265`](https://github.com/fragiola/calendar/commit/801d2654ae5ae565f07fee08f119f5036b372070) Thanks [@maurodesouza](https://github.com/maurodesouza)! - A scope `all` or `following` edit started from an occurrence that its own change (scope `this`) had turned all-day or timed, unlike its series, is now refused with "a series stays all-day or timed: change this occurrence alone". It used to answer `ok` and leave a series with no occurrences, in a document that no longer loaded.

## 0.1.0

### Minor Changes

- [#18](https://github.com/fragiola/calendar/pull/18) [`4719b42`](https://github.com/fragiola/calendar/commit/4719b421b54fbb18fce6f1527e6306e997cb3352) Thanks [@maurodesouza](https://github.com/maurodesouza)! - The time grid's layer of columns is the grid's last row and each column its day's gridcell, so each day's list of timed events sits in a cell (axe reports no violation). A day's "+N more" link is the last item of its events on the keyboard: Down from the last event (or Enter on a day whose events are all hidden) focuses it, Up goes back, Escape returns to the day.

- [#17](https://github.com/fragiola/calendar/pull/17) [`0684b02`](https://github.com/fragiola/calendar/commit/0684b020944cbf510cd17b9127f3bb48f8b24fa5) Thanks [@maurodesouza](https://github.com/maurodesouza)! - Start `@fragiola/calendar`: the package exists with its entry, its packaging (dist-only published `exports`, no side effects, zero runtime dependencies) and its core guard. Its first API, the date and time-zone engine, follows.

- [#19](https://github.com/fragiola/calendar/pull/19) [`a854096`](https://github.com/fragiola/calendar/commit/a854096cf2c5abc290e8af49d97913eac64581f3) Thanks [@maurodesouza](https://github.com/maurodesouza)! - The grids say their date cells' state in ARIA: `aria-current="date"` on today's day (and a time grid's header of today), `aria-selected` on every day and slot while `selection()` is installed (its grid `aria-multiselectable`), `aria-disabled` on the days and slots outside `validRange`. A month's column headers carry only their weekday's `data-date` and `data-weekend`, never the first row's day state. A time grid numbers its columns (`aria-colcount` on the grid, `aria-colindex` on every cell, the time axis first), so every row counts the same columns.

- [#18](https://github.com/fragiola/calendar/pull/18) [`5bdbe2c`](https://github.com/fragiola/calendar/commit/5bdbe2c97707ebca4124e624cd1ccc82d0dde235) Thanks [@maurodesouza](https://github.com/maurodesouza)! - The time grid's ARIA is row-major: a header row, the all-day row, then a row per slot (a row header and a gridcell per day); each day's timed events are a list in a positioned column layer, and an event's part is named where it shows (`segment`, `time-event`, `list-event`). New: `partAttributes` (a part's attributes before an engine), `event.set-all` (a controlled list of events), `engine.get("selection-segments")`, `ENGINE_EVENT_CALLBACKS`, the engine events typed by feature (`EngineEventTypeOf`), and the navigation buttons' parts. A key on an app's control or a registered button inside the root is left to it; a "+N more" link's Enter and assistive click are its tap.

- [#20](https://github.com/fragiola/calendar/pull/20) [`ea671b3`](https://github.com/fragiola/calendar/commit/ea671b3af425fb160d8985a51e89becf200a50b9) Thanks [@maurodesouza](https://github.com/maurodesouza)! - A month whose rows render their week number numbers its columns: `partAttributes` and `engine.adapter.attributes` take `{ weekNumberColumn }` (`PartAttributeOptions`), and the roots' `weekNumberColumn` (`week-number-column` in Vue) passes it to every part. The grid's `aria-colcount` then counts the week numbers' column, each week number is column 1 and the days and their headers from 2, so the header row of seven and the rows of eight agree; a `Calendar.WeekNumber` rendered without it warns once.

### Patch Changes

- [#28](https://github.com/fragiola/calendar/pull/28) [`00b2fda`](https://github.com/fragiola/calendar/commit/00b2fdaf2e0c9e48ee6c79ea32904fa183fc66ed) Thanks [@maurodesouza](https://github.com/maurodesouza)! - A faster Next: the parts' attributes read the time grid, its columns and each day's attributes once per state, the engine keeps its tab stop, and an element an adapter reuses for another date stays registered when its new date is registered before its old one goes.
  
  A key that shows another range (PageUp, PageDown, Shift with them, an arrow past the grid) emits `announce` with `{ kind: "range", range, focused }`: the view's current range and the focused cell. A reused cell keeps DOM focus, so no `focus` event tells a screen reader the date changed; feed the announcement to a polite live region.

- [#28](https://github.com/fragiola/calendar/pull/28) [`d4c1d82`](https://github.com/fragiola/calendar/commit/d4c1d8279ea6cf0b04ed330c198d33eb22cba97c) Thanks [@maurodesouza](https://github.com/maurodesouza)! - Faster drags and drops: the host's zone (`timeZone: "local"`) is read once and again at the engine's midnight refresh, "today", zone and locale checks are cached, so no `Intl` object is built on a hot path. `engine.adapter.attributes` is memoised per part and returns the same record while a part's attributes are the same; a `ViewChange` names its scopes (`focus`, `gesture`, `preview`, `selection`, `layout`), told once per input event, and `engine.adapter.affects(change, part)` says which parts a change may reach.

- [#18](https://github.com/fragiola/calendar/pull/18) [`ae1ce8f`](https://github.com/fragiola/calendar/commit/ae1ce8f2d530ead296f6f8585c29d7896760d850) Thanks [@maurodesouza](https://github.com/maurodesouza)! - The keyboard keeps the day it entered a multi-day segment from: Up and Down move among that day's events, and a pending focus lands on the segment's part in the day's row.

- [#35](https://github.com/fragiola/calendar/pull/35) [`1792a51`](https://github.com/fragiola/calendar/commit/1792a512a408a8b20acf74f91c65d40bd3b02649) Thanks [@maurodesouza](https://github.com/maurodesouza)! - The READMEs say how to install each package and link the documentation on fragiola.com.
