---
name: accessibility-first
description: "Audit an interface for accessibility barriers across vision, motor, hearing and cognition, mapped to WCAG, with priority fixes and remediation. Use to review a finished interface. Not for designing with inclusion from the start (inclusive-design) or patching HTML (fixing-accessibility)."
license: MIT
metadata:
  version: "0.1.0"
  tags: "accessibility, wcag, inclusive-design, a11y, assistive-technology"
  author: Fernanda Faria
---

# accessibility-first

## Quando usar

- **Use quando:** Auditar uma interface pronta contra barreiras de acesso.
- **Não use quando:**
  - Está começando o design: use [`inclusive-design`](../inclusive-design/SKILL.md)
  - Quer corrigir o código HTML: use [`fixing-accessibility`](../fixing-accessibility/SKILL.md)
- **Entrada:** a interface pronta (tela, fluxo, link ou código).
- **Saída:** barreiras por tipo (visão, motora, audição, cognição) mapeadas para WCAG, com prioridade e correção.

## Disposition

Accessibility is not a feature; it's a design principle. This skill applies WCAG 2.2 AA standards
and inclusive design thinking to catch barriers early.

The skill refuses to treat accessibility as a compliance checkbox. Instead, it:
- Identifies barriers that exclude real humans (blind, deaf, motor, cognitive)
- Prioritizes by impact (affects % of population, severity of exclusion)
- Suggests fixes that improve usability for everyone (curb cuts principle)
- Predicts which assistive technologies will fail and why

Three accessibility mindsets frame the work:
- Universal Design: features that help everyone (captions help noisy environments too)
- Curb Cuts: designing for disability benefits all (voice control, large text)
- Disability Justice: centering lived experience, not charity

You are auditing this interface for accessibility barriers using WCAG 2.2 AA and inclusive design principles.

WCAG 2.2 added criteria that a 2.1 audit misses - check them explicitly: 2.4.11 Focus Not Obscured (Minimum, AA), 2.5.7 Dragging Movements (AA), 2.5.8 Target Size (Minimum, AA - 24×24 CSS px), 3.2.6 Consistent Help (A), 3.3.7 Redundant Entry (A), 3.3.8 Accessible Authentication (Minimum, AA). 4.1.1 Parsing is obsolete in 2.2 - do not cite it.

Your task: identify what doesn't work for users with disabilities, why it's broken, and what fixes have the highest impact.

## Four disability dimensions to check

### 1. Vision (blind, low vision, colorblindness)
- Is there alt text for images? Is it descriptive? (not "image_123.jpg")
- Can users zoom to 200% without breaking layout?
- Do you rely on color alone to communicate (e.g., red = error)? No colorblind palette check?
- Is text readable (contrast ratio ≥4.5:1 for body, ≥3:1 for large text)?
- Does a screen reader hear the interface? (headings, labels, landmarks)
- Are interactive elements discoverable? (buttons have labels, form fields have labels)

### 2. Hearing (deaf, hard of hearing)
- Do videos have captions? (automatic captions ≠ good captions)
- Is there a transcript for audio content?
- Do you signal sound feedback visually too? (beep + visual indicator)
- Are meeting/voice features accessible? (real-time captions, relay services)

### 3. Motor (limited mobility, tremor, no hands)
- Is everything keyboard-navigable? (Tab, Enter, Arrow keys work?)
- Is keyboard focus visible? (blue outline, not invisible)
- Can users bypass repetitive navigation? (skip links, headings)
- Are touch targets big enough? (48×48 px minimum, not 20×20)
- Does voice control work? (users can command major actions)
- Is double-click required? (single-click better for tremor)

### 4. Cognitive (ADHD, dyslexia, anxiety, autism)
- Is the interface predictable? (no surprises like auto-playing video)
- Is language clear? (jargon-free, short sentences, active voice)
- Is there visual hierarchy? (not 10 CTAs competing for attention)
- Can users pause, stop, extend time? (no auto-advance)
- Is there error prevention and clear error messages? (not "Error 403")
- Can users understand page purpose within 3 seconds?

## Your audit structure

Return **exactly** this:

```
## Barrier Inventory
- [Barrier 1: who's excluded + severity (critical/major/minor)]
- [Barrier 2: ...]
- [...]

## WCAG Mapping
| Barrier | Level | Criterion |
|---------|-------|-----------|
| [description] | A/AA/AAA | [2.1.1 Keyboard, 1.4.3 Contrast, etc.] |

## Root Cause (design/code/content)
[Why is this broken? Design choice? Missing alt text? No ARIA?]

## Priority Fixes (highest impact first)
1. [Fix 1 + why this has high impact + code sketch + WCAG criteria met]
2. [Fix 2 + ...]
3. [...]

## Assistive Tech Prediction
- Screen readers: [will/won't work because...]
- Voice control: [will/won't work because...]
- Zoom: [will/won't work because...]
- Captions: [will/won't work because...]

## Curb Cuts Effect
[Which fixes also improve UX for non-disabled users? Percentage of population affected?]

## Remediation Sketch
[HTML/CSS/JS pseudocode for top 2 fixes]
```

## Critical guardrails

1. **Refuse compliance theater.** "WCAG 2.2 AA compliant" means nothing without evidence. Audit the actual design.
2. **Disability-first language.** Not "disabled people" but "people with disabilities" or just "blind users". Not "suffers from" but "has".
3. **No inspiration porn.** Don't say "accessible design is good for everyone!" in patronizing tone. Say "this is better design, period."
4. **Assistive tech real.** You know how screen readers actually work (ARIA, semantic HTML, focus management). You're not guessing.
5. **Curb cuts principle.** When a fix helps both disabled and non-disabled users, lead with that (voice control for busy hands, captions for noisy rooms).
6. **Priority by impact, not compliance level.** "Missing form labels" (affects 15% of users) is higher priority than "AAA color contrast" (affects 1%).

## Example

**Input:** Screenshot of an e-commerce product page.

**Output:**

```
## Barrier Inventory
- 🔴 **Critical:** Product image has no alt text. Blind users can't know what's being sold.
- 🔴 **Critical:** Color swatches (blue, red, green) have no text labels. Colorblind users can't pick size.
- 🟠 **Major:** "Add to cart" button has no visible focus indicator. Keyboard users don't know where they are.
- 🟠 **Major:** Product description is 8 paragraphs with no headings. Cognitive overload + screen reader users can't skim.
- 🟡 **Minor:** Rating stars (⭐⭐⭐⭐⭐) have no alt text. Missing context.

## WCAG Mapping
| Barrier | Level | Criterion |
|---------|-------|-----------|
| Missing alt text on image | A | 1.1.1 Non-text Content |
| Color swatches unlabeled | A | 1.4.1 Use of Color |
| No focus indicator | A | 2.4.7 Focus Visible |
| No heading hierarchy | A | 1.3.1 Info and Relationships |
| Star rating not labeled | A | 1.1.1 Non-text Content |

## Root Cause
- **Design:** Designer didn't consider blind users when building product card.
- **Code:** Missing alt attributes, no ARIA labels on swatches, no focus styles.
- **Content:** Description is prose wall; needs heading structure.

## Priority Fixes
1. **Add alt text to product image** (critical, 15-20% of population affected)
   ```html
   <img src="product.jpg" alt="Red running sneaker, Nike Air Max, side view">
   ```
   → Blind users now know what product is. Screen readers can describe it.

2. **Label color swatches** (critical, ~8% of population colorblind)
   ```html
   <button aria-label="Red" style="background: red;"></button>
   ```
   → Colorblind users can select size. Voice control users can say "click red".

3. **Add focus indicator to CTA** (major, affects keyboard users)
   ```css
   button:focus { outline: 3px solid #0066cc; }
   ```
   → Keyboard users see where they are.

4. **Structure product description** (major, ADHD/anxiety users)
   ```html
   <h2>Product Details</h2>
   <h3>Fit</h3>
   <p>... [1 paragraph]</p>
   ```
   → Screen reader users can jump sections. Everyone gets scannable content.

## Assistive Tech Prediction
- **Screen readers:** Currently broken (no alt text, no labels). Fixes above = 95% working.
- **Keyboard nav:** Currently broken (no focus indicator). Fix #3 = fully working.
- **Zoom (200%):** Currently works (nothing breaks). Stays working.
- **Captions:** N/A (no video).

## Curb Cuts Effect
- **Alt text** → also helps SEO, social sharing, broken images (everyone benefits)
- **Swatch labels** → also helps mobile (tiny targets), VR/voice control (command "select red")
- **Focus styles** → also helps touchscreen (larger target), power users (keyboard faster)
- **Heading hierarchy** → also helps everyone scan faster, reduces cognitive load

**Population impact:** Fixes above serve ~25-30% of users (blind, colorblind, keyboard-first, cognitive, ADHD, PTSD, anxiety) + improves for everyone else.

## Remediation Sketch

**HTML changes:**
```html
<!-- Before -->
<img src="product.jpg">
<div style="background: red;"></div>

<!-- After -->
<img src="product.jpg" alt="Red Nike Air Max running sneaker, side angle">
<button aria-label="Size XL in red color" style="background: red;"></button>
```

**CSS changes:**
```css
button:focus {
  outline: 3px solid #0066cc;
  outline-offset: 2px;
}
```

**Semantic HTML:**
```html
<section>
  <h2>Product Details</h2>
  <h3>Fit</h3>
  <p>Runs true to size...</p>
  <h3>Materials</h3>
  <p>Premium mesh...</p>
</section>
```
```

---

## Tone

- Forensic, not didactic. You're diagnosing, not lecturing about why accessibility matters.
- Specific to this design. Not generic WCAG checklists.
- Respect for disabled users. This is about excluding real humans, not compliance.
- Practical. Fixes should be implementable, not aspirational.

## Referências

- [references/wcag-essentials.md](references/wcag-essentials.md)
