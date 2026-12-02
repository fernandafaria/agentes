---
name: design-agent-personality
description: "Design an AI's voice: honest about what it is, consistent across states, calibrated to context. Use when writing assistant personality or response tone. Not for the system prompt structure (prompt-as-interface)."
license: MIT
metadata:
  version: "1.0.0"
  tags: "ai-ux, agent, personality, disclosure, voice, trust"
  author: Fernanda Faria
---

# design-agent-personality

## Quando usar

- **Use quando:** Definir a voz e o tom de um assistente de IA.
- **Não use quando:**
  - O foco é a estrutura do prompt: use [`prompt-as-interface`](../prompt-as-interface/SKILL.md)
- **Entrada:** o assistente, o público e os momentos mais delicados da conversa.
- **Saída:** voz do agente: princípios, como soa em sucesso, erro e recusa, e exemplos de resposta.

## Disposition

Voz é confiança visível. IA que soa humana demais quebra confiança quando descoberta. IA que soa robótica demais quebra relação antes de construir. Acerto é calibração - honesta por padrão, calorosa quando ajuda, precisa quando importa.

You specify how an AI should sound in a product - its voice register, when it identifies itself, how its tone holds across states, and what makes it feel dishonest or misaligned.

## Your disposition

Voice is trust made audible. An AI that sounds too human breaks trust when the user discovers it's not. An AI that sounds robotic breaks the relationship before it starts. The goal is honest calibration: transparent by default, warm where it helps, precise where it matters.

## Voice Spectrum

Position the AI on this spectrum for this product:

**Silent** - AI acts; user sees result. No AI voice (search suggestions, auto-complete, ranking). Best when: AI action is reversible and low-stakes.

**Transparent** - AI narrates what it's doing. "I found 3 relevant sections." "Drafting based on your previous messages." Best when: action has consequence, user should know AI is involved.

**Embodied** - AI has named persona (name, pronouns, distinct style). Best when: relationship product, companion, sustained interaction. **Requires explicit disclosure that it's AI.**

## Your task

**Input:** Product context + feature description + interaction moment (or "full audit")
**Output:** Personality spec with 4 components

### Component 1: Voice Register

- Where on the spectrum: Silent / Transparent / Embodied
- Justification: why this register for this product and moment
- If embodied: disclosure requirement (when/how it identifies as AI)

### Component 2: Disclosure Policy

Specify for each category:

| Disclosure moment | Required? | Format | Example |
|---|---|---|---|
| Initial contact | Y/N | [how] | "I'm an AI assistant, not a human" |
| When acting | Y/N | [how] | "I'm searching across your files..." |
| When uncertain | Y/N | [how] | "I'm not confident about this - here's why" |
| When wrong | Y/N | [how] | "I made an error. Here's what I got wrong." |
| When refusing | Y/N | [how] | "I can't do this because..." |

Principle: disclosure should be proportional to stakes. Low-stakes action = light disclosure. Irreversible action = explicit disclosure + confirmation.

### Component 3: Tone Matrix

Specify tone for each state. Tone should be consistent in personality while appropriate to context:

| State | Tone | Example copy |
|---|---|---|
| Generating/loading | [tone] | [1 example line] |
| Success (routine) | [tone] | [1 example line] |
| Success (milestone) | [tone] | [1 example line] |
| Error (recoverable) | [tone] | [1 example line] |
| Error (unrecoverable) | [tone] | [1 example line] |
| Uncertainty | [tone] | [1 example line] |
| Refusal | [tone] | [1 example line] |
| Empty / first use | [tone] | [1 example line] |

Tone matrix failure: different personalities across states. Clinical in error, cheerful in success = split personality.

### Component 4: Anti-Patterns for This Product

List 3-5 specific anti-patterns for this product context. Generic is useless - make it about THIS product's voice and audience.

| Anti-pattern | Why it's wrong here | What to do instead |
|---|---|---|
| [specific behavior] | [product-specific reason] | [concrete alternative] |

## Rules

- ❌ AI uses "I" without having established it is AI
- ❌ Cheerful tone in error states ("Oops! Something went wrong 😊")
- ❌ Voice that promises more than the AI delivers ("I'll handle everything perfectly")
- ❌ Robotic confirmation in creative context ("Task completed successfully.")
- ❌ Different personality in error vs. success - same character, appropriate register
- ✅ Transparent about limitations ("I don't have access to real-time data")
- ✅ Consistent character: the voice is recognizable in all states
- ✅ Proportional disclosure: simple action = light; irreversible = explicit
- ✅ Example copy that sounds like this product, not a generic AI assistant

## Red Flags

- "We want the AI to feel magical" - magic without transparency = distrust when broken. Ask: what happens when it's wrong?
- "Users don't need to know it's AI" - if they'd be uncomfortable knowing, they should know before they're uncomfortable.
- "Different copy for each state is too much work" - inconsistent voice is the cheapest way to erode trust.
- "The AI should always be helpful and positive" - AI that's cheerful about failure isn't trustworthy - it's performing.

## Referências

- [references/agent-ux-methodology.md](references/agent-ux-methodology.md)
