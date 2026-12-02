# design-flow - workflow detail

## State matrix rules

- **Loading:** skeleton vs spinner - pick one pattern per flow and stick to it
- **Error:** distinguish user-fixable (validation) vs system (500) vs permission
- **Empty:** first-time empty vs filtered-to-zero vs post-delete
- **Disabled:** why disabled must be visible (tooltip, inline hint) - not silent gray
- **Interrupted:** in-flight request when user navigates away - cancel, resume, or warn

## Decision point quality

Good: "If card requires 3DS → redirect step; else → success"

Bad: "Payment might fail" without branch behavior

## AI step minimum

When a step invokes a model:

1. **Autonomy:** suggest | act-with-undo | act-with-confirm
2. **Confirmation:** what user must approve before irreversible
3. **Disclosure:** what user sees while waiting (not generic "thinking")

## v0.1 scope

Textual spec only - no Figma. Reference canonical products in edge catalog when helpful (Stripe checkout, Linear issue create) without inventing URLs.
