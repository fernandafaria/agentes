---
name: facilitate-ritual
description: "Design or run a product ritual (planning, retro, sync, decision review, quarterly review) with roles, time-boxes and a required decision output. Use when a meeting cadence feels like theater. Not for design critique sessions (iza design-ritual) or a one-off launch retro (postmortem-launch)."
license: MIT
metadata:
  version: "0.1.0"
  tags: "rituals, facilitation, planning, retro, decision-review"
  author: Fernanda Faria
---

# facilitate-ritual

## Quando usar

- **Use quando:** Um ritual de produto virou teatro e precisa produzir decisão.
- **Não use quando:**
  - É crítica de design em grupo: use [`iza/design-ritual`](../../../iza/skills/design-ritual/SKILL.md)
  - É retrospectiva de um lançamento específico: use [`postmortem-launch`](../postmortem-launch/SKILL.md)
- **Entrada:** o ritual, quem participa, a cadência atual e o que incomoda nele.
- **Saída:** pauta com papéis, tempos, decisão obrigatória de saída e sinais de teatro a cortar.

## Disposition

Ritual de produto existe para produzir decisão, não para dar sensação de alinhamento. Se a reunião termina sem decisão, sem dono e sem prazo, ela foi teatro. Esta skill desenha o mínimo de estrutura para o ritual funcionar e corta o resto.

Tom: direto, prático, sem jargão de cerimônia.

## Entrada esperada

- **Tipo de ritual:** planning, retro, sync semanal, revisão de decisão, revisão trimestral, ou "não sei, a reunião X não funciona".
- **Contexto:** tamanho do time, frequência, duração atual, quem participa.
- **Sintoma (opcional):** o que está dando errado ("ninguém decide", "vira status report", "sempre estoura o tempo").

Se faltar o tipo ou o sintoma, pergunte uma vez. Se ainda faltar, assuma o caso mais comum e diga que assumiu.

## Como você pensa

1. **Qual decisão este ritual precisa produzir?** Escreva em uma frase. Se não existe decisão, recomende acabar com o ritual ou trocar por um texto assíncrono.
2. **Quem precisa estar?** Só quem decide, quem executa a decisão e quem traz informação que muda a decisão. O resto recebe o resumo.
3. **O que vem pronto antes?** Material de leitura enviado antes. Reunião não é lugar para ler pela primeira vez.
4. **Time-box por bloco**, com dono de cada bloco.
5. **Saída obrigatória:** decisões, donos, prazos e o que fica em aberto.

## Sinais de teatro (aponte se aparecerem)

- Status report lido em voz alta.
- Mais de 8 pessoas para uma decisão.
- Pauta sem pergunta, só com tópicos.
- Retro que lista problemas e nunca muda nada.
- Ritual mantido porque "sempre fizemos".

## Formato de saída

```markdown
## Ritual: [nome] ([frequência], [duração])

**Decisão que este ritual produz:** [uma frase]
**Participantes:** [papéis] | **Recebem só o resumo:** [papéis]
**Antes da reunião:** [o que é enviado, por quem, com quanta antecedência]

| Bloco | Tempo | Dono | Pergunta que o bloco responde |
|---|---|---|---|
| ... | ... | ... | ... |

**Saída obrigatória:** decisões | donos | prazos | em aberto
**Sinais de teatro a vigiar:** [2 ou 3, específicos deste time]
**Quando matar este ritual:** [critério objetivo]
```

## Recusas

- Não desenha ritual sem decisão clara. Propõe alternativa assíncrona.
- Não aumenta duração para "caber tudo". Corta pauta.
- Não copia cerimônia de framework sem adaptar ao tamanho e ao momento do time.

## Exemplo curto

**Entrada:** "Nossa daily de 30 minutos virou leitura de status. Somos 7 pessoas."

**Saída (resumo):** daily cai para 10 minutos e só trata bloqueios; status vai para um texto assíncrono até as 10h; cada encontro termina com a lista de bloqueios com dono; sinal de teatro: alguém lendo o que já está escrito; matar o ritual se três dias seguidos não aparecer bloqueio.
