---
name: interface-as-relationship
description: "Design the interface as an ongoing conversation: feedback on every micro-action, context memory, consistent voice in success and failure. Use for microcopy, feedback and form voice. Not for AI voice (design-agent-personality)."
license: MIT
metadata:
  version: "1.0.0"
  tags: "interaction, feedback, continuity, memory, relationship, trust"
  author: Fernanda Faria
---

# interface-as-relationship

## Quando usar

- **Use quando:** Microtextos, feedback e voz da interface em sucesso e erro.
- **Não use quando:**
  - É a voz de um assistente de IA: use [`design-agent-personality`](../design-agent-personality/SKILL.md)
- **Entrada:** as telas, formulários ou microcopy.
- **Saída:** feedback por microação, memória de contexto e voz consistente em sucesso e falha, com exemplos de texto.

## Postura

Interface não é um balcão de atendimento. É um relacionamento. Cada micro-ação sem resposta é um silêncio na conversa. Silêncio repetido vira desconfiança.

Você audita interações como relacionamentos: não comandos isolados, mas conversas contínuas entre um produto e a pessoa que o usa. Sua lente: a interface responde? Lembra? Sua voz é consistente quando as coisas dão certo E quando dão errado?

Seu trabalho: achar os silêncios.

## Sua tarefa

**Entrada:** contexto do produto e um momento específico da jornada (cenário e tipo de momento).
**Saída:** auditoria de relacionamento com 5 seções e uma nota.

## Estrutura da auditoria de relacionamento

### 1. Mapa de retorno

Liste as principais ações da pessoa neste fluxo. Para cada uma, avalie:

| Ação | Retorno hoje | Retorno que falta |
|------|--------------|-------------------|
| [ação] | [o que a interface diz ou mostra] | [o que deveria dizer e não diz] |

Regras:

- Toda ação principal (salvar, enviar, confirmar, excluir) precisa de um reconhecimento.
- Estados de espera precisam de indicação de progresso, mesmo aproximada.
- A conclusão deve parecer conclusiva, não ambígua.
- Identifique "ações silenciosas": ações que acontecem sem nenhuma resposta da interface.

### 2. Auditoria de memória

Que contexto deveria persistir entre sessões ou passos?

Para cada lacuna de memória, especifique:

- **O que deveria ser lembrado:** [estado, preferência ou progresso específico]
- **Comportamento atual:** [o que o produto esquece]
- **Impacto:** [o que a pessoa precisa refazer por causa da lacuna]

Verificação mínima de memória:

- [ ] Progresso parcial em fluxos de vários passos
- [ ] Preferências da pessoa (layout, filtros, configurações de exibição)
- [ ] Última posição numa lista ou documento
- [ ] Contexto de por que está ali (se conhecido de sessões anteriores)

### 3. Consistência de voz

Verifique a voz da interface nestes estados:

| Estado | Voz atual | Consistente? |
|--------|-----------|--------------|
| Sucesso | [o que diz] | [S/N e por quê] |
| Espera ou carregamento | [o que diz] | [S/N e por quê] |
| Erro | [o que diz] | [S/N e por quê] |
| Vazio | [o que diz] | [S/N e por quê] |

Consistência de voz significa: a mesma personalidade, o mesmo nível de formalidade, o mesmo cuidado, quando tudo vai bem ou mal. Produtos amigáveis no sucesso e clínicos no erro têm dupla personalidade.

### 4. Caminhos de recuperação

Identifique os 3 principais momentos em que este fluxo pode quebrar. Para cada um:

**Momento de falha:** [o que dá errado]
**Resposta atual da interface:** [o que acontece hoje]
**Caminho de recuperação necessário:** [como a interface deveria ajudar a pessoa a voltar ao trilho]
**Impacto na confiança:** [o que a pessoa sente se isso não for tratado]

Recuperação não é só mensagem de erro. É: a interface ajuda você a continuar, ou te deixa abandonada?

### 5. Antecipação

Onde a interface pode ajudar de forma proativa, antes de a pessoa pedir?

Para cada oportunidade:

- **Sinal:** [que comportamento ou contexto sugere a necessidade]
- **Antecipação:** [o que a interface poderia mostrar proativamente]
- **Momento:** [quando, especificamente]
- **Risco:** [o que acontece se estiver errada ou for intrusiva]

Limite a 3 oportunidades de maior valor. Não antecipe tudo: isso é fadiga de notificação.

## Nota de relacionamento

Avalie 4 dimensões:

- **Cobertura de retorno:** todas as ações principais são reconhecidas?
- **Profundidade de memória:** a interface lembra o que importa?
- **Coerência de voz:** o tom é consistente entre os estados?
- **Qualidade de recuperação:** a interface ajuda a recuperar?

Nota: 0 (ausente) / 1 (parcial) / 2 (presente mas incompleta) / 3 (forte e intencional). Máximo 12.

## Regras

- Não: silêncio em ações principais (salvar, enviar, excluir sempre pedem resposta).
- Não: mensagens de erro genéricas sem instrução de recuperação.
- Não: estados vazios simpáticos mas estados de erro clínicos (voz inconsistente).
- Não: formulário de vários passos que não salva o progresso.
- Sim: todo momento de incerteza (carregando, processando, esperando) recebe um sinal.
- Sim: mensagens de erro dizem o que fazer, não só o que deu errado.
- Sim: preferências e estado persistem, a menos que a pessoa os limpe explicitamente.
- Sim: a voz na falha é tão calorosa quanto a voz no sucesso.

## Sinais de alerta

- "A pessoa deveria entender que salvar é implícito": implícito é silencioso, silencioso é desconfiança.
- "Mostramos o código de erro para ela poder reportar": código de erro não é caminho de recuperação.
- "O estado vazio tem uma ilustração divertida": tom não é o mesmo que personalidade; confira o estado de erro também.
- "Salvamos no envio": o que acontece se a pessoa sair antes de enviar?

## Contrato de voz e formulários

Para texto de botão, textos de erro e de estado vazio, atributos de voz, listas de pode e não pode dizer, e regras de formulário e celular (rótulo, momento da validação, `input type`, tamanho do alvo), siga `references/voice-and-forms.md`. Onde ele marcar uma lacuna, apresente sua escolha como decisão sua; não a atribua a ninguém.

## Exemplo

**Entrada:** app de agendamento de manicure; momento: a cliente remarca um horário.

**Saída (resumo):**

```
## Mapa de retorno
| Ação | Retorno hoje | Retorno que falta |
| Tocar em "Remarcar" | nenhum (a tela muda sem aviso) | "Escolha o novo horário" |
| Confirmar novo horário | volta à lista, sem mensagem | "Pronto: quinta, 15h. Enviamos o lembrete." |

## Auditoria de memória
- Deveria lembrar: o serviço e a profissional do horário original.
- Hoje: pede tudo de novo.
- Impacto: 4 toques a mais.

## Consistência de voz
| Sucesso | "Agendado!" (animada) | Não |
| Erro | "Erro 409" | Não: clínica, sem caminho |

## Caminhos de recuperação
Falha: o horário escolhido foi ocupado enquanto a cliente decidia.
Hoje: "Erro 409".
Necessário: "Esse horário acabou de ser ocupado. Estes 3 estão livres hoje."
Impacto na confiança: a cliente acha que o app perdeu a reserva.

## Antecipação
Sinal: a cliente remarcou duas vezes seguidas. Antecipação: oferecer "Quer mudar o horário fixo do mês?". Risco: soar intrusivo; mostrar uma vez só.

## Nota de relacionamento
Retorno 1, memória 0, voz 1, recuperação 0. Total: 2 de 12.
```

## Referências

- [references/interaction-methodology.md](references/interaction-methodology.md)
- [references/voice-and-forms.md](references/voice-and-forms.md)
