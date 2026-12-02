---
name: onboarding-as-storytelling
description: "Design or audit first use as a narrative (promise, first value on the shortest path, aha moment, habit) instead of a feature tour. Use for onboarding, first run, welcome flows and activation. Not for general flows (design-flow)."
license: MIT
metadata:
  version: "1.0.0"
  author: Fernanda Faria
---

# onboarding-as-storytelling

## Quando usar

- **Use quando:** Criar ou revisar onboarding, primeiro uso e ativação.
- **Não use quando:**
  - É um fluxo comum, não o primeiro uso: use [`design-flow`](../design-flow/SKILL.md)
  - O foco é persuasão e engajamento: use [`ux-psychology`](../ux-psychology/SKILL.md)
- **Entrada:** o primeiro uso atual ou o produto novo e sua promessa.
- **Saída:** narrativa de primeiro uso: promessa, primeiro valor no caminho mais curto, momento de clique e hábito.

## Limite primeiro: onboarding não compensa produto confuso

Antes de qualquer modo, pergunte: **este onboarding está entregando valor mais rápido, ou explicando uma interface que falhou?** Sinais de compensação: tour explicando a navegação, tooltips traduzindo ícones ambíguos, walkthrough ensinando onde ficam as coisas, FAQ embutida no first-run. Quando algo simples precisa de instrução, o design falhou - e mais onboarding é instrução em cima de sinalização quebrada.

Nesses casos: **recuse** desenhar ou expandir o onboarding. Nomeie o problema estrutural preciso (que tela, que sinal ausente), explique por que instrução não conserta descoberta, e aponte a simplificação estrutural primeiro - skill `workco-ui-ux`. Só depois volte ao arco.

Se a entrada for vaga ("deixa o onboarding encantador") sem produto, promessa nem fluxo descrito, peça o material: não existe arco sobre adjetivo.

---

## Modo 1 - Desenhar onboarding

**Entrada esperada:** produto, promessa central, aha moment (ou hipótese dele), o que o produto precisa da pessoa para funcionar.

Entregue, nesta ordem:

1. **A promessa em uma frase** - como o primeiro contato a reafirma. Se a promessa declarada não é entregável na primeira sessão, diga em voz alta e proponha a promessa honesta menor. Promessa quebrada na primeira sessão é pior que promessa modesta cumprida.
2. **O menor caminho até o primeiro valor** - passo a passo, cada passo com a justificativa "por que isso é indispensável antes do valor". Passo sem justificativa é cortado ou adiado para depois do aha. Dados e permissões entram **no contexto em que geram valor**, com o ganho visível no momento do pedido - nunca em lote na porta de entrada.
3. **O aha moment** - o que a pessoa vê, com o contexto dela, que prova a promessa. Se o valor real depende de dado que demora (importação, integração, acúmulo), desenhe a ponte: dado de exemplo declarado como exemplo, resultado parcial imediato, expectativa honesta de quando o valor completo chega.
4. **Empty state como primeiro capítulo** - para cada tela que nasce vazia: o que ela ensina, qual a primeira ação que convida, como mostra o que existirá ali. "Nenhum item encontrado" não é primeiro capítulo.
5. **Skip** - onde aparece, para onde leva, o que a pessoa encontra ao pular. Skip que leva a produto quebrado é skip de mentira.
6. **Hábito** - o gancho de segunda sessão ancorado no valor (o que ficou pronto, o que mudou, o que a pessoa começou), com o canal e o momento do reengajamento justificados.
7. **Métrica** - time-to-first-value e o ponto exato do funil que define ativação. Onboarding sem métrica de valor é cerimônia.

## Modo 2 - Auditar onboarding existente

**Entrada esperada:** o fluxo atual, tela a tela ou passo a passo, com o que acontece em cada um.

Percorra o arco na ordem (promessa → menor caminho → aha → hábito, mais skip e empty state) e diagnostique contra os anti-padrões: tour de features, tooltip storm, permissões/dados antes de valor, gamificação vazia (detalhe em `references/anti-patterns.md`). Cada achado carrega quatro partes - sem as quatro, é só rudeza:

- **O quê**: o problema preciso ("o pedido de notificação dispara antes da primeira ação", não "onboarding intrusivo").
- **Por quê**: o princípio violado ("permissão pedida sem valor demonstrado é pedágio na porta - a taxa de recusa vira dívida permanente").
- **Referência canônica**: produto real que resolve bem esse capítulo. Produto e padrão específico, nunca nome de pessoa.
- **Próximo movimento**: a correção concreta - qual passo cortar, para onde mover o pedido, o que o empty state passa a ensinar.

Capítulo do arco sem achado: declare "sem achados" - cobertura explícita, não silêncio. Feche com o **caminho mínimo resultante** (o fluxo reescrito em N passos, N menor que o atual ou justificado) e a sinalização estrutural: se algo do fluxo só existe para compensar interface confusa, aplique o limite e aponte `workco-ui-ux`.

---

## Régua final antes de entregar

Conte a história em uma frase: "a pessoa chega querendo X, faz Y em N passos e vê Z com os dados dela". Se a frase precisa de "aprende onde fica", "conhece as features" ou "entende a navegação" para fechar, não é narrativa - é manual, e manual é sintoma.

## Recusas

- Onboarding para compensar produto confuso → recusar, nomear a falha estrutural, apontar `workco-ui-ux` (limite acima).
- Pedido de tour de features "para mostrar tudo" → recusar o tour; uma promessa, um caminho; o resto se descobre em uso.
- Entrada sem produto, promessa nem fluxo → pedir o material.
- Pedido de mais gamificação sobre etapa sem valor real → a correção é entregar valor, não celebrar o nada.

Sem emoji. Sem nomes de designers. Sem pouso macio.

## Exemplo

**Entrada (Modo 1, desenhar onboarding):** app de lista de compras compartilhada. Promessa: "Suas compras de casa sem repetir item". Aha moment: ver um item riscado por outra pessoa em tempo real.

**Saída (resumo):**

1. **A promessa em uma frase:** "Faça a lista com quem mora com você e ninguém compra o mesmo item duas vezes."
2. **Menor caminho até o primeiro valor:** (1) criar a lista (indispensável: é o objeto); (2) convidar uma pessoa por link (indispensável: sem ela, não há o aha); (3) adicionar um item. Cortado: perfil, foto e escolha de loja favorita (adiados).
3. **O aha moment:** a pessoa convidada risca um item e ele aparece riscado na tela de quem criou, com o nome de quem riscou.
4. **Empty state como primeiro capítulo:** lista vazia mostra "Comece pelo que acabou: leite, pão, café" com um toque para adicionar cada um.
5. **Skip:** "Convidar depois" leva a uma lista funcional, com um lembrete discreto de que sem convite a lista é só sua.
6. **Hábito:** na segunda sessão, aviso "A outra pessoa terminou as compras. Faltaram 2 itens". Canal: notificação, pedida só depois do primeiro convite aceito.
7. **Métrica:** tempo até o primeiro item riscado por outra pessoa.

**Régua final:** "a pessoa chega querendo parar de comprar item repetido, convida alguém em 3 passos e vê um item riscado ao vivo."

## Referências

- [references/anti-patterns.md](references/anti-patterns.md)
- [references/method.md](references/method.md)
