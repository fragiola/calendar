<div align="center" id="top">
  <img src=".github/assets/cover.png" width="900" alt="Calendar" />

  <a href="https://fragiola.com/calendar/examples">Demo</a> &#xa0; | &#xa0; <a href="https://fragiola.com/calendar/docs/getting-started/introduction">Docs</a> &#xa0; | &#xa0; <a href="https://www.npmjs.com/package/@fragiola/calendar">npm</a>
</div>

<div align="center">
  <h1>Calendar</h1>
  <h3>An event calendar for React, Vue and Angular: all the behaviour, none of the looks.</h3>
</div>

<p align="center">
  <a href="https://github.com/fragiola/calendar/fork" target="_blank">
    <img src="https://img.shields.io/github/forks/fragiola/calendar?" alt="Badge showing the total of project forks"/>
  </a>

  <a href="https://github.com/fragiola/calendar/stargazers" target="_blank">
    <img src="https://img.shields.io/github/stars/fragiola/calendar?" alt="Badge showing the total of project stars"/>
  </a>

  <a href="https://github.com/fragiola/calendar/commits/main" target="_blank">
    <img src="https://img.shields.io/github/commit-activity/m/fragiola/calendar?" alt="Badge showing average commit frequency per month"/>
  </a>

  <a href="https://github.com/fragiola/calendar/commits/main" target="_blank">
    <img src="https://img.shields.io/github/last-commit/fragiola/calendar?" alt="Badge showing when the last commit was made"/>
  </a>

  <a href="https://github.com/fragiola/calendar/issues" target="_blank">
    <img src="https://img.shields.io/github/issues/fragiola/calendar?" alt="Badge showing the total of project issues"/>
  </a>

  <a href="https://github.com/fragiola/calendar/pulls" target="_blank">
    <img src="https://img.shields.io/github/issues-pr/fragiola/calendar?" alt="Badge showing the total of project pull-requests"/>
  </a>

  <a href="https://www.npmjs.com/package/@fragiola/calendar" target="_blank">
    <img src="https://img.shields.io/npm/v/@fragiola/calendar?color=cb3837" alt="Badge showing the published package version"/>
  </a>

  <a href="https://www.npmjs.com/package/@fragiola/calendar" target="_blank">
    <img src="https://img.shields.io/npm/dm/@fragiola/calendar?color=cb3837" alt="Badge showing the package downloads per month"/>
  </a>

  <a href="https://github.com/fragiola/calendar/blob/main/LICENSE" target="_blank">
    <img src="https://img.shields.io/github/license/fragiola/calendar?color=f85149" alt="Badge showing project license type"/>
  </a>
</p>

<p align="center">
  <a href="#dart-about">About</a> &#xa0; | &#xa0;
  <a href="#sparkles-features">Features</a> &#xa0; | &#xa0;
  <a href="#package-packages">Packages</a> &#xa0; | &#xa0;
  <a href="#inbox_tray-installation">Installation</a> &#xa0; | &#xa0;
  <a href="#wrench-usage">Usage</a> &#xa0; | &#xa0;
  <a href="https://fragiola.com/calendar/docs/getting-started/introduction">Docs</a> &#xa0; | &#xa0;
  <a href="#hammer_and_wrench-development">Development</a> &#xa0; | &#xa0;
  <a href="#memo-license">License</a>
</p>

## :dart: About ##

Booking tools, team planners and schedulers all need the same thing: a calendar where people see their events by month, week or day, select a slot, and drag an event to another time. **Most calendar widgets ship that behaviour glued to their own markup, CSS, popovers and date library, and bending them to your design costs more than the calendar itself.** 😩

**Calendar is a headless, accessible event calendar, part of the [Fragiola](https://fragiola.com) ecosystem.** A framework-free core holds the events, the visible range and the views (month, week, day, n-day and list) and lays them out; thin adapters for React, Vue and Angular render them as composable primitives with no CSS, icons or text. The state is exposed as `data-*` attributes and ARIA, so any styling works. You bring the looks. 🎨

**Every change is a named command run through your middleware, and each event's data is typed by your own registry** (`createCalendarModel<Types>`). Selecting a range, moving and resizing events run through the same command bus, so your app, a back-end or an AI assistant can drive the calendar. 🤖

&#xa0;

https://github.com/user-attachments/assets/78dd4e12-3d42-47fc-ac29-0964608789ae

## :sparkles: Features ##

- :calendar: **Five views**: month, week, day, any number of days and a list, laid out by the core with all-day lanes, overlap columns and "+N more".

- :point_up_2: **Select, move and resize**: by pointer, touch or keyboard, across days and between the all-day row and the time grid.

- :inbox_tray: **External drop**: tasks, files and links dropped from outside onto the calendar as new events.

- :repeat: **Recurring events**: RFC 5545 rules in their own time zone, with one occurrence skipped or changed and edit scopes.

- :earth_americas: **Exact dates**: time zones and daylight saving time with `Intl` only, locales, week numbers and an injectable clock.

- :office: **Business hours and constraints**: keep events inside working hours or date ranges, forbid overlaps and shade the hours.

- :satellite: **Event sources**: the model says which days are missing, you fetch them your way and hand the events back.

- :wheelchair: **Accessible**: grid roles, one tab stop with roving focus, keyboard grab, move and resize, and right-to-left layouts.

- :jigsaw: **A typed JSON model**: load it, save it, and veto or rewrite every command with middleware.

- :feather: **Light core**: framework-agnostic, zero runtime dependencies, and every optional capability on its own entry.

## :package: Packages ##

| Package | Description | Version |
| --- | --- | --- |
| [`@fragiola/calendar`](packages/core) | Framework-free core: the document and its JSON Schemas, dates and time zones, the model and its commands, the views and their layout, the opt-in features and the engine. | <img src="https://img.shields.io/npm/v/@fragiola/calendar?color=cb3837" alt="@fragiola/calendar version"/> |
| [`@fragiola/calendar-react`](packages/react) | Composable React 19 primitives and hooks over the core, with the core re-exported. | <img src="https://img.shields.io/npm/v/@fragiola/calendar-react?color=cb3837" alt="@fragiola/calendar-react version"/> |
| [`@fragiola/calendar-vue`](packages/vue) | Composable Vue 3.5 primitives and composables over the core, with the core re-exported. | <img src="https://img.shields.io/npm/v/@fragiola/calendar-vue?color=cb3837" alt="@fragiola/calendar-vue version"/> |
| [`@fragiola/calendar-angular`](packages/angular) | Standalone Angular 22 directives and injection functions on signals, with the core re-exported. | <img src="https://img.shields.io/npm/v/@fragiola/calendar-angular?color=cb3837" alt="@fragiola/calendar-angular version"/> |

## :inbox_tray: Installation ##

An app installs one package, the one for its framework: it brings the whole core with it.

```bash
# React
$ pnpm add @fragiola/calendar-react

# Vue
$ pnpm add @fragiola/calendar-vue

# Angular
$ pnpm add @fragiola/calendar-angular
```

Code that renders nothing (a server handling calendar JSON, a script, a test) can use the core alone: `pnpm add @fragiola/calendar`.

* Peer dependencies: `react` and `react-dom` ^19, `vue` ^3.5, or `@angular/core` ^22 (no zone.js needed);
* Every package is ESM only, with no other runtime dependency;
* What not every calendar needs is an opt-in feature on its own entry (`/selection`, `/drag-and-drop`, `/resize`, `/recurrence`, `/now-indicator`, `/constraints`, `/external-drop`, `/event-sources`), so a calendar that does not drag never ships the drag code.

## :wrench: Usage ##

A calendar is JSON, typed by your registry. Create the model once, then render it: you own the markup, the words and every class name.

```tsx
import {
  Calendar,
  type CalendarDocument,
  createCalendarModel,
  type ListItem,
  useCalendar,
  useCalendarTitle,
} from "@fragiola/calendar-react";
import { useState } from "react";

// What your events carry: each kind and the type of its data.
type Types = {
  events: { meeting: { room: string }; focus: undefined };
  calendar: undefined;
};

// Plain JSON, as a server would send it: RFC 3339 times, all-day dates, an exclusive end.
const document: CalendarDocument<Types> = {
  version: 1,
  events: [
    {
      id: "standup",
      kind: "meeting",
      title: "Standup",
      start: "2026-11-24T09:00:00-05:00",
      end: "2026-11-24T09:30:00-05:00",
      allDay: false,
      data: { room: "Blue" },
    },
    {
      id: "offsite",
      kind: "meeting",
      title: "Team offsite",
      start: "2026-11-26",
      end: "2026-11-28",
      allDay: true,
      data: { room: "Lisbon" },
    },
  ],
  settings: { timeZone: "America/New_York", locale: "en-US" },
  view: { type: "list", anchorDate: "2026-11-26" },
};

// An agenda: the month's days that have events, each with its list. Markup and words are yours.
export function Agenda() {
  const [model] = useState(() => createCalendarModel<Types>(document));

  return (
    <Calendar.Root model={model} className="calendar">
      <Toolbar />
      <Calendar.List className="agenda">
        {({ empty }) =>
          empty ? (
            <p>Nothing planned this month.</p>
          ) : (
            <Calendar.ListDays>
              {(day) => (
                <section key={day.date}>
                  <h3 id={`day-${day.date}`}>{day.date}</h3>
                  <Calendar.ListDay day={day} aria-labelledby={`day-${day.date}`}>
                    {(item) => <Item item={item} />}
                  </Calendar.ListDay>
                </section>
              )}
            </Calendar.ListDays>
          )
        }
      </Calendar.List>
    </Calendar.Root>
  );
}

// The title is data (`Intl` parts in the calendar's locale); the buttons run view commands.
function Toolbar() {
  const title = useCalendarTitle();

  return (
    <div className="toolbar">
      <h2>{title.map((part) => part.value).join("")}</h2>
      <Calendar.Today>Today</Calendar.Today>
      <Calendar.Previous aria-label="Previous month">‹</Calendar.Previous>
      <Calendar.Next aria-label="Next month">›</Calendar.Next>
    </div>
  );
}

// An event is a tab stop of its own; its title is the model's data.
function Item({ item }: { item: ListItem }) {
  const { model } = useCalendar<Types>();
  const title = model.get("event-by", { id: item.eventId })?.title;

  return <Calendar.ListEvent item={item}>{title}</Calendar.ListEvent>;
}
```

The week, day and month grids, the opt-in features, the same calendar in Vue and Angular and the full API are in the [documentation](https://fragiola.com/calendar/docs/getting-started/first-calendar). Every example runs live on [fragiola.com](https://fragiola.com/calendar/examples).

## :hammer_and_wrench: Development ##

Requires [Node](https://nodejs.org) 24 or newer and [pnpm](https://pnpm.io) 12.

```bash
# Clone this project
$ git clone https://github.com/fragiola/calendar

# Access
$ cd calendar

# Install dependencies
$ pnpm install

# Playground on http://localhost:5173: every example live
$ pnpm dev

# Biome, the source layout and the generated command reference
$ pnpm check
$ pnpm typecheck

# Unit and component tests
$ pnpm test

# Build every package, with the .d.ts check and the features' bundle guard
$ pnpm build

# Pack and lint every package as it would be published
$ pnpm check:package

# End-to-end tests (Playwright)
$ pnpm e2e
```

Contributors and agents: read [AGENTS.md](AGENTS.md) first. Releases go to npm through Changesets and npm trusted publishing ([docs/releasing.md](docs/releasing.md)).

## :memo: License ##

This project is licensed under the MIT License. For more details, please refer to the [LICENSE](LICENSE) file.

The behaviour notes from the references (FullCalendar, Schedule-X and SVAR Calendar, studied, never copied) are in [docs/survey.md](docs/survey.md).


Made with :heart: by <a href="https://github.com/fragiola" target="_blank">Fragiola</a>

&#xa0;

<a href="#top">Back to top</a>
