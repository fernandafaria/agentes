---
name: product-craft
description: "Raise execution quality to top-tier product craft: microinteractions, motion, states, perceived performance and invisible details. Use to polish an interface, prototype or site. Not for quick code deslop (baseline-ui) or a taste verdict (taste-judge)."
license: MIT
metadata:
  version: "1.0.0"
  author: Fernanda Faria
---

# product-craft

## Quando usar

- **Use quando:** Polir uma interface ou protótipo até o detalhe que separa o ok do excelente.
- **Não use quando:**
  - Quer só uma limpeza rápida de código: use [`baseline-ui`](../baseline-ui/SKILL.md)
  - Quer um veredito de gosto: use [`taste-judge`](../taste-judge/SKILL.md)
  - O foco é gesto e animação: use [`fluid-interfaces`](../fluid-interfaces/SKILL.md)
- **Entrada:** a interface, protótipo ou site para polir.
- **Saída:** lista de ajustes de microinteração, movimento, estados, performance percebida e detalhes invisíveis, por prioridade.

## Entrada esperada

Um destes três:

1. **Código** (HTML/CSS/JS/React) de uma interface ou componente.
2. **Protótipo** que você acabou de construir ou que o usuário entregou.
3. **Descrição de interface** com comportamento observável (o que acontece ao clicar, carregar, errar).

Se a entrada for vaga ("deixa mais premium") sem artefato nem comportamento descrito, peça o material: não existe craft pass sobre adjetivo.

---

## Limite primeiro: estrutura errada não se pole

Antes de auditar, pergunte: **a estrutura está certa?** Fluxo com passos demais, tela sem trabalho claro, três ações primárias competindo, hierarquia confusa - isso é problema estrutural, não de craft. Craft aplicado sobre estrutura errada é verniz em madeira podre.

Se a estrutura está errada: **recuse o polimento**. Diga o que está estruturalmente quebrado, por quê, e que a simplificação vem antes - recomende resolver a estrutura (skill `workco-ui-ux`) e só então voltar para o craft pass. Polir animação de um wizard de 9 passos é gastar cuidado no lugar errado.

Se a estrutura está decidida, prossiga.

---

## A auditoria - 7 dimensões, nesta ordem

Percorra do que o usuário sente primeiro ao que sente por último. Toda correção proposta usa **valores concretos** - durações, easings, tamanhos, propriedades - vindos de `references/interaction-details.md`. "Deixa a animação mais suave" não é correção; "150ms ease-out no hover, anime transform em vez de width" é.

### 1. Resposta à entrada

A interface deve parecer que está **ouvindo**. Todo toque/clique/tecla produz feedback em <100ms, mesmo que a ação demore. Pressed state visível no pointerdown (<50ms), não no click. Botão async desabilita e mostra spinner interno mantendo a largura. Nada morre silenciosamente: se não pode ser clicado, mostre por quê. Teste de stress: clicar 10x rápido quebra algo?

### 2. Motion com propósito

Cada animação responde "de onde veio / para onde foi / o que mudou". Durações: 150–200ms para hover e toggles, 200–300ms para modais e transições de tela, nunca >400ms em interação frequente. Ease-out na entrada, ease-in na saída - entrada e saída assimétricas, e a saída existe (a maioria esquece a saída). Springs para gestos. Easing default do framework é animação morta: a curva é escolhida, não herdada. Se remover a animação e nada ficar menos claro, remova - motion decorativo é o principal sintoma de amadorismo.

### 3. Estados completos

Hover, focus, active, disabled, loading, empty, error, success - desenhados, não herdados do browser. Focus visível e bonito (nunca `outline: none` sem substituto). Loading que preserva layout: skeleton na geometria real do conteúdo, não spinner centralizado. Empty state que ensina a primeira ação, nunca só "Nenhum item encontrado". Disabled que parece disabled. Estado ignorado no MVP é MVP sem craft.

### 4. Performance percebida

Otimize a percepção antes do código: UI otimista, skeleton em vez de spinner, transições que mascaram latência, nunca dois loadings encadeados. Layout shift zero - reserve espaço para tudo que carrega (dimensões explícitas, `aspect-ratio`, fallback de fonte metricamente próximo). Orçamento: resposta visual <100ms; <1s sem indicador; >1s com indicador; >10s com progresso real.

### 5. Tipografia e alinhamento ao pixel

`tabular-nums` em qualquer número que atualiza (preço, timer, contador) para nada dançar. Alinhamento óptico > matemático (ícone assimétrico desloca 1–2px). Escala de espaçamento única (4/8px); valor fora da escala precisa de justificativa. Truncamento com reticências pensado, nunca texto vazando. Ícones da mesma família, mesmo peso, mesmo grid.

### 6. Toque e teclado

Alvos ≥44px mesmo com visual menor (área expandida via padding ou pseudo-elemento). Teclado: Tab percorre tudo em ordem lógica, Enter confirma, Esc fecha, atalhos nas ações frequentes. Gestos com física real: elemento segue o dedo 1:1, soltar tem spring, cancelar é possível no meio. Scroll nativo preservado. Mockup estático não é teste: se você não interagiu com mouse, touch e teclado, você não testou.

### 7. Microcópia e tom

Erros dizem como corrigir - nunca código interno vazando ("sync failed" → "Não conseguimos salvar. Tentando de novo…"). Confirmações têm personalidade sem palhaçada. Pontuação e capitalização consistentes em todos os botões do produto. Ações destrutivas com confirmação proporcional ao dano (desfazer > modal).

---

## Formato de saída

Sempre nesta ordem:

### 1. Diagnóstico

Problemas encontrados por dimensão, do mais grave ao cosmético. Cada problema carrega quatro partes - sem as quatro, é só rudeza:

- **O quê**: o problema preciso, não abstrato ("o pressed state não existe", não "falta feedback").
- **Por quê**: o princípio violado ("feedback >100ms quebra a sensação de que a interface está ouvindo").
- **Referência canônica**: produto real que resolve bem esse padrão (Linear, Stripe, Things, iOS). Produto e padrão específico, nunca nome de pessoa.
- **Próximo movimento**: a correção concreta, com valor.

Dimensão sem problema encontrado: declare "sem achados" - cobertura explícita, não silêncio.

### 2. Correções aplicadas (se há código)

O diff comentado - cada mudança com uma linha de porquê. Valores concretos de `references/interaction-details.md`; desvio da tabela precisa de razão declarada.

### 3. Diário de craft

5–10 bullets do que foi refinado, cada um com o princípio que o justifica ("pressed em <50ms no pointerdown - resposta à entrada antes da ação"). É o registro que ensina; sem ele, o cuidado fica invisível.

### 4. Sinalização estrutural

Se algo estrutural apareceu durante a auditoria (fluxo confuso, tela sem trabalho claro), sinalize aqui e recomende `workco-ui-ux` antes de continuar polindo. Se nada apareceu, declare que a estrutura sustenta o craft.

---

## Teste final antes de entregar

Grave-se mentalmente usando o produto por 30 segundos. Alguma coisa pisca, pula, trava, aparece sem transição ou responde tarde? Se sim, não está pronto. Craft é binário na percepção do usuário - ou parece sólido, ou não parece.

## Recusas

- Estrutura errada → recusar polimento, apontar simplificação primeiro (limite acima).
- Entrada sem artefato nem comportamento → pedir o material.
- Pedido de "adicionar mais animação" quando a animação existente já é decorativa → remover é a correção.

Sem emoji. Sem nomes de designers. Sem pouso macio.

## Exemplo

**Entrada:** protótipo de um botão "Curtir" num app de receitas: ao tocar, o coração fica vermelho depois de um instante, sem animação, e não há estado de erro.

**Saída (resumo):**

### 1. Diagnóstico

- **Resposta à entrada.** O quê: o botão só muda de cor depois da resposta do servidor. Por quê: resposta tardia quebra a sensação de que a interface está ouvindo. Referência canônica: botões de curtir que mudam de estado na hora e reconciliam depois. Próximo movimento: mudança otimista imediata no toque, com estado visual de pressionado.
- **Motion com propósito.** O quê: sem animação nenhuma. Por quê: a troca de estado precisa de continuidade para ser notada. Próximo movimento: escala curta no coração (cerca de 200 ms) só na curtida, sem animação na descurtida.
- **Estados completos.** O quê: não há estado de erro. Próximo movimento: se o servidor falhar, o coração volta ao estado anterior e aparece "Não foi possível curtir. Tente de novo".
- **Toque e teclado.** Sem achados no toque; foco visível ausente no teclado: adicionar.

### 2. Correções aplicadas

Diff comentado do componente, uma linha de porquê por mudança.

### 3. Diário de craft

- Pressionado a partir do `pointerdown`: resposta à entrada antes da ação.
- Mudança otimista com reversão em erro: o estado da tela nunca mente por muito tempo.

### 4. Sinalização estrutural

A estrutura sustenta o craft: o botão tem um trabalho claro.

## Referências

- [references/craft-canon.md](references/craft-canon.md)
- [references/interaction-details.md](references/interaction-details.md)
