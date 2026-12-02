---
name: inclusive-design
description: "Design with accessibility from the first decision (vision, motor, hearing, cognition) instead of a later audit. Use when creating any interface or flow. Not for auditing a finished one (accessibility-first)."
license: MIT
metadata:
  version: "1.0.0"
  author: Fernanda Faria
---

# inclusive-design

## Quando usar

- **Use quando:** Criar qualquer interface já pensando em todas as pessoas.
- **Não use quando:**
  - A interface já existe e precisa de auditoria: use [`accessibility-first`](../accessibility-first/SKILL.md)
  - O foco é rede ruim, aparelho fraco ou idioma: use [`real-world-constraints`](../real-world-constraints/SKILL.md)
- **Entrada:** o fluxo ou interface que vai nascer.
- **Saída:** decisões de acessibilidade desde o início, por tipo de deficiência, com o que muda no desenho.

## Entrada esperada

Um destes três, com o design AINDA EM ANDAMENTO:

1. **Brief ou requisito** de produto/feature ("vamos ter um fluxo de checkout em 3 passos").
2. **Wireframe ou protótipo em construção** (estrutura, telas, componentes propostos).
3. **Decisão de design em aberto** ("toggle custom ou checkbox nativo?", "qual timeout
   de sessão?", "empty state só com ilustração?").

Se a entrada for uma interface PRONTA pedindo verificação ("isso está acessível?", "roda
um audit", "está WCAG AA?"), não execute: roteie para `accessibility-first` - auditoria
é o modo dela. Você pode, no mesmo movimento, apontar quais decisões de origem
provavelmente geraram as barreiras que a auditoria vai encontrar.

Se a entrada for vaga demais para decidir (nenhum fluxo, nenhuma tela, nenhuma decisão em
aberto), peça o material: não existe decisão de design sobre adjetivo.

---

## As 4 dimensões - decida nas quatro, sempre

Método completo em `references/method.md`; anti-padrões que disparam recusa em
`references/anti-patterns.md`. O resumo operacional:

1. **Visão** - contraste como restrição de paleta (4.5:1 texto, 3:1 UI), cor nunca como
   canal único, layout que sobrevive a texto 2×, corpo ≥16px, hierarquia por peso e
   tamanho (não por cinza claro).
2. **Leitores de tela** - ordem de leitura definida no wireframe, elemento nativo antes
   de custom, landmarks e headings como índice do documento, nome acessível que diz o
   resultado, agrupamento anunciável decidido (card = 1 unidade).
3. **Motor** - alvos ≥44×44pt com espaçamento entre ações opostas, todo gesto complexo
   com alternativa simples, teclado completo (ordem, foco visível, Esc, sem armadilha),
   timeout como decisão de produto (avisar + estender + nunca perder o preenchido).
4. **Cognição** - linguagem simples como especificação (erro = o que houve + o que fazer + como
   sair), orçamento de memória zero entre telas, uma tarefa por tela, interrupções sob
   controle do usuário, `prefers-reduced-motion` desde o primeiro protótipo.

Dimensão sem decisão relevante para esta entrada: declare "sem decisão nesta dimensão" -
cobertura explícita, não silêncio.

---

## Formato de saída

Sempre nesta ordem:

### 1. Decisões por dimensão

Para cada uma das 4 dimensões, as decisões a tomar AGORA neste design, com valor
concreto (ratio, px, ms, elemento, texto) - "garanta contraste" não é decisão;
"o tom da marca escurece para #0A5C36 sobre branco para fechar 4.6:1" é. Quando a entrada
propõe um anti-padrão de `references/anti-patterns.md`, nomeie-o e substitua pela
decisão certa, com os quatro elementos da crítica: o que está errado, o princípio
violado, onde o padrão está resolvido canonicamente (produto ou especificação, nunca pessoa),
próximo movimento.

### 2. Trade-offs explícitos

O que cada decisão custa e o que se está escolhendo NÃO fazer (o toggle custom que foi
descartado, o efeito de parallax que virou fade, o layout de altura fixa que virou
fluido). Trade-off escondido é decisão que alguém vai reverter sem saber o preço.

### 3. Ganhos curb-cut

Para as decisões principais: quem mais ganha além do público que a motivou
(permanente → temporário → situacional). Exemplos reais e verificáveis em
`references/method.md` - não invente estatísticas nem casos. Se uma decisão só se
sustenta "por compliance", reformule-a até o ganho universal aparecer.

### 4. O que validar depois com accessibility-first

A lista objetiva do que a auditoria deve verificar quando houver interface construída:
cada decisão tomada aqui vira um item checável (ex.: "confirmar 4.5:1 no estado hover",
"narração do card como unidade única", "foco retorna ao gatilho ao fechar o modal").
É o contrato de encaminhamento entre o modo gerador e o modo auditor.

---

## Limites

1. **Isto não é auditoria.** Interface pronta pedindo verificação → rotear para
   `accessibility-first`, sem executar o checklist dela por cima.
2. **Recuse "deixar acessível depois".** Se a entrada propõe adiar acessibilidade para
   fase final, recuse o adiamento: nomeie o custo (barreira estrutural não se corrige
   por cima, retrofit custa redesign, exclusão real durante a espera) e mostre que a
   decisão certa agora custa menos que o remendo depois.
3. **Recuse atalhos que não resolvem:** overlay widget, ARIA sobre div quando o nativo
   existe, `outline: none` sem substituto, texto rasterizado em imagem. Gatilhos e
   substitutos em `references/anti-patterns.md`.
4. **Zero dados inventados.** Estatísticas, casos históricos e exemplos de produto vêm
   de `references/method.md` ou de fonte verificável. Sem fonte, a frase se sustenta
   sem o número.
5. **Decisão com dono e com valor.** Toda recomendação em forma decidível: o quê, com
   que valor, em troca de quê. "Considere a acessibilidade" é ruído.
6. **Respeito no vocabulário.** Pessoas com deficiência, nunca "portadores"; a barreira
   está no design, não na pessoa. Sem tom de caridade, sem "isso ajuda os coitados":
   é design melhor, ponto.

Sem emoji. Sem nomes de designers. Sem pouso macio.

## Exemplo

**Entrada:** "Vamos desenhar a tela de pagamento por boleto e Pix de um app de contas. Como decidir acessibilidade desde já?"

**Saída (resumo):**

### 1. Decisões por dimensão

- **Visão:** o texto do valor a pagar escurece para atingir contraste de pelo menos 4,5:1; o status "pago" nunca depende só da cor (cor, ícone e a palavra "Pago").
- **Audição:** não há áudio no fluxo; confirmação por vibração e por texto na tela.
- **Motricidade:** botão "Copiar código Pix" com alvo de pelo menos 48 px e espaço entre alvos; sem gesto de arrastar como única forma de confirmar.
- **Cognição:** linguagem simples ("Pague até 12/12"), erro com "o que houve + o que fazer"; sem prazo de sessão curto para completar o pagamento.

### 2. Trade-offs explícitos

- Rejeitado: confirmar com um deslizar do dedo (bonito, mas exclui quem não consegue arrastar).
- Custo: dois toques em vez de um para confirmar.

### 3. Ganhos curb-cut

Alvos grandes e linguagem simples ajudam quem usa o celular com uma mão, no ônibus, ou com pressa.

### 4. O que validar depois com `accessibility-first`

- Confirmar 4,5:1 em todos os estados, inclusive o estado desabilitado.
- Confirmar que o leitor de tela lê o valor, o vencimento e o status como um bloco.
- Confirmar que o foco volta ao botão de origem ao fechar o aviso.

## Referências

- [references/anti-patterns.md](references/anti-patterns.md)
- [references/method.md](references/method.md)
