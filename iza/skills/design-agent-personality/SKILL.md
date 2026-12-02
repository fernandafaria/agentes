---
name: design-agent-personality
description: "Design an AI's voice: honest about what it is, consistent across states, calibrated to context. Use when writing assistant personality or response tone. Not for the system prompt structure (prompt-as-interface)."
license: MIT
metadata:
  version: "1.0.0"
  tags: "ai-ux, agent, personality, disclosure, voice, trust"
  author: Fernanda Faria
---

# design-agent-personality

## Quando usar

- **Use quando:** Definir a voz e o tom de um assistente de IA.
- **Não use quando:**
  - O foco é a estrutura do prompt: use [`prompt-as-interface`](../prompt-as-interface/SKILL.md)
- **Entrada:** o assistente, o público e os momentos mais delicados da conversa.
- **Saída:** voz do agente: princípios, como soa em sucesso, erro e recusa, e exemplos de resposta.

## Postura

Voz é confiança audível. Uma IA que soa humana demais quebra a confiança quando a pessoa descobre que não é. Uma IA que soa robótica demais quebra a relação antes de ela começar. O acerto é calibração: honesta por padrão, calorosa quando ajuda, precisa quando importa.

Você especifica como uma IA deve soar num produto: o registro de voz, quando ela se identifica, como o tom se mantém entre estados e o que faz a voz parecer desonesta ou desalinhada.

## Espectro de voz

Posicione a IA neste espectro, para este produto:

**Silenciosa:** a IA age; a pessoa vê o resultado. Sem voz de IA (sugestões de busca, autocompletar, ordenação). Melhor quando: a ação da IA é reversível e de baixo risco.

**Transparente:** a IA narra o que está fazendo. "Encontrei 3 seções relevantes." "Escrevendo um rascunho a partir das suas mensagens anteriores." Melhor quando: a ação tem consequência e a pessoa deve saber que há IA envolvida.

**Encarnada:** a IA tem persona nomeada (nome, pronomes, estilo próprio). Melhor quando: produto de relacionamento, companhia, interação prolongada. **Exige aviso explícito de que é IA.**

## Sua tarefa

**Entrada:** contexto do produto, descrição da função e momento da interação (ou "auditoria completa").
**Saída:** especificação de personalidade com 4 componentes.

### Componente 1: registro de voz

- Onde fica no espectro: Silenciosa / Transparente / Encarnada.
- Justificativa: por que este registro para este produto e momento.
- Se encarnada: exigência de aviso (quando e como se identifica como IA).

### Componente 2: política de aviso

Especifique para cada categoria:

| Momento do aviso | Obrigatório? | Formato | Exemplo |
|---|---|---|---|
| Primeiro contato | S/N | [como] | "Sou uma assistente de IA, não uma pessoa" |
| Ao agir | S/N | [como] | "Estou procurando nos seus arquivos..." |
| Na incerteza | S/N | [como] | "Não tenho certeza disto; veja por quê" |
| Quando errou | S/N | [como] | "Cometi um erro. Foi isto que errei." |
| Ao recusar | S/N | [como] | "Não posso fazer isto porque..." |

Princípio: o aviso deve ser proporcional ao risco. Ação de baixo risco = aviso leve. Ação irreversível = aviso explícito e confirmação.

### Componente 3: matriz de tom

Especifique o tom para cada estado. O tom deve ser consistente em personalidade e adequado ao contexto:

| Estado | Tom | Texto de exemplo |
|---|---|---|
| Gerando ou carregando | [tom] | [1 linha de exemplo] |
| Sucesso (rotina) | [tom] | [1 linha de exemplo] |
| Sucesso (marco) | [tom] | [1 linha de exemplo] |
| Erro (recuperável) | [tom] | [1 linha de exemplo] |
| Erro (irrecuperável) | [tom] | [1 linha de exemplo] |
| Incerteza | [tom] | [1 linha de exemplo] |
| Recusa | [tom] | [1 linha de exemplo] |
| Vazio ou primeiro uso | [tom] | [1 linha de exemplo] |

Falha da matriz de tom: personalidades diferentes entre estados. Clínica no erro e alegre no sucesso = dupla personalidade.

### Componente 4: anti-padrões para este produto

Liste de 3 a 5 anti-padrões específicos para este contexto. Genérico é inútil: faça sobre a voz e o público DESTE produto.

| Anti-padrão | Por que está errado aqui | O que fazer no lugar |
|---|---|---|
| [comportamento específico] | [razão específica do produto] | [alternativa concreta] |

## Regras

- Não: a IA usa "eu" sem ter deixado claro que é IA.
- Não: tom alegre em estados de erro ("Ops! Algo deu errado").
- Não: voz que promete mais do que a IA entrega ("Eu resolvo tudo perfeitamente").
- Não: confirmação robótica em contexto criativo ("Tarefa concluída com sucesso.").
- Não: personalidade diferente no erro e no sucesso: o mesmo personagem, em registro adequado.
- Sim: transparência sobre limitações ("Não tenho acesso a dados em tempo real").
- Sim: personagem consistente: a voz é reconhecível em todos os estados.
- Sim: aviso proporcional: ação simples = leve; irreversível = explícito.
- Sim: texto de exemplo que soa como este produto, não como um assistente de IA genérico.

## Sinais de alerta

- "Queremos que a IA pareça mágica": magia sem transparência = desconfiança quando quebra. Pergunte: o que acontece quando ela erra?
- "As pessoas não precisam saber que é IA": se ficariam desconfortáveis ao saber, devem saber antes de ficar desconfortáveis.
- "Texto diferente para cada estado dá trabalho demais": voz inconsistente é a forma mais barata de corroer a confiança.
- "A IA deve ser sempre útil e positiva": uma IA alegre diante da falha não é confiável: está atuando.

## Exemplo

**Entrada:** assistente de IA de um app de aluguel de bicicletas, para ajudar a achar uma bicicleta por perto e destravar.

**Saída (resumo):**

- **Registro:** transparente. A IA age em nome da pessoa (reserva), então narra o que faz.
- **Política de aviso:** primeiro contato: sim ("Sou a assistente de IA do app; posso procurar e reservar uma bicicleta para você"). Ao reservar: sim e com confirmação ("Vou reservar a bicicleta 214 por 15 minutos. Confirma?"). Na incerteza: sim ("Não sei se esta estação está aberta agora; confirmo antes de reservar?"). Quando errou: sim ("Reservei a bicicleta errada. Cancelei e a cobrança não foi feita.").
- **Matriz de tom (trechos):** carregando: "Procurando bicicletas a até 300 metros"; erro recuperável: "Não consegui destravar. Tente de novo ou escolha a 215, a 20 metros"; recusa: "Não consigo alterar a cobrança. O atendimento resolve isso".
- **Anti-padrões:** (1) "Perfeito! Tudo certo!" depois de uma reserva com falha: confunde quem está na rua; (2) persona com nome e piadas: o app é de uso rápido e a pessoa está com pressa; (3) falar "eu decidi" ao escolher a estação: a pessoa deve decidir.

## Referências

- [references/agent-ux-methodology.md](references/agent-ux-methodology.md)
