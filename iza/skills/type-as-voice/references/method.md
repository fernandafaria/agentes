# Método - Type as Voice

---

## As 4 decisões primárias (nesta ordem)

As quatro escolhas que definem a qualidade de qualquer texto, em ordem de alavancagem (corpus: as quatro decisões mais importantes de qualquer documento são point size, line spacing, line length e font):

1. **Point size / tamanho do corpo** - na tela, corpo de texto entre **15–25px** (print: 10–12pt) (corpus). UI densa (tabelas, sidebars, metadados) pode descer a 13–14px se medida e contraste compensarem; abaixo de 12px é zona de recusa para texto que precisa ser lido.
2. **Line spacing / entrelinha** - **120–145% do point size** (corpus). Regra prática: quanto mais longa a linha, maior a entrelinha. Headings apertam (100–115%); corpo de leitura respira (140–145%); UI funcional fica no meio (120–135%).
3. **Line length / medida** - **45–90 caracteres por linha** incluindo espaços (corpus). Use `ch` no CSS: `max-width: 65ch` resolve a medida independente do tamanho da fonte. Marketing tolera menos (45–60); documentação tolera mais (até 90).
4. **Font / família** - a decisão de voz. Vem por último porque as três primeiras salvam qualquer fonte decente, e nenhuma fonte salva as três primeiras erradas.

**Corolário de audit:** verifique as 4 na ordem. A maioria dos problemas de "essa tela não parece profissional" está em 1–3, não na escolha da fonte.

## A tipografia fala (taxonomia de voz)

- **Serif:** tradição, autoridade, editorial. Em produto: conteúdo longo, marcas que querem gravitas (editorial, jurídico, financeiro premium).
- **Sans-serif:** moderno, neutro, funcional. Default de produto - o que exige que a voz venha das outras decisões (peso, escala, ritmo), não da família.
- **Mono:** técnico, preciso. Código, dados, IDs, valores que o usuário compara caractere a caractere.
- **Display:** personalidade concentrada. Só em momentos de marca (hero, onboarding, empty state) - display em UI funcional é fantasia de festa em reunião de trabalho.

**Default apático:** a fonte de sistema "porque sim" não é uma escolha de fonte - é a ausência de uma (corpus: a crítica canônica ao Times New Roman como "the absence of a font choice"). System stack é legítimo quando a razão é performance/nativo - mas aí a voz PRECISA vir de escala, peso e ritmo, e a justificativa precisa estar escrita no spec.

## Construção da escala

- 6–8 níveis, cada um com **size + line-height + weight + uso definido**. Nível sem uso definido é decoração de spec.
- Progressão: minor third (1.2×) ou major second (1.125×) para produto; ratios maiores (1.25–1.333) para marketing/editorial. Display pode quebrar a escala para impacto - uma vez, no topo.
- A escala é de **pares** (size, line-height), não de sizes soltos: line-height unitless ou %, nunca px fixo herdado entre níveis.
- Pesos: 2–3 por família (regular + semibold/bold; medium se o regular da família for leve demais). Peso é hierarquia, não enfeite.

## Hierarquia (mecânica)

- 3 níveis de importância visual por tela, no máximo. Mais que isso, nenhum é importante.
- Contraste entre níveis adjacentes por **pelo menos 2 atributos** (size+weight, size+cor, weight+cor) - contraste por 1 atributo só é ambíguo de relance.
- Heading vs body: ≥1.5× em size OU salto de peso + cor. 18px/16px regular/regular não é hierarquia, é ruído.
- Hierarquia por COR usa proximidade ao background (texto secundário = mais perto do fundo), não "cinza claro" fixo - o mesmo cinza claro em dark mode vira texto primário. Ver `souls/refatoradores-de-ui.md`.

## Ritmo e medida

- Espaçamento vertical em escala consistente (4/8px), com espaço ANTES de heading > espaço DEPOIS (o heading pertence ao bloco que intitula).
- Line-height como ferramenta: 1.1 headings, 1.2–1.35 UI, 1.4–1.45 leitura (dentro da faixa 120–145% do corpus).
- Parágrafos: ou espaço entre eles ou indent - nunca os dois.

## Tipografia para dados (UI de produto)

- **Números tabulares** (`font-variant-numeric: tabular-nums`) em qualquer valor que muda ou se alinha: preços, contadores, timers, tabelas. Números proporcionais em dado que muda fazem o layout "dançar".
- Números em coluna: alinhados à direita, mesma precisão decimal.
- IDs/hashes/códigos em mono, mesmo dentro de texto sans.

## Tela ≠ print (ajustes)

- Optical sizes: família com eixo `opsz` usa o eixo; sem opsz, tracking levemente positivo só em sizes pequenos (12–13px), nunca em corpo 15px+.
- Rendering varia por OS - testar a família no pior renderizador do público-alvo (Windows/ClearType), não só no Retina do designer.
- Dark mode: texto claro sobre fundo escuro "engorda" - peso um step abaixo ou tracking levemente aberto no dark theme.

## Português e i18n

- PT-BR roda ~20–30% mais longo que EN - escala e medida precisam sobreviver à expansão (testar labels reais traduzidos, não lorem). Ver `real-world-constraints/references/i18n-privacy.md`.
- Diacríticos (ã, ç, õ) exigem line-height que não corte ascendentes em headings apertados - testar "ÃÇÕ" no nível Display antes de fechar 1.1.
- Verificar cobertura completa de glifos PT na família antes de especificar.

## Piso de acessibilidade (não negociável)

- Corpo nunca abaixo de 12px; alvo de leitura 15px+ (faixa do corpus).
- Zoom 200% sem quebra - medida em `ch`/`rem`, nunca contêiner px fixo.
- Contraste de texto é decisão de cor (rotear para `color-psychology`/`accessibility-first`), mas a tipografia participa: peso leve + size pequeno + cinza é barreira composta.
- Nunca comunicar hierarquia SÓ por cor.

## Performance

- Cada família/peso é um download: 2 famílias × 2–3 pesos é o teto sem justificativa forte. Variable font quando precisar de mais eixos.
- `font-display: swap` + fallback métrico compatível (`size-adjust`) para não ter layout shift no swap.
