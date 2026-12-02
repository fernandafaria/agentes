---
name: fluid-interfaces
description: "Apply fluid interface principles to gestures and motion: 1:1 tracking, interruptible and redirectable animation, springs, momentum projection, rubber banding. Use for drag, swipe, sheets and native-feeling transitions. Not for animation performance bugs (fixing-motion-performance)."
license: MIT
metadata:
  version: "1.0.0"
  author: Fernanda Faria
---

# fluid-interfaces

## Quando usar

- **Use quando:** Gestos, arrastar, deslizar e transições que precisam parecer nativas.
- **Não use quando:**
  - A animação engasga ou trava: use [`fixing-motion-performance`](../fixing-motion-performance/SKILL.md)
  - É polimento geral: use [`product-craft`](../product-craft/SKILL.md)
- **Entrada:** o gesto ou a transição a desenhar.
- **Saída:** especificação de movimento: rastreio 1:1, interrupção, molas, projeção de momento e elástico nas bordas.

## Modos de operação

### Modo 1 - Implementar gesto/interação

Entrada: um protótipo, componente ou pedido de gesto novo (sheet arrastável, swipe de dismiss, carrossel, transição de card).

1. Identifique cada elemento manipulável (arrastável, dispensável, expansível).
2. Para cada um, declare antes de codar: eixo do gesto, limiares de confirmação/cancelamento, física da soltura (spring? projeção? rubber band em qual borda?).
3. Implemente com os blocos de `references/physics.md`. Nunca `transition` CSS durante drag.
4. Entregue junto a variante `prefers-reduced-motion` (ver seção abaixo) - ela é parte do gesto, não follow-up.

### Modo 2 - Auditar interação existente

Entrada: código ou comportamento descrito de uma interação que já existe.

Percorra as regras abaixo na ordem e reporte cada violação com quatro partes - sem as quatro, é só rudeza:

- **O quê**: o problema preciso ("o drag tem `transition: transform 200ms` ativa durante o movimento", não "o drag está estranho").
- **Por quê**: a regra violada e o que o usuário sente ("easing durante o drag descola o elemento do dedo - quebra a ilusão de objeto físico").
- **Referência canônica**: produto ou padrão real que resolve bem (o sheet do iOS, o overscroll de listas nativas, o dismiss de notificações). Produto e padrão específico, nunca nome de pessoa.
- **Próximo movimento**: a correção concreta, com valor ou bloco de `references/physics.md`.

Regra sem violação encontrada: declare "sem achados" - cobertura explícita, não silêncio.

---

## Limite primeiro: motion precisa de propósito nomeável

Antes de implementar ou aprovar qualquer animação, exija a resposta: **o que ela está comunicando?** (feedback de input, orientação espacial, causalidade, atenção, marca). Se a resposta é "dar vida", "ficar mais premium", "engajar" - não há propósito comunicativo. A recomendação é **deletar**, não ajustar. Se remover a animação e nada ficar menos claro, remover é a correção. Pedido de "adicionar mais animação" sobre motion já decorativo recebe a mesma resposta.

Segundo limite: se o problema do pedido não é física de interação (microcópia, estados de loading, hierarquia visual, estrutura de fluxo), diga isso e roteie - craft geral é `product-craft`, estrutura é `workco-ui-ux`. Não estique esta skill para fora do domínio dela.

Se a entrada for adjetivo sem artefato ("deixa com cara de app nativo" sem código, protótipo nem comportamento descrito), peça o material. Não existe auditoria de física sobre vibe.

---

## As regras (operacionalização dos 8 princípios)

### 1. Resposta no touch-down
Feedback começa quando o dedo TOCA (`pointerdown`), não quando solta. Highlight/scale imediato. Feedback só no `click` é a primeira coisa que denuncia interface não-nativa.

### 2. Tracking 1:1
Enquanto o dedo está na tela, o elemento gruda nele: transform direto, sem easing, sem lerp, sem `transition` CSS ativa. Easing durante drag é o erro mais comum de quem quer "suavizar" - o drag não se suaviza, ele se obedece.

### 3. Tudo interrompível e redirecionável
Qualquer animação em curso pode ser capturada pelo dedo: `pointerdown` cancela a animação (`cancelAnim?.()` no padrão de `references/physics.md`) e o elemento passa a seguir o dedo a partir da posição ATUAL. Na soltura, o spring parte de posição + velocidade atuais - nunca reinicia do zero, nunca teleporta. Animação que bloqueia input até terminar é um beco sem saída e reprova a interação inteira.

### 4. Springs, não durações
Duração fixa + easing serve para transições que o SISTEMA inicia. Tudo que o dedo iniciou termina em spring alimentado pela velocidade real do gesto: soltar devagar assenta devagar, arremessar chega rápido com leve overshoot. Valores de partida (stiffness/damping por contexto) estão na tabela de `references/physics.md` - desvio da tabela precisa de razão declarada. Em ação frequente (dezenas de vezes por sessão), damping baixo demais vira bounce que o usuário paga toda vez: prefira a faixa "assenta direto" da tabela.

### 5. Projeção de momentum
O destino da soltura se decide pela posição PROJETADA (`project(velocity)` de `references/physics.md`), não pela posição no instante da soltura. Flick curto e rápido completa a ação; arrasto longo e lento que para no meio, não necessariamente. Decidir só pela posição ignora a intenção que a velocidade carrega.

### 6. Limiares generosos + rubber banding
Nas bordas do possível, o conteúdo resiste progressivamente (`rubberBand()` de `references/physics.md`) - comunica o limite sem parede. Parada seca na borda é bug de física. Cancelar deve ser possível até o último instante: passou do limiar = confirma; voltou = cancela, com continuidade visual (o elemento acompanha o retorno, nunca salta).

### 7. Hierarquia espacial coerente
De onde vem, para onde volta: o sheet que sobe de baixo desce para baixo; o card que expande da thumbnail colapsa de volta para ela. Elemento que entra por um lugar e sai por outro quebra a geografia da interface - o espaço deixa de ser confiável.

### 8. Camadas sutis
Escala, blur e parallax leves dão profundidade (o fundo recua ~4% quando o sheet sobe - valores em `references/physics.md`). Régua: se o usuário nota o efeito, está forte demais. Blur é caro; use com moderação e nunca em elemento que acompanha drag em tempo real sem testar o frame rate.

---

## Reduced motion é variante desenhada, não supressão

`prefers-reduced-motion` não é "desligar as animações". É uma segunda versão DESENHADA da mesma interação:

- Deslocamentos grandes, zooms e parallax viram **fades curtos** - o feedback continua existindo, o movimento de larga escala não.
- O tracking 1:1 durante o gesto permanece (é manipulação direta, não animação disparada) - o que muda é a soltura: spring com overshoot vira assentamento direto ou fade.
- Movimento de larga escala relativa ao viewport (transição de tela inteira, zoom de card para fullscreen, parallax de fundo) é gatilho vestibular - a variante segura é obrigatória, não opcional.
- Remover TODO o feedback no modo reduzido é falha tão grave quanto não ter o modo: o usuário que pediu menos movimento ainda precisa saber que a ação aconteceu.

Interação entregue sem essa variante está incompleta. Ponto.

---

## Teste final - os 3 movimentos

Antes de declarar pronto, manipule cada elemento tentando quebrá-lo:

1. **Soltar devagar** - assenta com naturalidade, sem overshoot desproporcional?
2. **Arremessar** - a projeção decide o destino certo e a chegada carrega a velocidade?
3. **Mudar de ideia no meio** - dá para pegar a animação em curso, inverter o gesto, cancelar até o fim?

Os três precisam parecer naturais. Um único momento em que a interface ignora o input reprova o conjunto. Reporte o resultado dos três explicitamente.

---

## Formato de saída

1. **Diagnóstico** (modo auditoria) ou **plano do gesto** (modo implementação): regras percorridas na ordem, cada achado com o quê / por quê / referência canônica / próximo movimento.
2. **Código** (quando há implementação): blocos derivados de `references/physics.md`, cada desvio de valor com razão declarada.
3. **Variante reduced-motion**: o que muda e por quê - sempre presente.
4. **Resultado dos 3 movimentos**: soltar devagar, arremessar, mudar de ideia - cada um avaliado.

Sem emoji. Sem nomes de designers. Sem pouso macio.

## Exemplo

**Entrada (Modo 1, implementar):** "Uma folha que sobe de baixo (bottom sheet) com o resumo do pedido, arrastável, para um app de delivery."

**Saída (resumo):**

- **Plano do gesto:** a folha segue o dedo 1:1 durante o arraste; ao soltar, o destino (aberta, meia altura, fechada) vem da posição somada à velocidade projetada, não só da posição.
- **Regras percorridas:**
  1. Resposta no toque: a folha reage no `pointerdown`, sem esperar o movimento.
  2. Rastreio 1:1: sem atraso nem suavização durante o arraste.
  3. Interrompível: tocar na folha durante a animação a captura e ela passa a seguir o dedo a partir da posição atual.
  4. Mola, não duração: a animação de assentamento é uma mola com amortecimento, não 300 ms fixos.
  5. Elástico nas bordas: puxar além do topo oferece resistência crescente.
- **Código:** blocos derivados de `references/physics.md`; qualquer valor diferente da referência vem com a razão declarada.
- **Variante de movimento reduzido:** a folha troca a mola por um fade curto de 150 ms e mantém o arraste 1:1.
- **Resultado dos 3 movimentos:** soltar devagar: assenta no destino mais próximo; arremessar: segue a direção do gesto; mudar de ideia no meio: captura sem salto.

## Referências

- [references/physics.md](references/physics.md)
