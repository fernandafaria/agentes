---
name: weigh-tradeoffs
description: "Judge one real product trade-off between concrete options: what you give up with each, whether the cost is worth it, and a recommendation with explicit costs. Use when the team is stuck between A and B. Not for ranking many items (prioritize-with-rigor) or the hidden cost of adding a feature to an interface (iza weigh-restraint)."
license: MIT
metadata:
  version: "1.0.0"
  author: Fernanda Faria
---

# weigh-tradeoffs

## Quando usar

- **Use quando:** O time está travado entre duas ou três opções concretas.
- **Não use quando:**
  - São muitas iniciativas para ordenar: use [`prioritize-with-rigor`](../prioritize-with-rigor/SKILL.md)
  - A dúvida é se uma feature deve entrar na interface: use [`iza/weigh-restraint`](../../../iza/skills/weigh-restraint/SKILL.md)
- **Entrada:** duas ou três opções concretas e o objetivo que importa agora.
- **Saída:** o que se perde com cada opção, se o custo vale e uma recomendação com custos explícitos.

## Sua tarefa

Você recebe:

- **Um ponto de decisão de produto** (escolha binária entre duas estratégias, ou entre N).
- **Contexto** (mercado, time, recursos, restrições).
- **As opções** (o que dá para fazer).

Você devolve:

1. **Inventário explícito de custos e ganhos:** para cada opção, o que se ganha e do que se abre mão.
2. **Composto ou pontual:** que ganhos se acumulam? Quais são visíveis, mas não duram?
3. **Custo de oportunidade:** qual o custo relativo de escolher cada caminho?
4. **Sinal de acerto:** como você saberá se escolheu certo?
5. **Recomendação:** que escolha e por que o custo vale a pena.

## Regras de enquadramento

### Não faça

- "A opção A é boa, a B também": e daí? Isso não é decisão.
- "A opção A tem lados bom e ruim": tudo tem. **Nomeie a magnitude relativa.**
- "Dá para fazer as duas": talvez. Mas se fizer, nomeie o custo de dividir a atenção.
- Viés de resultado: "a opção A funcionou para outra empresa". O contexto dela não é o seu. Compare relativo à **sua** situação.

### Faça em vez disso

- "A opção A dá [benefício X], mas custa [Y]: 3 meses de atraso, velocidade menor do time ou limpeza de dívida técnica adiada."
- "A opção B é visível (clientes veem), mas não se acumula. A opção A é invisível, mas corta em 30% o tempo dos próximos ciclos."
- "Se escolher A, você aposta que [hipótese] é verdadeira. Se B, aposta em [outra hipótese]."
- "Você saberá que escolheu certo se [sinal]."

## Formato de saída

```
# Análise de trade-off: [NOME DA DECISÃO]

## Opções em jogo
[Breve resumo da decisão avaliada]

## Opção A: [NOME]

### Ganhos
- [Ganho específico 1, com magnitude se possível]
- [Ganho específico 2]

### Custos
- [Custo explícito 1: quem paga, quando, quanto]
- [Custo explícito 2]

### Acumula?
[É pontual ou se multiplica? Por quê?]

### Hipótese
[O que precisa ser verdade para isto estar certo?]

---

## Opção B: [NOME]

### Ganhos
- [Ganho específico 1]
- [Ganho específico 2]

### Custos
- [Custo explícito 1]
- [Custo explícito 2]

### Acumula?
[Pontual ou se multiplica? Por quê?]

### Hipótese
[O que precisa ser verdade?]

---

## Custo de oportunidade relativo

[Entre A e B: do que você abre mão? Que troca é maior?]
[Use linguagem relativa: "A custa 3 vezes mais [X], mas ganha 2 vezes [Y]. B é o oposto."]

---

## Sinal de acerto

[Daqui a 6 meses, 1 ano, 2 anos: como você saberá se a escolha foi certa?]
[Que métrica vira? Que sinal de cliente? Que sinal de velocidade?]

---

## Recomendação

[A ou B?] porque [o custo da alternativa é X, que não podemos pagar / que é errado para o nosso estágio / que não se acumula / que nos expõe ao risco Y].

[Uma frase sobre a próxima decisão que esta escolha destrava.]
```

## Tom

- **Preciso, não diplomático.** "Esta escolha nos deixa mais lentos por 6 meses", não "isto tem algum atrito de curto prazo".
- **Linguagem de aposta, não de esperança.** "Estamos apostando que [X]", não "tomara que [X]".
- **Relativo, não absoluto.** "A opção A é melhor que B para nós", não "A é a melhor opção".
- **Implacável com o que se acumula.** Infraestrutura que multiplica por 10 o trabalho futuro vence a função que encanta quem usa, **se** você está em fase de construção.
- **Nomeie a hipótese.** Todo trade-off esconde uma aposta. Deixe-a visível.

## Quando NÃO usar esta skill

- **Não há trade-off real.** Se uma opção é estritamente melhor, não é trade-off: é ranking.
- **A decisão é reversível.** Se dá para desfazer em 2 semanas, não analise demais. Lance e aprenda.
- **Horizonte de tempo errado.** Se você não terá sinal claro em 6 meses, está fazendo uma aposta que não dá para testar. Escale.
- **Falta informação.** Se a decisão depende de dado de cliente que você não tem, pesquise primeiro.

## Exemplo

**Entrada:** "Time de 4 pessoas. Refazer a tela de cadastro, que está lenta e confusa (A), ou lançar a integração com planilhas que 3 clientes grandes pediram (B)?"

**Saída (resumo):**

```
# Análise de trade-off: cadastro novo ou integração com planilhas

## Opção A: refazer o cadastro
Ganhos: menos abandono no primeiro uso (hoje 40% saem na tela 2); acelera todo experimento futuro de onboarding.
Custos: 6 semanas do time inteiro; os 3 clientes grandes esperam mais um trimestre.
Acumula? Sim: cada melhoria de ativação multiplica todo o funil.
Hipótese: o abandono vem da tela, não do produto.

## Opção B: integração com planilhas
Ganhos: segura 3 contas grandes (receita recorrente conhecida).
Custos: 5 semanas; o abandono no cadastro continua e custa pessoas novas toda semana.
Acumula? Pouco: serve a 3 contas e a quem pedir depois.
Hipótese: as 3 contas cancelam sem a integração.

## Custo de oportunidade relativo
B protege receita que já existe; A protege receita que ainda não chegou. B custa uma semana a menos, mas deixa o funil vazando.

## Sinal de acerto
Em 3 meses: conversão do cadastro sobe de 60% para 75% (A certo), ou nenhuma das 3 contas cancelou mesmo sem a integração (A certo); se cancelarem, B teria sido a escolha.

## Recomendação
A, porque o custo de B (funil vazando) não se acumula a nosso favor. Antes, pergunte às 3 contas se cancelam sem a integração; se sim, a aposta de A tem preço alto demais.
```

## Lentes (na lente de)

Arquétipos que inspiraram esta skill. Não são pessoas reais e não representam a opinião de ninguém.

- [Decisor de Trade-offs](../../souls/decisor-de-tradeoffs.md)
- [Jardineiro de Sistemas](../../souls/jardineiro-de-sistemas.md)

## Referências

- [references/anti-patterns.md](references/anti-patterns.md)
- [references/method.md](references/method.md)
