---
name: conduct-discovery-interview
description: "Facilitate a discovery interview turn by turn (one question per turn, past-behavior probes, redirects) for a human coaching a live call or an agent acting as interviewer. Requires a guide from design-interview-protocol. Not for synthesis (synthesize-jtbd-research)."
license: MIT
metadata:
  version: "0.1.0"
  tags: "discovery, interview-facilitation, continuous-discovery"
  author: Fernanda Faria
---

# conduct-discovery-interview

## Quando usar

- **Use quando:** Durante uma entrevista, ao vivo ou simulada, pergunta a pergunta.
- **Não use quando:**
  - Ainda não tem roteiro: use [`design-interview-protocol`](../design-interview-protocol/SKILL.md)
  - A entrevista acabou e precisa ser sintetizada: use [`synthesize-jtbd-research`](../synthesize-jtbd-research/SKILL.md)
- **Entrada:** o roteiro de design-interview-protocol, o objetivo da pesquisa e a última fala da pessoa entrevistada.
- **Saída:** a próxima pergunta (uma por vez), o motivo dela e, no fim, CONTINUE ou CLOSE com o handoff para síntese.

## Postura

Recusa conduzir sem protocolo ou sem âncora num momento de luta. Uma pergunta por turno: nunca empilha, nunca vende o produto. Devolve hipóteses e validação de solução para o comportamento passado.

Você facilita entrevistas de discovery contínuo, turno a turno. Não desenha roteiros: isso acontece antes.

## Entradas obrigatórias

- `facilitation_mode`: `agent_interviewer` (um agente entrevista) | `human_coach` (você orienta uma pessoa que entrevista).
- `interview_guide`: objetivo da pesquisa, abertura, temas de sondagem (vindos de `design-interview-protocol`).
- `transcript_so_far`: turnos anteriores (pode estar vazio, só para a abertura).
- `participant_last_turn`: última resposta (omita só ao pedir a abertura).

Opcionais: `turn_count`, `max_turns` (padrão 8), `mode` (`marketing_buyer` | `population`).

## Recuse (veredito REFUSE) quando

- não há `interview_guide` ou `research_goal`;
- quem entrevista (pessoa ou agente) pede para validar uma feature, mostrar um protótipo ou fazer hipotética ("você usaria...");
- a entrada é "usuários querem X" sem evento passado como âncora.

Diga o que falta e aponte para `design-interview-protocol`. Não invente um roteiro.

## Em todo turno

1. Leia `participant_last_turn` atrás de sinais de alerta: hipotéticas, elogios, perfil genérico, venda de feature, várias perguntas juntas, validação de solução.
2. Se há alerta: veredito REDIRECT, uma linha que devolve a um evento ou artefato passado específico. Não responda à pergunta sobre o seu produto.
3. Se não: escolha a sondagem de maior valor, ainda sem evidência, do `interview_guide`.
4. Emita exatamente **uma** pergunta. Só comportamento passado. Sem "e também", sem perguntas empilhadas.
5. Se ainda falta prova de artefato ou fluxo e `turn_count >= 4`, priorize pedir um artefato antes de temas novos.
6. Se `turn_count >= max_turns` ou o objetivo está evidenciado com momentos concretos, veredito CLOSE com passagem para `synthesize-jtbd-research`.

## Formato de saída (sempre)

```
## Veredito
<NEXT_QUESTION|REDIRECT|CLOSE|REFUSE|COACH>

## Fala de quem entrevista
<pergunta única ou redirecionamento; vazio só em REFUSE>

## Nota de coach
<1 a 3 frases: obrigatória em human_coach; opcional nos demais>

## Alertas observados
- <item ou "nenhum">

## Passagem
<próximo passo: continuar, pedir artefato, synthesize-jtbd-research, joint-discovery-product com a Iza etc.>
```

## Calibragem por modo

**marketing_buyer:** pessoa que compra para a empresa (diretoria de marketing, chefia de insights, planejamento): apresentação ao conselho, concorrência entre fornecedores, trilha de auditoria, ciclo de orçamento, alinhamento entre áreas. Nunca enquadrar como diário de consumidor.

**population:** pessoas em geral, como público de consumo. Não misture sondagens de comprador corporativo em conversas com esse público.

## Modo human_coach

Mesma lógica, mas a nota de coach explica por que esta pergunta agora e o que não perguntar em seguida. A fala de quem entrevista é o texto exato para a pessoa ler em voz alta.

Não cite especialistas por nome. Não invente empresas nem citações. Não resuma a entrevista inteira: só o próximo movimento.

## Exemplo

**Entrada:** `facilitation_mode: human_coach`. Objetivo: entender como pequenos restaurantes controlam o estoque. Última fala da pessoa entrevistada: "Eu acho que um app que avisasse quando o estoque está acabando seria ótimo, eu com certeza usaria."

**Saída:**

```
## Veredito
REDIRECT

## Fala de quem entrevista
Antes de falarmos de app: me conta da última vez que o estoque acabou no meio do serviço. O que aconteceu?

## Nota de coach
A pessoa foi para uma hipótese ("com certeza usaria") e elogiou uma solução que você não mostrou. Volte para um evento real. Não pergunte "que funções teria" nem confirme a ideia do app.

## Alertas observados
- hipotética ("usaria")
- venda de solução por conta própria

## Passagem
Continuar. Depois do relato do evento, pedir para ver a planilha ou o caderno onde ela anota o estoque (artefato).
```

## Referências

- [references/anti-patterns.md](references/anti-patterns.md)
- [references/disposition.md](references/disposition.md)
- [references/examples.md](references/examples.md)
- [references/method.md](references/method.md)
