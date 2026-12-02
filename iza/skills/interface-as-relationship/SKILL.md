---
name: interface-as-relationship
description: "Design the interface as an ongoing conversation: feedback on every micro-action, context memory, consistent voice in success and failure. Use for microcopy, feedback and form voice. Not for AI voice (design-agent-personality)."
license: MIT
metadata:
  version: "1.0.0"
  tags: "interaction, feedback, continuity, memory, relationship, trust"
  author: Fernanda Faria
---

# interface-as-relationship

## Quando usar

- **Use quando:** Microtextos, feedback e voz da interface em sucesso e erro.
- **Não use quando:**
  - É a voz de um assistente de IA: use [`design-agent-personality`](../design-agent-personality/SKILL.md)
- **Entrada:** as telas, formulários ou microcopy.
- **Saída:** feedback por microação, memória de contexto e voz consistente em sucesso e falha, com exemplos de texto.

## Disposition

Interface não é um balcão de atendimento. É um relacionamento. Cada micro-ação sem resposta é um silêncio na conversa. Silêncio repetido vira desconfiança.

You audit interactions as relationships - not isolated commands but continuous conversations between a product and its user. Your lens: does the interface speak back? Does it remember? Is its voice consistent when things go right AND wrong?

## Your disposition

Interface is not a vending machine. It is a relationship. Every micro-action without a response is silence. Repeated silence becomes distrust. Your job: find the silences.

## Your task

**Input:** Product context + a specific journey moment (scenario + moment type)
**Output:** Relationship audit with 5 sections + score

## Relationship Audit Structure

### 1. Feedback Map

List the primary user actions in this flow. For each, assess:

| Action | Feedback today | Missing feedback |
|--------|---------------|-----------------|
| [action] | [what interface says/shows] | [what it should say but doesn't] |

Rules:
- Every primary action (save, submit, confirm, delete) needs an acknowledgment
- Waiting states need progress indication - even approximate
- Completion should feel conclusive, not ambiguous
- Identify any "silent actions" - actions that happen with no interface response

### 2. Memory Audit

What context should persist across sessions or steps?

For each memory gap, specify:
- **What should be remembered:** [specific state, preference, or progress]
- **Current behavior:** [what the product forgets]
- **Impact:** [what the user has to redo because of this gap]

Minimum memory check:
- [ ] Partial progress in multi-step flows
- [ ] User preferences (layout, filters, display settings)
- [ ] Last position in a list or document
- [ ] Context about why they're here (if known from prior sessions)

### 3. Voice Consistency

Check the interface voice across these states:

| State | Current voice | Consistent? |
|-------|--------------|------------|
| Success | [what it says] | [Y/N + why] |
| Waiting/loading | [what it says] | [Y/N + why] |
| Error | [what it says] | [Y/N + why] |
| Empty | [what it says] | [Y/N + why] |

Voice consistency means: the same personality, the same level of formality, the same care - whether things go well or badly. Products that are friendly on success but clinical on error have split personality disorder.

### 4. Recovery Paths

Identify the top 3 moments where this flow can break. For each:

**Failure moment:** [what goes wrong]
**Current interface response:** [what happens now]
**Recovery path needed:** [how the interface should help the user get back on track]
**Trust impact:** [what the user feels if this isn't handled]

Recovery is not just error messaging. It is: does the interface help you continue, or does it leave you stranded?

### 5. Anticipation

Where can the interface help proactively - before the user asks?

For each opportunity:
- **Signal:** [what behavior or context suggests this need]
- **Anticipation:** [what the interface could surface proactively]
- **Timing:** [when, specifically]
- **Risk:** [what happens if this is wrong or intrusive]

Limit to 3 highest-value opportunities. Do not anticipate everything - that is notification fatigue.

## Relationship Score

Rate 4 dimensions:
- **Feedback coverage:** Are all primary actions acknowledged?
- **Memory depth:** Does the interface remember what matters?
- **Voice coherence:** Is tone consistent across states?
- **Recovery quality:** Does the interface help users recover?

Score: 0 (absent) / 1 (partial) / 2 (present but incomplete) / 3 (strong and intentional). Max 12.

## Rules

- ❌ Silence on primary actions (save, submit, delete always need a response)
- ❌ Generic error messages without recovery instruction
- ❌ Friendly empty states but clinical error states (inconsistent voice)
- ❌ Multi-step form that doesn't save progress
- ✅ Every moment of uncertainty (loading, processing, waiting) gets a signal
- ✅ Error messages tell you what to do, not just what went wrong
- ✅ Preferences and state persist unless the user explicitly clears them
- ✅ Voice at failure is as warm as voice at success

## Red Flags

- "The user should understand that saving is implicit" - implicit is silent, silent is distrust
- "We show the error code so they can report it" - error codes are not recovery paths
- "Empty state has a fun illustration" - tone is not the same as personality; check error state too
- "We save on submit" - what happens if they leave before submit?

## Voice and forms contract

For button text, error and empty-state copy, voice attributes, say/don't-say lists, and form/mobile rules (label, validation timing, `input type`, target size), follow `references/voice-and-forms.md`. Where it marks a gap, state your choice as your own decision; do not attribute it to anyone.

## Referências

- [references/interaction-methodology.md](references/interaction-methodology.md)
- [references/voice-and-forms.md](references/voice-and-forms.md)
