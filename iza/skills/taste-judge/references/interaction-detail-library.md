# Interaction Detail Library

> Heurísticas concretas para microinteração, animação, estados, robustness.

---

## Estados de componente

### Heurística 1.1 - Default state only

**Sintoma:** componente desenhado e shipado em apenas 1 estado (default). Hover, focus, active, disabled, loading, error, empty, success todos faltando ou usando defaults do framework.

**Causa:** designer parou no "tá pronto" do mockup. Estados são afterthought.

**Fix canônico:** **8 estados são parte do design**, não polish posterior:

1. **Default** - at rest
2. **Hover** - mouse over (desktop)
3. **Focus** - keyboard navigation (accessibility crítico)
4. **Active** - being clicked/pressed (mid-action)
5. **Disabled** - não interativo, mas visualmente diferente de default
6. **Loading** - async em curso
7. **Error** - algo deu errado
8. **Empty** / **Success** - completion states

**Referência:** Radix UI components (every primitive ships com 8 states default). Linear's button - todos os 8 estados pensados.

### Heurística 1.2 - Hover muda só cor

**Sintoma:** hover do button muda só `background-color`. Sem scale, sem shadow, sem transform.

**Causa:** designer usou Tailwind default `hover:bg-blue-700` e parou.

**Fix canônico:** hover real combina **2-3 mudanças sutis**:
- Background color ligeiramente diferente
- `transform: translateY(-1px)` ou `scale(1.02)` muito sutil
- Shadow lift (resting → lifted)
- Cursor pointer (sempre)

**Referência:** Linear sidebar items hover - observe os 3 mudanças que acontecem em ~150ms simultaneamente.

### Heurística 1.3 - Focus state ignorado (accessibility kill)

**Sintoma:** componente sem outline visível em focus. Keyboard user fica perdido.

**Causa:** designer removeu outline default browser ("é feio"), não substituiu.

**Fix canônico:** focus ring **sempre visível**, sempre contrastado. Pattern moderno: `outline: 2px solid currentColor; outline-offset: 2px;`. Aceptable: Radix focus-ring.

**Referência:** Radix UI focus rings, GOV.UK accessibility patterns.

### Heurística 1.4 - Disabled indistinguível de default

**Sintoma:** disabled state tem opacity baixa. User clica, não entende por quê não funcionou.

**Causa:** "vou usar opacity 0.5 e pronto."

**Fix canônico:** disabled deve ser:
- (a) Visualmente lower-contrast (opacity 0.5-0.6)
- (b) `cursor: not-allowed`
- (c) Optional: tooltip explicando **por quê** disabled
- (d) `pointer-events: none` quando apropriado

**Referência:** GitHub button disabled state - opacity + cursor + tooltip on hover.

---

## Animação e easing

### Heurística 2.1 - Linear easing (sem motivo)

**Sintoma:** animation com `ease: linear` ou `transition: all 200ms linear`.

**Causa:** designer não escolheu easing. Default escolheu por ele.

**Fix canônico:** **nada na natureza é linear**. Toda animação precisa easing curve com física plausível:
- **ease-out** (rápido começa, lento termina) - entries (modal opens, content appears)
- **ease-in** (lento começa, rápido termina) - exits (modal closes)
- **ease-in-out** (lento → rápido → lento) - transitions internas
- **cubic-bezier(0.4, 0, 0.2, 1)** - Material Standard easing
- **cubic-bezier(0.34, 1.56, 0.64, 1)** - overshoot bounce (use sparingly)

**Referência:** Material Motion guidelines, Apple HIG animation guidelines.

### Heurística 2.2 - Sem follow-through

**Sintoma:** modal abre, para de uma vez. Drag termina e item para frio. List bate no fim e fica parada.

**Causa:** falta noção de física - peso, momentum, fricção.

**Fix canônico:** **follow-through = energia continua brevemente, depois assenta**:
- Modal abre: scale de 0.95 → 1.02 → 1.0 (overshoot pequeno, depois settle)
- Drag termina: continua brevemente com momentum, depois para com friction
- List bate no fim: borrar elastic + bounce back

**Referência:** Prototipador de Interação's rubber band scroll (canonical). Things 3 task completion animation. iOS swipe-to-delete.

### Heurística 2.3 - Animation interrompido quebra

**Sintoma:** user inicia animation, clica de novo mid-transition, glitch ou wait até terminar.

**Causa:** animation sem interrupt handling.

**Fix canônico:** todo state animation precisa ser **interruptible**:
- Use `framer-motion` com `animate` API que respeita interruption
- Ou CSS transitions com `transition-property` sem block
- Reverse transitions devem **não esperar** forward terminar

**Referência:** Framer Motion docs on layout animations + interruption. iOS keyboard animation (interrompível mid-transition sempre).

---

## Loading e async

### Heurística 3.1 - Spinner sem context

**Sintoma:** spinner girando sem informação do **que** está sendo feito.

**Causa:** designer assumiu que spinner = "loading" suficiente.

**Fix canônico:** loading com **disclosure**:
- "Searching 3 sources..." → "Drafting response..." → "Checking facts..."
- Skeleton screen mostrando estrutura do que vai aparecer
- Progress bar quando ETA conhecido
- Spinner + texto explanatório (worst case)

**Referência:** Claude.ai's progressive disclosure during response generation. Linear's skeleton during issue load. Stripe Connect onboarding progressive steps.

### Heurística 3.2 - Loading muito rápido (flash)

**Sintoma:** loading aparece por 100ms e desaparece. User só vê flash.

**Causa:** developer mostra loading state mesmo quando network é instantâneo.

**Fix canônico:** **delay loading state** por 200-300ms. Se response veio antes, sem loading aparece. Usa hook como `useDelayedLoading` ou similar.

**Referência:** Linear's loading delay heuristic. Vercel preview deploy status.

### Heurística 3.3 - Empty state genérico

**Sintoma:** "No data" + ilustração genérica de pessoa com lupa. Desperdiçou momento.

**Causa:** empty state é afterthought.

**Fix canônico:** empty state é **oportunidade de educar**:
- Por que está vazio?
- O que user pode fazer pra resolver?
- Voz consistente com brand
- Sem stock illustrations

**Referência:** Linear empty states (typography + clear CTA). Things 3 empty list (warm, specific). Notion's empty page (educational, voice).

---

## Robustness sob stress

### Heurística 4.1 - Quebra com input agressivo

**Sintoma:** user clica button 10x rápido. App quebra ou queue de actions disparam.

**Causa:** sem debounce, sem disabled-after-click.

**Fix canônico:**
- **Debounce** input (300ms typical)
- **Disable button mid-action** (loading state)
- **Idempotent backend** - multiple submissions don't create multiple resources

**Referência:** Linear issue creation - button disabled mid-submit. Stripe payment flow - submission lock.

### Heurística 4.2 - Quebra com conexão lenta

**Sintoma:** loading state que nunca termina, ou error genérico.

**Causa:** sem timeout handling, sem retry logic, sem offline detection.

**Fix canônico:**
- Timeout configurado (10-30s typical)
- Retry com exponential backoff (1s, 2s, 4s)
- Error state específico (não "Something went wrong")
- Offline detection com banner persistente

**Referência:** Apple HIG on connectivity. Workflow patterns em apps mobile-first.

### Heurística 4.3 - Quebra em mobile

**Sintoma:** desktop layout que não responde a mobile. Touch target 12px. Modal cobre tela inteira sem dismiss.

**Causa:** mobile-as-afterthought.

**Fix canônico:** mobile-first ou **at minimum** mobile-tested:
- Touch targets mínimo 44x44pt (Apple HIG)
- Modais com dismiss claro (X, swipe-down, tap-outside)
- Layout responsive desde pelo menos 320px width

**Referência:** Apple HIG touch targets, Material design touch targets.

---

## Microinterações icônicas

### Heurística 5.1 - Falta gesture-as-feature

**Sintoma:** app sem nenhuma microinteração icônica reconhecível.

**Causa:** designer não invest em gestures que viram **features memoráveis**.

**Fix canônico:** invest em **1-2 gestures icônicos** que viram parte da identidade:
- iOS swipe-to-delete
- Twitter pull-to-refresh
- Things 3 task completion (slide + check)
- Linear cmd+k command menu
- Arc browser tabs sliding

Não precisa inventar new - pode adopt e refinar.

**Referência:** ver canonical-examples.md.

### Heurística 5.2 - Animation sem propósito

**Sintoma:** elementos animando sem responder pergunta. Decoração.

**Causa:** designer adicionou animation porque "fica legal".

**Fix canônico:** toda animation responde **uma das três** perguntas:
- **O que vai acontecer?** (preview do destino)
- **Onde estou?** (transition espacial)
- **O que mudou?** (feedback de change)

Se animation não responde nenhuma, deletar.

**Referência:** Apple HIG on motion. Material Motion principles.

---

## Voice / copy in interaction

### Heurística 6.1 - Loading text genérico

**Sintoma:** "Loading...", "Please wait...", "Processing..."

**Causa:** copy default sem voice.

**Fix canônico:** loading com voice + specificity:
- "Generating your report..."
- "Crunching the numbers..."
- "One sec, finding the best matches..."

Não over-cute. Specific + voice consistente.

**Referência:** Slack's loading microcopy. Linear's specific status messages.

### Heurística 6.2 - Error genérico

**Sintoma:** "An error occurred. Please try again."

**Causa:** copy default + lazy error handling.

**Fix canônico:** error com:
- **What happened** (specific)
- **Why it happened** (if known)
- **What user can do** (action)

Exemplo: "Couldn't reach the server (network issue). Check your connection and try again."

**Referência:** Linear's error messages. Vercel deploy errors (specific + actionable).

### Heurística 6.3 - AI smell na microcopy

**Sintoma:** "Let's go!", "I'm here to help!", "How about we...", "Awesome!", smiley emoji.

**Causa:** copy gerado por LLM sem editing, ou designer infectado pela voice padrão de AI products.

**Fix canônico:** voice direto sem teatro:
- ❌ "Let's go! What can I help with today?"
- ✅ "What needs doing?"

Pessoal sem ser empolgado. Confidence sem hype.

**Referência:** Linear's tone (direto, calmo). Stripe's voice (precise). Things 3 (sober, calm).
