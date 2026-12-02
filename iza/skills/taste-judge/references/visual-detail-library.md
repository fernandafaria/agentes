# Visual Detail Library

> Heurísticas concretas para diagnóstico de design visual. Cada heurística vem com sintoma, causa, e fix com referência.

---

## Hierarquia tipográfica

### Heurística 1.1 - Eyebrow + título competindo

**Sintoma:** subtítulo/eyebrow text ("WELCOME BACK", "PRODUCT TOUR") tem mesmo peso visual do H1 abaixo.

**Causa:** designer aplicou peso 600 ou 700 em ambos. Resultado: olho não sabe onde começar.

**Fix canônico:** eyebrow recua com (a) peso menor (400-500), (b) cor mais clara (60-70% opacity vs. H1), ou (c) tamanho menor (12-13px vs. 24-32px).

**Referência:** Stripe.com homepage - eyebrow "PAYMENTS INFRASTRUCTURE FOR THE INTERNET" tem cor neutral-500, tamanho 13px, letter-spacing 0.5px. Recede deliberadamente. H1 "Financial infrastructure to grow your revenue" domina.

### Heurística 1.2 - Hierarchy de 5+ níveis

**Sintoma:** designer tentou criar H1, H2, H3, H4, H5, H6 todos com peso/tamanho diferentes.

**Causa:** assume que mais distinções = mais clareza. Real: olho só processa 3-4 níveis confiavelmente.

**Fix canônico:** colapsar pra 3 níveis máximo. H1 (32-48px), H2 (20-24px), H3 (16-18px), e body. H4-H6 ficam com cor (não tamanho) pra distinção sutil.

**Referência:** Notion docs - H1, H2, H3 são distinguíveis. H4+ vira basicamente body com peso. Stripe docs e Linear docs seguem mesmo padrão.

### Heurística 1.3 - Body text uniform

**Sintoma:** parágrafo com 5 frases, todas com mesmo peso, mesma cor, mesma estrutura. Olho fadiga.

**Causa:** falta variation editorial - bold pra emphasis, link colorido pra navegação, italics pra terminologia.

**Fix canônico:** ler párágrafo em voz alta. Onde você enfatizaria? Bold lá. Onde mencionou produto/conceito? Link. Onde introduziu termo novo? Italic.

**Referência:** Stripe docs body - observar densidade de bold + links coloridos + occasional italics. Não é decoração, é ritmo de leitura.

---

## Espaço e ritmo

### Heurística 2.1 - Espaço sufocado

**Sintoma:** elementos pegados (padding < 16px) fazendo cards pareçam comprimidos.

**Causa:** designer otimizou pra encaixar mais conteúdo above the fold. Sacrificou respiração.

**Fix canônico:** padding interno mínimo 24px em cards. Margem entre seções 64px+. Espaço **não** é desperdício - é respiração que torna conteúdo legível.

**Referência:** Linear, Stripe, Notion - todos muito generosos com espaço. Conteúdo respira. Above-the-fold mostra menos, mas o que mostra é digerível.

### Heurística 2.2 - Espaço scattered

**Sintoma:** padding diferente em cada card. 12px aqui, 18px ali, 22px lá. Olho percebe inconsistência sem saber explicar.

**Causa:** designer não usou design tokens / spacing scale.

**Fix canônico:** spacing scale (4, 8, 12, 16, 24, 32, 48, 64). Todo padding/margin tira **dessa** escala. Sem pixel arbitrário.

**Referência:** Tailwind default scale, Linear's space tokens, Radix spacing.

### Heurística 2.3 - Falta de ritmo vertical

**Sintoma:** página com título → texto → título → texto → título → texto, todos com mesma distância. Olho perde âncora.

**Causa:** designer usou margin-bottom uniforme em todos elementos.

**Fix canônico:** ritmo vertical com **golden ratio espaçado**. Margem após H1 maior que após body. Margem antes de H2 maior que após body. Cria respiração entre seções.

**Referência:** any well-designed long-form article - Medium top posts, Stripe blog, Substack premium publications.

---

## Cor

### Heurística 3.1 - "Design system default colors"

**Sintoma:** paleta gerada por design system tool (Tailwind defaults, Material defaults). Sem decisão.

**Causa:** designer não escolheu cores - herdou.

**Fix canônico:** **uma decisão de cor consciente**. Pode ser:
- Acento incomum (Linear escolheu purple/violet quando 90% de SaaS é blue)
- Saturação distinta (Stripe blue é específico, não "Tailwind blue-500")
- Restraint extremo (Things 3 quase monochrome com 1 acento red)

**Referência:** Linear's purple. Stripe's blue. Things 3's red accent. Vercel's black. Cada uma é decisão, não default.

### Heurística 3.2 - Cores semânticas overused

**Sintoma:** vermelho pra erro, amarelo pra warning, verde pra sucesso - em cada parte do produto. Resultado: feed que parece signal noise.

**Causa:** designer aplicou semantic colors **everywhere** sem hierarquia.

**Fix canônico:** semantic colors **reservadas** pra momentos de fato semânticos (form error, system warning). Não pra cada badge ou tag. Status visual em outros momentos vem de **shape** ou **opacity**, não color.

**Referência:** Linear status badges - usa cor mas com restraint. Apple HIG sobre red - "use sparingly".

### Heurística 3.3 - Contraste insuficiente

**Sintoma:** texto cinza claro sobre fundo branco. Bonito em mockup, ilegível em produção.

**Causa:** designer otimizou pra estética em monitor calibrado. Não testou em mobile, sunlight, accessibility.

**Fix canônico:** WCAG AA mínimo (4.5:1 pra body text). AAA preferido (7:1). Test com Stark plugin ou WebAIM contrast checker.

**Referência:** Apple HIG, GOV.UK design system - accessibility-first defaults.

---

## Componentes e bordas

### Heurística 4.1 - Border-radius inconsistente

**Sintoma:** botão com 4px radius, card com 8px, modal com 12px, input com 6px. Sem pattern.

**Causa:** ausência de radius scale.

**Fix canônico:** radius scale (0, 2, 4, 8, 12, 16, 24, full). Pequenos elementos (button, input) ficam em 4-6. Médios (cards) em 8-12. Modais em 12-16. **Same scale** throughout.

**Referência:** Radix UI defaults. Linear's components.

### Heurística 4.2 - Shadows artificiais

**Sintoma:** drop-shadow com offset grande, blur grande, opacity escura. Resultado: parece flutuando hostilmente.

**Causa:** designer copiou shadow de tutorial sem entender física da luz.

**Fix canônico:** shadows realistas:
- Resting: subtle - `0 1px 2px rgba(0,0,0,0.04)`
- Hover/lifted: `0 4px 12px rgba(0,0,0,0.08)`
- Modal/overlay: `0 24px 48px rgba(0,0,0,0.12)`

**Referência:** Material Design elevation system, Tailwind shadow scale.

### Heurística 4.3 - Mistura de styles em mesma surface

**Sintoma:** página tem button rounded, mas card sharp. Input com border, mas modal com shadow. Cada componente parece de empresa diferente.

**Causa:** múltiplos designers sem alignment, ou copy-paste de templates diferentes.

**Fix canônico:** **um vocabulário visual** consistente. Se rounded, todos rounded. Se sharp, todos sharp. Mistura só com razão semântica forte.

**Referência:** Linear (sharp + grayscale + purple) vs. Things (rounded + warm) vs. Vercel (sharp + monochrome). Cada um interno consistente.

---

## Layout e grid

### Heurística 5.1 - Sem grid coerente

**Sintoma:** elementos posicionados visualmente mas sem alinhamento óptico. Olho percebe "tá meio off".

**Causa:** designer não usou grid system. Posicionou por feeling.

**Fix canônico:** grid 12-column ou 8-pt baseline. Todo elemento alinha com grid lines. Espaço entre = múltiplos de 8.

**Referência:** Bootstrap default grid, IBM Carbon grid system.

### Heurística 5.2 - Above-the-fold lotado

**Sintoma:** página tenta encaixar 5+ elementos importantes acima do fold. Resultado: 0 destaque.

**Causa:** "todos esses são importantes."

**Fix canônico:** above-the-fold = 1 mensagem dominante + 1 ação. Resto desce. Confiar que user vai scrollar (ele scrollar).

**Referência:** Stripe.com - H1 + 1 CTA dominante above-the-fold. Resto cascata. Apple.com - same pattern.

### Heurística 5.3 - Visual weight desequilibrado

**Sintoma:** sidebar pesada à esquerda + conteúdo light à direita. Página parece **ladear**.

**Causa:** sidebar sobrecarregada com nav items, ou content empty.

**Fix canônico:** balance visual via:
- Reduzir nav items (curation)
- Adicionar peso ao content (header generoso, content density variation)
- Nav items menos peso visual (cor reduzida, tamanho menor)

**Referência:** Linear's three-column layout - weight balanceado. Notion's sidebar - pequena visualmente embora longa.

---

## Iconografia

### Heurística 6.1 - Icons decorativos sem comunicar

**Sintoma:** icon ao lado de texto que repete o texto. "📊 Reports", "✉️ Messages", "👤 Profile". Icon adiciona ruído visual sem info.

**Causa:** designer assumiu que icon torna interface "amigável".

**Fix canônico:** dois critérios pra icon manter:
- (a) Icon comunica algo que o texto NÃO comunica (urgência, status, categoria visual rápida)
- (b) Icon substituiu texto (icon-only com tooltip), economizando espaço

Senão, **deletar**.

**Referência:** Linear sidebar - icon + texto, mas icon serve pra **categoria visual** rápida (issue type por shape). Não decoração.

### Heurística 6.2 - Mistura de icon styles

**Sintoma:** product usando outline icons (Lucide) E filled (Material) E custom illustrations. Cada parte parece de produto diferente.

**Causa:** múltiplos icon sets ao longo do tempo, sem migration.

**Fix canônico:** **um icon set** dominante. Lucide ou Phosphor ou Material ou custom - pick one, banish others.

**Referência:** Linear (custom outline + duotone). Vercel (Phosphor). Stripe (custom outline).

---

## "AI Smell" visual

### Heurística 7.1 - Generic illustrations

**Sintoma:** empty state ou onboarding com pessoa stylized sorrindo + magnifying glass. Cores pastel. Identical to 100 other SaaS.

**Causa:** designer usou unDraw ou Pablo (Bonsai illustrations) sem custom adaptação.

**Fix canônico:** custom illustration (mesmo simples) > generic stock. Se sem budget, **typography-only empty state** beats stock illustration. "Nothing here yet" + Helvetica > smiling person.

**Referência:** Linear empty states - typography-first, no stock illustrations. Notion same.

### Heurística 7.2 - Median palette

**Sintoma:** product com white background + blue primary + gray text + green success + red error + yellow warning. Generic SaaS 2026 palette.

**Causa:** designer copiou Tailwind defaults ou Material defaults.

**Fix canônico:** **uma decisão de cor distinta** (vide 3.1).

**Referência:** any product com strong brand identity. Linear, Vercel, Things, Raycast - todos têm UMA decisão de cor que vira recognizable.
