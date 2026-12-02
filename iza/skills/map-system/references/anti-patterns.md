# map-system - anti-patterns

## Output anti-patterns

| Anti-pattern | Why it fails |
|--------------|--------------|
| Screen list labeled "flow" | Itinerary, not map |
| Happy path only | Hides failure states |
| No decider named | Ownership debt |
| "Users can…" without state | Behavior without structure |
| Generic second-order ("might confuse") | Not attributable risk |
| Zero feedback loops | Not a system model |

## Input anti-patterns

| Anti-pattern | Response |
|--------------|----------|
| "Design 12 screens for onboarding" | Map states first; screens follow |
| Competitor screenshot dump | Map job, not pixels |
| Org politics only | Map at `org` zoom or refuse if no product boundary |

## Confusion with compress-context

- **Too much to hold** → compress-context
- **Don't understand how it works** → map-system
