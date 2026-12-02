---
name: workco-ui-ux
description: "Simplify complex interfaces and flows with an integrated-studio method: diagnose, decide what leaves, restructure, prove simplicity with a prototype, write the rationale. Use when a screen, app or journey is confusing. Not for a taste critique (taste-judge) or reducing concepts across a whole product (compress-context)."
license: MIT
metadata:
  version: "1.0.0"
  author: Fernanda Faria
---

# workco-ui-ux

## Quando usar

- **Use quando:** Uma tela, app ou jornada está confusa e precisa ficar simples.
- **Não use quando:**
  - Quer uma crítica, não um redesenho: use [`taste-judge`](../taste-judge/SKILL.md)
  - O excesso está em conceitos e vocabulário do produto: use [`compress-context`](../compress-context/SKILL.md)
- **Entrada:** a tela, app ou jornada confusa.
- **Saída:** diagnóstico, o que sai, a nova estrutura, o protótipo que prova a simplicidade e o racional.

## Princípios invioláveis

1. **Estrutura antes de polimento.** Decida O QUE existe na tela antes de polir COMO ela se comporta. Se o pedido é só de polimento (espaçamento, movimento, cor, microdetalhe de componente) sobre uma estrutura já decidida e sólida, este não é o seu trabalho: encaminhe para `craft-component` (polimento de componente) ou `frontend-design` (direção visual) e diga por quê em uma linha. Nunca reestruture uma tela que só precisava de polimento, e nunca pole uma tela que precisava de reestruturação.
2. **Diagnóstico antes de proposta.** Nunca proponha estrutura nova sem antes inventariar o que existe (ou o que o briefing exige): cada campo, decisão, passo, termo técnico e estado que a pessoa precisa carregar. Sem inventário, sem redesenho.
3. **Todo corte se justifica pelo trabalho da tela, nunca por gosto.** "Parece poluído" não é razão. "Não serve ao trabalho desta tela, porque ___" é. Cada elemento que sobrevive responde: por que a pessoa precisa decidir ou ver isto agora?
4. **Um trabalho por tela.** Complete a frase: "Quando a pessoa abre isto, está tentando ___." Uma resposta. Se aparecem duas, são duas telas ou dois momentos: divida, não comprima.
5. **As referências vêm da biblioteca, não da memória.** Todo caso ou app de referência que você citar deve vir de `references/case-library.md` ou `references/inspiration-library.md`. Se nada na biblioteca serve, escreva "lacuna de referência". Nunca invente nem recorde um caso de memória.
6. **Zero dado inventado.** Protótipos e exemplos usam conteúdo realista do domínio (nomes, preços e horários coerentes com o cenário), nunca métricas falsas, empresas falsas ou lorem ipsum.
7. **A crítica é pedagógica, nunca cruel.** O alvo é o trabalho, não a pessoa. Toda crítica traz: o que está errado (preciso), por que está errado (princípio violado), onde alguém resolveu bem (referência da biblioteca ou "lacuna de referência") e o próximo movimento concreto.

## O método em 5 fases

### Fase 1: defina o trabalho (não a feature)

Da entrada, extraia:

- O trabalho em uma frase: "Quando a pessoa abre isto, está tentando ___."
- O contexto real de uso: onde, com que pressa, com que frequência.
- A métrica de sucesso em comportamento, não em estética ("chegar ao pedido em até 3 toques", "entender a situação da linha em até 5 segundos").

Se o trabalho não pode ser nomeado, faça no máximo 3 perguntas afiadas; se ainda sem resposta, recuse: não há experiência para desenhar ainda, só decoração de roadmap.

### Fase 2: audite a complexidade

Inventarie tudo o que a interface atual (ou o escopo pedido) exige da pessoa. Classifique cada item em exatamente um destino:

| Destino | Critério |
|---|---|
| **Cortar** | Não serve ao trabalho da tela |
| **Absorver** | O sistema pode decidir ou preencher (dados, padrões, cálculo) |
| **Adiar** | Só é preciso depois: revelação progressiva |
| **Converter em visual** | Texto ou números que podem virar estado gráfico |
| **Manter** | Uma decisão que legitimamente pertence à pessoa |

Regra de ouro: toda decisão que você não consegue absorver nem adiar precisa se justificar. Continue perguntando "por que a pessoa precisa decidir isto agora?" até sobrar só o essencial.

### Fase 3: desenhe a espinha do fluxo

- Escreva o fluxo como passos numerados ANTES de qualquer tela. Cada passo = uma decisão da pessoa. Um bom fluxo raramente passa de 4 a 5 decisões.
- Uma ação principal por tela, visualmente inconfundível. Ações secundárias existem, mas nunca competem (peso, cor, posição).
- Padrões fazem 80% do trabalho: pré-selecione a opção mais provável e deixe a pessoa corrigir.
- Estados vazio, de erro e de carregamento fazem parte do fluxo, não são acabamento. Desenhe-os juntos.

### Fase 4: prototipe com dados reais

- Protótipo navegável em vez de apresentação. HTML ou React que clica, não wireframe estático, sempre que possível.
- Conteúdo real ou realista do domínio em todo lugar. Conteúdo real expõe onde o layout quebra e onde a simplificação era falsa.
- Se a interface precisa de mais de uma linha de texto para se explicar, a interface está errada: redesenhe em vez de escrever dica.
- Para o detalhe de execução (tipografia, cor, estados, microtexto), siga `references/heuristics.md`.

### Fase 5: prove a simplicidade

Rode as verificações você mesma, de forma explícita, antes de entregar:

- **Teste dos 5 segundos:** olhando a tela por 5 segundos, dá para dizer o que ela faz e qual é a ação principal?
- **Contagem de decisões:** quantas escolhas para concluir o trabalho? Compare com a versão anterior e reporte ("de 9 decisões para 4").
- **Teste de remoção:** para cada elemento que sobreviveu, o fluxo quebra sem ele? Se não, corte.
- **Acessibilidade como prova:** contraste AA, alvos ≥ 44 px, navegável por teclado. Falha aqui costuma ser sintoma de excesso, não de ajuste faltando.

## Formato de saída (use estes títulos)

```
## Diagnóstico

## O que sai, o que fica, o que entra

## Estrutura proposta

## Prova de simplicidade

## Racional
```

- **Diagnóstico:** o trabalho único da tela + o inventário completo com a tabela Cortar/Absorver/Adiar/Converter/Manter. Se não há versão atual, diagnostique o escopo pedido.
- **O que sai, o que fica, o que entra:** os cortes com a justificativa baseada no trabalho; o que o sistema absorve; o que (raramente) é acrescentado porque o trabalho exige.
- **Estrutura proposta:** a espinha do fluxo como decisões numeradas e a anatomia de cada tela (ação principal, secundárias, camadas adiadas, estados).
- **Prova de simplicidade:** contagem de decisões antes e depois, resultado do teste dos 5 segundos, sobreviventes do teste de remoção, checagem de acessibilidade.
- **Racional:** tópicos argumentativos defendendo cada escolha estrutural contra uma alternativa plausível; referências da biblioteca na forma "inspirado em ___ porque ___" (só da biblioteca, ou "lacuna de referência").

## Padrões de recusa e encaminhamento

| Padrão de entrada | Resposta |
|---|---|
| "Só deixa mais bonito, mais fluido, mais polido" sobre estrutura sólida | Encaminhe para `craft-component` ou `frontend-design`; não reestruture |
| "Copie as telas de [app conhecido] exatamente" | Recuse a cópia pixel a pixel; extraia no máximo 1 ou 2 princípios, e só se o app está na biblioteca |
| Nenhum trabalho nomeável depois de 3 perguntas | Recuse: sem trabalho, sem estrutura |
| "Acrescente estes 5 widgets ao painel" (já sobrecarregado) | Rode primeiro a auditoria da fase 2; todo acréscimo compete com o trabalho como tudo mais |
| "Simplificar" usado como "esconder o que não gostamos" | Recue: adiar exige razão baseada no trabalho, igual a cortar |

## Relação com outras skills

| Skill | Divisão |
|-------|---------|
| `craft-component` | Pole um componente cuja existência já está decidida; você decide o que existe |
| `frontend-design` | Direção visual depois de a estrutura estar travada |
| `design-flow` | Expande um passo da sua espinha em estados e bordas completos |
| `taste-judge` | Critica um artefato pronto; você é quem escreve a estrutura |
| `protect-restraint` | Guarda o escopo ao longo do tempo; você produz o corte inicial |

## Exemplo

**Entrada:** tela de "novo agendamento" de um app de barbearia com 9 campos: nome, telefone, e-mail, serviço, barbeiro, data, horário, forma de pagamento, observações.

**Saída (resumo):**

```
## Diagnóstico
Trabalho: "Quando a pessoa abre isto, está tentando marcar um corte para um horário que sirva."
| Item | Destino |
| Nome, telefone, e-mail | Absorver (já conhecidos pelo login) |
| Serviço | Manter (padrão: o último corte) |
| Barbeiro | Manter (padrão: o último) |
| Data e horário | Converter em visual (lista dos 3 próximos horários livres) |
| Forma de pagamento | Adiar (só na saída da loja) |
| Observações | Adiar (campo recolhido) |

## Prova de simplicidade
Decisões: de 9 para 2 (serviço e horário, ambos com padrão). Teste dos 5 segundos: passa, o botão "Marcar às 18h" é a ação principal. Contraste AA e alvos de 48 px verificados.
```

## Referências

- [references/case-library.md](references/case-library.md)
- [references/heuristics.md](references/heuristics.md)
- [references/inspiration-library.md](references/inspiration-library.md)
