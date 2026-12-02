# Método - as 4 dimensões como decisões de projeto

Este documento operacionaliza as 4 dimensões do `SKILL.md` em decisões que se tomam
DURANTE o design - no briefing, no wireframe, na escolha de componente - não depois.
Cada dimensão lista: o que decidir, quando decidir, e qual é o default seguro quando
ninguém decidiu nada.

A divisão de trabalho com a skill irmã: aqui se DECIDE; `accessibility-first` VERIFICA
o que foi construído. Uma decisão registrada aqui vira um item verificável lá.

---

## 1. Visão - decidir contraste, tamanho e canais antes de escolher a paleta

**O que decidir durante o design:**

- **Contraste como restrição de paleta, não como ajuste.** Antes de fechar as cores da
  marca na interface: texto normal ≥4.5:1, texto grande (≥24px ou ≥19px bold) e
  componentes de UI ≥3:1 (WCAG 2.2, critérios 1.4.3 e 1.4.11). Se a cor da marca não
  passa sobre o fundo escolhido, a decisão é agora - escurecer o tom, trocar o fundo ou
  reservar a cor para elementos decorativos. Ajustar depois quebra a paleta inteira.
- **Cor nunca é o único canal.** Toda informação de estado (erro, sucesso, seleção,
  disponibilidade) nasce com pelo menos dois canais: cor + ícone, cor + texto, cor +
  posição. Decisão de wireframe, não de tema.
- **Orçamento de zoom no layout.** O layout precisa sobreviver a texto 2× (WCAG 1.4.4:
  200% sem perda de conteúdo ou função). Isso é decisão de grid: alturas fixas em
  pixels para containers de texto são a causa raiz da quebra. Default seguro: altura
  derivada do conteúdo, larguras em unidades relativas, truncamento decidido caso a caso.
- **Piso tipográfico.** Corpo ≥16px como default; texto informativo nunca em cinza claro
  sobre branco "porque fica elegante". Baixa visão é o grupo maior dentro da dimensão
  visão - hierarquia se faz com peso e tamanho, não com contraste reduzido.

**Pergunta de projeto:** "esta tela em grayscale e com texto 2× ainda comunica e ainda cabe?"

## 2. Leitores de tela - decidir a narração antes de decidir o markup

**O que decidir durante o design:**

- **Ordem de leitura = ordem de importância.** No wireframe, numerar a ordem em que a
  tela deve ser anunciada. Se a ordem visual (grid, colunas) diverge da ordem de
  leitura desejada, isso é decisão de estrutura do documento - não deixar o DOM decidir.
- **Elemento nativo primeiro.** A escolha entre componente custom e elemento nativo
  (`button`, `select`, `input type="checkbox"`, `details`, `dialog`) é decisão de design
  com custo assimétrico: o nativo traz semântica, foco, teclado e anúncio de estado de
  graça; o custom precisa reconstruir tudo isso à mão. Custom só quando o nativo
  comprovadamente não atende ao requisito - e o requisito vai escrito na decisão.
- **Landmarks e hierarquia de headings decididos no wireframe.** Uma região `nav`, uma
  `main`, `header`/`footer` quando existirem; h1 único, h2/h3 sem pular níveis. É o
  índice do documento que o leitor de tela oferece - se o wireframe não tem essa
  estrutura, a implementação não vai inventá-la.
- **Nome acessível definido junto com o rótulo visual.** Todo controle nasce com nome
  que diz o resultado ("Adicionar ao carrinho", não "clique aqui" nem o nome do ícone).
  Ícone sem texto visível = decisão explícita de qual será o nome anunciado.
- **Agrupamento anunciável.** Card, linha de tabela, item de lista: decidir o que é UMA
  unidade de anúncio e o que é navegável por dentro. Card anunciado como 6 fragmentos
  soltos é decisão de agrupamento que ninguém tomou.

**Pergunta de projeto:** "lendo esta tela em voz alta na ordem definida, a narração conta uma história compreensível?"

## 3. Motor - decidir alvos, alternativas e tempo antes do visual apertar

**O que decidir durante o design:**

- **Alvos ≥44×44pt** (Apple HIG; WCAG 2.5.8 exige mínimo de 24×24 CSS px como piso
  absoluto), com espaçamento extra entre ações de consequências opostas
  (excluir ao lado de salvar). Se o visual pede um alvo menor, a área de toque expande
  por padding invisível - decisão de spec, não de ajuste.
- **Todo gesto complexo nasce com alternativa simples.** Arrastar, pinçar, pressionar
  longo, shake: no momento em que o gesto entra no design, entra também o caminho por
  toque simples ou botão (WCAG 2.5.1). Swipe-para-excluir sem botão equivalente é
  decisão incompleta.
- **Teclado como cidadão de primeira classe.** Ordem de tab lógica, foco visível
  desenhado (não o default do browser removido), Esc fecha, sem armadilha de foco.
  Decidir no design de cada overlay/modal: para onde o foco vai ao abrir e ao fechar.
- **Timeout é decisão de produto, não de infra.** Nada crítico expira em tempo curto
  fixo: ou não expira, ou avisa e oferece estender (WCAG 2.2.1). Sessão bancária,
  checkout, formulário longo - decidir o tempo, o aviso e a preservação do que foi
  preenchido ANTES de implementar.

**Pergunta de projeto:** "opera-se este fluxo inteiro só com Tab + Enter, e com uma mão trêmula num ônibus?"

## 4. Cognição - decidir carga, linguagem e interrupções (a dimensão mais ignorada)

**O que decidir durante o design:**

- **Linguagem simples como spec de conteúdo.** Frases curtas, voz ativa, zero jargão
  interno vazando ("Error 403" nunca chega ao usuário). Toda mensagem de erro nasce com
  três partes: o que houve, o que fazer, como sair. Se um adolescente não entende, reescrever.
- **Orçamento de memória: zero.** O usuário não carrega informação de uma tela para
  outra de cabeça. Dado necessário para decidir aparece onde a decisão acontece
  (resumo no passo de confirmação, não "como visto anteriormente").
- **Uma tarefa por tela, progresso visível, erro nunca pune.** Formulário que perde
  dados preenchidos ao errar é decisão de arquitetura de estado - decidir cedo que o
  preenchimento sobrevive a erro, refresh e voltar.
- **Interrupções sob controle do usuário.** Nada auto-avança, nada auto-play sem pausa,
  modal não rouba o meio da digitação. Movimento respeita `prefers-reduced-motion`
  desde o primeiro protótipo; nada pisca mais de 3×/s (WCAG 2.3.1).
- **Consistência absoluta.** Mesmo elemento, mesmo lugar, mesmo nome em todo o produto -
  cada exceção é carga cognitiva cobrada de quem tem menos sobra.

**Pergunta de projeto:** "um usuário cansado, interrompido no meio, retoma este fluxo sem reler tudo?"

---

## Teste de 5 minutos - checklist executável

Rodar antes de qualquer entrega (wireframe navegável, protótipo, PR de UI). Cada item
tem um passo concreto e um critério binário de passagem.

| # | Passo | Como executar | Passa se |
|---|-------|---------------|----------|
| 1 | Tab + Enter | Percorrer o fluxo inteiro sem mouse, do primeiro foco à conclusão | Tudo alcançável, ordem lógica, foco sempre visível, Esc fecha overlays, nenhuma armadilha |
| 2 | Narração | Ler a tela em voz alta na ordem do código/estrutura | A leitura conta uma história compreensível; controles anunciam resultado, não "botão" |
| 3 | Texto 2× | Zoom de texto a 200% (ou fonte do sistema no máximo) | Nada some, nada sobrepõe, nenhuma função perdida; scroll ok, clipping não |
| 4 | Grayscale | Tela em escala de cinza (filtro do SO ou `filter: grayscale(1)`) | Estados e hierarquia continuam distinguíveis - todo estado tem segundo canal além da cor |
| 5 | Pior erro | Provocar o erro mais grave do fluxo (conexão caída, dado inválido, timeout) | A mensagem diz o que houve e como sair; nada preenchido foi perdido |

Falhou um item = a entrega volta. O teste custa 5 minutos aqui; o mesmo problema
encontrado em auditoria posterior custa o redesign.

---

## Curb-cut effect - projetar para o extremo melhora para todos

O nome vem das rampas de calçada (curb cuts). Casos documentados:

- **Rampas de calçada.** Kalamazoo (Michigan) instalou rebaixamentos de calçada em 1945
  para veteranos da Segunda Guerra em cadeira de rodas; nos anos 1970, ativistas da
  deficiência em Berkeley (Califórnia) pressionaram a cidade a instalá-los
  sistematicamente. Hoje quem mais os usa são carrinhos de bebê, malas de rodinha,
  entregadores e ciclistas - a origem é acessibilidade, o benefício é universal.
- **Legendas de vídeo.** A TV pública americana (WGBH, Boston) exibiu "The French Chef"
  com legendas abertas em 1972, para a audiência surda; o closed caption em escala
  chegou à TV dos EUA em 1980. Hoje a maioria de quem ativa legendas ouve normalmente -
  pesquisa da Ofcom (Reino Unido) encontrou milhões de usuários de legenda sem
  deficiência auditiva (ambiente barulhento, idioma não nativo, vídeo sem som em público).
- **Máquina de escrever.** Um dos primeiros protótipos documentados foi construído por
  um inventor italiano em 1808 para que uma condessa cega pudesse escrever
  cartas. A tecnologia que nasceu para uma pessoa cega virou infraestrutura da escrita.
- **OXO Good Grips.** o fundador de uma marca de utensílios acessíveis criou a linha em 1990 porque a artrite da esposa,
  Betsey, tornava os descascadores comuns dolorosos. Os cabos grossos e
  antiderrapantes viraram padrão de mercado - comprados majoritariamente por quem não
  tem artrite.
- **Audiolivros.** O programa "Talking Books" (Library of Congress + American
  Foundation for the Blind, anos 1930) gravava livros para leitores cegos. É o ancestral
  direto da indústria de audiolivros consumida hoje por todos.

**Uso no projeto:** ao registrar uma decisão de acessibilidade, nomear também quem mais
ganha (deficiência permanente → temporária → situacional, o espectro do Microsoft
Inclusive Design Toolkit). Contraste para baixa visão salva qualquer tela ao sol; alvo
grande para tremor serve à mão ocupada; linguagem simples para carga cognitiva serve a
qualquer pessoa cansada. Se uma decisão só se justifica "por compliance", ela foi mal
formulada - reformular até o ganho universal ficar visível.
