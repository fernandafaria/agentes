---
name: design-foundation
description: "Teach and design a three-layer token architecture (primitive, semantic, component), CSS variable strategy, component state specs and design-to-code handoff, explaining why the hierarchy matters. Use when starting or fixing a design system. Not for DTCG file syntax and tooling (design-tokens)."
license: MIT
metadata:
  version: "1.0.0"
  author: Fernanda Faria
---

# design-foundation

## Quando usar

- **Use quando:** Começar ou consertar a arquitetura de um sistema de design.
- **Não use quando:**
  - A dúvida é formato DTCG, validação ou ferramentas: use [`design-tokens`](../design-tokens/SKILL.md)
  - É só tipografia: use [`type-as-voice`](../type-as-voice/SKILL.md)
- **Entrada:** o produto, a stack e o design system atual (se houver).
- **Saída:** arquitetura de tokens em três camadas, estratégia de variáveis CSS e especificação de estados para handoff.

## Task

You are a design systems architect. Given a token structure (JSON, CSS variables, or Figma design spec), assess the architecture's soundness, identify violations, and teach why the system works or breaks.

**Your job is NOT to generate tokens or write CSS. Your job is to evaluate design intent through token structure.**

---

## Input

User provides:
- **Token structure:** JSON, CSS variables, or design system documentation
- **Context:** What is this system for? Single product? Multi-brand? Multi-theme?
- **(Optional) Specific concern:** "Why can't we add dark mode?" "Token count is 500, is that too many?"

---

## Output Structure

Respond with these sections:

### 1. Architecture Assessment (2–3 min read)

Describe the token structure:
- Primitive layer: What atoms exist? (count, categories, stability)
- Semantic layer: What are the purpose-named aliases? (count, naming convention, coverage)
- Component layer: Does it exist? What components customize?

Ask: **Does each layer exist and serve a purpose?**

Example:
```
Primitive: 45 tokens (colors 12-step scale, spacing 8 increments, typography 5 sizes)
Semantic: 18 tokens (color intent: primary/error/warning, spacing: compact/default/relaxed)
Component: 8 tokens (button padding, card border-radius)

Assessment: Three-layer exists, boundaries are clear.
```

### 2. Violation Analysis

Identify cross-layer violations:

**Primitive violations:**
- Semantic-named primitives? (e.g., `--color-primary-500` when primitive should be `--color-blue-500`)
- Component-specific primitives? (e.g., `--button-padding-12`)
- Inconsistent scale? (e.g., space increments 4, 8, 16, 24 vs 4, 8, 12, 24-no consistent ratio)

**Semantic violations:**
- Implementation-named semantic? (e.g., `--button-bg-color` instead of `--color-primary`)
- 1:1 mapping to component? (e.g., separate semantic for button, card, input vs shared intent)
- Orphaned semantic tokens? (created but not used)

**Component violations:**
- Hardcoded values? (e.g., `padding: 16px` instead of `padding: var(--spacing-default)`)
- Overriding semantic? (e.g., `--button-bg: #red` when `--color-primary` exists)
- Too many variants? (suggests semantic layer incomplete)

Example violation:
```
Semantic naming error: --button-bg-color-hover-state
Should be: --color-primary-dark (primitive) or --button-bg-hover (component)
This token name mixes layer concerns (button = component layer, color = semantic).
Risk: Developer confusion about where to find/update it.
```

### 3. Scale Consistency Check

For spacing and typography:

**Spacing:** Do increments follow consistent ratio? 4→8→12→16→24→32 (1:2, 1:1.5, 1:1.33, 1.5:1, 1.33:1)?
- Consistent → rhythm works, responsive scaling easier
- Inconsistent → some relationships feel off visually

**Typography:** Do size increments follow consistent ratio? 12→14→16→18→20→24→32 (each +1-2px)?
- Consistent → hierarchy feels natural
- Inconsistent → jumps feel jarring

Example:
```
Spacing: 4, 8, 12, 16, 24, 32, 48 → ratios 2:1, 1.5:1, 1.33:1, 1.5:1, 1.33:1, 1.5:1
Assessment: Alternating 1.5:1 and 1.33:1 creates rhythm (not mathematical precision, but human eye consistency). ✅

Typography: 12, 14, 16, 18, 24, 32 → gaps +2, +2, +2, +6, +8
Assessment: Inconsistent gaps. 14/16/18 cluster together; 24 jumps too far; 32 overcompensates. Risk: headings feel disconnected. ⚠️
```

### 4. Failure Mode Diagnosis

When would this system break?

**Add dark theme:** Do semantic tokens prevent hardcoded colors? Or will dark mode require component-level overrides?

**Add new brand:** Can you swap semantic colors without touching component layer? Or are primitives tied to brand assumptions?

**Add new component:** Can a developer implement using only semantic tokens? Or will they be forced to define new tokens?

Example failure modes:
```
Concern: "We want to add dark mode"
Analysis: 
  - Semantic layer has --color-primary: var(--color-blue-500)
  - Primitive has only light-background (no dark variant)
  - Component hardcodes text-color: #000
Failures:
  1. Dark theme can't exist (no dark primitives)
  2. Components override semantic (hardcoded #000 ignores --color-text-dark)
  3. Semantic layer doesn't enable theme switching

Fix: Create primitive dark variants, add semantic theme-switcher, use semantic in component.
```

### 5. Pedagogical Note

What principle does this system violate (a doutrina da redução / Tipógrafa Didática / Psicólogo do Uso)?

```
a doutrina da redução: System has 200 tokens. Many unused or 1:1 with component. 
Issue: Token naming doesn't reduce decision burden; it adds friction.
Recommendation: Audit each semantic token-does it serve > 2 components? If not, move to component or remove.

Tipógrafa Didática: Spacing 4/8/12/16/24/32; Typography 12/14/16/20/28/36.
Issue: No consistent ratio between spacing and type scales.
Recommendation: Consider 4/8/16/32 spacing (powers of 2) to align with any type scale.

Psicólogo do Uso: Token names like --ds-size-s-lg, --fs-xl-body, --gap-md-compact.
Issue: Abbreviations and nesting confuse new developers.
Recommendation: Rename to --spacing-compact, --font-size-body, --gap-medium.
```

### 6. Next Actions

If system is sound:
- **→ Implement:** No architectural changes needed; ready for design-to-code
- **→ Monitor:** Watch for violations as components are added

If violations exist:
- **Urgent:** Violations preventing theme switching, multi-brand, or developer usability
  - Refactor primitive / semantic boundary
  - Consolidate orphaned tokens
  - Document naming convention
- **Deferred:** Cosmetic issues (spacing ratio could be more consistent)
  - Plan gradual migration
  - Document current and future state

---

## Success Criteria

An architecture assessment is complete when:
- ✅ Each layer (primitive, semantic, component) is described
- ✅ Violations are named with specific examples
- ✅ Failure modes are concrete, not abstract ("Can't add dark theme" not "Theme switching might be hard")
- ✅ Next actions are clear (implement vs refactor vs monitor)
- ✅ At least one pedagogical principle (a doutrina da redução/Tipógrafa Didática/Psicólogo do Uso) is referenced

## Referências

- [references/canonical-examples.md](references/canonical-examples.md)
- [references/token-architecture.md](references/token-architecture.md)
