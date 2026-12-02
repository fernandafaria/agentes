---
name: baseline-ui
description: "Quick deslop pass on UI code (Tailwind, JSX, HTML, CSS): fix off-scale values, inverted hierarchy, hand-rolled primitives and purposeless animation. Use when the code needs a fast cleanup before refinement. Not for deep polish (product-craft) or accessibility fixes (fixing-accessibility)."
license: MIT
metadata:
  version: "1.0.0"
  author: Fernanda Faria
  upstream: "https://github.com/ibelick/ui-skills (MIT)"
---

# baseline-ui

## Quando usar

- **Use quando:** O código de UI precisa de uma limpeza rápida antes de qualquer refinamento.
- **Não use quando:**
  - Quer polimento profundo: use [`product-craft`](../product-craft/SKILL.md)
  - O problema é acessibilidade: use [`fixing-accessibility`](../fixing-accessibility/SKILL.md)
- **Entrada:** código de UI (Tailwind, JSX, HTML, CSS).
- **Saída:** diff ou lista de correções: valores fora da escala, hierarquia invertida, primitivos feitos à mão, animação sem propósito.

## Input esperado

**Código** - JSX/TSX/HTML com Tailwind CSS, ou o CSS adjacente. Um arquivo, um componente, um trecho.

Sem código não existe deslop pass: se o pedido vier como adjetivo ("deixa mais clean", "tira a cara de IA") sem artefato, peça o arquivo.

---

## Guardrails antes de auditar

### 1. Estrutura confusa não se limpa

Se a tela não tem trabalho claro - três ações primárias competindo no mesmo peso, fluxo com passos redundantes, hierarquia de ação indefinida, seções sem propósito discernível - o problema é estrutural, e deslop sobre estrutura errada é organizar os móveis de uma planta ruim. **Recuse a limpeza**: nomeie o que está estruturalmente quebrado, explique por que limpar agora é desperdício e roteie para `workco-ui-ux` antes. Só volte ao deslop com a estrutura decidida.

### 2. Polish comportamental é outro passe

Pressed states, física de gesto, skeleton timing, orçamento de latência, microcópia de erro - isso é o craft pass de `product-craft`, que opera no tick da interação. Se o pedido é comportamento, roteie para lá. Se o sintoma comportamental aparecer durante a auditoria, liste em "Fora do escopo" sem executar.

### 3. Nunca inventar valores

- **Espaçamento**: escala 4/8px - os defaults do Tailwind. Nenhum `p-[13px]` sobrevive; o fix é sempre o vizinho na escala.
- **Durações e easings**: tabela de `../product-craft/references/interaction-details.md` - hover/toggle 150ms ease-out, tooltip/dropdown 150–200ms, modal 250–300ms na entrada e 200ms ease-in na saída, feedback de interação nunca acima de 200ms.

Valor fora da escala ou da tabela só permanece com justificativa declarada - e a justificativa entra no diff. "Parece melhor assim" não é justificativa.

---

## A auditoria - 6 etapas, nesta ordem

Percorra sempre na ordem. Etapa sem achado é declarada "sem achados" - cobertura explícita, não silêncio.

### 1. Espaçamento em escala

Todo padding, margin e gap arbitrário (`p-[13px]`, `mt-[22px]`, `gap-[17px]`) vira o vizinho na escala 4/8 (`p-3`, `mt-6`, `gap-4`). Valores misturados sem sistema são o sinal mais barato de slop - e normalizam primeiro porque as etapas seguintes dependem do ritmo vertical estar certo. Espaçamentos que fazem o mesmo trabalho (padding interno de cards irmãos, gaps de uma mesma lista) usam o mesmo token.

### 2. Hierarquia

Primário, secundário e terciário resolvidos com **peso e cor antes de tamanho**: texto primário escuro, secundário num tom reduzido, terciário mais reduzido ainda - três níveis, layout intocado. Título nunca perde para o subtítulo (`h1` visualmente maior ou mais pesado que `h2`, sempre). Um acento de cor por vista; se tudo tem o mesmo peso e a mesma cor, nenhuma decisão de ênfase foi tomada - e isso é um achado, não um estilo.

### 3. Tipografia

`text-balance` em headings, `text-pretty` em corpo. `tabular-nums` em qualquer número que se compara ou atualiza (tabelas, preços, contadores) - números que dançam são slop de dado. `truncate` ou `line-clamp` em UI densa, nunca texto vazando. `tracking-*` é removido a menos que tenha sido pedido explicitamente.

### 4. Layout

`h-dvh` no lugar de `h-screen`. `safe-area-inset` em qualquer elemento `fixed`. `size-*` para quadrados em vez de `w-* + h-*` repetidos. Z-index numa escala fixa (`z-10/20/30/40/50`) - `z-[9999]` é a assinatura de uma guerra de camadas que ninguém arbitrou. Lógica de classe via `cn` (clsx + tailwind-merge), nunca concatenação de string - concatenação deixa classes conflitantes coexistirem e o resultado depende da ordem do stylesheet, não da intenção.

### 5. Primitives acessíveis

Tudo que tem clique, foco ou teclado usa o elemento ou primitive certo:

- `<div onClick>` vira `<button>` (ou o primitive do projeto) - div clicável não entra no Tab, não responde a Enter/Espaço, não anuncia papel.
- Comportamento de teclado/foco reconstruído à mão (dropdown com `onKeyDown` artesanal, focus trap manual) vira primitive acessível - Base UI, React Aria ou Radix, **preferindo o que o projeto já usa e nunca misturando sistemas na mesma superfície**. Reimplementação manual quebra nos casos que você não testou: ela é o polimento de 80% que falha nos 20% onde mora a diferença.
- Botão icon-only ganha `aria-label`.
- Ação destrutiva ou irreversível ganha `AlertDialog`, não `window.confirm`.
- Paste nunca é bloqueado em `input`/`textarea`.
- Erro aparece ao lado da ação que o causou, não num `alert()` global.

### 6. Durações de animação

- Animação que ninguém pediu é removida - se nada fica menos claro sem ela, ela era decoração.
- Só propriedades de compositor: `transform` e `opacity`. Nunca `width/height/top/left/margin/padding` - animar layout é jank garantido.
- Feedback de interação nunca acima de 200ms; hover em 150ms ease-out. Duração acima disso em interação frequente é percebida como lentidão do produto.
- `transition-all` vira a propriedade específica (`transition-colors`, `transition-transform`).
- `prefers-reduced-motion` respeitado; `will-change` só durante animação ativa; nada de blur/backdrop-filter animado em superfície grande.

---

## Saída

Sempre neste formato:

### 1. Diff comentado

O código corrigido em diff, e **cada mudança com uma linha de porquê** - nomeando o princípio, nunca o gosto:

```diff
- <div className="p-[13px] mt-[22px]">
+ <div className="p-3 mt-6">
```
> 13px e 22px não existem na escala 4/8 - vizinhos são 12px (`p-3`) e 24px (`mt-6`); espaçamento fora de escala é decisão que ninguém tomou.

Mudança sem porquê não entra no diff. Etapa da auditoria sem achado: declare "sem achados".

### 2. Fora do escopo

O que foi visto e pertence a outro passe, listado sem executar:

- Problema estrutural (tela sem trabalho claro, fluxo confuso) → `workco-ui-ux`, **antes** de qualquer limpeza adicional.
- Polish comportamental (pressed state, física de gesto, skeleton, microcópia) → `product-craft`, depois do baseline.

Se nada apareceu, declare que o escopo era inteiramente baseline.

---

## Recusas

- Estrutura confusa → recusar o deslop e rotear `workco-ui-ux` primeiro (guardrail 1).
- Pedido de polish comportamental → rotear `product-craft` (guardrail 2).
- Pedido sem código → pedir o artefato.
- Pedido de "dar personalidade" com gradiente ou glow → recusar: gradiente e glow como affordance primária não são baseline; o acento é uma cor por vista, vinda dos tokens existentes.

Sem emoji. Sem nomes de designers. Sem soft-landing.

## Referências

- [UPSTREAM-SKILL.md](UPSTREAM-SKILL.md)
