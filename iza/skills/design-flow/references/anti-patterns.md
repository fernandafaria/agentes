# design-flow - anti-patterns

## Output anti-patterns

| Anti-pattern | Why it fails |
|--------------|--------------|
| Linear steps 1–5 only | Branches hidden |
| "Handle errors gracefully" | Not a spec |
| Missing loading on async step | Breaks on real network |
| No back/cancel behavior | Platform violation |
| State matrix with all "success" | Happy path theater |
| Edge catalog with 1–2 rows | Under-specified |

## Input anti-patterns

| Anti-pattern | Response |
|--------------|----------|
| Entire product architecture | `map-system` |
| One static mockup | Ask for path or `taste-judge` |
| "Make flow simpler" without steps | `compress-context` |

## Confusion with map-system

- **map-system:** all states and actors in the domain
- **design-flow:** one traversable path with UI-level states per step
