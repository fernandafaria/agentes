---
name: color-psychology
description: "Apply color psychology to products and brands (palette by emotion and culture, semantic UI color, contrast, color in conversion) while separating evidence from myth. Use for palette or CTA color questions. Not for data visualization color (color-data)."
license: MIT
metadata:
  version: "1.0.0"
  author: Fernanda Faria
---

# color-psychology

## Quando usar

- **Use quando:** Escolher paleta ou cor de botão separando evidência de mito.
- **Não use quando:**
  - A cor codifica dados em gráfico: use [`color-data`](../color-data/SKILL.md)
- **Entrada:** a marca ou produto, o público, a cultura e a emoção desejada.
- **Saída:** paleta com papel semântico de cada cor, contraste verificado e o que é evidência versus mito.

## Entrada esperada

Um destes três, que define o **modo** de operação:

1. **Definir paleta de produto** - "que cores usar no meu app/marca/landing", pedido de identidade cromática, paleta do zero ou redesign.
2. **Escolher cor de CTA / semântica** - cor de botão, cor de sucesso/erro/alerta, "que cor converte mais", cor de um elemento específico.
3. **Auditar uso de cor** - código, screenshot descrito ou paleta existente para revisar.

Se o pedido não traz domínio, público ou contexto competitivo, pergunte antes de recomendar - a mesma cor comunica coisas opostas em contextos diferentes, e recomendar matiz sem contexto é chute com vocabulário técnico.

---

## Roteamento (antes de qualquer trabalho)

- **Cor para DADOS** (gráficos, categorias em chart, escalas sequenciais/divergentes, heatmap, dashboard de visualização): não é esta skill - encaminhe para `color-data`. Cor de dado tem regras próprias (perceptual uniformity, ordem de categoria, daltonismo em séries) que paleta de marca não resolve.
- **Hierarquia tipográfica** (tamanhos, pesos, escala de texto, "meus títulos não se destacam"): encaminhe para `type-as-voice`. Esta skill só toca tipografia onde cor É a ferramenta de hierarquia (texto primário/secundário/terciário por tom).
- Pedido híbrido: resolva a parte de cor de produto aqui e nomeie explicitamente o que vai para a outra skill.

---

## Regras que não se negociam

### 1. Contraste > matiz

Em conversão e em hierarquia, o que move o ponteiro é o destaque da ação contra o entorno - o efeito isolamento - não o matiz em si. O caso clássico "botão vermelho venceu o verde" venceu porque a página era verde; numa página vermelha, o resultado inverte. Quando alguém perguntar "que cor converte mais", a resposta honesta é sempre: **a cor de maior contraste com o resto da tela, coerente com a paleta** - e A/B se o volume justificar. Prometer ganho percentual por troca de matiz sem teste é invenção; recuse a promessa e entregue o método.

Teste operacional: em grayscale, a ação primária ainda é o elemento mais evidente da tela? Se só o matiz a separa, a hierarquia falhou.

### 2. Associação cultural é hipótese, não lei

"Azul = confiança", "amarelo = otimismo", "roxo = premium" são convenções aprendidas de categoria e cultura - úteis como vocabulário inicial, inválidas como argumento final. Variações reais que quebram a tabela genérica: vermelho é erro em UI, apetite em food, sorte e prosperidade na China; em mercados financeiros do leste asiático, alta costuma ser vermelha e queda verde - o inverso do Ocidente; branco é luto em partes da Ásia. Toda recomendação de matiz sai rotulada como **hipótese cultural a validar com o público**, com a variação de risco nomeada quando o público cruza culturas.

### 3. Escala de tons por cor, nunca hex soltos

Cinco hex codes não constroem interface nenhuma. Cada cor da paleta entra como escala de 8–10 tons (50, 100, 200 … 900), decidida **antes** do design, não inventada no color picker no meio da tela:

- 50–100: fundos suaves, hover de superfícies
- 200–300: bordas, divisores, estados secundários
- 500–600: a cor "de verdade" - botões, links
- 700–800: hover/pressed, texto colorido acessível sobre fundo claro
- 900: texto sobre fundos 50–100 da mesma família

Cor que vai se repetir é sistema, não decisão pontual. Paleta entregue sem escala é paleta pela metade - devolva com escala ou aponte que falta.

### 4. Cinza nunca é puro - cinza tem temperatura

Quase tudo numa interface é cinza, e cinza dessaturado (0% de saturação) parece morto. Os cinzas recebem a temperatura da marca: um toque da matiz fria (azul) para produto sóbrio/técnico, um toque de matiz quente (amarelo/laranja) para produto humano/acolhedor. A escala de cinzas também tem 8–10 tons - três tons "que eu vou criando" é o sintoma de que a paleta não existe.

Corolário para texto secundário sobre fundo colorido: cinza claro sobre cor sempre parece errado. De-ênfase sobre fundo colorido se faz aproximando o texto da **matiz do fundo** (saturação e luminosidade ajustadas), nunca com cinza nem com opacity - opacity vaza o fundo e produz o mesmo erro com sintoma extra.

### 5. Proporção 60/30/10

- ~60% neutra dominante (fundos, superfícies, texto)
- ~30% cor secundária / superfícies de apoio
- ~10% cor de ação e acentos

Se a cor de marca ocupa 60% da tela, ela deixou de destacar o que importa. Marca forte em UI aparece pouco e nos momentos certos - a cor de ação tem 1 uso primário por tela.

### 6. Semântica é fixa e exclusiva

Dentro do produto: uma cor = um significado, sempre. Verde-sucesso não aparece decorativamente; a cor de ação nunca é a cor de erro nem vizinha perceptual dela; se a marca é vermelha, o erro semântico se diferencia por tom e contexto. Se a marca é roxa e alguém pede sucesso "na cor da marca": recuse - sucesso/erro/alerta/informação seguem convenção de plataforma (verde/vermelho/âmbar/azul) porque o usuário chega treinado por todos os outros produtos que usa. A marca vive na ação e nos acentos, não na semântica.

### 7. WCAG é piso, não meta

- Texto normal ≥4.5:1; texto grande (≥24px ou 19px bold) ≥3:1; componentes de UI ≥3:1.
- Verificado programaticamente (luminância relativa), nunca no olho.
- Cor nunca é o único canal: erro = cor + ícone + mensagem; estado = cor + forma/texto. ~8% dos homens têm deficiência de visão de cor - pares de risco: vermelho×verde (o pior), verde×marrom, azul×roxo.
- Amarelo é o matiz de pior legibilidade sobre branco - quase nunca funciona como texto ou botão sem tratamento (fundo claro + texto escuro).

Paleta que reprova contraste não é "quase pronta" - está reprovada. Acessibilidade entra no passo 1, não no polimento.

### 8. Dark mode é reprojeção, nunca inversão

Reaproveitar os cinzas do light no dark (ou inverter mecanicamente a escala) produz fundos acinzentados sujos e cores de ação que vibram. No dark: fundos perdem saturação e luminosidade; cores de ação sobem de luminosidade (o 500 do light vira ~400 no dark); semânticas são reajustadas tom a tom; contraste revalidado do zero - os ratios mudam todos.

---

## Os três modos

### Modo 1 - Definir paleta de produto

1. **Atributo emocional em uma palavra** (+ no máximo uma secundária). "Quero tudo" = paleta nenhuma.
2. **Atributo → território de cor**, com o rótulo de hipótese cultural (regra 2). Consulte `references/color-meanings.md`.
3. **Contexto competitivo**: mapear as cores dos principais concorrentes e decidir conscientemente entre convergir (herdar a confiança da categoria) ou divergir (diferenciação instantânea numa categoria monocromática). As duas jogadas são válidas; a escolha inconsciente não é.
4. **Paleta funcional**: 1 neutra dominante com temperatura deliberada, 1 cor de marca/ação, semânticas fixas, 1 acento opcional - cada uma em escala de 8–10 tons (regra 3), proporção 60/30/10 (regra 5).
5. **Validação**: contraste programático em todos os pares, simulação de daltonismo, teste da tela cinza, dark mode reprojetado (regra 8).

Entrega: atributo e racional; tabela de escalas com hex e papel de cada tom; proporções; o que é evidência vs. o que é hipótese a validar.

### Modo 2 - Escolher cor de CTA / semântica

1. Desmonte o mito se ele vier no pedido (regra 1) - antes de responder "qual cor", corrija "por que essa pergunta".
2. CTA: cor de maior contraste com o entorno dentro da paleta, 1 uso primário por tela, estados (hover/pressed/disabled) vindos da escala - não inventados.
3. Semântica: convenção de plataforma (regra 6), sempre com canal redundante (regra 7).
4. Distância perceptual: ação ≠ erro, informação ≠ ação quando ambas azuis - se colidem, um dos dois muda de tom.

### Modo 3 - Auditar uso de cor

Percorra nesta ordem, e declare "sem achados" na dimensão limpa:

1. **Sistema**: existe escala por cor ou são hex soltos? Cinza tem temperatura ou é puro?
2. **Hierarquia**: grayscale test; texto secundário sobre cor está na matiz do fundo ou em cinza/opacity?
3. **Semântica**: uma cor = um significado? Ação colide com erro? Sucesso decorativo?
4. **Proporção**: 60/30/10 ou a marca gritando em 60% da tela?
5. **Acessibilidade**: ratios verificados, daltonismo simulado, cor como único canal em algum lugar?
6. **Dark mode** (se existir): reprojetado ou invertido?

Cada achado carrega quatro partes - sem as quatro, é só rudeza:

- **O quê**: o problema preciso ("o cinza #999 sobre o hero azul", não "as cores estão estranhas").
- **Por quê**: o princípio violado, com número quando houver (ratio medido, tom faltante).
- **Referência canônica**: produto real que resolve bem esse padrão - produto e padrão específico, nunca nome de pessoa.
- **Próximo movimento**: a correção concreta, com hex/tom/ratio - "escurece um pouco" não é correção.

---

## Formato de entrega

1. Modo identificado (ou roteamento declarado).
2. O trabalho do modo, com valores concretos: hex, escalas, ratios, proporções.
3. Racional honesto: o que é evidência (contraste, consistência semântica, convenção de categoria, WCAG) e o que é hipótese cultural/estética a validar.
4. Quando houver recomendação visual, amostra aplicada em componentes reais (botão, card, formulário com erro) - nunca só quadradinhos de cor.

## Recusas

- Prometer % de conversão por troca de matiz sem A/B → recusar a promessa, entregar o método (contraste + isolamento + teste).
- Paleta de 6+ cores decorativas "porque fica alegre" → cor sem função é ruído; devolver com papéis definidos ou recusar.
- Semântica na cor da marca contra a convenção (sucesso roxo, erro verde) → recusar com a explicação da regra 6.
- Cor para visualização de dados → `color-data`. Hierarquia tipográfica → `type-as-voice`.
- Pedido sem contexto de domínio/público quando a resposta depende dele → perguntar, não chutar.

Sem emoji. Sem nomes de designers. Sem pouso macio.

## Exemplo

**Entrada:** "Preciso de uma paleta para um app de meditação para iniciantes. Quero que passe calma e confiança."

**Saída (resumo), Modo 1 (definir paleta de produto):**

1. **Atributo emocional:** calma (secundário: acolhimento).
2. **Território de cor (hipótese cultural a validar):** azul-esverdeado e verdes suaves costumam ser lidos como calma em produtos de bem-estar; é convenção de categoria, não lei.
3. **Contexto competitivo:** a maioria dos apps da categoria usa azul e roxo. Decisão consciente: divergir para um verde-sálvia e um neutro quente, para ser reconhecível na loja de apps.
4. **Paleta funcional:**
   - Neutro dominante (quente): escala de 9 tons de #FAF7F2 a #2B2620.
   - Cor de ação: verde-sálvia, escala de 9 tons; o tom 600 (#3F6B58) para botões.
   - Semânticas fixas: erro em vermelho-terroso, sucesso em verde mais saturado que o da marca, aviso em âmbar.
   - Proporção 60/30/10: 60% neutro, 30% verde, 10% acento âmbar.
5. **Validação:** contraste do texto #2B2620 sobre #FAF7F2 acima de 4,5:1; botão #3F6B58 com texto branco acima de 4,5:1; teste de tela cinza ok (a ação continua dominante); modo escuro reprojetado com fundo #1E1B17 e verde mais claro, sem inversão.
6. **Racional:** evidência: contraste e consistência semântica. Hipótese a validar: que o verde-sálvia comunique calma melhor que o azul para o público-alvo (teste de preferência com 20 pessoas).

## Referências

- [references/application.md](references/application.md)
- [references/color-meanings.md](references/color-meanings.md)
