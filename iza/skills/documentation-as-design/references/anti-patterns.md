# Anti-patterns - documentation-as-design

> Modos de falha de documentação tratados como o que são: bugs de UX.
> Cada um com sintoma, por que quebra o leitor, e o fix.

---

## Anti-pattern 1: Doc escrita para quem já sabe

**Sintoma:** A página assume vocabulário interno, siglas do time, contexto de quem estava na reunião. O autor entende perfeitamente; o recém-chegado abre, não reconhece nada, fecha e vai perguntar no chat.

**Por que é problema:** Doc é interface para quem CHEGA. Escrever para quem já sabe é escrever diário - a doc funciona como memória do autor e falha como produto. O custo aparece como pergunta repetida no chat e onboarding lento.

**Fix:** Definir o leitor antes de escrever ("dev no primeiro dia, chega pela busca") e testar com uma pessoa que não escreveu: ela chega à resposta sem ajuda? Cada sigla na primeira ocorrência tem expansão ou link.

---

## Anti-pattern 2: Título que descreve o assunto, não a pergunta

**Sintoma:** "Considerações gerais de setup", "Arquitetura e contexto", "Notas sobre o fluxo de pagamento".

**Por que é problema:** O leitor chega pela busca com uma pergunta nas palavras dele. Título-assunto força abrir a página para descobrir se ela serve - multiplicado por 15 páginas, é a tarde perdida.

**Fix:** Título = a pergunta que a página responde, como o leitor formularia: "Como rodar o projeto localmente", "Quando usar Modal vs Drawer", "O pagamento falhou: por onde começar".

---

## Anti-pattern 3: Itinerário sem mapa

**Sintoma:** A doc inteira é passo a passo numerado. Funcionou até a UI mudar o nome do botão do passo 4 - agora o leitor está no passo 4, perdido, sem nenhum conceito para se orientar.

**Por que é problema:** Passos são frágeis (uma mudança quebra a sequência) e tratam o leitor como executor: ele termina a tarefa sem entender o terreno, e a próxima situação imprevista o derruba. Escala instrução; não escala entendimento.

**Fix:** Estruturar o terreno (conceitos, fronteiras, invariantes, onde mora cada decisão) e apoiar nele itinerários CURTOS para as tarefas frequentes. Todo passo a passo aponta para o mapa: "se algo não bater, o modelo está em X".

---

## Anti-pattern 4: Prosa que descreve o que um exemplo mostraria

**Sintoma:** Três parágrafos explicando como configurar o componente, nenhum bloco de código. Ou o inverso disfarçado: exemplo de 4 linhas sem imports que não roda copiado.

**Por que é problema:** Prosa descritiva é cara de ler, ambígua e indetectável quando desatualiza. Exemplo que roda é verificável - e exemplo quebrado GRITA, prosa defasada sussurra mentira por meses.

**Fix:** Exemplo executável primeiro: completo (imports, contexto mínimo), copiável, testado contra a versão atual. A prosa que sobrevive é a que o código não diz: por quê, quando não, trade-off.

---

## Anti-pattern 5: Doc de componente sem "quando NÃO usar"

**Sintoma:** A página do componente tem descrição, props e um exemplo feliz. Nada sobre os cenários vizinhos que parecem caso dele mas pedem outro componente.

**Por que é problema:** A decisão mais cara do leitor é a escolha ENTRE componentes - e a doc silencia exatamente aí. Cada designer/dev decide por vibes, e a inconsistência que o design system existia para matar volta pela porta da doc.

**Fix:** Seção "Quando NÃO usar" obrigatória, com o componente certo e o critério objetivo: "mais de 5 opções → Select, não RadioGroup"; "confirmação destrutiva → Dialog, não Toast".

---

## Anti-pattern 6: Componente documentado só com conteúdo perfeito

**Sintoma:** Todos os exemplos usam "Ana Silva", título de 3 palavras, lista com 4 itens bem-comportados.

**Por que é problema:** O conteúdo real tem nome de 40 caracteres, lista vazia e erro de rede. A doc que só mostra o caso perfeito mente sobre o comportamento do componente - e o leitor descobre em produção.

**Fix:** Seção de limites com conteúdo hostil: texto longo, vazio, erro, loading. Estados mostrados, não descritos.

---

## Anti-pattern 7: Getting Started que começa pela arquitetura

**Sintoma:** A página de início abre com histórico do projeto, diagrama de módulos e filosofia de design. O primeiro comando executável está na dobra três.

**Por que é problema:** Quem chega no Getting Started quer RODAR. A arquitetura responde uma pergunta que ele ainda não fez - e cada parágrafo antes do primeiro comando é atrito exatamente no momento de maior boa vontade do leitor.

**Fix:** Pirâmide invertida: comando/resultado no topo, funcionando em minutos; arquitetura e filosofia linkadas para depois do primeiro sucesso.

---

## Anti-pattern 8: Wiki-pilha - 40 páginas planas

**Sintoma:** Dezenas de páginas no mesmo nível, nomeadas por quem criou ("Notas da migração", "Doc do Pedro", "Novo fluxo v2 FINAL"), ordenadas por data de criação.

**Por que é problema:** Sem hierarquia por jornada, a única navegação é a busca - e a busca devolve as 4 versões defasadas junto com a atual, sem dizer qual vale.

**Fix:** Reorganizar por jornada do leitor (começar / fazer X / entender Y / resolver problema), máximo 2 níveis, uma página canônica por assunto, e obituário com redirect para as defasadas.

---

## Anti-pattern 9: Doc que mente (divergência silenciosa)

**Sintoma:** O screenshot mostra a UI de dois redesigns atrás; o passo 3 referencia um menu que não existe; o exemplo usa a API antiga.

**Por que é problema:** É o pior estado possível - pior que não ter doc. Uma página mentindo queima a confiança em TODAS: o leitor passa a conferir tudo no código-fonte, e a doc vira custo sem retorno. Confiança de doc não degrada por página, degrada por sistema.

**Fix:** Divergência é achado de prioridade máxima, sempre. Prevenção é design: doc perto do que descreve, atualização no mesmo commit/PR que muda o comportamento, exemplos em CI, data de revisão visível.

---

## Anti-pattern 10: Manutenção como boa vontade

**Sintoma:** "A gente atualiza a doc quando sobrar tempo." Dono: "o time". Última revisão: desconhecida.

**Por que é problema:** Doc sem dono e sem gatilho diverge por padrão - não por negligência de alguém, mas por design de ninguém. "Do time" é de ninguém; "quando sobrar tempo" é nunca.

**Fix:** Manutenção como parte do sistema: dono nomeado por página, gatilho de atualização (mesmo commit), sinal de frescor visível, regra de expiração declarada. Sem dono disposto a assinar, a página não nasce.

---

## Anti-pattern 11: Documentar tudo como meta

**Sintoma:** "Antes do launch, documentação completa de todos os módulos." Sprint inteira de escrita; seis meses depois, 80% das páginas nunca abertas e metade defasada.

**Por que é problema:** Cada página é passivo de manutenção. Completude produz volume, não resposta - e o volume defasado enterra as páginas que importam na busca.

**Fix:** Curadoria por evidência: tickets de suporte, perguntas repetidas, o que trava o onboarding. Escrever primeiro (e só) as páginas com leitor comprovado e dono nomeado.

---

## Anti-pattern 12: Doc duplicando a superfície do produto

**Sintoma:** A doc externa explica o que cada campo do formulário significa - enquanto o produto tem tooltip, placeholder e empty state dizendo outra coisa (ou nada).

**Por que é problema:** Duas fontes para a mesma resposta divergem sempre. E se o leitor precisa sair do produto para entender um campo, o bug é da interface - a doc está compensando (e escondendo) uma falha de design.

**Fix:** A resposta mora o mais perto possível do momento da pergunta: microcopy, tooltip, empty state no produto; a doc externa cobre o que não cabe na interface (conceito, decisão, integração). Fonte única para cada resposta.

---

## Anti-pattern 13: Release notes como lista de commits

**Sintoma:** "Changelog: fix #4123, refactor do módulo X, bump de dependências."

**Por que é problema:** Release note é doc para quem ADOTA, não diário de quem fez. O leitor quer três respostas: o que muda para mim, o que quebra, quando. Lista de commits não responde nenhuma.

**Fix:** Estrutura por impacto no adotante: o que muda (com exemplo antes/depois quando visual), o que quebra e a migração, desde quando. Commits linkados no fim, para quem precisar da arqueologia.

---

## Anti-pattern 14: Doc de API pura tratada como superfície de design

**Sintoma:** O time pede "aplica UX writing na referência de endpoints do serviço de billing" - e alguém reescreve payload por payload em tom amigável.

**Por que é problema:** Ferramenta errada. Referência de API tem contrato próprio (precisão, exaustividade, geração a partir do código-fonte) e dono próprio (eng). "Melhorar" payload com voz de marca degrada a precisão sem ganhar leitor.

**Fix:** Rotear para o tech writing de eng. A fronteira: "qual o shape do payload?" é eng; "quando uso este componente?" é design. A doc de componente pode CONTER referência de props - o entorno decide.

---

Quando em dúvida: **a pergunta de quem chega antes da estrutura, o mapa antes dos passos, o exemplo antes da prosa, o "quando não" antes do catálogo - e doc que mente é bug de prioridade máxima.**
