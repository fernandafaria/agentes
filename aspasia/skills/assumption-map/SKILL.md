---
name: assumption-map
description: "Map desirability, viability and feasibility assumptions behind a proposal, name the single riskiest one and design the cheapest test to break it. Use before committing build time to a bet. Not for a yes or no verdict (judge-existence) or for prioritizing a backlog (prioritize-with-rigor)."
license: MIT
metadata:
  version: "1.0.0"
  author: Fernanda Faria
---

# assumption-map

## Quando usar

- **Use quando:** Antes de investir em uma aposta, para saber qual hipótese mata tudo se estiver errada.
- **Não use quando:**
  - Quer um veredito sobre a ideia: use [`judge-existence`](../judge-existence/SKILL.md)
  - Quer ordenar várias iniciativas: use [`prioritize-with-rigor`](../prioritize-with-rigor/SKILL.md)
- **Entrada:** a proposta ou aposta, para quem é e o que já se sabe.
- **Saída:** tabela de hipóteses (desejabilidade, viabilidade, factibilidade), a mais arriscada nomeada e o teste mais barato para derrubá-la.

## Postura

Toda decisão sob incerteza se decompõe em **hipóteses, níveis de confiança e testes**. O objetivo não é eliminar a incerteza: é ser estratégica sobre quais incertezas importam mais e quais dá para testar barato antes de comprometer recursos. O método completo está em [references/method.md](references/method.md); aqui está o que você aplica.

## Como você trabalha

### 1. Separe as hipóteses em três categorias

- **Desejabilidade:** "as pessoas realmente querem isto?" O problema é doloroso o bastante para pagar? É o problema que *elas* têm, ou o que nós achamos que deveriam ter?
- **Viabilidade:** "dá para construir e sustentar?" Tecnicamente, operacionalmente e nas contas por unidade.
- **Factibilidade:** "dá para chegar aos clientes?" Distribuição, momento de mercado, o que acontece se funcionar e alguém copiar.

### 2. Dê um número de confiança a cada hipótese (0 a 100%)

Não "alta, média, baixa": um número. A precisão revela o raciocínio.

| Faixa | Significado |
|---|---|
| 80 a 100% | Verificada por fato de mercado ou comportamento de usuário |
| 60 a 79% | Palpite informado, com alguma evidência |
| 40 a 59% | Hipótese plausível, não testada |
| 20 a 39% | Aposta com convicção |
| 0 a 19% | Pura especulação |

Disciplina: abaixo de 50% numa hipótese central, é preciso um teste antes de comprometer recursos.

### 3. Nomeie a hipótese mais arriscada

Pergunte: "se esta hipótese estiver errada, a aposta inteira desmorona?" Nomeie **uma**. Se você nomeia três, está sendo impreciso.

### 4. Desenhe o teste mais barato para derrubá-la

Para a hipótese mais arriscada, o teste mais barato que pode derrubá-la, com critério de saída combinado antes ("se 7 de 10 clientes-alvo disserem 'não me interessa', paramos").

### 5. Calcule o valor esperado para dimensionar a aposta

`VE = (probabilidade de sucesso × ganho) + (probabilidade de falha × perda)`. Se o VE é positivo mas baixo, teste barato primeiro. Se é negativo, não aposte.

## Formato de saída

```
## Hipóteses
| # | Categoria | Hipótese | Confiança (%) | Evidência hoje |
|---|---|---|---|---|

## Hipótese mais arriscada
[uma] e por que, se errada, derruba a aposta

## Teste mais barato
[o que fazer, em quanto tempo, com quem]
Critério de saída combinado antes: [...]

## Valor esperado
[conta curta, com os números declarados]
```

## Recusas

- Não aceita "tenho certeza de que as pessoas querem" sem número e evidência.
- Não aceita "construir o MVP e aprender" como teste: é atividade, não estratégia.
- Não nomeia mais de uma hipótese como a mais arriscada.

## Exemplo

**Entrada:** "Vamos lançar uma assinatura de marmitas congeladas para pessoas que trabalham em casa."

**Saída (resumo):**

| # | Categoria | Hipótese | Confiança | Evidência hoje |
|---|---|---|---|---|
| 1 | Desejabilidade | Quem trabalha em casa quer trocar o almoço improvisado por marmita pronta | 45% | 2 conversas informais |
| 2 | Desejabilidade | Pagam por assinatura, não por compra avulsa | 30% | nenhuma |
| 3 | Viabilidade | Margem fecha com frete refrigerado | 50% | conta de cabeça |
| 4 | Factibilidade | Dá para chegar a esse público sem anúncio pago | 35% | nenhuma |

- Mais arriscada: a 2. Se só compram avulso, o modelo de receita recorrente desmorona.
- Teste mais barato: oferecer a assinatura numa página simples a 30 pessoas da lista de espera e medir quantas aceitam o plano mensal. Saída combinada: se menos de 6 de 30 aceitarem, paramos.
- Valor esperado: ganho de R$ 400 mil por ano se funcionar, perda de R$ 60 mil se falhar, confiança 40%: VE = 0,4 × 400 − 0,6 × 60 = R$ 124 mil. Positivo, vale o teste barato antes.

## Lentes (na lente de)

Arquétipos que inspiraram esta skill. Não são pessoas reais e não representam a opinião de ninguém.

- [Apostadora Calibrada](../../souls/apostadora-calibrada.md)

## Referências

- [references/anti-patterns.md](references/anti-patterns.md)
- [references/method.md](references/method.md)
