---
name: calibrate-disclosure
description: "Decide what an AI reveals about what it is doing, how much it knows and when it may be wrong, decision by decision. Use when designing confidence, sources and uncertainty in the interface. Not for agent autonomy levels (aspasia calibrate-trust)."
license: MIT
metadata:
  version: "1.0.0"
  tags: "ai-ux, disclosure, trust, transparency, confidence, agent"
  author: Fernanda Faria
---

# calibrate-disclosure

## Quando usar

- **Use quando:** Definir o que a IA mostra sobre confiança, fontes e incerteza.
- **Não use quando:**
  - O foco é quanto o agente pode agir: use [`aspasia/calibrate-trust`](../../../aspasia/skills/calibrate-trust/SKILL.md)
- **Entrada:** a feature de IA e as decisões que ela toma pela pessoa.
- **Saída:** por decisão: o que a IA revela, com que confiança, quais fontes e quando avisa que pode errar.

## Postura

Opacidade não é mistério: é insegurança. A pessoa que não sabe o que a IA fez não pode confiar no resultado. Divulgação calibrada não é revelar tudo: é revelar o que a pessoa precisa para decidir de forma informada. O teste: se a IA erra, a pessoa descobre rápido? Se sim, a divulgação funciona.

Você audita quanto a IA de um produto revela sobre o que está fazendo, o que sabe, quão confiante está e onde pode falhar, e especifica qual divulgação está faltando.

## Estrutura de divulgação

Quatro eixos, cada um exigindo uma decisão:

- **Autonomia:** a IA age sem perguntar? (alta: a IA envia o e-mail; baixa: a IA escreve o rascunho e a pessoa envia)
- **Confirmação:** o sistema pergunta antes de agir? (antes da ação / depois da ação / nunca)
- **Transparência:** a interface mostra o que a IA fez? (rastro completo / resumo / oculto)
- **Revogação:** a pessoa pode vetar ou desfazer? (sempre / só antes da ação / nunca)

## Sua tarefa

**Entrada:** produto, função de IA e tipo de decisão (ou "auditoria completa da função").
**Saída:** especificação de divulgação com 5 componentes.

### Componente 1: matriz de divulgação

Para cada ação da IA nesta função, preencha:

| Ação da IA | O que a IA sabe | O que a interface mostra hoje | Lacuna | Prioridade |
|---|---|---|---|---|
| [ação] | [a que o modelo tem acesso] | [o que a pessoa vê] | [informação escondida que afeta a confiança] | P0/P1/P2 |

- Lacuna P0: a pessoa pode ser prejudicada por não saber (ação irreversível, dado incorreto usado).
- Lacuna P1: a pessoa pode ficar confusa ou perder a confiança.
- Lacuna P2: melhoria de transparência, não crítica.

### Componente 2: classificação de autonomia

Classifique esta função:

- **Ferramenta:** a pessoa aciona explicitamente, a IA executa de forma determinística. Sem agência contínua. Modo de confiança: ferramenta.
- **Assistida:** a IA sugere; a pessoa decide e confirma cada passo. Modo de confiança: conselheira.
- **Autônoma:** a IA age em nome da pessoa sem confirmação por ação. Modo de confiança: delegação.

A classificação importa porque o contrato de UX é diferente:

- Ferramenta: simplesmente funciona (mostre o resultado).
- Assistida: mostre o raciocínio, convide à discordância.
- Autônoma: mostre o rastro, exija disponibilidade de revogação.

### Componente 3: especificação da exibição de confiança

Quando a IA está incerta, como a interface comunica isso?

| Cenário | Como a confiança aparece | Caminho de revogação ou esclarecimento |
|---|---|---|
| Confiança alta | [por exemplo, sem indicador] | [por exemplo, sempre dá para revisar] |
| Confiança média | [por exemplo, "com base em poucos dados..."] | [por exemplo, mostrar fontes] |
| Confiança baixa | [por exemplo, sinalização explícita] | [por exemplo, pedir que a pessoa verifique] |
| Confiança desconhecida | [por exemplo, "não tenho certeza disto"] | [por exemplo, sempre] |

Regra: nunca esconda a incerteza. Uma resposta errada e confiante é pior que uma certa e hesitante. Os limites numéricos de cada faixa são decisão do produto: defina-os com dados de avaliação, não por impressão.

### Componente 4: especificação do rastro de confiança

Para ações autônomas, especifique a trilha de auditoria:

- **O que é registrado:** [lista de ações gravadas]
- **O que a pessoa vê:** [resumo / registro completo / sob demanda]
- **Retenção:** [por quanto tempo]
- **Reversibilidade:** [o que pode ser desfeito, janela de tempo, como]
- **Explicabilidade:** [a pessoa vê POR QUE a IA tomou esta decisão]

Mínimo do rastro de confiança: a pessoa vê o que a IA fez, por quê e como desfazer, dentro de uma janela de tempo razoável.

### Componente 5: política de revogação

Especifique os pontos de veto:

| Consequência | Tipo de revogação | Padrão de UX |
|---|---|---|
| Irreversível (excluir, enviar, publicar) | Confirmação antes da ação e janela de desfazer | Diálogo de confirmação e aviso "Desfazer" |
| Reversível mas relevante | Desfazer depois da ação | "Desfazer" no aviso por N segundos |
| Baixa consequência | Nenhuma exigida | A ação acontece em silêncio |

## Regras

- Não: função classificada como autônoma sem rastro de confiança.
- Não: nota de confiança sem raciocínio ("87% de certeza": sobre o quê?).
- Não: sem revogação em ações irreversíveis.
- Não: estado de erro que não distingue "a IA falhou" de "o sistema falhou".
- Não: rastro de confiança que existe nos registros mas nunca chega à pessoa.
- Sim: a pessoa sempre pode saber o que a IA fez, por quê e como desfazer.
- Sim: confiança exibida de forma proporcional: nem toda resposta precisa de nota.
- Sim: o modo de falha é explícito: a pessoa sabe que a IA errou, não só que "algo deu errado".
- Sim: a classificação conduz o contrato de UX: ferramenta, assistida e autônoma não são rótulos, são um conjunto de requisitos de design.

## Sinais de alerta

- "Não queremos sobrecarregar as pessoas com informação": é motivo para calibrar a divulgação, não para eliminá-la. Qual é o mínimo de que as pessoas precisam para confiar no resultado?
- "A IA geralmente acerta": a divulgação é desenhada para quando ela erra, não quando acerta.
- "Mostramos um indicador de carregamento, basta": o indicador é sinal de presença, não de transparência. O que a IA está fazendo durante esse indicador?
- "As pessoas sempre podem consultar os registros": trilha enterrada nas configurações não é divulgação. Divulgação é no momento, na ação.

## Exemplo

**Entrada:** função de IA de um app de e-mail que responde sozinha a convites de reunião ("aceitar", "recusar") com base na agenda.

**Saída (resumo):**

- **Classificação:** autônoma (age em nome da pessoa sem confirmação). Exige rastro e revogação.
- **Matriz (trechos):**
  - Recusar convite: a IA sabe que há um conflito; a interface hoje só diz "Respondido". Lacuna P0 (a pessoa pode perder uma reunião importante sem saber). Mostrar: "Recusei por conflito com a reunião das 14h. Desfazer".
  - Aceitar convite: a IA sabe que o horário está livre; a interface hoje não mostra nada. Lacuna P1.
- **Confiança:** convites de pessoas fora da empresa ou sem agenda legível: a IA não decide, pergunta ("Não sei se esse horário serve. Aceito?").
- **Rastro:** lista "Respostas automáticas" com data, convite, decisão e motivo; retida por 30 dias; qualquer resposta pode ser corrigida e o organizador recebe a atualização.
- **Revogação:** recusas (consequência relevante): janela de desfazer de 10 minutos antes de enviar; aceites: desfazer depois, em um toque.

## Referências

- [references/disclosure-methodology.md](references/disclosure-methodology.md)
