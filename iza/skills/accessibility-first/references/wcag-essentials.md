# Accessibility First - WCAG & Disability-Centered Design

## Core Principles (WCAG 2.2 AA)

### Perceivable - Can users see/hear/sense the content?
- **1.1 Text Alternatives:** All images need alt text
- **1.4 Distinguishable:** High contrast (4.5:1 for text), not color-only (also need patterns/text)
- **2.2 Enough Time:** Users can pause, stop, extend time (no auto-advances)
- **2.3 Seizures:** No content flashing >3x/second (photosensitive epilepsy risk)

### Operable - Can users navigate and interact?
- **2.1 Keyboard Accessible:** Everything works via keyboard (Tab, Enter, Arrows)
- **2.4 Navigable:** Skip navigation links, logical tab order, clear headings, focus visible
- **2.5 Input Modalities:** Voice control, gesture, motion detection work too

### Understandable - Is content clear and predictable?
- **3.1 Readable:** Plain language, defined jargon, abbreviations expanded
- **3.2 Predictable:** No surprise layout shifts, auto-playing video, form submissions without warning
- **3.3 Input Assistance:** Clear error messages, suggestions, confirmation for critical actions

### Robust - Does this work with assistive technology?
- **4.1 Compatible:** Valid HTML/ARIA, semantic markup, labels on form fields

## Disability Dimensions

| Disability | What Breaks | Design Fix |
|---|---|---|
| **Blindness** | Images, visual hierarchy, color-only info | Alt text, heading structure, text labels |
| **Low vision** | Small text, low contrast, no zoom | 16px+ text, 4.5:1 contrast, responsive zoom |
| **Colorblindness** | Red/green (8% of men) | Use patterns, icons, text + color |
| **Deafness** | Video without captions, audio alerts | Captions, transcripts, visual indicators |
| **Hard of hearing** | Faint audio, no captions | Loud audio, optional captions |
| **Motor impairment** | Tiny buttons, double-click, hover-only | 48×48 px targets, keyboard nav, no hover-only |
| **Tremor** | Precision clicking, narrow gaps | Large targets, generous spacing, single-click |
| **ADHD** | Information overload, auto-play | Clear hierarchy, user control, pause buttons |
| **Dyslexia** | Dense text, poor contrast, sans-serif | Readable fonts, chunking, illustrations |
| **Autism** | Overstimulation, predictability | Calm design, consistency, no flashing |
| **Anxiety** | Time pressure, pressure to decide | Extensions, clear exit paths, transparent pricing |

## Assistive Technologies

### Screen Readers (blind, low vision)
- **How they work:** Convert interface to speech/braille. Tab through elements. Listen to headings, labels, landmarks.
- **What breaks them:** Images without alt text, form fields without labels, buttons with no text, semantic HTML ignored.
- **Test with:** NVDA (Windows), JAWS (Windows), VoiceOver (Mac/iOS)

### Voice Control (motor, tremor, fatigue)
- **How it works:** User says "Click add to cart", "scroll down", "tab".
- **What breaks it:** Buttons with no accessible names, tiny targets, nested components.
- **Test with:** Voice Control (Windows), Voice Control (Mac), Dragon NaturallySpeaking

### Zoom & Text Scaling (low vision, cognitive)
- **How it works:** User zooms to 200%. Layout should reflow, not break.
- **What breaks it:** Fixed-size containers, horizontal scrolling, overlapping content.
- **Test:** Browser zoom to 200%, check reflow.

### Keyboard Navigation (motor, blind, power users)
- **How it works:** Tab between interactive elements, Enter to activate, Arrow keys to navigate.
- **What breaks it:** Focus not visible, tab order illogical, buttons hidden behind JavaScript, skip links missing.
- **Test:** Unplug mouse, navigate entire site via Tab + Enter.

### Captions & Transcripts (deaf, hard of hearing, noisy environments)
- **How it works:** Synchronized text of dialogue + sound descriptions. Transcript = full text.
- **What breaks it:** Auto-generated captions (30% error rate), captions missing sound cues.
- **Test:** Mute video, watch captions. Can you follow the story?

## WCAG Levels

- **A:** Minimum - must have this or you're excluding people
- **AA:** Recommended - industry standard (AODA, ADA compliance target)
- **AAA:** Enhanced - nice-to-have, very high contrast, longer content

Target: **WCAG 2.2 AA**.

### What 2.2 added (and a 2.1 audit misses)

| Criterion | Level | What to check |
|---|---|---|
| 2.4.11 Focus Not Obscured (Minimum) | AA | Sticky header, cookie bar or chat bubble never fully hides the focused element |
| 2.5.7 Dragging Movements | AA | Every drag (sort, slider, map) has a single-pointer alternative (buttons, tap) |
| 2.5.8 Target Size (Minimum) | AA | Targets ≥24×24 CSS px, or enough spacing; 44–48 px stays the house goal on touch |
| 3.2.6 Consistent Help | A | Help/contact sits in the same relative place across pages |
| 3.3.7 Redundant Entry | A | Don't ask again for data the user already gave in the same flow (auto-fill or let them pick) |
| 3.3.8 Accessible Authentication (Minimum) | AA | Login doesn't depend on a cognitive test (memorize, transcribe, puzzle); allow paste and password managers |

4.1.1 Parsing is obsolete in 2.2 - don't cite it as a failure.

## Curb Cuts Examples

| Accessibility Fix | Who Benefits | Reach |
|---|---|---|
| **Captions on video** | Deaf, hard of hearing, noisy rooms, language learners, job interviews with sound off | ~15% of population |
| **Large buttons (48×48 px)** | Motor impairments, tremor, old hands, mobile users, kids | ~20% of population |
| **Skip navigation links** | Blind users, keyboard users, power users | ~5% direct, but saves everyone time |
| **High contrast** | Low vision, colorblind, outdoors (bright sun), tired eyes | ~10% of population |
| **Heading hierarchy** | Blind (screen readers scan), ADHD (skimmers), everyone (scannable) | ~30% of population |
| **Plain language** | Cognitive disabilities, language learners, tired brains | ~15% of population |
| **Clear error messages** | Dyslexia, anxiety, ADHD, power users | ~20% of population |
| **Voice control** | Motor disabilities, hands busy (cooking, driving), accessibility preferences | ~5% direct, growing |

**Bottom line:** Fixing accessibility for 1-2% of disabled users often improves UX for 15-30% of everyone.

---

## Testing Checklist (Quick Audit)

- [ ] Images have descriptive alt text (not "image_123.jpg")
- [ ] Color is never the only way to communicate (use patterns, icons, text)
- [ ] Contrast ≥4.5:1 for body text (WCAG AA)
- [ ] All buttons/links have visible focus indicator (blue outline, not invisible)
- [ ] Form fields have visible labels (not placeholder-only)
- [ ] Tab order is logical (left-to-right, top-to-bottom)
- [ ] Videos have captions (real captions, not auto-generated)
- [ ] Headings structure the page (h1 > h2 > h3, not skipped levels)
- [ ] Can zoom to 200% without breaking layout
- [ ] Entire interface works via keyboard (Tab, Enter, Arrows only)
- [ ] No content flashing >3x/second
- [ ] No auto-playing audio/video (or user can pause)

---

## Red Flags in Design

🚩 "We'll add accessibility later"  
🚩 "Only 2% of users need this"  
🚩 "Our users don't have disabilities" (untrue + excludes aging populations)  
🚩 No alt text because "image explains itself"  
🚩 Color alone (red = error, green = success)  
🚩 Auto-playing video with sound  
🚩 Hover-only interactions  
🚩 No keyboard support  
🚩 Form fields without labels  
🚩 "Compliant with WCAG" without evidence  

Iza audits these patterns and suggests fixes.
