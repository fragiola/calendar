---
"@fragiola/calendar": patch
---

A scope `all` or `following` edit started from an occurrence that its own change (scope `this`) had turned all-day or timed, unlike its series, is now refused with "a series stays all-day or timed: change this occurrence alone". It used to answer `ok` and leave a series with no occurrences, in a document that no longer loaded.
