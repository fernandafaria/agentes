# Canonical Color-Data Examples

Real-world examples (published products, dashboards, research viz) demonstrating good and bad color encoding. Skill learns from these patterns.

---

## Example 1: ✅ GOOD - Stripe Dashboard (financial metrics)

**What:** Revenue, transactions, refunds over time (line chart + numbers)

**Color encoding:**
- Revenue = dark blue (sequential, lightness varies)
- Transactions = teal (distinct hue, but used with icons + numbers)
- Refunds = orange (alert color, stands out; critical to see quickly)

**Why it works:**
1. **Lightness varies** - dark blue for primary metric (readable in B&W)
2. **Hue is secondary** - helps distinguish, but not required
3. **Orange for alert** - refunds are "negative"; use alert color to signal importance
4. **Redundant encoding** - number labels visible at all points; color is fast confirmation
5. **CVD-safe** - blue, teal, orange distinct in Deuteranopia simulation
6. **Mobile-safe** - colors don't cramp; still distinguishable at 200% zoom

**Data-color match:** Ordered data (revenue over time, increasing) → sequential palette (dark blue). Ordered data (transactions) → distinct hue + redundant label. Negative data (refunds) → alert color.

---

## Example 2: ❌ BAD - COVID-19 Dashboard (state hotspots)

**What:** US states colored by case count (choropleth map)

**Color encoding:**
- 0–100 cases = light green
- 100–500 cases = yellow
- 500–2000 cases = orange
- 2000+ cases = red

**Why it fails:**
1. **Red-green collision** - Green (low cases) + Red (high cases) are indistinguishable in Deuteranopia → map becomes unreadable for 1% of users
2. **Palette type mismatch** - Categorical-looking palette (5 distinct colors) but data is **ordered** → should be sequential (light→dark one hue)
3. **Yellow is ambiguous** - Is yellow "warning" or "medium"? No legend explains
4. **Color-only encoding** - State name visible only on hover; colorblind user can't scan map
5. **Mobile failure** - On phone, colors crammed; light green + light yellow + light orange all look similar

**CVD simulation:**
- Deuteranopia: green, yellow, orange become similar brownish tones; user can't distinguish low from high
- Protanopia: Red becomes dark; low end becomes greenish; very confusing
- Risk: **CRITICAL** (user can't assess hotspot severity at all)

**Data-color mismatch:** Ordered data (case count, 0–high) → categorical palette (implied 5 discrete buckets). User expects lighter = lower, but pale green + pale yellow + pale orange all appear similar.

---

## Example 3: ✅ GOOD - GitHub Contributions Heatmap

**What:** Contribution activity over 52 weeks (grid of squares, one per day)

**Color encoding:**
- 0 contributions = white / very light gray
- 1–5 contributions = light green
- 6–10 contributions = medium green
- 11–20 contributions = darker green
- 20+ contributions = darkest green

**Why it works:**
1. **Sequential + single hue** - Light → dark green. User intuitively reads darker = more active
2. **Lightness is primary** - Grayscale test still works (all shades of gray distinguishable)
3. **CVD-safe** - Single hue means colorblind users see lightness variation + subtle hue shift (enough to distinguish)
4. **Compact + mobile** - 52 x 7 grid is small; colors don't cramp even at 200% zoom
5. **Redundant encoding** - Tooltip shows numeric value (contribution count); color is fast preview
6. **No legend needed** - Gradient is intuitive (darker = more)

**Data-color match:** Ordered data (0–high contribution count) → sequential palette (light→dark). Perfect alignment.

---

## Example 4: ❌ BAD - Feature Adoption Dashboard (5 features)

**What:** Dashboard showing adoption % for 5 new features

**Color encoding:**
- Feature A = Red
- Feature B = Purple
- Feature C = Yellow
- Feature D = Blue
- Feature E = Green

**Why it fails:**
1. **5 colors exceed working memory** - working memory holds about 4 items at once. With 5, cognitive load spikes
2. **Color-only encoding** - Legend is tooltip-on-hover; no static legend visible. Mobile users can't see legend
3. **No clear order** - Are features ranked by importance? By launch order? Color suggests categorical, but maybe they should be ranked
4. **Colorblind risk** - 5 colors increase chance of collision. Blue + Purple might be indistinguishable in Tritanopia
5. **Yellow is risky** - Low contrast against white background; hard to read on mobile

**WCAG contrast check:**
- Red (#e74c3c) on white = 5.5:1 ✓ (passes)
- Purple (#9467bd) on white = 3.2:1 ✗ (fails WCAG AA for graphics)
- Yellow (#fffd7d) on white = 1.1:1 ✗ (fails)
- Blue (#1f77b4) on white = 3.8:1 ✗ (fails for 4.5:1 AAA)
- Green (#2ca02c) on white = 4.1:1 ✓ (passes)

**Fix:**
- Reduce to 3 tiers: High (dark color), Medium (medium color), Low (light color) adoption
- Add static legend below title: "Feature A: High | Feature B: Medium | Feature C: Low"
- Replace yellow with higher-contrast color
- Test at 200% zoom to ensure readability

---

## Example 5: ✅ GOOD - Tableau Public (multi-metric dashboard)

**What:** Sales by region + customer segment + time (complex viz with 3+ dimensions)

**Color encoding:**
- **Primary dimension** (sales value) = sequential blue palette (light→dark)
- **Secondary dimension** (region) = slight hue shift within same lightness (e.g., light blue + light teal + light cyan)
- **Accent** (top performer) = red circle around bar (redundant encoding: position + color + size)

**Why it works:**
1. **Hierarchy clear** - Primary data (sales) uses the lightest color changes; regions are secondary hue shifts
2. **Redundant multi-encoding** - Sales = lightness + size + position. Region = hue + position. Top performer = color + size + icon. Multiple channels mean colorblind users still decode
3. **Legend available** - Both static legend (visible on load) and tooltips (on hover)
4. **Mobile-tested** - Dashboard responsive; colors remain distinct at mobile widths
5. **CVD-safe** - Primary signal (lightness) is accessible; hue shifts are bonus

**Data-color relationship:** Multi-dimensional data → hierarchical encoding: lightest for primary (sales), hues for secondary (region), redundant markers for accent (top performer). Each dimension gets appropriate channel.

---

## Example 6: ❌ BAD - Research Heatmap (gene expression)

**What:** Gene expression across 50 samples (heatmap, rows = genes, columns = samples)

**Color encoding:**
- Low expression = blue
- Medium = white
- High = red

**Why it fails:**
1. **Diverging palette, but data isn't divergent** - Gene expression is 0 to high, NOT negative to positive. Should be sequential (low→high), not diverging
2. **User intuition violated** - Blue (cold, calm) = low is ok. But red (hot, danger) = high is arbitrary. User might infer "red = bad" when it just means "high"
3. **Blue-white-red is classic, but not for all data** - Works for temperature (cold–hot), not for gene expression (low–high)
4. **White is dangerous** - White background + white midpoint = middle values invisible
5. **Colorblind heatmap collapse** - Blue + red become similar under Deuteranopia; whole heatmap loses dimensionality

**CVD simulation:**
- Deuteranopia: Blue + Red become similar brownish-gray → heatmap becomes unreadable
- Risk: **CRITICAL** (researcher can't see differentially expressed genes)

**Fix:**
- Switch to single-hue sequential (light→dark blue, or light→dark purple)
- Or use diverging only if data is truly bipolar (up-regulated vs. down-regulated)
- Add grayscale alternative (for print + accessibility)
- Label highest/lowest values explicitly

---

## Pattern Summary

### ✅ Good patterns

| Pattern | Example | Reason |
|---------|---------|--------|
| Sequential, light→dark, single hue | GitHub heatmap | Lightness universal signal |
| Multi-hue with strong lightness variation | Stripe dashboard | Primary signal via lightness |
| Diverging only for true bipolar data | Blue ← white → red (temperature) | Center = zero/neutral is meaningful |
| Redundant encoding (color + icon + text) | GitHub + tooltip | Accessibility via multiple channels |
| Distinct hues far apart in LCH | Blue + orange + green | Colorblind-safe (Deuteranopia-tested) |
| Static legend visible on load | Tableau Public | Mobile-accessible (no hover required) |

### ❌ Bad patterns

| Pattern | Example | Reason |
|---------|---------|--------|
| Red + green only | COVID map | Fails Deuteranopia completely |
| 5+ colors for categories | Feature adoption | Exceeds working memory (about 4 items) |
| Color-only with hidden legend | COVID map + feature dashboard | Mobile users can't decode |
| Diverging for non-divergent data | Gene heatmap | Violates data-color relationship |
| Low-contrast colors | Feature dashboard (yellow) | Fails WCAG AA (3:1 min for graphics) |
| Palette type mismatch | Categorical palette for ordered data | User infers order where none exists |

---

**Last updated:** 2026-05-31  
**Status:** Canonical examples for color-data v0.1 skill audit
