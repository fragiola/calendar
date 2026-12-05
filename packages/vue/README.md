# @fragiola/calendar-vue

The Vue adapter of [Fragiola Calendar](https://fragiola.com/calendar): headless, accessible
primitives (`Calendar.Root`, `Calendar.DayGrid`, `Calendar.TimeGrid`, `Calendar.List`, …) and
composables over `@fragiola/calendar`, which it re-exports whole, so a Vue app installs this package
only. Each opt-in feature has an entry of its own (`@fragiola/calendar-vue/selection`,
`/drag-and-drop`, `/resize`, `/external-drop`, `/now-indicator`, `/constraints`, `/recurrence`,
`/event-sources`). It ships no CSS and no text: you render and style every part.

```sh
pnpm add @fragiola/calendar-vue
```

Documentation: **<https://fragiola.com/calendar>**. ESM only.

MIT licence.
