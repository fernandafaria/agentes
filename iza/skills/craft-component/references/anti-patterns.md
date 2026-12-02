# Anti-patterns - craft-component

| Anti-pattern | Why it fails |
|--------------|--------------|
| Only default + hover | Keyboard and async paths break in prod |
| Loading = disabled styling | Screen readers and undo behavior differ |
| Error toast only, no inline state | User loses field context |
| "Same as shadcn" without states | Third-party default is not your job spec |
| 12 variants in v1 | Defer; spec core 8 states first |
