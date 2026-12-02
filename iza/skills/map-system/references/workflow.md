# map-system - workflow detail

## Minimum bar for "non-trivial"

- ≥2 actors OR human + automated agent
- ≥4 states OR ≥3 decision points
- ≥1 named feedback loop

Below that, say so and produce a minimal map anyway (don't refuse unless input is fog).

## AI-native products

When an LLM/agent is an actor:

- Label **automation boundary** (what agent may decide vs must escalate)
- State for **escalation / handoff** required
- Loop risk: "more autonomy → less trust → more guardrails → less value"

## Multi-team ownership

If two teams own adjacent states:

- Map the **handoff state** explicitly
- Decision row: who resolves conflict when states disagree

## Zoom levels

| Level | Map shows |
|-------|-----------|
| **product** | Core job, primary loops, major actors |
| **feature** | States inside one capability (e.g. checkout) |
| **org** | Teams, incentives, internal tools - not UI |

Pick one primary zoom per request; mention others only if input crosses levels.

## ASCII state maps (v0.1)

ASCII is encouraged when it clarifies transitions. Not a wireframe - no layout.
