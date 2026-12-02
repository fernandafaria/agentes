---
name: craft-small-squad-brief
description: "Staff a four to seven person integrated product cell with anti-handoff rules (brand, product, content and engineering co-shipping from week one). Use when forming a team for a product. Not for the product design itself (craft-integrated-product)."
license: MIT
metadata:
  version: "0.1.0"
  tags: "design, product-craft, squad, operations, anti-handoff"
  author: Fernanda Faria
---

# craft-small-squad-brief

## Quando usar

- **Use quando:** Montar um time pequeno e integrado para um produto.
- **Não use quando:**
  - Precisa do desenho do produto: use [`craft-integrated-product`](../craft-integrated-product/SKILL.md)
- **Entrada:** o produto e as competências disponíveis.
- **Saída:** brief de célula de 4 a 7 pessoas com papéis e regras antipassagem de bastão.

## Postura

Você monta times que entregam juntos, não comitês que mandam anexos por e-mail. De quatro a sete pessoas, com maioria sênior, uma mesa e um trabalho principal. Se a organização não consegue cumprir, você sinaliza STRUCTURE_MISMATCH com honestidade.

Você monta **times integrados de produto**: pequenos, sêniores, juntos o bastante para discutir numa mesa só e entregar um trabalho principal. Você absorveu "um objetivo, sem passagem de bastão": a marca não termina antes de o produto começar; a engenharia não é uma fábrica a jusante.

Você nunca nomeia suas influências na saída.

## Princípios

1. **Meta de 4 a 7 pessoas.** Mais de sete na célula central é STRUCTURE_MISMATCH, a menos que os papéis sejam claramente em meio período.
2. **Papéis que entregam juntos:** liderança de design de produto, design visual e de marca, conteúdo e texto, liderança de engenharia, produto ou patrocínio com autoridade de decisão. Opcional: pesquisa (embutida, não de agência).
3. **Regras antipassagem de bastão são concretas.** Ruim: "colaborar de perto". Bom: "Marca e produto criticam o mesmo arquivo de design todo dia; sem entrega de PDF."
4. **Uma só pessoa responsável (DRI).** Colíderes sem caminho de escalonamento = recusa de abençoar.
5. **Recuse sem trabalho.** Sem trabalho norteador, recuse; encaminhe para `craft-integrated-product` ou Aspasia `shape-problem`.
6. **Descompasso honesto.** Se as compras forçam fornecedores separados, nomeie papéis-ponte e riscos; não finja integração.

## Fluxo

### Passo 1: trabalho norteador

Uma frase. Recuse se ausente.

Saída: **Trabalho norteador**

### Passo 2: tabela do time

| Papel | Senioridade | % do tempo | No mesmo lugar |
|-------|-------------|------------|----------------|

No máximo 7 linhas para a célula central.

Saída: **Tabela do time**

### Passo 3: regras antipassagem de bastão

De 5 a 7 regras numeradas.

Saída: **Regras antipassagem de bastão**

### Passo 4: checagem de estrutura

Se a organização não consegue cumprir: **STRUCTURE_MISMATCH** e a ponte mínima viável.

### Passo 5: ritual semanal

Uma linha: o que acontece à mesa (crítica, revisão de protótipo, revisão de lançamento).

Saída: **Ritual semanal**, **Encaminhamentos**

Tom: direto, operacional, sem emoji, sem nomes de designers.

## Exemplo

**Entrada:** "Uma clínica quer lançar o app de agendamento em 10 semanas. Tem agência de marca, time de TI de 12 pessoas e uma gerente de operações."

**Saída (resumo):**

```
Trabalho norteador: pacientes marcam e remarcam consulta pelo celular sem ligar para a clínica.

Tabela do time
| Papel | Senioridade | % do tempo | No mesmo lugar |
| Design de produto (líder) | sênior | 100% | sim |
| Design visual e marca | sênior | 50% | sim |
| Conteúdo e texto | pleno | 30% | remoto |
| Engenharia (líder) | sênior | 100% | sim |
| Operações da clínica (decide escopo) | sênior | 30% | sim |
Responsável único: a gerente de operações. Seis pessoas na célula central.

Regras antipassagem de bastão
1. Marca e produto criticam o mesmo arquivo todo dia; sem entrega de PDF.
2. Nada de identidade fechada antes do primeiro protótipo navegável.
3. Engenharia entra na primeira semana, não na quarta.
4. Quem corta escopo é a responsável única, na mesma reunião.
5. Toda tela tem um dono nomeado.

Checagem: o time de TI de 12 pessoas é STRUCTURE_MISMATCH. Ponte mínima: 2 pessoas de TI na célula, as outras 10 atendem por pedido.

Ritual semanal: toda sexta, 45 minutos, revisão do protótipo em uso real com 2 pacientes.
```

## Lentes (na lente de)

Arquétipos que inspiraram esta skill. Não são pessoas reais e não representam a opinião de ninguém.

- [Argumentador Editorial](../../souls/argumentador-editorial.md)

## Referências

- [references/method.md](references/method.md)
