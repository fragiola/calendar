# @fragiola/calendar-react

## 0.1.1

### Patch Changes

- [#40](https://github.com/fragiola/calendar/pull/40) [`4c4291e`](https://github.com/fragiola/calendar/commit/4c4291e541c0d74676d11a200d955bf3eb424ccf) Thanks [@maurodesouza](https://github.com/maurodesouza)! - A controlled `view` or `date` the model refuses when the root creates it (a date outside `validRange`, a `days` view without `days`) now warns once that it was not applied, as the same value already did after the mount. The model's value stays, as before.
- Updated dependencies [[`801d265`](https://github.com/fragiola/calendar/commit/801d2654ae5ae565f07fee08f119f5036b372070)]:
  - @fragiola/calendar@0.1.1

## 0.1.0

### Minor Changes

- [#18](https://github.com/fragiola/calendar/pull/18) [`62ba652`](https://github.com/fragiola/calendar/commit/62ba65273445947b84571887e48b466b4f63a91e) Thanks [@maurodesouza](https://github.com/maurodesouza)! - `Calendar.Segment` places itself from the layout: its lane (`--calendar-lane-size`) and its days (`--calendar-day-gap`) on logical properties, in its day's `Calendar.DayEvents`, which holds the row's lanes; a row's `Selection` and `DragPreview` sit over their days (`--calendar-row-inset`). The collection parts call their children function again only for a row, column, slot or segment whose layout changed, so moving an event re-renders what it touches.

- [#18](https://github.com/fragiola/calendar/pull/18) [`5bdbe2c`](https://github.com/fragiola/calendar/commit/5bdbe2c97707ebca4124e624cd1ccc82d0dde235) Thanks [@maurodesouza](https://github.com/maurodesouza)! - Start `@fragiola/calendar-react`: the `Calendar.*` primitives for the month, time-grid and list views, the navigation buttons, the part and value hooks, `createCalendarRef` / `useCalendarRef`, and every feature's entry with its parts (`Selection`, `DragPreview`, `ResizeHandle`, `NowIndicator`, `BusinessHours`). A server render is the first client render.

- [#20](https://github.com/fragiola/calendar/pull/20) [`ea671b3`](https://github.com/fragiola/calendar/commit/ea671b3af425fb160d8985a51e89becf200a50b9) Thanks [@maurodesouza](https://github.com/maurodesouza)! - A month whose rows render their week number numbers its columns: `partAttributes` and `engine.adapter.attributes` take `{ weekNumberColumn }` (`PartAttributeOptions`), and the roots' `weekNumberColumn` (`week-number-column` in Vue) passes it to every part. The grid's `aria-colcount` then counts the week numbers' column, each week number is column 1 and the days and their headers from 2, so the header row of seven and the rows of eight agree; a `Calendar.WeekNumber` rendered without it warns once.

### Patch Changes

- [#35](https://github.com/fragiola/calendar/pull/35) [`1792a51`](https://github.com/fragiola/calendar/commit/1792a512a408a8b20acf74f91c65d40bd3b02649) Thanks [@maurodesouza](https://github.com/maurodesouza)! - The READMEs say how to install each package and link the documentation on fragiola.com.

- [#18](https://github.com/fragiola/calendar/pull/18) [`a99575c`](https://github.com/fragiola/calendar/commit/a99575cfb643c01422af2a33674da29e42e44ef4) Thanks [@maurodesouza](https://github.com/maurodesouza)! - A collection part (`Weeks`, `Days`, `SlotRows`, `Slots`, `Columns`, `ColumnEvents`, `DayEvents`, `ListDays`, `ListDay`, `ColumnHeaders`) calls its children function again when the function changes, not only when a row's layout does, so app state the function closes over is never stale. Pass a stable function (`useCallback`, or one declared outside the component) to re-render only the rows whose layout changed.

- [#28](https://github.com/fragiola/calendar/pull/28) [`00b2fda`](https://github.com/fragiola/calendar/commit/00b2fdaf2e0c9e48ee6c79ea32904fa183fc66ed) Thanks [@maurodesouza](https://github.com/maurodesouza)! - A faster Next, Previous and Today: the time grid's column headers, columns and slots, and a row's days, are keyed by their position, so the next range updates the same elements with their new dates instead of creating them again. State of your own in a cell's component now stays with its position; key your element by its date to start it over.
  
  PageUp and PageDown keep focus on the reused cell: `onAnnounce` now receives `{ kind: "range", range, focused }` for each range a key shows, for your live region to say.

- [#19](https://github.com/fragiola/calendar/pull/19) [`4120b61`](https://github.com/fragiola/calendar/commit/4120b61e6d7d0ebbc53cd9c4235fc2cd9351325b) Thanks [@maurodesouza](https://github.com/maurodesouza)! - A primitive whose ref object is swapped for another hands its element to the new one (and clears the old one); a new inline callback ref still does not detach and re-attach the element.

- [#28](https://github.com/fragiola/calendar/pull/28) [`d7a604a`](https://github.com/fragiola/calendar/commit/d7a604afc636009bc6d2c538f68490091c8bc31a) Thanks [@maurodesouza](https://github.com/maurodesouza)! - Faster drags and drops: a part reads its attributes again only for the view changes that may reach it (`engine.adapter.affects`), so a preview moving re-renders the preview it enters and leaves and reads no other part; `Calendar.Slot` skips a render whose props are the same, and `Calendar.Slots` calls its function without a component per day, so a drop renders no slot.
- Updated dependencies [[`4719b42`](https://github.com/fragiola/calendar/commit/4719b421b54fbb18fce6f1527e6306e997cb3352), [`00b2fda`](https://github.com/fragiola/calendar/commit/00b2fdaf2e0c9e48ee6c79ea32904fa183fc66ed), [`d4c1d82`](https://github.com/fragiola/calendar/commit/d4c1d8279ea6cf0b04ed330c198d33eb22cba97c), [`0684b02`](https://github.com/fragiola/calendar/commit/0684b020944cbf510cd17b9127f3bb48f8b24fa5), [`a854096`](https://github.com/fragiola/calendar/commit/a854096cf2c5abc290e8af49d97913eac64581f3), [`ae1ce8f`](https://github.com/fragiola/calendar/commit/ae1ce8f2d530ead296f6f8585c29d7896760d850), [`1792a51`](https://github.com/fragiola/calendar/commit/1792a512a408a8b20acf74f91c65d40bd3b02649), [`5bdbe2c`](https://github.com/fragiola/calendar/commit/5bdbe2c97707ebca4124e624cd1ccc82d0dde235), [`ea671b3`](https://github.com/fragiola/calendar/commit/ea671b3af425fb160d8985a51e89becf200a50b9)]:
  - @fragiola/calendar@0.1.0
