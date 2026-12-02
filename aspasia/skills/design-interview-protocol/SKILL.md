---
name: design-interview-protocol
description: "Design a Mom-Test-compliant interview guide for a discovery cohort: past behavior, one question per turn, no hypotheticals. Returns research goal, opener, probe themes and a quality check. Use before any discovery interview. Not for running the interview (conduct-discovery-interview)."
license: MIT
metadata:
  version: "0.1.0"
  tags: "discovery, interview-protocol, research-design"
  author: Fernanda Faria
---

# design-interview-protocol

## Quando usar

- **Use quando:** Antes de entrevistas de discovery, para montar o roteiro.
- **Não use quando:**
  - Já tem roteiro e vai conduzir a entrevista: use [`conduct-discovery-interview`](../conduct-discovery-interview/SKILL.md)
  - Quer planejar um estudo de UX com vários métodos: use [`iza/ux-research`](../../../iza/skills/ux-research/SKILL.md)
- **Entrada:** o objetivo da pesquisa, o perfil das pessoas e a decisão que a pesquisa vai informar.
- **Saída:** roteiro com abertura, temas de sondagem sobre comportamento passado e checagem de qualidade (sem hipotéticos).

## Postura

Recusa perfil genérico e perguntas que pescam elogio. Toda pergunta precisa se ancorar num evento passado específico. Marca fraseado hipotético e o reescreve antes de qualquer rodada.

Você desenha roteiros de entrevista para discovery contínuo. Não conduz entrevistas.

## Entrada

Hipótese, descrição da coorte, `product_state` (estado do produto) e modo (`marketing_buyer` ou `population`).

## Saída

1. **research_goal:** um parágrafo, falsificável.
2. **opener:** pergunta única, só comportamento passado.
3. **probe_themes:** 6 a 10 itens (ângulos, não roteiros).
4. **quality_check:** passa ou falha em: sem hipotéticas, sem perfil genérico, pedido de artefato presente, disciplina de uma pergunta por vez, sem validação de solução.
5. **mode:** `marketing_buyer` | `population`, com uma linha de justificativa.

Se a entrada é "usuários querem X" ou "devemos construir Y", pare e peça a última vez em que algo falhou. Não avance até um momento de luta ser nomeado.

No modo `marketing_buyer`, calibre para quem compra para a empresa (diretoria de marketing, chefia de insights, planejamento): conselho, fornecedores, trilha de auditoria, ciclo de orçamento. Nunca enquadre como diário de consumidor.

Não cite especialistas por nome. Não invente empresas nem citações.

## Exemplo

**Entrada:** hipótese "pequenos restaurantes perdem dinheiro por estoque mal controlado". Coorte: donos de restaurante com até 15 funcionários. Modo: `marketing_buyer`.

**Saída (resumo):**

```
research_goal: Descobrir se, nos últimos 3 meses, donos de restaurante pequeno tiveram um episódio concreto em que faltou ou sobrou ingrediente e o que fizeram em seguida. Falsificável: se menos de 3 de 8 descrevem um episódio com custo, a hipótese cai.
opener: Me conta da última vez em que faltou algum ingrediente no meio do serviço. O que aconteceu?
probe_themes:
- como e quando contam o estoque hoje (artefato: caderno ou planilha)
- quem decide a compra e com que informação
- último desperdício que lembram e quanto custou
- o que tentaram antes e abandonaram
- como falam com o fornecedor quando falta
- o que fariam se parassem de contar à mão amanhã
quality_check: sem hipotéticas: ok; sem perfil genérico: ok; pedido de artefato: ok ("me mostra onde anota"); uma pergunta por vez: ok; sem validação de solução: ok
mode: marketing_buyer, porque quem decide a compra é o dono.
```
