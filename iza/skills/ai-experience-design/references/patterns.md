# Catálogo de padrões de UI para IA

## Superfície: onde a IA mora

| Padrão | Quando usar | Risco |
|---|---|---|
| Inline (ghost text, autocomplete) | IA acelera tarefa que o usuário já está fazendo (Copilot, Gmail Smart Compose) | Sugestão intrusiva vira ruído; aceite deve ser 1 tecla, ignorar deve ser zero teclas |
| Chat/conversa | Tarefa exploratória, multi-turno, intenção vaga | Chat para tudo é preguiça de design - tarefa estruturada merece UI estruturada |
| Painel lateral (copilot) | IA assiste sobre um documento/tela que continua visível | Perda de contexto se o painel não "vê" o que o usuário vê |
| Botão de ação pontual ("Resumir", "Melhorar") | Transformação bem definida de conteúdo existente | Proliferação de botões mágicos sem coerência |
| Agente em background | Tarefa longa delegada; usuário volta depois | Exige notificação de conclusão + log auditável do que foi feito |

## Entrada

- **Chips de sugestão**: 3–5 exemplos clicáveis contextuais ao estado atual; renovam a cada uso. Ensinam o espaço do possível.
- **Templates estruturados**: formulário curto que monta o prompt (tom, tamanho, público) - melhor que texto livre para tarefas repetidas.
- **Refinamento guiado**: depois do 1º output, ofereça direções ("mais curto", "mais técnico") em vez de esperar prompt novo.

## Durante a geração

- **Streaming com cursor**: texto aparecendo em fluxo; permite cancelar cedo (economiza tempo e custo).
- **Plano visível (agentes)**: lista de passos com o atual destacado; passos concluídos com resultado resumido.
- **Skeleton semântico**: para outputs estruturados (tabela, card), mostre a estrutura vazia preenchendo.
- Sempre ofereça **Parar** - controle durante a geração é parte da confiança.

## Resultado

- **Regenerar com histórico**: setas ‹ › entre versões; nunca destrua a anterior.
- **Edição direta**: o output é um campo editável, não um bloco read-only com botão de copiar.
- **Citações**: números/links por afirmação (padrão Perplexity); hover mostra o trecho da fonte.
- **Distinção visual**: conteúdo gerado com marcador sutil (borda, ícone) até o usuário aceitar/editar - vira "dele" depois do aceite.
- **Confirmação proporcional**: ação externa (enviar, publicar, comprar) = preview + botão explícito; nunca auto-executar na primeira vez.

## Erro e feedback

- 👍👎 + motivo opcional em 1 toque; o produto deve reagir visivelmente ao 👎 (oferecer alternativa), senão o feedback parece ir para o vazio.
- **Edição como sinal**: o que o usuário corrige no output é o feedback mais rico - capture (com consentimento).
- **Clarificação > chute**: intenção ambígua gera pergunta curta com opções, não resposta genérica.
- **Handoff**: "não consigo fazer isso bem" com caminho alternativo (humano, manual, docs) preserva mais confiança que tentar e errar.

## Autonomia de agentes (degraus)

1. Sugere → humano executa
2. Executa com confirmação prévia
3. Executa e reporta (com undo)
4. Executa silenciosamente (só para ações de custo ~zero e reversíveis)
Suba um degrau por vez, por tipo de tarefa, com histórico de acertos visível. Dê ao usuário o controle do degrau ("sempre confirmar antes de enviar").

## Sinais de qualidade num design de IA (checklist de review)

1. Expectativa calibrada antes do primeiro uso?
2. Entrada nunca é tela em branco?
3. Geração cancelável com progresso visível?
4. Output editável, regenerável, com undo?
5. Fontes/incerteza comunicadas onde relevante?
6. Caminho de erro desenhado (não improvisado)?
7. Ação de consequência real tem humano no loop?
8. Feedback do usuário tem efeito visível?
