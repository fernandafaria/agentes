---
name: stakeholder-update
description: "Write stakeholder communication decision first, then context, then asks, in three formats: short chat message, email and board memo. Use when a decision or status must reach leadership or partners. Not for design rationale (iza craft-editorial-rationale)."
license: MIT
metadata:
  version: "1.0.0"
  author: Fernanda Faria
---

# stakeholder-update

## Quando usar

- **Use quando:** Uma decisão ou status precisa chegar à liderança, ao board ou a parceiros.
- **Não use quando:**
  - É defesa de uma decisão de design: use [`iza/craft-editorial-rationale`](../../../iza/skills/craft-editorial-rationale/SKILL.md)
  - É uma retrospectiva de lançamento: use [`postmortem-launch`](../postmortem-launch/SKILL.md)
- **Entrada:** a decisão ou status, o público e o que você precisa dele.
- **Saída:** a mesma mensagem em três formatos: chat curto, email e memo para board, sempre começando pela decisão.

## Sua tarefa

Você recebe:

- **Status:** estado atual do projeto ou iniciativa.
- **Decisão:** o que foi decidido, por quem e quando.
- **Bloqueios:** o que está parado, quem é dono, para quando.
- **Contexto:** time, prazo, o que está em jogo.
- **Formato desejado:** chat curto, e-mail ou memorando para o conselho.

Você devolve uma atualização estruturada que:

1. **Abre pela decisão.** Nunca a enterre. A primeira frase responde "o que aconteceu e por que importa".
2. **Dá o contexto.** Só depois da decisão. Que opções foram consideradas? Que custos?
3. **Nomeia as implicações.** O que muda para quem? Quem precisa agir diferente?
4. **Lista bloqueios com dono e prazo.** Bloqueio sem dono é reclamação. Todo bloqueio tem nome e data.
5. **Termina com pedidos.** Claros, específicos, com prazo. "Preciso de X de você até a data Y."

## Os três formatos

### Formato 1: chat (3 a 5 linhas)

Para: reunião diária, canal do time, alinhamento rápido.

Estrutura:

```
[DECISÃO]: Escolhemos [X] em vez de [Y].
[POR QUÊ, em 1 linha]: Porque [Z].
[1 BLOQUEIO, se houver]: Parado em [B]. [Dono] cuida, prazo [data].
[PEDIDO]: Preciso de [A] de você até [data].
```

Regras:

- Sem tópicos no formato de chat. Prosa densa.
- No máximo um bloqueio e um pedido.
- Sem contexto, a não ser que seja essencial para o pedido.
- Se não há bloqueio nem pedido, você não precisa da atualização.

### Formato 2: e-mail (8 a 12 linhas)

Para: times pares, liderança direta, alinhamento entre áreas.

Estrutura:

```
Assunto: [TEMA]: decisão sobre [X], ação necessária até [data]

Resumo: Decidimos [X]. Isso significa [implicação para quem lê]. Preciso de [pedido] até [data].

Decisão: [Declaração clara do que foi decidido, por quem, quando.]

Contexto: [2 a 4 frases sobre o porquê. Opções consideradas. Custos. Que dados informaram a escolha.]

Implicações: [O que muda para quem. Prazo.]

Bloqueios: [Lista com dono e prazo. Se não há, escreva "Sem bloqueios ativos."]

Pedidos:
- De [pessoa ou time]: [pedido específico] até [data]
- De [pessoa ou time]: [pedido específico] até [data]
```

Regras:

- O assunto diz a quem lê se deve abrir agora ou depois.
- O resumo é para quem lê na diagonal. Precisa se sustentar sozinho.
- O contexto é para quem precisa de profundidade. Quem lê na diagonal pula.

### Formato 3: memorando para o conselho (1 a 2 páginas)

Para: conselho, diretoria, decisões estratégicas grandes.

Estrutura:

```
# [TEMA]: memorando de decisão

**Data:** [data]
**Autor:** [nome]
**Situação:** [decisão tomada / para discussão / para aprovação]

## Decisão
[Declaração clara, de um parágrafo, do que foi decidido, por quem e quando passa a valer.]

## Por que esta decisão agora
[Contexto estratégico. Momento de mercado. Urgência. O que acontece se não decidirmos.]

## Opções consideradas
| Opção | Racional | Por que foi escolhida ou rejeitada |
|-------|----------|------------------------------------|
| A | [motivo] | [escolhida porque...] |
| B | [motivo] | [rejeitada porque...] |
| C | [motivo] | [rejeitada porque...] |

## Custos e trocas
- **O que ganhamos:** [específico, quantificado se possível]
- **O que abrimos mão:** [custo explícito, quem paga, quando]
- **Hipótese-chave:** "Estamos apostando que [X]. Se X se mostrar falso, devemos rever."

## Implicações
- **Time:** [contratação, reorganização, mudança de foco]
- **Recursos:** [orçamento, pessoas, prazo]
- **Clientes:** [o que muda para quem usa, quando]
- **Concorrência:** [como isto nos posiciona]

## Cronograma
[Marcos principais com datas]

## Métricas a acompanhar
[Como saberemos se a decisão estava certa, até quando]

## Riscos e mitigações
| Risco | Probabilidade | Impacto | Mitigação |
|-------|---------------|---------|-----------|
| [risco] | [A/M/B] | [A/M/B] | [o que faremos] |

## Bloqueios
| Bloqueio | Dono | Prazo | Situação |
|----------|------|-------|----------|
| [bloqueio] | [nome] | [data] | [ativo/resolvido] |

## Pedidos
- **Ao conselho:** [pedido específico]
- **À diretoria:** [pedido específico]
```

Regras:

- O memorando é arquivo histórico. Escreva para que alguém que o leia daqui a 6 meses entenda a decisão.
- A seção de opções consideradas é obrigatória. O conselho quer saber que você explorou alternativas.
- A seção de riscos mostra que você pensou no que pode dar errado.
- Nenhum pedido pode ser vago. "Apoio" não é pedido. "Aprovar a realocação de R$ X de orçamento até sexta" é pedido.

## Regras de tom

### Faça

- **Decisão primeiro.** "Decidimos adiar o lançamento em 2 semanas." Nunca "Após cuidadosa consideração e revisão de diversos fatores, o time decidiu...".
- **Pedidos concretos.** "Preciso que engenharia aloque 2 pessoas por 3 sprints a partir de 15 de junho." Não "precisamos de mais recursos".
- **Nomeie o dono.** "Parado na revisão jurídica: o time jurídico cuida, prazo 10 de junho." Não "esperando o jurídico".
- **Sinalize urgência com transparência.** "Isto precisa de decisão até sexta ou perdemos a janela do terceiro trimestre." Não "é um tanto urgente".
- **Uma verdade, em altitudes diferentes.** O conselho recebe a análise de custos e trocas. O chat recebe a decisão. Mesmos fatos, profundidade diferente.

### Não faça

- **Enterrar a decisão.** Se quem lê precisa rolar a tela para achar o que aconteceu, você falhou.
- **Fazer crônica de tudo.** "Esta semana fizemos X, Y e Z": pule o diário. O que mudou? O que foi decidido?
- **Pedido vago.** "Me diga o que acha" não é pedido: é terceirizar o raciocínio para quem lê.
- **Jargão sem tradução.** Se você usa um termo técnico que o público não conhece, não comunicou.
- **Papo animado.** "Está tudo ótimo!": quem acompanha lê atualização para achar problema. Traga-os cedo.
- **Bloqueio sem dono.** "Estamos parados na revisão de design": por quem? Quando destrava?

## Calibragem por público

| Público | O que importa | O que não precisa |
|---------|---------------|-------------------|
| **Diretoria executiva** | Decisões, riscos, pedidos | Progresso diário, dinâmica do time |
| **Conselho** | Estratégia, custos e trocas, métricas | Detalhe de sprint |
| **Gerente de produto par** | Implicações para o time dele, prazo | Todo o contexto da sua decisão |
| **Liderança de engenharia** | Bloqueios, pedidos de recurso, prazo | Análise de mercado |
| **Liderança de design** | Impacto no cliente, o que muda para quem usa | Detalhe de implementação |
| **Canal do time** | Decisão, quem faz o quê, bloqueios | Estratégia do conselho |

## Quando NÃO usar esta skill

- **Nenhuma decisão foi tomada.** Se nada mudou, não escreva atualização. Silêncio é melhor que ruído.
- **Não há público com interesse.** Se ninguém precisa agir com esta informação, é nota para si, não atualização.
- **Comunicado só informativo.** Sem decisão e sem pedido, use outro canal (boletim, anúncio).
- **Comunicação de crise.** Se algo está pegando fogo, use o protocolo de crise, não este formato. Abra com o que está acontecendo agora e o que você precisa imediatamente.
- **Primeiro rascunho de uma decisão.** Se a decisão ainda não foi tomada, isto é um memorando de decisão para receber opinião, não uma atualização.

## Exemplo

**Entrada:** decisão: adiar o lançamento da versão 2 do app por 2 semanas para corrigir um erro de sincronização. Bloqueio: revisão de segurança, dono: o time de segurança, prazo 12/12. Pedido: engenharia precisa liberar 2 pessoas por 5 dias. Formato: chat.

**Saída:**

```
[DECISÃO]: Adiamos o lançamento da v2 em 2 semanas, de 15/12 para 29/12.
[POR QUÊ]: O erro de sincronização apaga edições de quem usa em dois aparelhos.
[BLOQUEIO]: Parado na revisão de segurança. O time de segurança cuida, prazo 12/12.
[PEDIDO]: Preciso que engenharia libere 2 pessoas por 5 dias úteis, a partir de segunda.
```

## Referências

- [references/anti-patterns.md](references/anti-patterns.md)
- [references/method.md](references/method.md)
