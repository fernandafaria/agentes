# Canonical Examples: Token Systems in the Wild

Real design systems analyzed through the three-layer lens. What works, what breaks, and why.

---

## 1. Material Design 3 (Google)

**Type:** Multi-product, multi-platform (Android, Web, Flutter)

**Structure:**
```
PRIMITIVE:
  Color spaces: RGB, HSL, OKLCH (for accessibility)
  Dynamic color palette (140+ colors from seed color)
  Typography: 14 font sizes from 10sp to 57sp

SEMANTIC:
  "on-primary", "on-secondary", "error-container"
  "primary-container" (tonal variant)
  Interaction states: hover, focus, pressed
  Context: "primary" vs "primary-on-light" vs "primary-on-dark"

COMPONENT:
  Button: bg=primary, text=on-primary
  TextField: outline=outline, label=on-surface-variant
```

**What works:**
- ✅ Tonal palette system (Tipógrafa Didática: consistent ratios)
- ✅ on-X naming convention (Psicólogo do Uso: intuitive-on-primary = text color for primary surface)
- ✅ Dynamic color from seed (a doutrina da redução: one primitive generates entire palette)
- ✅ Accessibility baked in (OKLCH prevents CVD issues)

**What's challenging:**
- ⚠️ Complex: "error-container" and "on-error-container" add conceptual overhead
- ⚠️ Design systems must understand color math to implement (not newbie-friendly)

**Lesson:** Minimal primitives (seed color) enable semantic richness (140 colors). Scale matters.

---

## 2. Tailwind CSS

**Type:** Utility-first CSS framework (not design system, but token-adjacent)

**Structure:**
```
PRIMITIVE:
  Colors: 11-step scale blue-50 to blue-950
  Spacing: 4, 8, 12, 16, 20, 24, 28, 32, 36, 40, 44, 48, 52, 56, 60, 64, 72, 80, 96
  Typography: 12 (xs) to 36 (9xl)

SEMANTIC:
  Semantic layer is intentionally minimal. Users define their own.
  Example from Tailwind UI: "primary", "secondary" via config

COMPONENT:
  Users build components from utilities
  Example: button as `px-4 py-2 bg-blue-600 text-white rounded`
```

**What works:**
- ✅ Primitive scale is mathematical (Tipógrafa Didática: consistent increments enable rhythm)
- ✅ Minimal semantic (a doutrina da redução: reduction-let users decide intent)
- ✅ Developers understand utilities (Psicólogo do Uso: `px-4` is clear what it does)
- ✅ No setup overhead (pick colors, build)

**What's challenging:**
- ⚠️ No enforced semantic → teams create inconsistent naming ("primary" vs "btn-primary")
- ⚠️ Customization is powerful but undisciplined (900 custom spacing values possible)
- ⚠️ Scales are not ratio-based (colors 50/100/200/... is 10-step, but 11-step feels arbitrary)

**Lesson:** Minimal semantic works for single-product, design-systems-optional teams. Not for multi-brand or systems needing formal intent.

---

## 3. iOS / Apple Design System

**Type:** Multi-product (iOS, macOS, watchOS, tvOS), proprietary

**Structure:**
```
PRIMITIVE:
  Fixed point sizes: 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 22, 24, 26, 28, 32, 34pt
  System colors: Dynamic (automatic light/dark)
  Semantic vibrancy: Secondary, tertiary labels

SEMANTIC:
  "Large Title", "Title 1", "Title 2", "Headline", "Body", "Callout", "Subheadline", "Footnote", "Caption 1", "Caption 2"
  Each semantic has size, weight, leading
  Automatic dark mode (system-provided)

COMPONENT:
  Minimal-semantic tokens ARE component tokens
  Button: uses "Headline" + system blue
```

**What works:**
- ✅ Named semantic tied to hierarchy, not size (Tipógrafa Didática: Headline means structural role)
- ✅ System handles theme switching (developers don't touch)
- ✅ Tightly integrated (Psicólogo do Uso: mental model = this is a headline)
- ✅ Stability: same names across iOS versions

**What's challenging:**
- ⚠️ Not designed for multi-brand (system assumes Apple aesthetic)
- ⚠️ Limited customization (semantic layer is fixed)
- ⚠️ Not suitable for web (platform-specific)

**Lesson:** Tight coupling to platform (good for product, bad for scalability). Works because constraints ARE the feature.

---

**Type:** Single web product, single brand, potential multi-theme (dark mode)

**Structure:**
```
PRIMITIVE:
  Gray scale: 50, 100, 200, 300, 400, 500, 600, 700, 800, 900, 950
  Brand blue: 500
  Spacing: 4, 8, 12, 16, 24, 32, 48, 64 (powers + addition)
  Typography: 12, 14, 16, 18, 20, 24, 32 (base +2, +2, +2, +6, +8)

SEMANTIC:
  --color-primary (blue-500)
  --color-foreground (gray-900)
  --color-background (white)
  --color-border (gray-200)
  --color-muted (gray-500)
  --spacing-compact (8px), --spacing-default (12px), --spacing-relaxed (16px)

COMPONENT:
  --button-padding (default), --button-min-height (44px touch target)
  --card-border-radius (8px), --card-padding (relaxed)
```

**What works:**
- ✅ Three-layer exists and serves a purpose (a doutrina da redução: each layer has role)
- ✅ Spacing scale is readable (4, 8, 12, 16 is intuitive; +4 increments)
- ✅ Semantic intent is clear ("primary" = brand color, "muted" = secondary text)
- ✅ Component layer is minimal (only true customizations)

**Potential issues:**
- ⚠️ Typography gaps (12→14→16→18→24→32 is inconsistent) - Tipógrafa Didática concern
- ⚠️ Dark mode not yet designed (semantic assumes light theme)
- ⚠️ Scaling: will token count explode as new components are added?

**Recommendation:**
- Plan semantic dark variants early (add before dark theme ships)
- Consolidate typography scale (consider 12→16→20→24→32)
- Monitor component tokens (if exceeds 20, semantic layer is incomplete)

---

## 5. Stripe Design System (Public Docs)

**Type:** Multi-product, multi-platform, high accessibility bar

**Structure:**
```
PRIMITIVE:
  Color ramps: 9-step in multiple color spaces
  Spacing: 0, 2, 4, 6, 8, 12, 16, 24, 32, 40, 48, 64 (fibonacci-inspired)
  Typography: 12, 14, 16, 18, 24, 28, 32, 40 (paired with leading)

SEMANTIC:
  "Surface", "Surface Elevated", "Surface Overlay"
  "Foreground Primary", "Foreground Secondary", "Foreground Tertiary"
  "Border", "Border Subtle"
  Interactive states per component

COMPONENT:
  per-component tokens for states (Button, Input, etc.)
  Override semantic only when necessary
```

**What works:**
- ✅ Naming by role, not color (Tipógrafa Didática & Psicólogo do Uso: Foreground Secondary not gray-600)
- ✅ Fibonacci spacing (intuitive growth, a doutrina da redução principle of organic consistency)
- ✅ Paired typography (size + leading together, Tipógrafa Didática: maintaining vertical rhythm)
- ✅ "Elevated" vs "Subtle" concepts (semantic distinction, not color-name)

**Innovation:**
- Surface "Elevated" vs "Overlay"-subtle distinction that enables depth hierarchy without new colors

**Lesson:** Naming by design intent (not color/size) scales across teams.

---

## 6. Shopify Polaris

**Type:** Multi-product (admin, POS, storefront), multi-brand (merchants)

**Structure:**
```
PRIMITIVE:
  11-step color scales (designed for accessibility)
  Spacing: 0, 2, 4, 8, 12, 16, 20, 24, 28, 32

SEMANTIC:
  "Interactive" (primary action), "Subdued" (secondary)
  "Critical" (danger), "Success", "Warning", "Information"
  Platform-specific (desktop, mobile)

COMPONENT:
  Button sizes: Small, Medium, Large (not small/medium/large but mapped to specific padding/height)
  Color variants per component
```

**What works:**
- ✅ Accessibility first (all colors WCAG AAA, not just AA)
- ✅ Clear intent naming ("Critical" not "red-600")
- ✅ Platform-specific semantic (not forced to use same tokens on desktop/mobile)

**Complexity:**
- ⚠️ High token count (accessibility requirements + platform variations)
- ⚠️ Merchant theming layer (adds complexity for extensibility)

**Lesson:** Accessibility constraints drive semantic layer complexity. Plan for it.

---

## 7. Failure Case: Internal Startup System

**Type:** Series A startup, growing team

**Structure:**
```
PRIMITIVE:
  Colors: hardcoded everywhere, ~30 distinct values
  Spacing: no consistent scale, 4, 6, 8, 10, 12, 16, 20, 24 (no pattern)
  Typography: 10 different sizes, no relationships

SEMANTIC:
  Doesn't exist. Designers argue "is this the primary blue or the 'highlight' blue?"

COMPONENT:
  Scattered CSS. Some components use utility classes, some inline styles.
```

**What breaks:**
- ❌ No layer structure → redesign takes 3 weeks (every component has its own colors)
- ❌ No semantic → designers hardcoding per component
- ❌ Dark mode is impossible (no abstraction layer)
- ❌ New designer spends week understanding intent

**Failure timeline:**
- Month 1: "We'll make a design system"
- Month 3: "We have tokens in a Figma file"
- Month 6: "Tokens don't match code"
- Month 9: "We just hardcode; tokens are outdated"
- Month 12: "Can we redesign everything?"

**Root cause:** Skipped semantic layer. Only had primitives (if anything) and components fought over values.

**Lesson:** Token system debt accrues invisibly. Add structure early; refactor late is expensive.

---

## Synthesis

| System | Primitives | Semantic | Component | Best For | Risk |
|--------|----------|----------|-----------|----------|------|
| Material 3 | Complex (OKLCH math) | Rich (tonal + intent) | Minimal | Multi-platform | Complexity |
| Tailwind | Clean (11-step scale) | Optional | User-defined | Rapid prototyping | Inconsistency |
| iOS | Simple (type hierarchy) | System-provided | Implicit | Native apps | Platform lock-in |
| Produto Exemplo v2 | Clean (8 steps) | Clear (5 intents) | Light (3 tokens) | Single SaaS | Dark mode gaps |
| Stripe | Medium (9-step + semantic) | Strong (by role) | Per-component | Global scale | Setup time |
| Polaris | Complex (a11y first) | Strong (intent + status) | Flexible | Merchant theming | Overhead |
| Startup (failed) | Chaotic | None | Ad-hoc | Nothing | Everything |

**Pattern:** Systems that last have clear semantic layer. Semantic layer is the difference between "design system" and "CSS file."
