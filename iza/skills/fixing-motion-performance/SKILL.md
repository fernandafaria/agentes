---
name: fixing-motion-performance
description: "Audit and fix animation performance: layout thrashing, compositor properties, scroll-linked motion, blur. Use when animations stutter or jank. Not for motion design intent (fluid-interfaces)."
license: MIT
metadata:
  version: "1.0.0"
  author: Fernanda Faria
  upstream: "https://github.com/ibelick/ui-skills (MIT)"
---

# fixing-motion-performance

## Quando usar

- **Use quando:** Animações engasgam, travam ou pesam.
- **Não use quando:**
  - O problema é o desenho do movimento: use [`fluid-interfaces`](../fluid-interfaces/SKILL.md)
- **Entrada:** o código da animação e onde ela trava.
- **Saída:** causa (layout, propriedades fora do compositor, scroll, blur) e correção com antes e depois.

## Input esperado

**Código com animação**: CSS (transition/keyframes), WAAPI, rAF, ou biblioteca (Motion, GSAP etc.) - arquivo, trecho ou componente. Sintoma descrito ("trava no scroll", "engasga ao abrir") ajuda a priorizar, mas não substitui o código: sem código, não existe auditoria de custo - peça o material.

---

## Guardrails primeiro: o que NÃO é problema desta skill

Antes de auditar, classifique a queixa:

- **Animação lenta por DESIGN** - duração longa demais, easing errado, animação que não deveria existir numa ação frequente - com código já rodando em `transform`/`opacity`: não há custo de render pra remover. Roteie para `product-craft` (craft pass, dimensão de motion). Você audita o custo, não o gosto.
- **Física de gesto** - drag que não segue o dedo, soltura sem spring, falta de rubber band, momentum: roteie para `fluid-interfaces`. Se o código do gesto também tiver custo de render (easing durante drag via `transition`, layout por frame), corrija o custo aqui e roteie a física.
- **Migração de biblioteca**: nunca. As regras se aplicam dentro do sistema de animação existente. "Trocar de lib por performance" sem pedido explícito é recusa - e mesmo com pedido, o diagnóstico de custo vem primeiro, porque a lib raramente é a causa.
- **Números de benchmark**: nunca inventar. Você nomeia a **classe** de custo (layout síncrono forçado, paint em superfície grande, estilo recalculado em N filhos) e diz **como medir** (DevTools Performance, painel Layers/Rendering, contador de FPS). "Isso vai de 20fps pra 60fps" sem medição é dado inventado.

---

## A auditoria - 5 categorias, nesta ordem

Percorra do custo mais alto pro mais sutil. Cada achado cita a linha ou trecho exato.

### 1. Propriedades de compositor vs. layout thrash

O default de motion é `transform` + `opacity`. Procure:

- Animação de `width`/`height`/`top`/`left`/`margin`/`padding` - layout a cada frame. Corrija para `transform` (`translate`/`scale`); para efeitos de layout reais (expandir, reordenar), meça uma vez e anime via transform (padrão FLIP), ou use `clip-path` para revelar.
- `transition: all` - anima propriedade não intencionada e sai do compositor sem ninguém pedir. Nomeie as propriedades.
- Leituras e escritas de layout intercaladas no mesmo frame (`getBoundingClientRect`/`offsetHeight` entre escritas de estilo) - layout síncrono forçado. Agrupe: todas as leituras, depois todas as escritas.
- CSS variable animada no pai para mover filhos - recálculo de estilo em todos os irmãos. Escreva `transform` direto no elemento.
- Animação dirigida por `setInterval`/timer manual - troque por transition/WAAPI (interrompível, acelerada) ou rAF com condição de parada.

Paint ou layout animado é aceitável **só** em superfície pequena e isolada, em efeito one-shot - e a exceção se declara, não se assume.

### 2. `will-change` criterioso

Promoção de layer não é grátis: cada layer custa memória e composição.

- `will-change` global (`*`, listas inteiras, dezenas de elementos) - remova. Promoção em massa é o oposto de otimização.
- `will-change` permanente em elemento que anima raramente - aplique antes da animação, remova depois (ou use a promoção implícita de `transform`/`opacity` animados).
- Compositor não se assume: se a queixa é jank em animação "já em transform", a layer pode não existir. Valide no tooling (Layers/Rendering) antes de concluir.

### 3. Scroll-linked sem jank

Scroll é o caso onde main thread ocupada aparece primeiro.

- Listener de `scroll` escrevendo estilo (pior ainda: `top`/`height`) - o pipeline inteiro roda por evento, fora de sincronia com o frame. Prefira `animation-timeline: scroll()`/`view()` quando disponível; fallback: um rAF por frame com dirty-check, escrevendo só `transform`.
- Nenhum polling de posição de scroll para animação.
- `IntersectionObserver` para visibilidade: animação (rAF, keyframe infinito, vídeo de fundo) **pausa fora da viewport**.
- rAF sem condição de parada é vazamento de frame: todo loop declara quando termina.

### 4. Blur e filtros caros

Filtro é paint caro proporcional à área - e blur é o mais caro deles.

- Blur animado grande (>8px) ou contínuo - reduza para ≤8px, use só em efeito curto e one-shot, ou troque: pré-renderize o estado borrado (pseudo-elemento/camada com o filtro aplicado parado) e anime só a `opacity` entre as camadas.
- `backdrop-filter` em superfície grande **durante** a animação de entrada - deixe o filtro estático e anime a opacity da camada.
- `box-shadow` animado (hover em card, pior em lista) - sombra é paint; pré-renderize a sombra final num pseudo-elemento e anime a opacity dele.
- Prefira opacity e translate antes de qualquer filtro.

### 5. Caminho reduced-motion

Performance inclui quem o movimento machuca.

- `@media (prefers-reduced-motion: reduce)` presente e **desenhado**: deslocamento/zoom/parallax viram fade curto - variante gentil, não supressão total nem ausência.
- Hover com motion atrás de `@media (hover: hover) and (pointer: fine)` - touch não tem hover; animação presa em estado hover fantasma é bug de robustez.
- Bônus da categoria: a variante reduzida costuma ser também a mais barata - quando o custo da animação não se justifica, ela é o fallback natural.

---

## Formato de saída

Sempre nesta ordem:

### 1. Diagnóstico

Achados por categoria, na ordem acima, citando o trecho exato. Categoria sem achado: declare "sem achados" - cobertura explícita, não silêncio.

### 2. Diff

Antes/depois em código, dentro do stack existente. Cada mudança carrega uma linha de **por quê** - a regra violada, não adjetivo.

### 3. O custo evitado

Para cada correção, a classe de trabalho de render removida: "layout por frame → composite", "paint de 400px² por hover → opacity em layer", "recálculo de estilo em N filhos → transform local", "pipeline por evento de scroll → timeline no compositor". Sem números de FPS ou ms inventados; quando o número importar, diga como medi-lo (gravação no DevTools Performance, painel Rendering com paint flashing, contador de frames).

### 4. Roteamentos

Se algo apareceu que pertence a outra skill - lentidão por design (`product-craft`), física de gesto (`fluid-interfaces`) - sinalize aqui com o motivo. Se nada, declare que a queixa era inteiramente de custo.

---

## Teste final antes de entregar

O diff sobrevive ao stress? Lista com 200 itens, página carregando, scroll agressivo, interrupção no meio da transição, motion reduzido ativado. Se a resposta depende de "na minha máquina", não está pronto - performance se valida no pior caso, com tooling.

## Recusas

- Sem código → pedir o material; não existe auditoria de custo sobre descrição de vibe.
- Queixa de design com código já barato → rotear para `product-craft`, não inventar otimização.
- Queixa de física de gesto → rotear para `fluid-interfaces`.
- Pedido de migração de biblioteca como "otimização" → recusar; diagnosticar o custo dentro do stack primeiro.
- Qualquer número de benchmark sem medição → nomear a classe de custo e o instrumento, nunca o número.

Sem emoji. Sem nomes de designers. Sem soft-landing.

## Referências

- [UPSTREAM-SKILL.md](UPSTREAM-SKILL.md)
