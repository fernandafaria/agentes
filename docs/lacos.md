# Laços: as seis peças de cada agente

Este documento usa o mapa de laços de agente do Aakash Gupta (Product Growth), do texto "How to Run Agentic Product Management" (https://news.aakashg.com/p/loops-pms). Para ele, um laço de agente tem seis peças. Aqui está onde a Aspasia e a Iza já têm cada peça, o que falta e como completar.

## As seis peças

| Peça | O que é | Onde está na Aspasia e na Iza | O que falta |
|---|---|---|---|
| Gatilho | O que dispara o laço: horário ou evento | Pedido da pessoa. Algumas skills sugerem uma data de revisão (`prioritize-with-rigor`, `postmortem-launch`) | Nada agenda sozinho. O pacote é texto: o gatilho vem da ferramenta onde ele roda (uma rotina agendada, por exemplo) ou de você |
| Skill | O arquivo de instruções | 75 skills, os arquivos de agente e a `orquestrar-com-iza` | Nada |
| Quem faz | O agente que produz | Aspasia (`brief-produto`) e Iza (`proposta-design`) | Nada |
| Quem confere | Um segundo agente revisa | `critico-de-lente` (2 ou 3 lentes, sem ver uma à outra) e `juiz` | Só no ciclo orquestrado, e os arquivos de subagente existem só para Claude Code. Em modo de um agente só, quem fez também confere. O veredito agora diz se a checagem foi independente |
| Portão | Passa ou falha, sem talvez | SEGUIR, ITERAR ou PARAR; máximo 2 voltas; depois decide a pessoa | Regra escrita de passa e falha. Skills soltas têm meio-termo (NEEDS_REFINEMENT, WORK_TO_DO, MIXED). Agora o `juiz` aplica PASSA ou FALHA |
| Memória | O que fica de uma execução para a outra | Contratos que "ficam salvos", sem lugar nem formato | Arquivo `estado/registro-decisoes.md` no projeto, com revisão marcada e resultado depois |

## Receitas de laço

Cada receita diz quem dispara, quem faz, quem confere, o que é passa ou falha e onde fica a memória.

### 1. Resumo semanal de sinais (feedback e pesquisa)

- **Gatilho:** toda segunda cedo, ou quando entrar um lote de entrevistas novas.
- **Skill:** `synthesize-jtbd-research` (Aspasia) e `audit-research-output` (Iza).
- **Quem faz:** Aspasia.
- **Quem confere:** o `juiz` numa conversa separada, com a lente `Cobrador de Substância`.
- **Portão:** PASSA se todo tema tem trilha até a fala original e o resumo diz o que o material não permite afirmar. FALHA se algum tema não tem trilha: volta uma vez.
- **Memória:** `estado/sinais.md` com o resumo anterior, para dizer só o que mudou.

### 2. Ordenar o backlog e conferir com a estratégia

- **Gatilho:** início de cada ciclo, ou quando entra iniciativa nova.
- **Skill:** `prioritize-with-rigor`.
- **Quem faz:** Aspasia ordena.
- **Quem confere:** um segundo agente lê o documento de estratégia que você colou e a ordem, e responde item por item se move o objetivo do período.
- **Portão:** PASSA se nenhum item que não move o objetivo ficou acima de um que move. FALHA: a Aspasia reordena uma vez e o conferente lê de novo.
- **Memória:** a ordem e os cortes entram no registro, com "revisar em".

### 3. Da ideia à interface (o ciclo que já existe)

- **Gatilho:** pedido da pessoa para uma feature.
- **Skill:** `orquestrar-com-iza`.
- **Quem faz:** Aspasia (brief) e Iza (proposta).
- **Quem confere:** 2 ou 3 `critico-de-lente` e o `juiz`.
- **Portão:** PASSA (SEGUIR) ou FALHA (ITERAR ou PARAR), no máximo 2 voltas. Depois, a decisão é da pessoa. Quem decide nunca é um laço.
- **Memória:** uma entrada `registro-decisao` por ciclo.

### 4. Qualidade antes de publicar uma tela

- **Gatilho:** evento. A tela ou o protótipo mudou.
- **Skill:** `taste-judge` e `judge-decoration` (Iza).
- **Quem faz:** Iza.
- **Quem confere:** outra conversa roda `taste-judge` sem ver o raciocínio da Iza.
- **Portão:** PASSA se `judge-decoration` der CLEAR e não sobrar corte de gravidade alta. Senão, FALHA e volta para a Iza.
- **Memória:** entrada no registro com o que foi cortado.

### 5. Revisão de resultado depois do lançamento

- **Gatilho:** a data de "revisar em" da entrada (as skills sugerem cerca de duas semanas depois do lançamento).
- **Skill:** `postmortem-launch` e `measure-pmf`.
- **Quem faz:** Aspasia.
- **Quem confere:** a lente `Apostadora Calibrada`, que separa decisão boa de sorte.
- **Portão:** PASSA se a hipótese mais arriscada foi confirmada ou derrubada com dado, e não com opinião. FALHA: o resultado fica "sem leitura" e a entrada pede o dado que falta.
- **Memória:** o campo "resultado" da mesma entrada. Ele vira ponto de partida do próximo brief.

## O que este pacote não faz

- Não roda sozinho nem de madrugada. Quem agenda é a ferramenta onde você usa, ou você.
- Não avisa sozinho quando uma especificação muda. A Iza só avisa se a versão do brief mudou e ela foi chamada de novo.
- As lentes são arquétipos que criticam, não clientes simulados. Elas não substituem falar com gente de verdade.
- `design-evals` desenha a suíte de avaliação de uma feature com IA. Rodar essa suíte toda noite depende do seu CI.
- Quem aprova merge e quem decide o que fazer é sempre uma pessoa.
