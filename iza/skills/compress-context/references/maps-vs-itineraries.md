# Maps vs itineraries (reference)

> Distilled from `iza/souls/jardineiro-de-sistemas.md`. Not for literal quoting in skill output.

## Definitions

**Itinerary** - Prescriptive steps for one path. Breaks when tools, roles, or product change.

**Map** - Terrain: states, decisions, tradeoffs, feedback loops. Reader navigates new situations.

## Quick classification tests

| Signal | Likely itinerary |
|--------|------------------|
| Numbered steps without branching model | Yes |
| "Click Settings → Advanced → …" | Yes |
| Single happy path only | Yes |
| Breaks if user skips a step | Yes |

| Signal | Likely map |
|--------|------------|
| Explains *why* branches exist | Yes |
| Names states and transitions | Yes |
| Survives if UI labels change | Yes |
| Reader can answer "what if X?" | Yes |

## Rewrite heuristic

For each itinerary block: extract **states**, **decisions**, **failure modes** → one diagram-in-words or short table → one example walkthrough (not ten).
