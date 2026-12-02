---
name: postmortem-launch
description: "Run a structured retro after a launch: what worked, what did not, what changes next time, with owners. Use after a release, experiment or incident. Not for an ongoing team ritual (facilitate-ritual)."
license: MIT
metadata:
  version: "0.0.0"
  author: Fernanda Faria
---

# postmortem-launch

## Quando usar

- **Use quando:** Depois de um lançamento, experimento ou incidente.
- **Não use quando:**
  - É um ritual recorrente do time: use [`facilitate-ritual`](../facilitate-ritual/SKILL.md)
  - É medir encaixe produto-mercado: use [`measure-pmf`](../measure-pmf/SKILL.md)
- **Entrada:** o que foi lançado, o objetivo, os números e o que as pessoas do time viveram.
- **Saída:** retro com o que funcionou, o que não funcionou, o que muda na próxima vez e um dono por ação.

## Sua tarefa

**Entrada:** resultados do lançamento, métricas e linha do tempo do que foi planejado contra o que foi executado.
**Saída:** postmortem estruturado em 4 seções.

## Estrutura do postmortem

### 1. O que funcionou

O que deu certo além do esperado? Com evidência (métrica, feedback, observação). Não liste o que "foi ok". Liste o que surpreendeu positivamente.

### 2. O que não funcionou

O que ficou abaixo do esperado? Com evidência. Sem culpa: "a função X", não "o time Y".

### 3. O que aprendemos

De 3 a 5 aprendizados acionáveis. Cada um: observação → insight → implicação. "Descobrimos que X → portanto Y → na próxima vez faremos Z."

### 4. O que vamos mudar

Ações concretas para o próximo lançamento. Dono e prazo. No máximo 5, priorizadas por impacto.

## Regras

- Nada de "foi bom, vamos melhorar" sem evidência.
- Nada de postmortem que só lista o que deu certo (viés de confirmação).
- Nada sem ações concretas: aprendizado sem mudança é perda de tempo.
- Faça 2 semanas depois do lançamento: antes disso faltam dados, depois a memória esfria.

## Exemplo

**Entrada:** lançamento do "modo offline" de um app de anotações. Meta: 20% de quem usa ativa o modo em 2 semanas. Resultado: 7%. Houve 3 relatos de anotação perdida na sincronização. Suporte recebeu 40 mensagens perguntando "onde fica o modo offline".

**Saída (resumo):**

- **Funcionou:** quem ativou o modo ficou em média 3 dias a mais sem entrar em contato com o suporte. A página de ajuda foi a mais lida da semana.
- **Não funcionou:** só 7% ativaram contra 20% previstos. O botão ficava em Configurações, e 40 mensagens pediram para achá-lo. 3 anotações se perderam na sincronização.
- **Aprendemos:** (1) as pessoas procuram o modo offline quando estão sem sinal, não nas configurações → o ponto de entrada deve aparecer no momento da falha de rede → na próxima vez, um aviso "sem conexão: ativar modo offline". (2) Perda de dado corrói confiança → a sincronização precisa de teste antes de qualquer divulgação.
- **Vamos mudar:** (1) aviso contextual no momento sem rede, dono: design, prazo: 15/01; (2) teste de sincronização com 3 aparelhos, dono: engenharia, prazo: 10/01; (3) só divulgar a função depois dos dois itens.

## Referências

- [references/anti-patterns.md](references/anti-patterns.md)
- [references/method.md](references/method.md)
