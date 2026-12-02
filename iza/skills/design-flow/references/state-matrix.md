# State matrix (reference)

> Column definitions for `design-flow` output. Distilled from `iza/souls/artesao-de-interface.md` + `iza/souls/prototipador-de-interacao.md`.

| Column | Question it answers |
|--------|---------------------|
| **Loading** | What shows while waiting? Can user cancel? |
| **Success** | Default completion UI - what confirms done? |
| **Error** | Message, retry, and whether data is preserved |
| **Empty** | First visit or zero results - CTA to escape empty |
| **Disabled** | Why action is unavailable - never unexplained gray |
| **Interrupted** | In-flight work if user leaves - leak? resume? discard? |

Use **N/A** only with a short reason (e.g. "Step 1 is instant local toggle - no loading").

## Transition purpose (Bas pattern)

Each major transition should answer at least one:

1. **Preview** - where am I going?
2. **Position** - where am I now?
3. **Feedback** - what changed?

If none apply, question whether the transition should exist.
