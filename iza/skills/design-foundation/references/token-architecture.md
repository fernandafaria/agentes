# Token Architecture: Three-Layer Decision Model

A design token system has three layers. Each layer answers a different question and serves different stakeholders. Confusion between layers is the root of most token system failures.

---

## The Three Layers

```
┌─────────────────────────────────────────────────┐
│ COMPONENT LAYER                                 │
│ "How does this specific UI element use tokens?"│
│ (per-component customization)                   │
├─────────────────────────────────────────────────┤
│ SEMANTIC LAYER                                  │
│ "What is the design intent behind this value?" │
│ (purpose-named aliases)                         │
├─────────────────────────────────────────────────┤
│ PRIMITIVE LAYER                                 │
│ "What are the raw material values?"             │
│ (the atoms; rarely change)                      │
└─────────────────────────────────────────────────┘
```

---

## Layer 1: Primitive

**Purpose:** Raw material. These are the atoms-colors, spacing increments, font sizes, etc. They rarely change.

**Characteristics:**
- Descriptive, not prescriptive. Names describe what they ARE, not what they DO.
- Examples: `color-blue-600`, `spacing-4`, `font-size-16`
- Tied to design tool output (Figma variables, design specs)
- Stable across products and brands (or change rarely)

**Decision Rules:**

1. **Is this value used more than once?** → Primitive token
2. **Is this value derived from another?** → Don't create primitive; reference existing
3. **Is this value specific to a component?** → Component layer, not primitive
4. **Is this value specific to an intent/use?** → Semantic layer, not primitive

**Example-Space Scale:**

```
Primitive (fixed, rarely change):
--space-1: 4px
--space-2: 8px
--space-3: 12px
--space-4: 16px
--space-5: 24px
--space-6: 32px
--space-7: 48px
--space-8: 64px
```

✅ These are atoms. They form the rhythm system (1:2, 1:2, 1:3, 1:3 increments).

**Common Mistake:** Creating primitives for every shade of a color.
```
❌ --color-blue-50, --color-blue-100, --color-blue-200, ..., --color-blue-900
```
This works (Tailwind does it) but requires discipline: primitives must have consistent ratio (e.g., lightness decreases by 10% each step).

---

## Layer 2: Semantic

**Purpose:** Aliases that describe design intent. These answer "WHY does this value exist?"

**Characteristics:**
- Prescriptive; names describe PURPOSE
- Examples: `color-primary`, `spacing-compact`, `font-size-heading-1`
- Reference the primitive layer
- Change when product/brand strategy changes (not implementation)

**Decision Rules:**

1. **Is this a design decision (not implementation detail)?** → Semantic token
2. **Would renaming this token require product conversation?** → Semantic layer
3. **Does this value have consistent meaning across components?** → Semantic layer
4. **Is this component-specific customization?** → Component layer, not semantic

**Example-Status Colors:**

```
Primitive:
--color-red-500: #e74c3c
--color-green-500: #27ae60
--color-yellow-500: #f39c12
--color-blue-500: #3498db

Semantic (product intent):
--color-status-error: var(--color-red-500)
--color-status-success: var(--color-green-500)
--color-status-warning: var(--color-yellow-500)
--color-status-info: var(--color-blue-500)

-- ALSO semantic (brand intent):
--color-brand-primary: var(--color-blue-500)
--color-brand-secondary: var(--color-green-500)
```

✅ Why two semantic tokens for same primitive? Because product meaning (error, success) is separate from brand meaning (primary, secondary). They currently align but can change independently.

**Semantic Layer Anti-Patterns:**

```
❌ --color-light-blue, --color-dark-blue (that's primitive naming)
❌ --button-bg, --button-text (that's component layer)
❌ --spacing-12px (that's primitive; "12px" is implementation detail)
✅ --spacing-compact (that's semantic; describes intent, not value)
```

---

## Layer 3: Component

**Purpose:** Component-specific tokens. How does this particular component use semantic tokens?

**Characteristics:**
- Component-namespaced
- Reference semantic (and primitives for edge cases)
- Only exist if component needs customization beyond semantic
- Optional layer (not all systems use it)

**Decision Rules:**

1. **Is this token specific to one component?** → Component layer
2. **Could another component use this token?** → Move to semantic
3. **Is this a state override (hover, active, disabled)?** → Component layer (unless pattern repeats across many components → semantic)
4. **Is this a theme-specific override?** → Semantic layer (theme token), not component

**Example-Button Component:**

```
Semantic (available to all components):
--color-primary: var(--color-brand-primary)
--color-primary-dark: var(--color-blue-700)
--spacing-md: 16px
--typography-font-button: 'Space Grotesk'

Component tokens (button-specific):
--button-padding: var(--spacing-md)
--button-bg: var(--color-primary)
--button-bg-hover: var(--color-primary-dark)
--button-text-color: white
--button-border-radius: 4px
```

✅ Button has a padding convention (medium spacing by default), hover darkens. Other components might use different spacing.

**Component Layer Anti-Pattern:**

```
❌ --button-padding: 16px (hardcoded; should reference semantic)
❌ --card-padding: var(--spacing-md)
   --card-gap: var(--spacing-md)
   (fine if card has unique layout, but suggests spacing semantic layer is incomplete)
```

---

## When to Skip Layers

### Single Product, Single Brand, Single Theme
→ Use **two-layer system** (primitive + component)

Semantic layer is overhead if:
- Same product forever
- No multi-brand plans
- No theme switching (light/dark is edge case)

Example: Internal tool, single client, no theme switching → skip semantic, go primitive → component.

### Many Products, Multi-Brand, Multi-Theme
→ **Three-layer is minimum**

If you're scaling, semantic layer prevents:
- Brand A using blue (primary), Brand B using green → each gets own semantic
- Light theme using 50% opacity, dark theme using 70% → separate semantic or theme variant
- Future theme (high-contrast) requiring different colors → semantic provides abstraction

---

## Testing Token Architecture

### Primitive Layer
**Test:** Can a new designer use primitives without understanding your product?
- If not → primitives are polluted with semantic meaning

### Semantic Layer
**Test:** Can a developer implement new component using only semantic tokens?
- If not → semantic layer is incomplete or poorly named

**Test:** Rename a semantic token. How many files break?
- If > 5 → semantic token is being used as primitive (design debt)

### Component Layer
**Test:** Can you add new component without creating new token?
- If not → component layer is too restrictive or semantic is incomplete

---

## Real Example: Produto Exemplo v2 Design System

Structure:

```
PRIMITIVE:
  --color-gray-50, --color-gray-100, ..., --color-gray-950 (11-step scale)
  --color-blue-500 (brand)
  --spacing-1 (4px) through --spacing-8 (64px)
  --font-size-xs (12px) through --font-size-2xl (32px)
  --font-family-display, --font-family-body
  --shadow-sm, --shadow-md, --shadow-lg

SEMANTIC:
  --color-primary: var(--color-blue-500)
  --color-foreground: var(--color-gray-900)
  --color-background: var(--color-white)
  --color-border: var(--color-gray-200)
  --color-muted: var(--color-gray-500)
  --spacing-compact: var(--spacing-2) [8px]
  --spacing-default: var(--spacing-3) [12px]
  --spacing-relaxed: var(--spacing-4) [16px]
  --typography-heading-1: 32px / Space Grotesk / Bold
  --typography-body-1: 16px / IBM Plex / Regular

COMPONENT:
  --button-padding: var(--spacing-default)
  --button-min-height: 44px (touch target)
  --card-border-radius: 8px
  --card-padding: var(--spacing-relaxed)
```

✅ Why this works:
- Primitive is stable (same colors, spacing for all brands)
- Semantic maps to product intent (primary, foreground)
- Component uses semantic + minimal customization
- New brand? Only change semantic, not primitive/component
- New theme? Semantic layer propagates

---

## Migration Path: From Ad-Hoc to Layered

**Stage 1: No tokens** → Hardcoded everywhere
**Stage 2: Primitive only** → Color swatches, but no semantic
**Stage 3: Primitive + Component** → Works for single product
**Stage 4: Three-layer** → Ready for multi-brand/multi-theme

**Checkpoint:** Moving from Stage 3 to 4?
1. Extract semantic intent from component tokens
2. Name for product meaning, not implementation ("primary" not "button-bg-1")
3. Test: can you swap one semantic value without breaking other components?
4. If not → semantic naming or organization is wrong
