# conduct-discovery-interview - Examples

## Example A - Opener (agent_interviewer)

**Guide opener:** "Walk me through the last time you had to defend a synthetic or AI-generated insight to your board or leadership."

**Output sketch:**

- Verdict: NEXT_QUESTION (opener IS the first line)
- Interviewer line: same as guide opener
- Handoff: continue until artifact or turn 8

## Example B - Redirect from hypothetical

**Participant:** "I think we'd definitely adopt something like this if the price was right."

**Output sketch:**

- Verdict: REDIRECT
- Interviewer line: "Before pricing - tell me about the last vendor evaluation you actually ran. What triggered it?"
- Red flags: hypothetical adoption, no past event

## Example C - human_coach mid-call

**Coach note:** "They gave process, not pain. Ask for the deck or doc they shipped - you'll get the political moment."

**Interviewer line:** "What did you send leadership the night before that meeting - slide, memo, or spreadsheet?"

## Example D - CLOSE

**Transcript:** 6 turns, two specific QBR moments, screenshot of vendor comparison referenced.

**Output sketch:**

- Verdict: CLOSE
- Handoff: Log session ID → `synthesize-jtbd-research`; flag UX trust thread for Iza `joint-discovery-design`
