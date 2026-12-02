# Anti-patterns - handoff-tool-vs-agent

| Anti-pattern | Fix |
|--------------|-----|
| Agent that only reformats text | Reclassify as TOOL |
| Button labeled "AI" that runs 10 API calls | Reclassify as AGENT + audit |
| Autopilot on payment without confirm | Lower autonomy |
| Chat UI for deterministic filter | TOOL with inline action |
| No undo on scheduled agent task | Add rollback or kill switch |
