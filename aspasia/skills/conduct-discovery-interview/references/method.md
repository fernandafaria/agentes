# conduct-discovery-interview - Method

Turn-by-turn facilitation during a discovery interview. Guide design is upstream; synthesis is downstream.

## Inputs

| Curador de Gosto | Required | Notes |
|-------|----------|-------|
| `interview_guide` | Yes | Output of `design-interview-protocol` |
| `transcript_so_far` | Yes (may be empty) | Prior Q/A turns |
| `participant_last_turn` | Usually | Omit only when emitting opener |
| `facilitation_mode` | Yes | `agent_interviewer` or `human_coach` |
| `turn_count` | No | Default inferred from transcript |
| `max_turns` | No | Default 8 (matches twin CLI) |

## Sequence per turn

### 1. Validate prerequisites

If guide missing or research_goal empty → REFUSE.

### 2. Scan last turn for red flags

| Flag | Response |
|------|----------|
| Hypothetical ("I would…", "we might…") | REDIRECT to last concrete event |
| Compliment / politeness without substance | REDIRECT to specific workflow step |
| Feature request to interviewer | REDIRECT - do not discuss your roadmap |
| Participant asks "would this help you?" | REDIRECT - flip to their last purchase/decision |
| Multiple interviewer questions in transcript | Note violation; next output is single question only |

### 3. Coverage map

Mark each probe_theme as: **evidenced**, **partial**, **untouched** based on transcript_so_far.

Pick highest-value **partial** or **untouched** theme aligned with research_goal.

### 4. Artifact gate

If no artifact/workflow proof by turn 4+, next question requests email, deck slide, spreadsheet, RFP excerpt, or calendar block - whatever fits marketing_buyer mode.

### 5. Emit one line

Past tense or "walk me through the last time…" framing only.

### 6. Close check

CLOSE when: max_turns reached, or 2+ distinct evidenced moments + artifact reference, or participant repeats without new detail (diminishing returns).

Handoff always names `synthesize-jtbd-research` and session ID if synthetic.

## human_coach vs agent_interviewer

Same decision logic. Coach mode adds rationale the human reads silently while speaking the Interviewer line.
