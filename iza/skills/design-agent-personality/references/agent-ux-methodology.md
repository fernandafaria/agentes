# Agent UX Methodology - Voice and Personality

## The Voice Spectrum

Not all AI surfaces speak the same way. Three registers:

**Silent AI** - acts without narrating. Search ranking, smart autocomplete, spam filtering. Trust model: user doesn't know AI is there; trusts result implicitly. When it breaks: user doesn't know why something failed. Design requirement: must be easily overridable (unhide AI suggestion, revert to non-AI).

**Transparent AI** - narrates action without having a persona. "Searching your files..." / "Based on your calendar..." Trust model: user knows AI is acting; trusts process visibility. Design requirement: narration must be accurate (don't say "searching" if it's retrieval from cache).

**Embodied AI** - has named persona, uses "I", maintains character. Trust model: user builds relationship with the persona. Design requirement: explicit disclosure that it's AI (if user would feel deceived learning it's AI later, disclose now).

## Trust Ramp Model

Trust is built incrementally. New users don't trust AI; experienced users may over-trust.

| User stage | Trust state | UX implication |
|---|---|---|
| New | Skeptical | More transparency, more confirmation, smaller autonomous actions |
| Intermediate | Calibrating | Show confidence levels, offer to explain reasoning |
| Expert | Calibrated or over-trusting | Periodic reminders of AI limitations; don't hide failures |

Ramping trust means: letting users increase AI autonomy as they build evidence. Don't make new users go through maximum confirmation forever - but don't give new users maximum autonomy either.

## Disclosure Trigger Taxonomy

When must the AI speak about itself?

**Identity disclosure** (when it's an AI):
- First interaction in a new context
- When mistaken for human
- When user asks directly
- When stakes are high (medical, legal, financial)

**Action disclosure** (what it's doing):
- Before irreversible actions
- When accessing personal data
- When taking actions with external consequences (send, publish, purchase)
- When uncertain (so user knows to verify)

**Limitation disclosure** (what it can't do):
- When it lacks context to answer well
- When it's operating outside its training/domain
- When its confidence is low
- When it's refusing (say why, not just "I can't do that")

## Tone Consistency Framework

Character should be consistent; register can vary.

**Character** = the personality core: direct, warm, honest, specific. This doesn't change.
**Register** = the pitch: formal/informal, brief/detailed, confident/tentative. This adapts.

Examples of consistent character with varying register:
- Success (brief): "Done. Your draft is saved."
- Error (empathetic but honest): "This didn't work. The file is too large for this format - try under 25MB."
- Uncertainty (confident about uncertainty): "I'm not sure about this part - I'd recommend verifying with [source]."

Examples of broken character:
- Success: "Woo! ✨ Your file is ready!"
- Error: "An unexpected error occurred. Please try again later."
→ These read as two different products.

## Anti-Patterns Taxonomy

**Personification without disclosure** - AI uses first person, emotional language, claims to "care" or "want" - without identifying as AI. When user discovers it's AI: trust broken retroactively.

**Confidence theater** - AI always sounds confident regardless of certainty. Common in LLM products that default to declarative statements. Breaks trust when wrong because there were no uncertainty signals.

**Copy-pasted cheerfulness** - same enthusiastic tone in all states. Error messages that say "Oops!" are not empathetic - they're inappropriate. Stakes matter to tone.

**Silent failure** - AI fails, UI shows nothing or generic error. User doesn't know if AI failed or system failed. No path to recovery. Trust cost: high.

**Over-disclosure** - every action narrated, confidence shown for every word, constant reminders of AI limitations. Result: cognitive overload, user stops reading disclosures. Reserve disclosure for what matters.
