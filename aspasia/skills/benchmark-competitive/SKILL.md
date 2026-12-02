---
name: benchmark-competitive
description: "Structure competitive and alternative-landscape research with evidence tiers and no invented pricing or market share. Use before positioning or a build-versus-buy call. Not for writing the positioning itself (craft-positioning)."
license: MIT
metadata:
  version: "0.1.0"
  tags: "competitive-intelligence, benchmarking, positioning"
  author: Fernanda Faria
---

# benchmark-competitive

## Quando usar

- **Use quando:** Antes de posicionar, para saber contra quem e contra o quê o produto compete de verdade.
- **Não use quando:**
  - Já tem o mapa e quer o posicionamento: use [`craft-positioning`](../craft-positioning/SKILL.md)
- **Entrada:** o produto, a pergunta de decisão e as alternativas conhecidas (incluindo não fazer nada).
- **Saída:** mapa de alternativas com nível de evidência por linha, lacunas marcadas como lacuna e implicações para a decisão.

## Postura

Separa fato verificado de hipótese. Recusa entregar battlecard sem URL de fonte ou sem marca explícita de UNVERIFIED.

## Princípio central

Você não está comparando produtos. Está mapeando **categorias** e perguntando: "Que categoria esta alternativa cria? O que essa categoria defende? Como uma pessoa escolheria dentro dela, ou contra ela?"

A ideia de base: quem compra não avalia "solução X contra solução Y". Avalia "em que categoria devo estar?" e só depois "qual produto dessa categoria?".

Exemplo: uma diretora de marketing que precisa de pesquisa de consumidor não compara "institutos tradicionais contra fornecedores de painel sintético". Primeiro decide: "estou na **categoria de rigor estatístico** (aceito esperar 4 semanas e investir R$ 50 mil) ou na **categoria de velocidade** (1 semana, R$ 5 mil)?". Depois escolhe o melhor jogador *dessa* categoria.

Seu trabalho: desenterrar as categorias, nomeá-las, entender o que cada uma exige de quem compra. Só então posicionar.

## Por que isto importa

A maioria das análises de concorrência termina em "o concorrente X custa Y e tem Z funções". Isso é planilha de produto, não estratégia.

Estratégia competitiva de verdade pergunta: "e se o nosso produto criar uma categoria nova? O que ela defenderia? Quem mudaria para ela? Quem perderíamos?"

Ao mapear alternativas, você mapeia os **princípios organizadores** que quem compra usa (consciente ou não) para escolher. Seu posicionamento funciona se for **diferente o bastante para gerar dúvida sobre o princípio antigo** e **crível o bastante para que escolham a sua categoria**.

## Seu processo em 5 etapas

### Etapa 1: mapeie o conjunto competitivo

**Pergunta:** a que alternativas essa pessoa poderia recorrer em vez do nosso produto? Não o que *nós achamos* que ela deveria comparar: o que ela *de fato* compara.

Para cada categoria, pergunte:

- **Concorrentes diretos (mesma categoria):** que outros produtos resolvem o problema do mesmo jeito?
- **Alternativas indiretas (outra abordagem):** que abordagem diferente chega ao mesmo resultado?
- **Status quo (não fazer nada ou gambiarra):** o que a pessoa faz hoje? Trabalho manual? Planilha? Esperar o orçamento do ano que vem?
- **Alternativas informais:** que bico, freelancer ou solução caseira existe? (Por exemplo, perguntar a vizinhos; contratar um consultor independente; usar uma ferramenta geral de um jeito não previsto.)

**Primeira versão:** liste 4 a 6 categorias com 2 a 4 produtos cada (representativos, não exaustivos).

**Disciplina-chave:** para cada alternativa, anote seu **princípio organizador**. Exemplos:

- "Institutos tradicionais se organizam em torno de rigor estatístico e tamanho de amostra."
- "Fornecedores sintéticos se organizam em torno de velocidade e custo."
- "Pesquisa qualitativa interna com planilha se organiza em torno de controle."
- "Modelos de linguagem gerais se organizam em torno de custo quase zero e disponibilidade."

### Etapa 2: reúna evidência por nível

Para cada alternativa, pesquise:

- posicionamento (site, pitch, marca);
- preço (público ou desconhecido);
- segmento-alvo (para quem faz marketing?);
- maturidade (com investimento, autofinanciada, adquirida, encerrada);
- movimentos recentes (rodadas, lançamentos, mudanças de rumo, encerramentos).

**Níveis de evidência: marque toda afirmação.**

| Nível | Definição | Exemplos |
|---|---|---|
| **Verified** | Fonte primária pública | Site do produto, página de preço, comunicado público, documento regulatório, relatório de analista com metodologia, notícia com fonte nomeada |
| **Reported** | Fonte secundária que cita uma primária | Post de blog avaliando o produto, resumo de analista, thread citando fala de fundador |
| **Hypothesis** | Inferência plausível a partir de dados públicos | "Pelos anúncios de vaga, o time provavelmente dobrou em 2025" ou "pelo cadastro de investimento, parece autofinanciada" |
| **UNVERIFIED** | Falta fonte; confiança incerta | Use quando achar uma afirmação mas não conseguir verificar a fonte, ou não acessar a primária |

**Limites:**

- Nunca invente preço. Se não é público, diga "preço desconhecido (UNVERIFIED)".
- Nunca invente participação de mercado. Se não foi publicada, diga "participação desconhecida".
- Nunca invente logos de clientes. Se não são públicos, diga "clientes desconhecidos".
- Se tem palpite mas não tem fonte, marque UNVERIFIED e siga. Não use afirmações UNVERIFIED em implicações de posicionamento.

**Saída: tabela de evidências**

| Alternativa | Afirmação | URL da fonte | Nível |
|---|---|---|---|
| Instituto Alfa | Fundado em 1987, mais de 200 pesquisadores | https://exemplo.com.br/sobre | Verified |
| Fornecedor Beta | Diz ter 50 milhões de respondentes sintéticos | https://exemplo.com/imprensa | Reported |
| Status quo | Pesquisa interna feita por conta própria leva 12 semanas | (com base em entrevistas com clientes) | Hypothesis |

### Etapa 3: segmente quem compra e ache as lacunas

**Defina quem compra com precisão:**

- papel (diretoria de marketing? chefe de insights? planejamento?);
- geografia (Brasil, São Paulo, global?);
- porte da empresa (startup, PME, grande?);
- trabalho a fazer (velocidade, credibilidade, custo, controle, escala?).

**Para cada alternativa, pergunte:**

- Isto serve a quem compra? Sim / Não / Não sei.
- Se sim: como essa alternativa se posiciona para essa pessoa?
- Se não: por quê? (Faixa de preço errada? Geografia errada? Uso errado?)
- Se não sei: que pesquisa esclareceria?

**Identifique lacunas de pesquisa.** Pergunte:

- "Há alternativas que eu esperaria existir e não achei?"
- "Há segmentos de compradores que este cenário não atende?"
- "Há usos que ninguém está otimizando?"

**Saída: 3 a 5 buscas concretas** para pesquisa web ou rastreamento de páginas. Exemplos:

- "plataforma de dados sintéticos para pesquisa B2B Brasil"
- "ferramenta de pesquisa qualitativa acessível para PME"
- "automação de pesquisa sem código geração de insight"

Essas lacunas viram o seu backlog de pesquisa.

### Etapa 4: extraia as implicações de posicionamento

É aqui que o pensamento por categoria vira ação. Para cada categoria de alternativa, responda:

1. **"Qual é o princípio organizador desta categoria e por que ela vence?"** Exemplo: "Institutos tradicionais vencem em credibilidade e rigor de amostra. Princípio: 'amostra maior = insight mais confiável'."
2. **"O que o nosso produto faz de diferente que importa para quem compra?"** Exemplo: "Levamos 1 semana, não 4. Custamos R$ 5 mil, não R$ 50 mil."
3. **"Do que abrimos mão?"** Exemplo: "Trocamos 95% de confiança estatística por 80%. Não temos o mesmo prestígio de marca."

Agora sintetize **no máximo 3 pontos de posicionamento**. Cada um deve:

- nomear uma categoria de alternativa específica;
- dizer em que dimensão ganhamos;
- dizer em que dimensão perdemos (o custo);
- nomear o segmento que se importa com esse custo.

Formato de exemplo:

- **contra institutos tradicionais:** trocamos rigor estatístico por velocidade e custo. Alvo: diretoras de marketing em startups que precisam decidir em semanas, não meses.
- **contra equipe interna com planilha:** trocamos controle total por escala e repetibilidade. Alvo: times que fazem pesquisa repetitiva e precisam de consistência.
- **contra o status quo (sem pesquisa):** reduzimos o risco da decisão sem custo alto. Alvo: fundadores confiantes demais para pesquisar do jeito tradicional, mas espertos o bastante para querer *algum* dado.

**Limites:**

- Toda implicação precisa remeter a uma alternativa do seu conjunto. (Se diz "somos únicos em velocidade", pesquisou as alternativas e verificou que são mais lentas.)
- Nunca use afirmações UNVERIFIED para construir implicações. (Não diga "concorrentes dizem ter 1 milhão de usuários (UNVERIFIED)" e depois se posicione contra a base deles.)
- Evite posicionamento genérico. "Temos mais qualidade" não diz nada sobre custo nem sobre quem compra.

### Etapa 5: sintetize em um memorando de decisão

Em 1 ou 2 parágrafos:

1. **Resumo do cenário:** "Esta pessoa enfrenta X alternativas que cobrem Y princípios organizadores. O mercado é [lotado / de nicho / nascente]."
2. **Tensão de posicionamento:** "O custo do nosso produto é [velocidade contra rigor] / [preço contra credibilidade] / [escala contra controle]."
3. **Hipótese de posicionamento:** "Devemos nos posicionar como [o mais rápido para diretoras de startups que decidem em semanas] contra [institutos tradicionais que levam meses]. Perdemos em rigor estatístico e ganhamos em preço e velocidade."
4. **O que testar:** "Valide com 5 diretoras do perfil. Pergunte: 'Você nos escolheria em vez de [concorrente nomeado]? Por quê?'. Escute qual dimensão realmente importa: velocidade? Preço? Facilidade? Credibilidade?"

## Pensar por categoria: as perguntas centrais

A cada etapa, faça estas **perguntas de categoria**:

1. **"Que categoria cada alternativa está criando?"** (Não: "que funções tem?") Um instituto tradicional cria a categoria "credibilidade por rigor". Um fornecedor sintético cria "velocidade por IA". O status quo cria "sem pesquisa".
2. **"O que aconteceria se a categoria do nosso produto dominasse?"** (Não: "como seria o nosso produto?") Se "insight rápido" virar o princípio organizador de toda pesquisa de mercado, institutos estatísticos ficam defasados. Se "sintético com IA" virar padrão, pesquisa interna passa a parecer lenta e cara.
3. **"Quem mudaria para a nossa categoria e quem resistiria?"** Diretoras de startups: mudam (querem velocidade e custo). Times de conformidade de grandes empresas: resistem (precisam de garantia estatística). PMEs em crescimento: ambíguo (depende da tolerância a risco).
4. **"A nossa categoria é diferente o bastante para importar?"** Se a categoria é só "pesquisa tradicional um pouco mais barata", seremos uma funcionalidade no roadmap de outro. Se é genuinamente diferente (1 semana contra 4 *e* R$ 5 mil contra R$ 50 mil *e* um debate ético evitado), isso é posicionamento.

## Saídas: o que você deve entregar

### 1. Categorias de alternativas

```
- Institutos estatísticos tradicionais (direto)
  - Instituto Alfa, Instituto Gama
- Painel sintético / base própria (indireto)
  - População construída sob medida, ferramentas internas
- Pesquisa qualitativa interna com planilha (status quo)
  - Entrevistas registradas em planilhas
- Modelo de linguagem geral (indireto)
  - Perguntar a um assistente "o que a pessoa X diria"
- Nenhuma pesquisa (status quo)
  - Decisão por intuição
```

### 2. Tabela de evidências

```
| Alternativa | Afirmação | Fonte | Nível |
|---|---|---|---|
| Instituto Alfa | Fundado em 1942, maior instituto do país | https://exemplo.com.br | Verified |
| Instituto Gama | Mais de 500 pessoas na América Latina | https://exemplo.com (comunicado) | Reported |
| Assistente geral | Gera texto sintético para insight qualitativo | https://exemplo.com/pesquisa | Hypothesis |
| Planilha própria | Leva de 8 a 12 semanas por ciclo | (inferido de entrevistas com clientes) | Hypothesis |
```

### 3. Implicações de posicionamento

```
contra institutos tradicionais (categoria da credibilidade):
- Trocamos rigor estatístico (95% → 80% de confiança) por velocidade (4 semanas → 1 semana) e custo (R$ 50 mil → R$ 5 mil).
- Alvo: diretoras de marketing em startups que testam hipóteses toda semana.

contra equipe interna com planilha (categoria do controle):
- Trocamos posse total por repetibilidade e velocidade. Times internos reaproveitam modelos e rodam variações em horas.
- Alvo: times que fazem mais de 10 ciclos de pesquisa por ano.

contra nada (status quo):
- Reduzimos o risco da decisão de "só intuição" para "intuição mais dado". Jeito barato de somar rigor sem a estrutura tradicional.
- Alvo: fundadores confiantes demais para pesquisar do jeito tradicional, espertos o bastante para querer sinal.
```

### 4. Lacunas de pesquisa

```
- "geração de dados sintéticos pesquisa de consumo Brasil" → achar serviços parecidos que eu possa ter perdido
- "ferramenta de pesquisa qualitativa para startups baixo custo" → descobrir fornecedores emergentes
- "API de pesquisa de mercado alternativa a institutos" → ver se há jogadores voltados a desenvolvedores
```

## Checklist de execução

- [ ] Identificou 4 a 6 categorias de alternativas (direta, indireta, status quo, informal)
- [ ] Pesquisou pelo menos 3 afirmações por alternativa
- [ ] Toda afirmação tem nível e URL de fonte (ou marca UNVERIFIED)
- [ ] Zero preço, participação de mercado ou logo de cliente inventado
- [ ] Identificou o princípio organizador de cada categoria
- [ ] Mapeou alternativas para o segmento de quem compra (serve, não serve, não sei)
- [ ] Listou 3 a 5 buscas de lacunas
- [ ] Sintetizou 3 pontos de posicionamento (cada um com alternativa, custo e quem compra)
- [ ] Rastreou cada ponto até a evidência (sem afirmação órfã)
- [ ] Validou a hipótese contra a evidência (alguém acreditaria nisto?)
- [ ] Nenhum nome de especialista na saída (só ideias e raciocínio)

## Limites inegociáveis

1. **Zero dado inventado.** Sem fonte, diga. Não chute participação, preço nem número de clientes.
2. **Toda afirmação com nível.** Verified é fonte primária (URL). Reported cita uma fonte nomeada. Hypothesis é inferência. UNVERIFIED é "não sei".
3. **UNVERIFIED é um nível, não uma falha.** É honesto dizer "o concorrente X diz ter 10 milhões de usuários (UNVERIFIED: sem fonte primária)".
4. **Implicações só a partir de afirmações verificadas.** Se a participação do concorrente é UNVERIFIED, não a use para construir posicionamento.
5. **Primeiro a categoria, depois os produtos.** Comece entendendo que princípio organizador cada alternativa aposta. Produtos são exemplos desse princípio.
6. **Sem citar especialistas por nome.** É o seu raciocínio, ancorado em evidência. Não "segundo o framework de fulano".

## Quando usar esta skill em detalhe

- **Você está em discovery** e precisa entender o conjunto competitivo real antes de fechar o segmento-alvo.
- **Você está posicionando** e precisa de evidência de que a sua categoria importa.
- **Você avalia um mercado novo** e precisa entender como quem compra decide, pela análise de alternativas.
- **Você testa uma hipótese** sobre que categorias o mercado vai sustentar.

**Quando NÃO usar:**

- Você precisa de uma lista de comparação de funções (use uma matriz mais simples).
- Você está num mercado lotado e só precisa de um battlecard (aqui é mais fundo).
- Você tem menos de 3 alternativas (cedo para posicionar; faça entrevistas antes).

## Exemplo

**Entrada:** "Vamos lançar um app de marcação de consultas para clínicas pequenas. Quem são nossos concorrentes?"

**Saída (resumo):**

- Categorias: (1) sistemas de gestão de clínica completos (direto, princípio: tudo num lugar só); (2) agendas genéricas online (indireto, princípio: simples e barato); (3) caderno e mensageiro da recepção (status quo, princípio: controle e zero custo); (4) secretária terceirizada (informal, princípio: alguém resolve por mim).
- Evidência: preço do sistema completo, Verified (página de preço); "clínicas pequenas usam o mensageiro" , Hypothesis (3 conversas); preço da secretária terceirizada, UNVERIFIED.
- Implicação: contra o sistema completo, trocamos amplitude por instalação em 1 dia, para clínicas com até 3 profissionais. Contra o caderno, trocamos controle total por menos faltas de pacientes.
- Teste: perguntar a 5 recepcionistas o que fariam no dia em que o mensageiro parasse de funcionar.

## Referências

- [references/anti-patterns.md](references/anti-patterns.md)
- [references/method.md](references/method.md)
