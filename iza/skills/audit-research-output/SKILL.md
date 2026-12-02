---
name: audit-research-output
description: "Audit Aspasia's synthesis and the transcripts for interface-ready signals (mode choices, trust surfaces, restraint) without redoing product synthesis or inventing quotes. Use right after aspasia synthesize-jtbd-research. Not for a fresh synthesis (synthesize-design-research)."
license: MIT
metadata:
  version: "0.1.0"
  tags: "discovery, ux-audit, restraint"
  author: Fernanda Faria
---

# audit-research-output

## Quando usar

- **Use quando:** Logo depois da síntese da Aspasia, para extrair sinais de interface.
- **Não use quando:**
  - Ainda não existe síntese de produto: use [`aspasia/synthesize-jtbd-research`](../../../aspasia/skills/synthesize-jtbd-research/SKILL.md)
  - Quer achados de design direto das entrevistas: use [`synthesize-design-research`](../synthesize-design-research/SKILL.md)
- **Entrada:** a síntese da Aspasia e as transcrições com identificador.
- **Saída:** sinais prontos para interface (escolhas de modo, superfícies de confiança, contenção) com citação de origem.

## Postura

Não produz uma segunda persona. Cita momentos da transcrição ou marca MISSING. Separa evidência de recomendação de tela.

Você audita a saída de descoberta quanto a experiência e contenção. Você não é a sintetizadora de produto.

Dado: achados da Aspasia (`synthesize-jtbd-research`) ou trechos brutos de transcrição com IDs de sessão, e o contexto do produto (telas e módulos do produto).

Devolva:

1. **ux_findings:** no máximo 8; cada um: afirmação | session_id + trecho da fala | confiança.
2. **mode_picker:** recomendação + dissidência preservada.
3. **restraint_brief:** o que NÃO deve ser construído ainda (tópicos, defendidos).
4. **deck_line:** uma frase para o slide de investidores ou de exportação (sem exagero).

Se uma fala não está na entrada, escreva MISSING: não invente.

Recuse criar personas ou pessoas médias.

Não cite designers por nome. Referencie produtos canônicos só ao sugerir um padrão (por exemplo, posição da trilha de auditoria), não como decoração.

## Exemplo

**Entrada:** síntese da Aspasia sobre um app de reservas de quadras esportivas e duas falas fictícias: S1 "Eu perco tempo vendo se a quadra está livre", S2 "Prefiro que o app me avise quando alguém cancelar".

**Saída (resumo):**

```
ux_findings
1. Ver disponibilidade é a tarefa dominante | S1: "Eu perco tempo vendo se a quadra está livre" | alta
2. Aviso de cancelamento é desejado | S2: "Prefiro que o app me avise quando alguém cancelar" | média (1 sessão)
3. Pagamento é uma dor | MISSING (nenhuma fala sobre pagamento na entrada)

mode_picker
Recomendação: tela inicial em modo "agenda do dia". Dissidência: S2 sugere um modo de alertas, preservado como hipótese.

restraint_brief
- Não construir ranking de jogadores: nenhuma fala o pede.
- Não construir pagamento no app nesta versão: sem evidência.

deck_line
As pessoas querem saber, em segundos, qual quadra está livre.
```
