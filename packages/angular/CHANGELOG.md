# @fragiola/calendar-angular

## 0.1.1

### Patch Changes

- [#40](https://github.com/fragiola/calendar/pull/40) [`4c4291e`](https://github.com/fragiola/calendar/commit/4c4291e541c0d74676d11a200d955bf3eb424ccf) Thanks [@maurodesouza](https://github.com/maurodesouza)! - A controlled `view` or `date` the model refuses when the root creates it (a date outside `validRange`, a `days` view without `days`) now warns once that it was not applied, as the same value already did after the mount. The model's value stays, as before.
- Updated dependencies [[`801d265`](https://github.com/fragiola/calendar/commit/801d2654ae5ae565f07fee08f119f5036b372070)]:
  - @fragiola/calendar@0.1.1

## 0.1.0

### Minor Changes

- [#20](https://github.com/fragiola/calendar/pull/20) [`f3b4428`](https://github.com/fragiola/calendar/commit/f3b4428157760da2b932676654e93020f42c37b3) Thanks [@maurodesouza](https://github.com/maurodesouza)! - Start `@fragiola/calendar-angular`: the calendar's parts as standalone attribute directives on your own elements (`[calendarRoot]`, `[calendarDayGrid]`, `[calendarDay]`, `[calendarTimeEvent]`, … listed in `CALENDAR`), each part's state as a signal through `exportAs`, `ng-template`s for the collections, structural directives for the parts shown only in some states (`*calendarMore`), the two-way `[(events)]`, `[(view)]` and `[(date)]`, the engine's events as outputs, the injection functions (`injectCalendar()`, `injectCalendarTitle()`, `injectDay()`, …), `createCalendarRef` / `injectCalendarRef`, and every feature's secondary entry point with its directives and the root's feature directive (`calendarSelection`'s `(rangeSelect)`, `calendarDragAndDrop`'s `(eventDrop)`, `calendarExternalDrop`'s `(externalDrop)`). Zoneless: a change of the calendar is on screen before the next task; a server render shows the model's state.

### Patch Changes

- [#28](https://github.com/fragiola/calendar/pull/28) [`00b2fda`](https://github.com/fragiola/calendar/commit/00b2fdaf2e0c9e48ee6c79ea32904fa183fc66ed) Thanks [@maurodesouza](https://github.com/maurodesouza)! - A faster Next, Previous and Today: the time grid's column headers, columns and slots, and a row's days, are keyed by their position, so the next range updates the same elements with their new dates instead of creating them again. State of your own in a cell's template now stays with its position; track it by its date (`@for (one of [date]; track one)`) to start it over.
  
  PageUp and PageDown keep focus on the reused cell: `(announce)` now receives `{ kind: "range", range, focused }` for each range a key shows, for your live region to say.

- [#28](https://github.com/fragiola/calendar/pull/28) [`9b1107d`](https://github.com/fragiola/calendar/commit/9b1107d4d7b24b405156e5e479065540fbbe1978) Thanks [@maurodesouza](https://github.com/maurodesouza)! - Faster drags and drops: each part's `computed` reads a revision bumped only by the view changes that may reach it (`engine.adapter.affects`), so a preview moving runs only the previews'; the root tells the engine a render committed only after a render that touched the calendar, not after every render of the application.

- [#35](https://github.com/fragiola/calendar/pull/35) [`1792a51`](https://github.com/fragiola/calendar/commit/1792a512a408a8b20acf74f91c65d40bd3b02649) Thanks [@maurodesouza](https://github.com/maurodesouza)! - The READMEs say how to install each package and link the documentation on fragiola.com.
- Updated dependencies [[`4719b42`](https://github.com/fragiola/calendar/commit/4719b421b54fbb18fce6f1527e6306e997cb3352), [`00b2fda`](https://github.com/fragiola/calendar/commit/00b2fdaf2e0c9e48ee6c79ea32904fa183fc66ed), [`d4c1d82`](https://github.com/fragiola/calendar/commit/d4c1d8279ea6cf0b04ed330c198d33eb22cba97c), [`0684b02`](https://github.com/fragiola/calendar/commit/0684b020944cbf510cd17b9127f3bb48f8b24fa5), [`a854096`](https://github.com/fragiola/calendar/commit/a854096cf2c5abc290e8af49d97913eac64581f3), [`ae1ce8f`](https://github.com/fragiola/calendar/commit/ae1ce8f2d530ead296f6f8585c29d7896760d850), [`1792a51`](https://github.com/fragiola/calendar/commit/1792a512a408a8b20acf74f91c65d40bd3b02649), [`5bdbe2c`](https://github.com/fragiola/calendar/commit/5bdbe2c97707ebca4124e624cd1ccc82d0dde235), [`ea671b3`](https://github.com/fragiola/calendar/commit/ea671b3af425fb160d8985a51e89becf200a50b9)]:
  - @fragiola/calendar@0.1.0
