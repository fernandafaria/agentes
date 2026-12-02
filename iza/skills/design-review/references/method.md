# Method - design-review

> Operacional: como estruturar, facilitar e diagnosticar a cerimônia de crítica de design em time.
> A cerimônia produz duas coisas: olho coletivo mais afiado e UMA decisão registrada com dono.

---

## O que esta skill é - e a divisão com as vizinhas

| Superfície | Quem cuida |
|---|---|
| Facilitação da cerimônia de crítica em time (estrutura, papéis, proteção do designer, pedagogia) | **design-review** (esta skill) |
| Veredito individual sobre artefato (mockup, screenshot, spec) - SHIP/ITERATE/REJECT por princípio | `taste-judge` |
| Prática diária de crítica como hábito (crit de 15min, cadência, silent round) | `design-ritual` |

`design-ritual` é o hábito - a repetição diária que desenvolve taste. `design-review` é a cerimônia - um trabalho específico, num estágio declarado, caminhando para uma decisão. Os dois compartilham DNA (vocabulário preciso, crítica nomeada, decisão sobre consenso); diferem no propósito da sessão: lá o ritual é o produto, aqui a decisão é o produto.

---

## Pré-condições

- [ ] Autor definido e presente. Sem autor na sala, não há cerimônia - há fofoca técnica.
- [ ] Papéis atribuídos: autor, facilitador, 3-6 críticos, escriba (rotativo).
- [ ] Estágio do trabalho conhecido pelo autor (direção vs execução) - ele vai declarar na abertura.
- [ ] Timebox na agenda: 30min padrão / 20min comprimida / 45min profunda.
- [ ] Canal de registro aberto (doc, thread) - a decisão precisa sobreviver à reunião.

---

## A cerimônia, minuto a minuto (formato padrão, 30 min)

### Abertura do facilitador (1 min)

> "Isso não é aprovação. O trabalho continua sendo do [autor] quando a gente sair daqui.
> Ordem: intenção, perguntas, crítica, decisão.
> Crítica mira o trabalho - sempre. Cada fala tem nome. 'Tá meio estranho' não existe aqui.
> [Autor], sua intenção - sem mostrar tela ainda."

### Fase 1 - Intenção (3 min, autor fala, telas fechadas)

O autor responde, nessa ordem:

1. **Problema e público:** o que este trabalho ataca, para quem.
2. **A frase:** o que o trabalho está tentando dizer, em uma frase. Se o autor não consegue formular, a sessão já achou o primeiro problema.
3. **Estágio:** direção ou execução.
4. **Pedido:** que tipo de crítica ele quer hoje. O facilitador vai usar isso para cortar crítica fora de estágio.

Por que intenção antes de telas: o pixel sequestra a conversa. Mostrou tela primeiro, a sala critica cor de botão em trabalho que precisa de crítica de direção. A intenção fixa o contrato da sessão - e devolve ao autor o controle sobre os termos em que será criticado.

### Fase 2 - Perguntas (5 min, telas abertas, só entendimento)

- Trabalho aparece. Um minuto de olhar em silêncio antes da primeira pergunta.
- Rodada aberta de perguntas de entendimento. Teste do facilitador para cada pergunta: *ela pede informação ou entrega julgamento?* "Por que três ações nesse card?" é pergunta. "Você não acha que três ações é demais?" é opinião fantasiada - o facilitador devolve: "guarda pra rodada de crítica, reformulada como achado".
- O escriba anota as perguntas que o trabalho não respondeu sozinho - cada uma é um dado sobre clareza.

### Fase 3 - Crítica (15 min, nomeada, quatro partes)

Um crítico por vez, chamado pelo facilitador. Estrutura de cada fala:

```
[Nome]: O quê (preciso) → Por quê (princípio) → Referência (produto canônico) → Próximo movimento (sugestão)
```

Regras ativas do facilitador:

- **Precisão forçada.** "Meio confuso onde? Qual elemento? O que exatamente nele?" Vago não entra no registro.
- **Alvo fixo.** Crítica à pessoa ("você sempre...") é interrompida na hora: "critica o trabalho. Reformula." Sem sermão, sem constrangimento prolongado - a regra corrige, não humilha.
- **Estágio respeitado.** Trabalho em estágio de direção não recebe crítica de kerning; o facilitador estaciona: "execução - registrado para quando a direção fechar."
- **Autor escuta.** Responde pergunta de fato ("isso é dado real ou mock?"), não defende decisão. "O prazo era curto" e "o usuário pediu assim" são defesas - o facilitador corta: "você decide na fase 4; agora escuta."
- **Divergência registrada, não resolvida.** Dois críticos discordam? O escriba registra os dois nomes e as duas posições. Consenso não é objetivo.

### Fase 4 - Decisão (7 min, autor decide, escriba registra)

O autor declara:

```
Mudo:      [máx. 3 itens, cada um com]
  Dono:        [nome]
  Prazo:       [data]
  Done quando: [critério visível e testável]

Não mudo:  [críticas ouvidas e rejeitadas - 1 linha de porquê cada]
```

- Rejeitar crítica com razão declarada é saudável e esperado. O que não existe é ignorar em silêncio: toda crítica registrada recebe destino (vira ação, ou é rejeitada com porquê, ou é estacionada para o próximo estágio).
- Mais de 3 ações = checklist; o facilitador força priorização.
- O facilitador fecha lendo a decisão em voz alta. Fim. Sem "só mais uma coisa".

---

## Variações

### Comprimida (20 min - ship amanhã)

Intenção 2 / perguntas 3 / crítica 10 / decisão 5. Máximo 4 críticos. O facilitador declara na abertura que o escopo é só o que bloqueia o ship - o resto entra por escrito no registro.

### Profunda (45 min - direção, redesign, multi-tela)

Intenção 5 / perguntas 8 / crítica 22 / decisão 10. Silêncio inicial de 3 minutos com o trabalho aberto antes das perguntas. Nunca passar de 60 - acima disso é workshop, outra ferramenta.

### Assíncrona (time distribuído)

1. Autor posta intenção (as 4 partes) SEPARADA do artefato - leitores confirmam que leram a intenção antes de abrir as telas (dois posts, na ordem).
2. Janela de perguntas (4h) - autor responde no thread.
3. Janela de crítica (4h) - cada crítica com nome e as quatro partes, por escrito.
4. Autor posta a decisão no mesmo formato da fase 4. Sync opcional de 10 min só para divergências.

### Sala grande (8+)

Dividir em grupos de 3-6 criticando o mesmo artefato; autor circula ouvindo. Reconvocar só para a fase 4 - as diferenças entre grupos são o achado mais interessante.

---

## Diagnóstico de review quebrada (Modo 3)

Ao receber transcript/relato, procurar nesta ordem (as mais destrutivas primeiro):

1. Sessão terminou sem decisão com dono? → a falha mãe; tudo o mais é secundário.
2. Autor abriu com telas, sem intenção? → crítica descalibrada garantida.
3. Crítica atingiu pessoa e ninguém interrompeu? → segurança estrutural rompida; próxima sessão começa relembrando a regra.
4. Opiniões antes de qualquer pergunta? → sala criticou trabalho imaginário.
5. Elogio-sanduíche / "interessante mas..."? → time aprendeu a decodificar; recalibrar: precisão sem amortecedor.
6. Feedback anônimo ou "o time acha"? → sem nome, sem registro.
7. Autor defendeu cada ponto? → ninguém mais criticou de verdade depois da segunda defesa.
8. Timebox estourou? → conversa sem fim é sintoma, checar se a fase 4 existia na agenda.

Cada achado do diagnóstico sai com: padrão violado + por que quebra a cerimônia + intervenção literal para a próxima sessão (a frase que o facilitador vai dizer).

---

## Métricas de saúde (após 4-5 cerimônias)

1. **Taxa de conclusão das ações** ≥ 70%? Abaixo disso, ações grandes demais ou critérios vagos.
2. **"Não mudo" aparece nas decisões?** Autor que nunca rejeita crítica não está decidindo - está obedecendo.
3. **Perguntas da fase 2 diminuindo por artefato?** Sinal de que os trabalhos estão comunicando melhor sozinhos.
4. **Crítica pessoal caiu a zero interrupções?** A regra internalizou.
5. **Alguém pediu para apresentar?** O sinal máximo: a cerimônia protege o suficiente para ser desejada, e afia o suficiente para valer o risco.
