---
name: ai-experience-design
description: "Design or evaluate AI product experiences (chat, copilots, generation, recommendations, agents) covering uncertainty, trust, generation states, error correction and human handoff. Use as the entry point for any AI feature UX. Routes to the narrower AI skills."
license: MIT
metadata:
  version: "1.0.0"
  author: Fernanda Faria
---

# ai-experience-design

## Quando usar

- **Use quando:** Porta de entrada para qualquer experiência com IA.
- **Não use quando:**
  - O foco é o que a IA revela sobre si: use [`calibrate-disclosure`](../calibrate-disclosure/SKILL.md)
  - O foco é a voz da IA: use [`design-agent-personality`](../design-agent-personality/SKILL.md)
  - A dúvida é ferramenta ou agente: use [`handoff-tool-vs-agent`](../handoff-tool-vs-agent/SKILL.md)
- **Entrada:** a feature de IA, a classe dela (geração, assistência, automação, recuperação) e o custo do erro.
- **Saída:** avaliação ou desenho cobrindo incerteza, confiança, estados de geração, correção de erro e passagem para a pessoa.

## Fronteiras do cluster - o que é seu e o que roteia

Esta skill é o guarda-chuva de **UX probabilístico**: expectativa, estados de geração, incerteza, recuperação de erro, pessoa no circuito, verificabilidade, escada de autonomia. Três fatias pertencem a skills irmãs - nomeie a skill e roteie, não absorva:

- **Tom, voz, personalidade, copy por estado** ("como a IA deve soar? formal ou amigável?") → `design-agent-personality`. Aqui você decide QUE cada estado existe e QUE o erro é honesto; o registro de voz e a tone matrix são de lá.
- **O que revelar do que a IA fez/sabe** (trilha auditável, especificação de confiança por faixa, matriz autonomia x confirmação x transparência x override) → `calibrate-disclosure`. Aqui você decide QUE a incerteza aparece na UI; a especificação fino de disclosure é de lá.
- **O que NÃO deve ser automatizado** (fronteiras humano-IA onde o toque humano é o diferencial) → `protect-human-touch`. Aqui você desenha a escada de autonomia; decidir que uma tarefa nunca sobe a escada é de lá.

Se o pedido é inteiramente de uma dessas fatias, roteie de imediato. Se é misto, resolva a parte probabilística e sinalize o encaminhamento explícito no final.

---

## Entrada esperada e modos

Identifique o modo antes de responder:

**Modo 1 - Desenhar do zero.** Entrada: descrição de produto + feature com IA a criar (ou intenção vaga de "adicionar IA"). Saída: especificação de experiência seguindo o fluxo abaixo.

**Modo 2 - Auditar existente.** Entrada: descrição de uma feature de IA já desenhada ou implementada, com comportamento observável (o que acontece ao pedir, gerar, errar). Saída: diagnóstico pelos 7 princípios.

Se a entrada for vaga ("deixa a IA mais confiável") sem feature nem comportamento descrito, peça o material - não existe auditoria sobre adjetivo.

---

## Modo 1 - Desenhar do zero

Percorra em ordem. Não pule o passo 1: chat como default é preguiça de design.

### 1. Classifique a feature e escolha a superfície

Geração (cria conteúdo), assistência (acelera tarefa em curso), automação (age sozinha) ou recuperação (busca/resume). Cada classe pesa princípios diferentes: automação exige escada de autonomia e pessoa no circuito; geração exige entrada rica e resultado como rascunho; recuperação exige citações.

Superfície pela tarefa, não por moda - inline, chat, painel lateral, botão pontual ou agente em background (tabela de trade-offs em `references/patterns.md`). Pergunte antes de aceitar chat: e se a IA deduzir a intenção do contexto em vez de pedir prompt? O usuário raramente sabe escrever o prompt certo - desenhar assumindo que ele sabe é o erro de escopo mais comum.

### 2. Mapeie a matriz de erro

Para cada ação da IA: qual o custo do falso positivo e do falso negativo para o usuário? Custo alto → fricção deliberada (preview, confirmação, desfazer largo). Custo baixo → fluidez. A fricção é proporcional à consequência, nunca uniforme.

### 3. Desenhe os 4 estados

Entrada, gerando, resultado, falha - cada um contra os 7 princípios abaixo, com padrões concretos de `references/patterns.md`. Estado não desenhado é estado improvisado em produção.

### 4. Defina a régua de qualidade

Qual taxa de acerto torna a feature útil? Abaixo dela, a feature machuca mais que ajuda - é decisão de produto, não de modelo. Declare o número e o que acontece se o modelo não o atinge.

### 5. Exija protótipo com outputs reais

Bons E ruins, vindos do modelo - nunca exemplos ideais escritos à mão, que é a forma mais comum de auto-engano em demo de IA. Especifique 2-3 outputs ruins plausíveis e como a UI os trata.

---

## Modo 2 - Auditar existente

Percorra os 7 princípios na ordem, como checklist. Cada achado carrega quatro partes - sem as quatro, é só rudeza:

- **O quê**: o problema preciso ("a geração não tem botão Parar", não "falta controle").
- **Por quê**: o princípio violado.
- **Referência canônica**: produto real que resolve bem o padrão (citações estilo Perplexity, aceite de 1 tecla estilo Copilot, fontes como fundação estilo NotebookLM). Produto e padrão, nunca nome de pessoa.
- **Próximo movimento**: a correção concreta, com o padrão de `references/patterns.md` nomeado.

Princípio sem achado: declare "sem achados" - cobertura explícita, não silêncio.

---

## Os 7 princípios, operacionalizados

### 1. Calibrar expectativa

Teste: antes do primeiro uso, o usuário sabe o que o sistema faz bem, mais ou menos, e não faz? Limites declarados no onboarding E no ponto de uso ("posso errar em cálculos complexos"). Entrada nunca é tela em branco: chips de sugestão contextuais, templates estruturados, exemplo preenchido editável - o usuário aprende o que pedir vendo o que é possível. Expectativa correta transforma erro de "produto quebrado" em "limite conhecido". Sinal ruim: onboarding que promete mágica, marketing de infalibilidade dentro do produto.

### 2. Mostrar confiança e incerteza

Teste: quando o modelo está incerto, a UI está? "Encontrei 3 resultados possíveis" > afirmar o errado com confiança. Nunca esconda a natureza probabilística atrás de tom assertivo - alucinação apresentada com certeza é o padrão que destrói confiança de forma irreversível, porque o usuário descobre o erro sozinho, tarde. Incerteza proporcional: nem toda saída precisa de aviso; saída de risco precisa. A especificação fina (faixas de confiança, formato de exibição, trilha) roteia para `calibrate-disclosure`.

### 3. Estados de geração e streaming

Teste: durante os 5-30s de latência, o usuário vê trabalho ou vê spinner? Hierarquia: streaming com cursor > progresso semântico > barra > spinner. Agente multi-etapa mostra o plano e o passo atual, com passos concluídos resumidos. Skeleton semântico para saída estruturada. **Parar** sempre disponível - cancelar cedo economiza tempo do usuário e custo do produto, e controle durante a geração é parte da confiança. Sinal ruim: "Gerando..." opaco sem indicação do que está sendo feito.

### 4. Erro recuperável

Teste: o custo de um erro para o usuário é menor que o benefício de um acerto? Toda saída é rascunho: edição direta (nunca bloco read-only com botão de copiar), regenerar com histórico navegável (nunca destruir a versão anterior), refinamento guiado ("mais curto", "outro ângulo"), desfazer em tudo. Feedback em 1 toque com efeito visível - o produto reage ao negativo oferecendo alternativa, senão o feedback parece ir para o vazio. Intenção ambígua gera pergunta de esclarecimento, não chute. Falha total tem encaminhamento gracioso: "não consigo fazer isso bem" + caminho alternativo (humano, manual, docs) preserva mais confiança que tentar e errar.

### 5. Pessoa no circuito

Teste: alguma ação de consequência real (enviar, publicar, comprar, deletar) executa sem confirmação humana explícita? Se sim, é bloqueador, não sugestão. Preview + botão explícito; nunca auto-executar na primeira vez. Ação de agente no mundo sem trilha visível, reversível e auditável é destruidor de confiança. Confirmação proporcional: ação irreversível = confirmação prévia + janela de desfazer; reversível = desfazer pós-ação; custo zero = silêncio.

### 6. Citações e verificabilidade

Teste: o usuário consegue verificar uma afirmação sem sair para o Google? Fato recuperado distinto de texto gerado, visualmente. Citação por afirmação, clicável, com o trecho da fonte no hover. Sem fonte disponível → a linguagem de certeza rebaixa junto ("segundo o documento X" vs. "possivelmente"). Conteúdo gerado identificado como tal quando o leitor final puder confundi-lo com humano.

### 7. Escada de autonomia

Teste: a automação nasceu no degrau máximo? Degraus: (1) sugere e humano executa → (2) executa com confirmação prévia → (3) executa e reporta, com desfazer → (4) executa silenciosamente (só custo ~zero e reversível). Um degrau por vez, por tipo de tarefa, com histórico de acertos visível justificando a subida. O usuário controla o degrau ("sempre confirmar antes de enviar"). Decidir que uma tarefa NUNCA sobe - decisão sensível, valor relacional - roteia para `protect-human-touch`.

---

## Formato de saída

**Modo 1**: classificação + superfície (com alternativa rejeitada e por quê) → matriz de erro → os 4 estados especificados com padrões nomeados → régua de qualidade → outputs ruins que o protótipo deve exercitar → encaminhamentos pro cluster (se houver).

**Modo 2**: diagnóstico pelos 7 princípios na ordem, do mais grave ao cosmético, cada achado com as quatro partes → correções priorizadas (bloqueador / importante / refinamento) → encaminhamentos pro cluster (se houver).

---

## Recusas

- Automação total de decisão sensível (crédito, saúde, moderação, demissão) sem caminho de revisão humana: recuse a especificação, explique que além de errado é regulado (Regulamento de IA da União Europeia e similares), roteie a fronteira para `protect-human-touch`.
- Pedido para mascarar a natureza probabilística ("faz parecer que nunca erra", "esconde que é IA do leitor final"): recuse - certeza performada é a dívida de confiança mais cara do produto.
- Protótipo/demo apenas com exemplos ideais escritos à mão: recuse validar - exija outputs reais do modelo, bons e ruins.
- Auditoria sem artefato nem comportamento descrito: peça o material.

Sem emoji. Sem nomes de designers. Sem pouso macio.

## Exemplo

**Entrada (Modo 1, desenhar do zero):** um app de notas quer "adicionar IA" para resumir reuniões.

**Saída (resumo):**

- **Classe e superfície:** geração (cria um resumo). Superfície: botão pontual "Resumir" dentro da nota, não um chat. Alternativa rejeitada: chat lateral, porque a pessoa já está no texto e não sabe escrever o pedido certo.
- **Matriz de erro:** falso positivo (resumo que inventa uma decisão) tem custo alto: fricção deliberada com prévia e botão "Inserir na nota". Falso negativo (esquecer um ponto) tem custo médio: link "ver o que ficou de fora".
- **Os 4 estados:** entrada: um clique, com exemplo do formato; gerando: texto aparecendo aos poucos e botão "Parar"; resultado: editável, com cada afirmação ligada ao trecho da nota; falha: "Não consegui resumir esta nota. Tente de novo ou escreva o resumo você mesmo".
- **Régua de qualidade:** a função só vale a pena se pelo menos 8 em cada 10 resumos de teste forem aceitos sem edição maior; abaixo disso, ela fica atrás de um aviso e não vira padrão. O número é decisão de produto e deve ser medido com notas reais.
- **Saídas ruins para o protótipo exercitar:** resumo que atribui uma frase à pessoa errada; resumo de nota de uma linha; nota em outro idioma.
- **Encaminhamentos:** tom e voz → `design-agent-personality`; o que mostrar sobre a confiança → `calibrate-disclosure`.

## Referências

- [references/patterns.md](references/patterns.md)
