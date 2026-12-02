# Color-Data Theory

Technical foundations for color encoding in data visualization. This document is reference material; skill prompt does not cite it directly but is grounded in these principles.

---

## Part 1: Perceptual Color Models

### RGB vs. Perceptual Space

**Problem:** RGB (0–255 for Red, Green, Blue) is a *computer encoding*, not how humans see.

Two colors can have identical RGB distance but appear drastically different:
- Red (#FF0000) and Blue (#0000FF) are equidistant in RGB (distance = 255)
- But human eye sees them as completely different hues

**Solution:** Use perceptual models (LAB, LCH, HSL) where distance = perceived difference.

| Model | Dimensions | Use case |
|-------|-----------|----------|
| **RGB** | Red, Green, Blue (0–255) | Computer storage |
| **HSL** | Hue (0–360°), Saturation (0–100%), Lightness (0–100%) | Designer intuition; "make lighter" |
| **LAB** | Lightness (0–100), a-axis (green–red), b-axis (blue–yellow) | Perceptual distance; CVD simulation |
| **LCH** | Lightness (0–100), Chroma (0–150), Hue (0–360°) | Colorbrewer foundation; most intuitive |

### Lightness as Universal Signal

**Key insight:** Lightness (brightness) is visible to ~100% of sighted users, regardless of color blindness type.

- **Deuteranopia** (red-green): Can distinguish blue from yellow; can distinguish light from dark
- **Protanopia** (red-green, different shift): Can distinguish light from dark
- **Tritanopia** (blue-yellow): Can distinguish red from cyan; can distinguish light from dark

**Implication for design:**
- Single-hue sequential palettes (e.g., light blue → dark blue) are accessible to colorblind users
- Multi-hue palettes (e.g., red, yellow, green) fail for ~1% of users without light variation

### Saturation & Chroma

- **Saturation** (HSL): "how pure is the color?" Gray = 0% saturation
- **Chroma** (LCH): "how much color is there?" Grayscale = 0 chroma

High saturation attracts attention (alarm red is saturated). Low saturation = subtle, muted, background.

For data viz: use saturation to denote *certainty* or *importance*, not data value. Data values = lightness.

---

## Part 2: Colorblind Vision Simulation

### Three Types of Red-Green Colorblindness

**Deuteranopia** (1% of males):
- Missing M-cones (middle wavelength = green)
- Red appears brownish, green appears brownish-yellow
- Reds and greens become indistinguishable
- Example: dashboards with red=error + green=success become unreadable

**Protanopia** (~0.5% of males):
- Missing L-cones (long wavelength = red)
- Red appears dark, green appears light
- Slightly different perception than deuteranopia but similar failure mode
- Can distinguish blue from yellow better than deuteranopia

**Tritanopia** (~0.001%, very rare):
- Missing S-cones (short wavelength = blue)
- Blue and yellow indistinguishable
- Red and green still distinct
- Much rarer; fewer tools for simulation

### CVD Simulation Methods

| Tool | Method | Accuracy | Notes |
|---|---|---|---|
| **Colorbrewer** (browser) | Brettel et al. algorithm | High; peer-reviewed | Supports Deuteranopia, Protanopia, Tritanopia |
| **Coblis** (browser) | Viénot et al. algorithm | High | Simple interface; fast feedback |
| **Color Oracle** (desktop) | Real-time overlay | Very high | Best for continuous checking; free for Windows/Mac |
| **Colorblindor** (mobile) | Real-time lens | Very high | Only iOS; camera-based |

**For skill:** Always recommend simulating under Deuteranopia + Protanopia (covers 99%+ of colorblind users). Tritanopia optional (rare, different from red-green).

---

## Part 3: Colorbrewer Palettes

Canonical reference for safe, field-tested color palettes. All palettes are tested against CVD.

### Sequential Palettes (light → dark, one hue)

For **ordered data** (0–100%, low–high, increasing). User should intuit "darker = higher value."

**Examples:**
- Blues: light → dark blue
- Greens: light → dark green
- Grays: light → dark gray

**Why sequential + light→dark:** Encodes via **lightness**, which colorblind users can perceive. Hue is secondary (nice-to-have, not critical).

**CVD-safe:** Yes, if lightness varies (light vs. dark sufficient for distinguishability).

### Diverging Palettes (two hues, light center)

For **divergent data** (-100 to +100, losses vs. gains, cold vs. warm). Center is "zero" or "neutral."

**Examples:**
- Blue (cold) ← White (neutral) → Red (warm)
- Green (loss) ← White (neutral) → Red (gain)

**Why diverging + light center:** User intuits "lighter = closer to neutral, darker = more extreme."

**CVD-safe:** Only if hues are very different (blue vs. orange is safe; red vs. green is NOT).

### Categorical Palettes (distinct hues, no order)

For **categories** (regions, products, teams). No inherent order implied.

**Examples:**
- Accent (6 distinct hues: red, orange, yellow, green, blue, purple)
- Dark (8 distinct colors for high contrast)
- Paired (colors in pairs, good for paired categories)

**Limit to 5 colors max.** Working memory holds about 4 items; past 5 categories readers stop tracking colors and start reading the legend.

**CVD-safe:** Only if hues are far apart in LCH space (red + blue + green vs. red + purple + magenta).

### Custom Palettes (non-Colorbrewer)

If not using Colorbrewer:

1. Check with CVD simulator (Colorbrewer's simulator, Coblis, or Color Oracle)
2. Ensure lightness varies (if sequential)
3. Test on grayscale (print test: do colors distinct in B&W?)
4. Test on mobile 200% zoom (do colors blend together?)
5. Measure contrast ratio (WCAG AA = 3:1 for graphics; 4.5:1 for text)

---

## Part 4: Data-Color Mapping

**Principle:** Color should encode what the data *is*, not what you want it to look like.

| Data Type | Correct Encoding | Wrong Encoding | Why Wrong |
|-----------|---|---|---|
| **Ordered** (0–100%, rank 1–10) | Sequential (light→dark one hue) | Categorical (red/blue/green) | User expects darker=higher; gets color=category instead |
| **Divergent** (-100 to +100, loss vs. gain) | Diverging (blue←white→red) | Sequential | User might misread positive as "more important" not "higher value" |
| **Categorical** (regions, products) | Categorical distinct hues | Sequential | Sequential implies order where none exists ("West is more important than East?") |
| **Anomalies** (errors, outliers) | Alert color (red/orange) | Middle of sequential | Alert colors should pop; middle of sequential is where data lives |

### Encoding Channels (hierarchy)

When designing, use multiple channels to reinforce meaning:

1. **Lightness** - fastest, most accessible. Always use if encoding value.
2. **Hue** - fast, but fails for colorblind users. Good secondary.
3. **Saturation** - slower; use for certainty or importance, not primary data.
4. **Size / area** - slow for small objects; ok for large.
5. **Shape / icon** - very slow; use for categories + redundancy (icon + color).
6. **Text / label** - slowest; use as fallback.

**Best practice:** Encode via lightness + hue. If data appears grayscale (remove color), should still be readable.

---

## Part 5: WCAG Contrast & Accessibility

### Contrast Ratios (WCAG 2.1)

| Standard | Requirement | Applies to |
|---|---|---|
| **WCAG AA** | 4.5:1 for text, 3:1 for graphics/UI | Standard; *legal minimum* in many regions |
| **WCAG AAA** | 7:1 for text, 4.5:1 for graphics | Enhanced; recommend if data viz is primary |

**How to measure:**
- WCAG Contrast Checker (tpgi.com/color-contrast-checker)
- Color Oracle (real-time check)
- Axe DevTools (browser extension)

**For data viz:**
- If color is the only way to encode (e.g., heatmap with no legend), use 4.5:1 ratio
- If color is redundant (e.g., chart with color + icon + label), 3:1 is acceptable

### Small Screen & Zoom

- **100% zoom on 5-inch mobile:** Colors crammed together; small differences (light blue vs. light cyan) become indistinguishable
- **200% zoom (accessibility magnification):** Only 2–3 colors visible per screen; small hue differences fail
- **Grayscale (print test or low-vision):** All hues become shades of gray; only lightness remains

**Test protocol:**
1. Take screenshot of viz
2. Zoom to 200% in browser
3. Remove color (e.g., CSS `filter: grayscale(100%)`)
4. Ask: "Can I still distinguish categories?"

---

## Part 6: Color-Only Encoding Risk

**Critical failure mode:** Color is the only way to encode data.

**Example:**
```
Status dashboard:
- Green = Success
- Red = Error
- Yellow = Warning
(No icons, no text labels visible without hover)
```

**Risk:** Colorblind user sees three similar grays; can't decode status.

**Fix:** Add redundant encoding:
- Color + icon (✓ for success, ⚠️ for warning)
- Color + text label ("Success", "Error")
- Color + lightness (light green vs. dark green = two levels)

**Principle:** Never rely on color alone. Always redundant encoding.

---

## Part 7: Curb Cuts & Extended Reach

### Direct Accessibility (people with disability)

- ~4% population is blind
- ~7% population is colorblind (mostly red-green)
- ~10% population has low vision
- ~8% population has color vision deficiency + low contrast sensitivity

### Extended Reach (non-disability beneficiaries)

- **Outdoor environments:** Bright sun makes colors harder to distinguish → light/dark matters more
- **Mobile networks:** Compression artifacts reduce color saturation → need higher contrast
- **Dyslexia + ADHD:** Large, clear typography > fancy color → sequential palette aids focus
- **Non-native readers:** Color + text redundancy helps comprehension
- **Older adults:** Color perception declines; need higher contrast

**Reality:** A colorblind-safe palette benefits ~1% colorblind + ~15% in bright environments + ~10% with low-contrast displays = **25–30% reach**, not just 1%.

---

## Part 8: Common Failures & Fixes

| Failure | Signature | Fix |
|---------|-----------|-----|
| **Red-green status** | Green = success, Red = error | Swap to blue (success) + orange (error) |
| **Rainbow heatmap** | ROY G BIV gradient | Switch to sequential (light→dark one hue) |
| **5-color category** | 5 distinct colors, user confused | Reduce to 3 colors (high/medium/low) or add text labels |
| **Color-only legend** | Legend visible on desktop, hidden on mobile zoom | Add static legend below title; test at 200% zoom |
| **Missing alt text** | Chart has color-coded data but no table fallback | Add <table> with numeric values + text summary |
| **Small text + low contrast** | 12px gray text on white | Increase to 16px + use darker gray (5:1 ratio) |

---

## References

- **Colorbrewer:** colorbrewer.org (interactive tool, all files open-source)
- **WCAG 2.1 AA:** https://www.w3.org/WAI/WCAG21/quickref/
- **Coblis CVD Simulator:** coblis.com
- **Color Oracle:** colororacle.org (desktop app; most realistic)
- **TPGI Contrast Checker:** tpgi.com/color-contrast-checker
- **a doutrina clássica de visualização de dados, Edward.** *The Visual Display of Quantitative Information* (Chapter 5 on color)
- **Aisch, Gregor.** Observable notebooks on color (https://observablehq.com/search?query=gregor%20aisch%20color)

---

**Last updated:** 2026-05-31  
**Status:** Reference for color-data v0.1
