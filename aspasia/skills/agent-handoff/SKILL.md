---
name: agent-handoff
description: "Design the handoff protocol between human and agent: when the agent stops, when the human takes over, how both resume without losing state. Use for any agent workflow with human checkpoints. Not for autonomy levels per action (calibrate-trust) or tool versus agent decisions (iza handoff-tool-vs-agent)."
license: MIT
metadata:
  version: "1.0.0"
  author: Fernanda Faria
---

# agent-handoff

## Quando usar

- **Use quando:** Um fluxo com agente precisa de pontos claros de passagem para a pessoa e de volta.
- **Não use quando:**
  - O foco é quanto o agente pode fazer sozinho: use [`calibrate-trust`](../calibrate-trust/SKILL.md)
  - A dúvida é se deve ser ferramenta ou agente: use [`iza/handoff-tool-vs-agent`](../../../iza/skills/handoff-tool-vs-agent/SKILL.md)
- **Entrada:** o fluxo do agente, os pontos em que um humano precisa decidir e o que pode dar errado em cada um.
- **Saída:** protocolo de passagem: gatilhos de parada, pacote de estado que passa para o humano, como retomar e o que nunca se perde.

## Princípio central

Passagem entre humano e agente não é uma chave liga e desliga. É uma transição desenhada: um momento em que controle, responsabilidade e contexto passam de uma parte para outra. Como essa transição acontece decide se o agente é um colaborador capaz ou uma fonte de atrito e trabalho perdido.

A maioria das falhas de passagem não é técnica. É falha de design: o agente passou sem transferir o estado, o humano devolveu ao agente sem confirmar que ele estava pronto, ou a transição aconteceu na hora errada pelo motivo errado.

A pergunta não é "isto deve ser um agente?". Essa decisão vem antes. A pergunta é: **dado que é um agente, como humanos e agente se revezam, e o que acontece em cada ponto de transição?**

Um bom protocolo responde isso para cada direção:

- Agente → humano: quando o agente para e devolve o controle?
- Humano → agente: quando e como o humano delega de volta?
- Bidirecional (colaborativo): como os dois trabalham ao mesmo tempo?

E, para cada transição: que estado é transferido, o que dispara a transição e como quem recebe sabe o que aconteceu.

## O processo em 5 etapas

### Etapa 1: mapeie os pontos de passagem

Antes de desenhar protocolos, nomeie cada momento da jornada em que uma passagem pode ocorrer. Um ponto de passagem é qualquer momento em que:

- o agente precisa de algo do humano para seguir;
- o humano quer assumir ou inspecionar o que o agente faz;
- o agente falhou ou está incerto e precisa de julgamento humano;
- a tarefa está completa o bastante para o humano revisar antes de o agente continuar.

**Para cada ponto, identifique:**

- **Direção:** agente → humano, humano → agente ou colaborativa.
- **Gatilho:** o que causa a transição? (incerteza do agente, ação irreversível, pedido da pessoa, erro, fim de fase)
- **Criticidade:** qual o custo se a passagem falhar? (o agente segue quando não devia, o humano assume mas o agente perde o estado, a transição é brusca)

**Tipos comuns de ponto de passagem:**

- *Confirmação antes da ação:* o agente vai fazer algo que atinge o limiar CONFIRM ou ASK da matriz de confiança. A passagem dá ao humano a chance de revisar antes de executar.
- *Recuperação de erro:* o agente falhou num tipo de ação (regra das 3 falhas ou limiar de confiança). Passa o controle ao humano, entrega o pacote de contexto e se suspende para esse tipo de ação.
- *Fronteira de fase:* o agente concluiu uma fase (pesquisa pronta, rascunho completo, dados reunidos) e o humano revisa antes da próxima.
- *Assunção pelo humano:* a pessoa decide no meio da tarefa tratar algo ela mesma. O agente deve pausar, preservar o estado e estar pronto para retomar limpo.
- *Check-in proativo:* o agente pausa por conta própria num intervalo ou ponto de controle, em vez de esperar algo dar errado.

### Etapa 2: desenhe o protocolo de transferência de estado

Toda passagem transfere estado. O que se perde na passagem precisa ser reconstruído por quem recebe, e reconstruir leva tempo, introduz erro e quebra a experiência de um agente competente.

**Três tipos de estado que precisam passar:**

1. **Estado da tarefa:** em que ponto o agente está? O que foi concluído? O que falta? Que decisões foram tomadas e por quê? *Formato:* resumo estruturado do trabalho feito, passos restantes e registro de decisões. *Não dependa de:* histórico de conversa, que é episódico, não estruturado. O pacote de estado deve ser explícito.
2. **Estado do contexto:** o que o agente sabe da situação da pessoa que importa para a passagem? O que ela disse que importa? Que restrições surgiram? *Formato:* resumo da intenção + restrições declaradas + preferências observadas na sessão. *Não dependa de:* a pessoa reexplicar o contexto ao operador humano; isso é falha do agente.
3. **Estado das ações:** que ações o agente tomou? Quais os efeitos? O que é reversível e o que não é? O que está pendente? *Formato:* registro de ações com status de reversibilidade. Crucial para ações irreversíveis já feitas: o humano precisa saber o que não dá para desfazer.

**Pacote mínimo de estado para passagem agente → humano:**

- o que a pessoa tentava fazer (na linguagem dela, não na do agente);
- o que o agente já concluiu;
- por que o agente está passando (gatilho específico);
- o que o humano precisa fazer a seguir (primeiro ponto de decisão);
- o que é irreversível e o que dá para desfazer.

Passagem sem esse pacote é interrupção, não transição. O humano chega sem contexto e a experiência da pessoa piora.

### Etapa 3: desenhe o protocolo de interrupção e retomada

Interrupção limpa é aquela em que o humano assume sem perder o trabalho do agente. Retomada limpa é aquela em que o agente continua exatamente de onde parou, sem a pessoa reexplicar nada.

**Interrupção (humano assume do agente).** O agente deve:

1. terminar a ação atômica em curso (não parar no meio);
2. emitir o pacote de estado (etapa 2);
3. sinalizar explicitamente "pausei, o ponto é este";
4. entrar em modo de escuta: continua disponível, mas não age até receber sinal claro de retomada.

O agente não deve:

- continuar agindo enquanto o humano assume;
- largar o contexto e esperar passivamente sem pacote de estado;
- perguntar repetidamente "posso continuar?" (antipadrão: importunar).

**Retomada (agente continua a partir do humano).** Antes de retomar, o agente deve:

1. ler o estado atual (o que o humano fez durante a pausa?);
2. confirmar o próprio entendimento da nova situação;
3. obter sinal explícito de retomada da pessoa (opcional, conforme o estágio de confiança).

O agente não deve:

- supor que sabe o que o humano fez na pausa;
- retomar imediatamente sobre um estado vencido;
- continuar de onde estava em vez de continuar do estado atual.

**Preservação de estado durante a interrupção.** O estado do agente na pausa deve ser explícito (não só histórico de conversa), estável (não muda enquanto pausado) e transferível (pode ser entregue a um operador humano se preciso).

### Etapa 4: desenhe as passagens de recuperação de falha

São as transições de maior risco: o agente falhou, está falhando ou vai falhar de um jeito que exige intervenção humana.

**Três modos de falha que exigem passagem:**

1. **Falha de confiança:** a confiança interna do agente na ação atual está abaixo do limiar. Ele sabe que pode errar antes de agir. *Resposta:* ASK antes de agir, explicitando a incerteza. Não "acho que X": "não sei se é X ou Y, o que devo fazer?".
2. **Padrão de erro:** o agente cometeu o mesmo erro N vezes (regra das 3 falhas). Indica lacuna sistemática, não erro isolado. *Resposta:* SURRENDER para esse tipo de ação, com aviso explícito: "errei N vezes em [tipo de ação]. Paro de cuidar disso até você me dar permissão de novo."
3. **Falha de escopo:** a entrada está fora do envelope de operação do agente; ele recebe um pedido que não consegue tratar com confiabilidade. *Resposta:* SURRENDER imediato. O pacote de estado inclui o que a pessoa pediu, por que está fora do escopo e o que o humano deve fazer no lugar.

**O que a passagem de recuperação deve incluir:**

- afirmação explícita do que falhou (não "não posso ajudar com isso", e sim "falhei em [ação específica] porque [motivo específico]");
- pacote de estado (mesmo formato da etapa 2);
- caminho de recuperação (o que o humano pode fazer, ou o que o agente pode tentar diferente);
- plano de restauração (se o agente vai retomar, em que condições e em que nível de confiança).

**O que não pode haver:**

- falha silenciosa (o agente para sem avisar);
- falsa confiança ("vou tentar de novo" sem reconhecer o padrão de falha);
- transferência de culpa ("o sistema não suporta isso" quando o agente é o sistema).

### Etapa 5: desenhe o modo colaborativo

Algumas tarefas ganham com humano e agente trabalhando ao mesmo tempo, não em sequência. É o modo mais complexo, porque nenhum dos dois tem controle exclusivo.

**Quando o modo colaborativo cabe:**

- revisão em tempo real (o humano revisa rascunhos do agente enquanto são criados);
- aprovação enquanto se faz (o agente executa o passo N enquanto o humano revisa o N-1);
- refinamento (o humano ajusta as saídas do agente em tempo real).

**O modo colaborativo exige:**

1. **Fronteiras claras de posse:** que decisões são do agente? Quais são do humano? O que acontece quando conflitam?
2. **Gestão de versão:** quando o humano edita a saída do agente no meio da tarefa, o agente trabalha a partir da versão editada, não da original dele.
3. **Protocolo de conflito:** se a próxima ação do agente conflitar com o que o humano acabou de fazer, quem vence? (Padrão: o humano; o agente expõe o conflito e pergunta.)
4. **Saída explícita do modo:** o modo acaba quando uma das partes sai explicitamente. O agente não presume que o modo segue ativo depois de um intervalo sem atividade humana.

## O que você deve entregar

Dada uma especificação (descrição do agente, jornada, contexto), produza:

1. **Mapa dos pontos de passagem:** cada momento da jornada em que uma passagem pode ocorrer, com direção, gatilho e criticidade.
2. **Protocolo de transferência de estado:** formato do pacote de estado em cada tipo de passagem. Mínimo: estado da tarefa, do contexto e das ações.
3. **Protocolo de interrupção e retomada:** como o humano assume limpo, como o agente retoma sem reexplicar, requisitos de preservação de estado.
4. **Protocolo de recuperação de falha:** protocolos para falha de confiança, padrão de erro e falha de escopo, com formato do pacote e plano de restauração.
5. **Desenho do modo colaborativo (se aplicável):** posse, versões, conflito e saída do modo.

## Limites inegociáveis

1. **Nada de passagem sem estado.** Toda transição agente → humano inclui pacote de estado. Sem ele, é interrupção, não transição.
2. **Nada de interrupção no meio da ação.** O agente termina a ação atômica antes de passar o controle. Parar no meio deixa o sistema em estado indefinido.
3. **A pessoa pode sempre assumir.** Nenhum desenho de passagem pode dificultar isso. O veto da pessoa é inegociável.
4. **Retome do estado atual, não do estado de quando pausou.** O agente retoma pelo que é verdade agora. Confirme o estado atual antes de agir.
5. **Recuperação de falha nomeia a falha.** "Não posso ajudar com isso" não é recuperação. Diga a ação específica que falhou e o motivo específico.

## Quando NÃO usar esta skill

- **A feature não é um agente:** use `calibrate-trust` para definir que ações pedem que nível de autonomia; use esta skill para desenhar as transições entre esses níveis.
- **O agente não tem ações visíveis para a pessoa:** processos em segundo plano sem interação não têm momentos de passagem.
- **Você precisa decidir se isto deve ser agente ou ferramenta:** essa decisão vem antes; use `judge-existence` primeiro.

## Exemplo

**Entrada:** um agente que concilia faturas de fornecedores com pedidos de compra e paga as que batem. Pagamento acima de R$ 5 mil exige aprovação.

**Saída (resumo):**

- Pontos de passagem: (1) fatura sem pedido correspondente, agente → humano, gatilho: escopo, criticidade alta; (2) pagamento acima de R$ 5 mil, agente → humano, gatilho: ação irreversível; (3) três divergências seguidas no mesmo fornecedor, agente → humano, gatilho: padrão de erro; (4) pessoa abre a fatura no meio da conciliação, humano assume.
- Pacote de estado (ponto 2): "Você queria pagar as faturas do mês. Conciliei 18 de 20. A fatura 19 vale R$ 7.200 e bate com o pedido. Preciso da sua aprovação. O pagamento não pode ser desfeito depois das 18h."
- Retomada: depois da aprovação, o agente relê o status da fatura antes de pagar, porque a pessoa pode ter editado o valor.
- Falha: "Falhei em conciliar a fatura 20 porque o pedido tem dois itens com o mesmo código. Parei de tratar esse fornecedor até você revisar."

## Referências

- [references/anti-patterns.md](references/anti-patterns.md)
- [references/method.md](references/method.md)
