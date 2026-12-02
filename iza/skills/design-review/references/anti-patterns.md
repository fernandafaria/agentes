# Anti-patterns - design-review

> Falhas que destroem a cerimônia de crítica. Se um destes padrões aparece, a cerimônia
> não está sendo seguida - e o output (decisão + olho coletivo) degrada em silêncio.

---

## Anti-pattern 1: Telas antes da intenção

**Sintoma:** Autor abre o Figma e sai navegando: "então, essa é a home, aqui a gente tem o card novo..."

**Por que é problema:** O pixel sequestra a conversa. Sem a intenção declarada (problema, frase, estágio, pedido), a sala critica no estágio errado - kerning em trabalho de direção, direção em trabalho a dois dias do ship. A crítica descalibrada desperdiça a sessão inteira e ensina o autor a temer reviews.

**Fix:** Telas fechadas até a intenção terminar. Facilitador: "Fecha a tela. Primeiro: qual problema, o que o trabalho está tentando dizer, que estágio, que crítica você pede."

---

## Anti-pattern 2: Opinião na primeira rodada

**Sintoma:** Trabalho aparece e em 30 segundos alguém diz "eu acho que esse fluxo tá longo demais".

**Por que é problema:** Opinião formada antes de entender critica um trabalho imaginário. E a primeira opinião ancora a sala - todo mundo passa a discutir a partir dela, não a partir do trabalho.

**Fix:** Rodada de perguntas obrigatória antes de qualquer julgamento. Facilitador: "Ainda estamos em perguntas. O que você precisa entender antes de julgar?"

---

## Anti-pattern 3: Pergunta que é opinião fantasiada

**Sintoma:** "Você não acha que três CTAs é demais?" - na rodada de perguntas.

**Por que é problema:** É julgamento com ponto de interrogação. Contamina a rodada de entendimento e pressiona o autor a se defender antes da hora.

**Fix:** Facilitador devolve: "Isso é crítica - guarda pra rodada certa, com as quatro partes. Aqui: o que você precisa ENTENDER?"

---

## Anti-pattern 4: Crítica à pessoa

**Sintoma:** "Você sempre complica os fluxos", "isso é típico seu", "você não pensou no mobile de novo".

**Por que é problema:** O alvo saiu do trabalho. A partir daí o autor está se defendendo como pessoa, não ouvindo sobre o trabalho - e todos os presentes aprendem que apresentar ali é perigoso. Uma ocorrência sem interrupção custa a segurança de todas as sessões seguintes.

**Fix:** Interrupção imediata e curta: "Critica o trabalho. Reformula." Sem sermão. A crítica reformulada ("esse fluxo tem 9 passos; o padrão do produto é 4") pode - e deve - manter toda a dureza do achado.

---

## Anti-pattern 5: Soft-landing como "proteção"

**Sintoma:** "Ficou super legal! Só uma coisinha boba...", sanduíche de elogio, problema grave dito como "detalhe pra pensar depois".

**Por que é problema:** Amortecedor verbal é desonestidade com cortesia. O time aprende a decodificar: elogio vira prefixo de aviso, e o elogio real perde valor. Pior - o problema grave suavizado não entra na decisão com a gravidade real, e shipa.

**Fix:** Proteção é estrutura (intenção primeiro, alvo no trabalho, nome em cada fala, autor decide), nunca diluição. O achado grave é dito preciso e completo. Se o que está funcionando merece registro, registre com a mesma precisão - não como anestesia.

---

## Anti-pattern 6: Autor defendendo em tempo real

**Sintoma:** Cada crítica recebe "mas é que o prazo...", "o PM pediu assim...", "tecnicamente não dava...".

**Por que é problema:** Depois da segunda defesa, os críticos param de criticar de verdade - não vale o atrito. A sessão vira negociação, e a fase de decisão (onde o autor tem TODO o poder) esvazia.

**Fix:** Facilitador: "Você decide na fase 4 - inclusive rejeitando. Agora escuta e anota." Responder pergunta factual, sim; defender decisão, não.

---

## Anti-pattern 7: Sessão sem decisão

**Sintoma:** "Ótima discussão, pessoal, vamos amadurecer." Fim.

**Por que é problema:** É a falha mãe. Sem decisão registrada com dono, prazo e critério, a cerimônia foi teatro - o custo (30 min × N pessoas) sem o produto. Três sessões assim e o time para de levar a review a sério.

**Fix:** A fase 4 é inegociável e tem tempo reservado. Se o timebox aperta, o facilitador corta a crítica - nunca a decisão. Formato mínimo: até 3 itens com dono/prazo/done, mais o "não mudo" com porquê.

---

## Anti-pattern 8: Decisão por comitê / review como gate

**Sintoma:** "Então estamos todos de acordo que...", votação, ou o formato institucional: "nada shipa sem passar pela review".

**Por que é problema:** Comitê que aprova dilui autoria e produz mediana - cada decisão vira o mínimo que ninguém odeia. Gate transforma a cerimônia em burocracia defensiva: autores passam a apresentar o menos possível, o mais tarde possível.

**Fix:** O autor decide, com nome, ouvindo tudo. A cerimônia informa a decisão; não a toma. Se a organização precisa de gate de qualidade, isso é outro instrumento (auditoria com critérios objetivos), não esta cerimônia.

---

## Anti-pattern 9: Crítica anônima ou coletivizada

**Sintoma:** "O feedback que chegou foi...", "o time acha que...", formulário anônimo pós-sessão.

**Por que é problema:** Sem nome, sem accountability - e sem a possibilidade de voltar na pessoa e perguntar "ainda pensa assim?". Anonimato também abriga o ataque que ninguém assinaria.

**Fix:** Toda crítica tem nome no registro. Quem não quer assinar, não entra.

---

## Anti-pattern 10: Crítica sem as quatro partes

**Sintoma:** "Achei genérico", "não me convence", "tá meio pesado" - e a sala segue em frente.

**Por que é problema:** Reação não é crítica. Sem o quê preciso + princípio + referência canônica + próximo movimento, o autor não tem nada acionável e o time não aprende vocabulário - a sessão não afia ninguém.

**Fix:** Facilitador força: "Genérico onde? Qual elemento? Que princípio isso viola? Quem resolve bem isso?" Se a pessoa não articula agora, registra como "a articular" e a vez passa.

---

## Anti-pattern 11: UI viva criticada de screenshot

**Sintoma:** A sala critica produção/preview a partir de prints estáticos colados no Figma.

**Por que é problema:** O que o browser serve não é o que o print mostra - classe órfã no bundle, foco invisível, estado de erro mudo, layout quebrando em 375px. Cerimônia sobre print de UI viva produz decisão sobre uma ficção.

---

## Anti-pattern 12: Cerimônia para pedido de veredito individual

**Sintoma:** Uma pessoa quer opinião sobre um mockup e alguém convoca reunião de 6 pessoas.

**Por que é problema:** Ferramenta errada. Veredito sobre artefato é `taste-judge` - mais rápido, mais barato, mesma dureza. Convocar cerimônia para tudo dilui o valor dela e queima o tempo do time.

**Fix:** Rotear. A cerimônia existe para trabalho que precisa de olhos múltiplos E decisão de time - não para toda crítica.

---

## Anti-pattern 13: Timebox como sugestão

**Sintoma:** "Só mais 10 minutinhos", sessão de 30 vira 75, fase de decisão engolida.

**Por que é problema:** Sem fim previsível, a crítica se espalha em conversa e a decisão evapora. E ninguém quer apresentar numa cerimônia que confisca a agenda.

**Fix:** Timebox anunciado na abertura e cumprido. O que não coube entra por escrito no registro. Estourou duas sessões seguidas? O artefato está grande demais para uma cerimônia - dividir.

---

## Anti-pattern 14: Crítica registrada sem destino

**Sintoma:** O registro lista 12 críticas; a decisão menciona 3; as outras 9 evaporam.

**Por que é problema:** Crítico que vê sua observação sumir sem resposta para de investir. O "não mudo" com porquê é o que mantém o contrato: toda crítica tem destino - ação, rejeição fundamentada, ou estacionamento declarado para o próximo estágio.

**Fix:** A fase 4 fecha o balanço completo: mudo / não mudo (porquê) / estacionado (para quando).

---

Quando em dúvida: **intenção antes de tela, pergunta antes de opinião, trabalho antes de pessoa, decisão antes do fim - e proteção é regra, nunca amortecedor.**
