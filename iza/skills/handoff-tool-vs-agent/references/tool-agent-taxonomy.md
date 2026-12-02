# Tool vs agent taxonomy

## TOOL signals

- Single-shot transform (summarize, format, validate)
- User selects scope explicitly each time
- Output inspectable before commit
- Failure = wrong output, not wrong action in the world

## AGENT signals

- Multi-step plan toward a goal
- Acts on external systems (send, book, purchase, delete)
- May run while user is absent
- Needs confidence + escalation UX

## HYBRID signals

- Same feature, different modes (e.g. draft = tool, publish schedule = agent)
- Enterprise vs consumer policy differences

## Default autonomy guidance

| Stakes | Default |
|--------|---------|
| Low, reversible | Suggest or copilot |
| Medium | Copilot with confirm on commit |
| High / irreversible | Tool with explicit steps OR agent with hard gates |
