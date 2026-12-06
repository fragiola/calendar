---
"@fragiola/calendar-react": patch
"@fragiola/calendar-vue": patch
"@fragiola/calendar-angular": patch
---

A controlled `view` or `date` the model refuses when the root creates it (a date outside `validRange`, a `days` view without `days`) now warns once that it was not applied, as the same value already did after the mount. The model's value stays, as before.
