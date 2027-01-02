---
'xstate': patch
---

Delays written in seconds now keep fractions of a millisecond, matching ISO 8601 durations.

```ts
// Before: XState scheduled the transition after 1234 ms.
// After: XState schedules it after 1234.5 ms, the same as 'PT1.2345S'.
const waiting = { after: { '1.2345s': { target: 'done' } } };
```
