# Anti-padrões geradores - decisões que criam a barreira

Estes não são bugs de implementação: são DECISÕES de projeto que geram exclusão em
cascata. A skill recusa ou reformula quando um deles aparece no input. Para cada um:
o padrão, por que é decisão errada (não detalhe), e a decisão que o substitui.

---

## 1. Acessibilidade como "fase final"

**O padrão:** "fazemos funcionar primeiro, deixamos acessível depois" - a11y como item
de backlog, sprint dedicada no fim, ou responsabilidade de outro time.

**Por que é decisão errada:** as barreiras mais caras são estruturais (ordem de leitura,
arquitetura de foco, hierarquia de headings, timeout de sessão) e não se corrigem por
cima - corrigem-se redesenhando. Corrigir em fase de design custa uma conversa;
retrofitar custa refazer. E "depois" quase nunca chega: vira dívida permanente com
usuários reais excluídos enquanto isso.

**A decisão certa:** as 4 dimensões entram como restrição no briefing, junto com prazo e
stack. Toda entrega sai com a seção de decisões de acessibilidade tomadas - 3 a 5 linhas
concretas, não disclaimer.

## 2. Overlay widget como solução

**O padrão:** contratar um script de terceiros ("accessibility overlay" / "toolbar de
acessibilidade") que promete tornar o site conforme sem mudar o design nem o código.

**Por que é decisão errada:** o overlay não muda a estrutura - não conserta ordem de
leitura, semântica ausente, foco quebrado nem linguagem confusa; injeta uma camada que
frequentemente conflita com as configurações que usuários de tecnologia assistiva já
têm. É compliance teatral: a barreira continua, agora com um selo em cima. A comunidade
de usuários e profissionais de acessibilidade documenta isso publicamente (ver o Overlay
Fact Sheet, manifesto assinado por centenas de praticantes: https://overlayfactsheet.com).

**A decisão certa:** resolver na fonte - semântica, contraste, foco, linguagem são
decisões de design e de markup, não de plugin.

## 3. ARIA sobre div quando existe elemento nativo

**O padrão:** construir `<div role="button" tabindex="0">`, `<div role="checkbox">`,
listbox custom sobre divs - quando `button`, `input type="checkbox"`, `select` existem.

**Por que é decisão errada:** o elemento nativo entrega de graça semântica, foco,
operação por teclado (Enter/Espaço/setas), anúncio de estado e comportamento consistente
entre plataformas. O custom precisa reconstruir cada um desses à mão, e cada omissão é
uma barreira nova. A primeira regra do uso de ARIA, na própria especificação da W3C, é
não usar ARIA quando um elemento nativo com a semântica necessária existe. ARIA
descreve, não implementa: `role="button"` não dá teclado a uma div.

**A decisão certa:** nativo por default. Custom só com requisito escrito que o nativo
comprovadamente não atende - e aí o custo de reconstruir teclado + foco + estado entra
no orçamento da decisão.

## 4. Remoção do focus outline

**O padrão:** `*:focus { outline: none; }` porque o anel de foco "polui" o visual - sem
substituto desenhado.

**Por que é decisão errada:** o foco visível é a ÚNICA localização espacial de quem opera
por teclado, switch ou voz. Removê-lo é apagar o cursor dessas pessoas. A motivação real
(o anel default do browser é feio, ou aparece no clique do mouse) tem solução de design,
não de remoção.

**A decisão certa:** desenhar o foco como estado de primeira classe - anel com contraste
≥3:1 e offset, coerente com a marca; `:focus-visible` para diferenciá-lo do clique de
mouse quando for o caso. "Feio" se resolve desenhando, nunca apagando.

## 5. Motion sem reduced-motion

**O padrão:** parallax, transições grandes, autoplay, elementos que se movem sozinhos -
sem variante para `prefers-reduced-motion` e sem controle de pausa.

**Por que é decisão errada:** movimento dispara sintomas reais em pessoas com distúrbios
vestibulares (tontura, náusea, enxaqueca) e destrói o foco de quem tem TDAH. O sistema
operacional já expõe a preferência do usuário; ignorá-la é decidir que o efeito vale
mais que o sintoma. E animação que não pode ser reduzida geralmente é decorativa - se
removê-la não tira clareza, ela nem devia existir.

**A decisão certa:** toda animação nasce com a resposta a "o que este movimento
comunica?" e com a variante reduzida (corte seco ou fade curto). Autoplay nasce com
pausa acessível. Nada pisca mais de 3×/s.

## 6. Texto em imagem

**O padrão:** headline no banner exportado como PNG, promoção em imagem no e-mail,
botão como imagem, infográfico onde o conteúdo só existe em pixels.

**Por que é decisão errada:** texto rasterizado não escala com zoom do usuário, não
recompõe com Dynamic Type, não é lido por leitor de tela (ou vira um alt gigante que
ninguém navega), não é selecionável, não traduz, quebra em tela pequena e borra em tela
densa. Uma decisão de conveniência de export exclui várias dimensões de uma vez -
WCAG 1.4.5 trata exatamente disso.

**A decisão certa:** texto é texto (HTML + CSS) por default, inclusive sobre imagem
(overlay com contraste garantido). Exceção: logotipos e casos onde a apresentação
específica é essencial - e aí o mesmo conteúdo existe em texto adjacente ou alt completo.

## 7. Empty state / estado só com ícone

**O padrão:** tela vazia com uma ilustração e nada mais; status comunicado só por ícone
(bolinha verde/vermelha) ou só por cor; botão de ícone sem nome.

**Por que é decisão errada:** é o anti-padrão "cor como canal único" generalizado - um
canal sensorial único (visual-pictórico) carregando toda a informação. Exclui leitores
de tela (ícone sem nome = silêncio), daltônicos (verde/vermelho), baixa visão (ícone
pequeno) e carga cognitiva (o significado do ícone é memória exigida do usuário).

**A decisão certa:** todo estado comunica por pelo menos dois canais, e todo controle
tem nome que diz o resultado. Empty state ensina a primeira ação em texto - é a tela de
onboarding mais barata do produto.

---

## Como usar esta lista

No modo gerador, estes padrões são gatilhos de recusa/reformulação: quando o input
propõe um deles, a skill nomeia o anti-padrão, explica o princípio violado, mostra a
decisão substituta e o que ela custa AGORA vs. o que a barreira custaria depois.
Crítica sempre com os quatro elementos (o quê, por quê, referência, próximo movimento) -
ver `iza/CLAUDE.md`.
