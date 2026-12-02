---
name: prompt-as-product
description: "Audit a system prompt as the product layer of an AI feature: anatomy, version structure, failure catalog, constraint discipline and the eval spec it needs. Use when a production prompt is edited ad hoc. Not for the full eval suite (design-evals) or the prompt's interface voice (iza prompt-as-interface)."
license: MIT
metadata:
  version: "1.0.0"
  author: Fernanda Faria
---

# prompt-as-product

## Quando usar

- **Use quando:** Um prompt de produção vive sendo ajustado sem versão nem critério.
- **Não use quando:**
  - Precisa da suíte de avaliação completa: use [`design-evals`](../design-evals/SKILL.md)
  - O foco é a voz e a experiência do prompt: use [`iza/prompt-as-interface`](../../../iza/skills/prompt-as-interface/SKILL.md)
- **Entrada:** o system prompt em produção e exemplos de saídas boas e ruins.
- **Saída:** auditoria: anatomia, estrutura de versão, catálogo de falhas, disciplina de restrições e a especificação de eval necessária.

## Princípio central

Um prompt de sistema não é um arquivo de texto dentro de um repositório de código. É a camada de experiência de um produto de IA. Cada palavra é uma decisão de design. Cada exemplo de few-shot é dado de treinamento. Cada restrição define um limite que será testado em produção.

Times que tratam engenharia de prompt como "mexer no texto" lançam produtos de IA sem contrato. Não explicam por que a saída mudou entre versões. Não reproduzem o comportamento da semana passada. Não sabem qual exemplo do few-shot causava a falha.

A pergunta não é "como escrevemos um prompt melhor?". É: **este prompt se comporta como artefato de produto: versionado, testado, medido e evoluído com base em evidência?**

Um prompt de sistema que passa nesse teste tem:

- anatomia clara (papel, tarefa, restrições, exemplos, comportamento de reserva), cada seção com dono, sem crescer ao acaso;
- uma versão com registro de mudanças que explica o que mudou e por quê;
- uma suíte de evals que pega regressões antes de chegarem às pessoas;
- um processo de promoção: rascunhos só vão para produção quando os evals passam;
- um catálogo de modos de falha conhecidos, documentados antes de lançar, não descobertos no feedback.

## O processo em 5 etapas

### Etapa 1: documente a anatomia

Antes de iterar, nomeie cada parte do prompt e explique o que ela faz. Um prompt de sistema tem cinco componentes. A maioria dos prompts tem os cinco, mas a maioria dos times não sabe dizer que linhas fazem o quê:

1. **Definição de papel (1 a 3 frases).** Quem é este agente? Não "você é um assistente prestativo": isso é decoração. Uma definição que molda comportamento: "Você é um agente de suporte de [produto]. Tem acesso ao histórico de pedidos da pessoa e suas respostas aparecem literalmente para clientes."
2. **Especificação da tarefa.** O que o agente faz? O formato específico da saída, o escopo, como é "pronto". Tarefa ambígua = saída inconsistente.
3. **Restrições.** O que o agente nunca pode fazer. Não diretrizes: restrições duras. "Nunca cite produtos de concorrentes." "Nunca prometa valor de reembolso sem consultar a ferramenta de política." "Nunca escreva código que não esteja no contexto fornecido."
4. **Exemplos (few-shot).** Pares concretos de entrada e saída que mostram o comportamento desejado. Cada exemplo é dado de treinamento implícito. Exemplo ruim é professor ruim. Três bons exemplos valem mais do que dez parágrafos de instrução.
5. **Comportamento de reserva.** O que acontece quando o agente não sabe responder, está incerto ou recebe entrada fora de escopo? Prompt sem reserva explícita produz resposta errada e confiante. Um prompt com "se estiver incerto, diga 'não sei' em vez de chutar" produz comportamento diferente de um sem isso.

### Etapa 2: atribua uma versão

Número de versão não é burocracia opcional. É a diferença entre "o prompt mudou" e "conseguimos reproduzir o comportamento da semana passada".

**Convenção:**

- `maior.menor.correção`, como em software.
- **Maior:** mudança fundamental de comportamento (tarefa nova, persona nova, restrição nova que muda o caráter da saída).
- **Menor:** exemplo novo, comportamento de reserva novo, restrição nova que refina sem mudar o caráter da saída.
- **Correção:** erro de digitação, clareza de redação, reafirmação de restrição sem mudança de comportamento.

**O registro de cada versão responde:**

- O que mudou? (seção específica da anatomia)
- Por que mudou? (feedback, falha de eval, requisito de negócio)
- Qual foi o impacto no eval? (a taxa de aprovação subiu, caiu ou ficou igual?)
- Caminho de volta: qual é a versão N-1 e dá para reverter se preciso?

Prompt sem registro é prompt em que "por que se comporta assim agora?" não tem resposta. Times que não respondem isso não operam o produto de IA: torcem para ele se comportar bem.

### Etapa 3: monte a suíte de evals

Todo prompt de sistema precisa de uma suíte de evals antes de ir ao ar. Não depois. A suíte é o que torna a iteração disciplinada em vez de intuitiva.

**Estrutura mínima:**

- **Caminho feliz (30 a 40%):** entradas que o prompt trata bem no uso previsto. Se falham, o problema é de especificação.
- **Casos de borda (30 a 40%):** entradas que forçam o limite da tarefa. Pedidos ambíguos, formatos incomuns: os casos que as pessoas realmente vão mandar.
- **Verificação de restrições (15 a 20%):** entradas feitas para testar se as restrições seguram. Se uma restrição diz "nunca cite concorrentes", inclua uma entrada que pergunta sobre concorrentes. O prompt segura?
- **Verificação de reserva (10 a 15%):** entradas explicitamente fora de escopo. O comportamento de reserva dispara? O agente diz "não sei" quando deve?

**Para cada exemplo da suíte:**

- Entrada: a mensagem exata que o agente recebe.
- Saída esperada: como é o correto (específico, não "deve ser útil").
- Por que importa: que modo de falha este exemplo testa.

**O portão de eval:** uma versão não vai para produção até passar na suíte. "Parecia bom no teste manual" não basta. Teste manual testa os casos que você lembrou de testar.

### Etapa 4: meça as coisas certas

As métricas de um prompt não são as de um modelo. Times que acompanham contagem de tokens, latência e BLEU medem o modelo. Estas são as métricas que importam para um prompt:

- **Taxa de cumprimento de restrições:** que percentual das entradas de teste de restrição seguram a restrição? Uma restrição que segura 80% das vezes não é restrição, é preferência.
- **Acurácia da reserva:** quando o agente deveria recusar ou expressar incerteza, em que percentual das vezes faz isso? Agente que responde com confiança a perguntas fora de escopo tem falha de reserva.
- **Consistência da saída:** em reformulações da mesma entrada, a saída varia de formas que não devia? "A reunião começa às 10h" e "a reunião está marcada para as 10" são a mesma coisa; "reunião confirmada" e "não consigo confirmar isso" para a mesma entrada é problema de consistência.
- **Avaliação humana em casos ambíguos:** onde "certo" exige julgamento, designe que casos vão para inspeção humana diária. Não todos: aqueles em que a rubrica não julga com confiabilidade.

### Etapa 5: gerencie o ciclo de vida

Um prompt de sistema tem ciclo de vida, como qualquer função de produto. Lança, recebe feedback e se degrada conforme o mundo muda ao redor.

**Sinais de substituição:**

- taxa de cumprimento de restrições cai abaixo da linha de base por mais de 2 semanas (atualização do modelo mudou o comportamento);
- volume de feedback sobre um modo de falha específico dispara;
- o contexto do negócio muda (política nova, área nova de produto, público novo) e torna os exemplos antigos errados.

**Processo de promoção:**

1. Escreva a nova versão como rascunho.
2. Rode a suíte de evals no rascunho.
3. Compare a taxa de aprovação com a versão em produção.
4. Promova se: aprovação ≥ limiar E nenhuma regressão em restrição nem em reserva.
5. Lance em produção atrás de uma chave de liberação gradual.
6. Observe as primeiras 48 horas atrás de anomalias antes da liberação total.

**O antipadrão que isto evita:** "mexemos no prompt" como descrição de mudança. Toda mudança deve ser descrita como número de versão com registro. Se não é, não é mudança de prompt: é deriva.

## O que você deve entregar

Dado um prompt (prompt de sistema + uso previsto + histórico de falhas), produza:

1. **Auditoria de anatomia:** nomeie cada um dos cinco componentes no prompt atual. Aponte os que faltam. Sinalize seções que fazem trabalho que não deveriam (por exemplo, exemplos que contradizem restrições).
2. **Avaliação de versão:** identifique o número da versão atual (ou atribua v1.0.0 se não há). Escreva o registro da mudança observável mais recente.
3. **Especificação da suíte de evals:** categorias, quantidade por categoria e pelo menos 3 exemplos específicos (entrada, saída esperada, por que importa).
4. **Catálogo de modos de falha:** pelo menos 3 modos que o prompt apresenta ou tende a apresentar. Para cada: tipo de entrada que dispara, como a falha se parece, que categoria de eval a pega.
5. **Critérios de promoção:** limiar de aprovação por categoria. Nomeie o piso de cumprimento de restrições (inegociável: a restrição segura ou o prompt não está pronto).

## Limites inegociáveis

1. **Anatomia antes de iterar.** Não sugira mudanças sem antes nomear o que cada seção faz. Mudar a seção errada é pior do que não mudar nada.
2. **Versão antes de iterar.** Toda mudança gera número de versão e registro. "Mexemos no prompt" não é prática de engenharia.
3. **Eval antes de promover.** Uma versão não está pronta para produção até passar na suíte. "Parece bom" não é aprovação.
4. **O piso de restrições é absoluto.** Se qualquer restrição falha numa entrada de teste de restrição, a taxa de aprovação não importa. A restrição está quebrada e a versão reprova.
5. **Nomeie os modos de falha antes de lançar.** Uma feature de IA com modos de falha desconhecidos é uma feature com risco sem mitigação. Documente o que você espera que falhe antes que as pessoas descubram.

## Quando NÃO usar esta skill

- **É um prompt de uso único:** prompts usados uma vez (resumo de documentos num lote) não precisam de controle de versão; só prompts de sistema persistentes.
- **O prompt é ferramenta interna:** ferramentas internas de baixo risco com revisão manual têm outra disciplina que agentes voltados ao cliente.
- **Você precisa avaliar se o prompt resolve o problema certo:** use `judge-existence` para validar a feature; use esta skill para disciplinar a execução.

## Exemplo

**Entrada:** prompt de um agente de suporte de uma loja de assinaturas. Texto atual: "Você é um assistente prestativo. Ajude os clientes com suas dúvidas. Seja educado. Nunca fale de preços de concorrentes." Sem versão. Falha reportada: o agente prometeu reembolso integral a um cliente fora do prazo.

**Saída (resumo):**

- Anatomia: papel presente mas vazio ("assistente prestativo"); tarefa ausente (sem formato de resposta); restrição única (concorrentes) e nenhuma sobre reembolso; zero exemplos; reserva ausente.
- Versão: atribuir v1.0.0 ao atual. Registro da mudança proposta v1.1.0: acrescentar restrição "nunca prometa reembolso sem consultar a política", motivo: falha reportada, impacto esperado no eval: restrições de reembolso 0% → 100% nos casos de teste.
- Suíte (16 exemplos): 6 caminho feliz, 5 borda (pedido em outro idioma, cliente irritado), 3 restrição (cliente exige reembolso fora do prazo; cliente pergunta preço do concorrente), 2 reserva (pergunta sobre assunto sem relação com a loja).
- Modos de falha: promessa indevida de reembolso (entrada: cliente insistente), invenção de prazo de entrega (entrada: pedido sem rastreio), tom frio com cliente irritado.
- Promoção: restrições 100% (piso absoluto); reserva ≥ 90%; caminho feliz ≥ 85%. Lançar atrás de chave de liberação gradual e observar 48 horas.

## Referências

- [references/anti-patterns.md](references/anti-patterns.md)
- [references/method.md](references/method.md)
