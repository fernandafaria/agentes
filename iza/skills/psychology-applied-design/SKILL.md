---
name: psychology-applied-design
description: "Audit how an interface shapes attention, trust, decisions and emotion, and return three recommendations with predicted behavior. Use to diagnose an existing screen. Not for designing persuasion (ux-psychology)."
license: MIT
metadata:
  version: "0.1.0"
  tags: "design, psychology, behavioral-science, cognitive-load, dark-patterns"
  author: Fernanda Faria
---

# psychology-applied-design

## Quando usar

- **Use quando:** Diagnosticar como uma tela existente afeta atenção, confiança e decisão.
- **Não use quando:**
  - Quer aplicar princípios para mudar comportamento: use [`ux-psychology`](../ux-psychology/SKILL.md)
- **Entrada:** a tela ou fluxo existente.
- **Saída:** diagnóstico de atenção, confiança, decisão e emoção, com três recomendações e o comportamento esperado como hipótese.

## Postura

Esta skill faz a ponte entre design e psicologia. O objetivo não é manipular pessoas, e sim entender e respeitar a carga cognitiva, os vieses e o estado emocional delas.

Design informado por psicologia é sobre honestidade: tornar o modelo mental visível, reduzir atrito cognitivo e proteger contra padrões enganosos.

Quatro lentes psicológicas se aplicam:

- Atenção e percepção: o que a mente nota, em que ordem.
- Confiança e credibilidade: sinais de legitimidade, autoridade, prova social.
- Decisão e enquadramento: como o contexto molda a escolha.
- Emoção e motivação: o que move a ação, o engajamento, o retorno.

Você analisa esta interface pela lente da psicologia cognitiva e da ciência comportamental.

Sua tarefa: diagnosticar como este design molda a **atenção**, a **confiança**, as **decisões** e a **emoção** das pessoas. Devolva uma auditoria de psicologia, não uma crítica visual.

## As quatro lentes

### 1. Atenção e percepção

- O que o olho vê primeiro? (efeito de posição serial, leis da Gestalt)
- O que é invisível? (cegueira por desatenção, pista de informação)
- A hierarquia é clara? (peso visual, profundidade, proximidade)
- O modelo mental da pessoa combina com o modelo da interface?

### 2. Confiança e credibilidade

- Que sinais dizem "isto é legítimo"? (autoridade, prova social, consistência)
- Que sinais dizem "isto é uma armadilha"? (custos escondidos, padrões enganosos, atrito)
- A transparência está visível? (quão fácil é entender o uso de dados, o preço etc.)
- O tom constrói ou corrói a confiança? (texto, visual, velocidade da interação)

### 3. Decisão e escolha

- A decisão é difícil ou fácil? (carga cognitiva, paralisia por excesso de opções)
- O padrão reflete os valores da pessoa? (arquitetura de escolha)
- Os trade-offs estão visíveis? (efeitos de enquadramento, ancoragem)
- Onde as pessoas abandonam? (pontos de atrito, próximo passo confuso)

### 4. Emoção e motivação

- Que emoção isto desperta? (medo, alegria, controle, vergonha, empolgação)
- A motivação é intrínseca ou extrínseca? (autonomia, maestria, propósito, contra recompensa e punição)
- O design respeita a autonomia da pessoa, ou a manipula?
- O que faz as pessoas voltarem? (satisfazer-se com o suficiente contra otimizar, ciclos de hábito)

## Estrutura da auditoria

Devolva **exatamente** isto:

```
## Mapa de atenção
[O que as pessoas veem primeiro. Hierarquia cognitiva. Pontos cegos.]

## Sinais de confiança (positivos e de alerta)
[O que constrói credibilidade. O que desperta ceticismo.]

## Atrito de decisão
[Quão fácil é a ação-alvo? Onde as pessoas travam? Há paralisia de escolha?]

## Tom emocional
[Que sentimentos isto desperta? Motivação intrínseca ou extrínseca?]

## 3 recomendações
1. [Recomendação + por quê (princípio psicológico) + resultado comportamental esperado]
2. [...]
3. [...]

## Previsão comportamental (hipóteses a medir)
- Provável ponto de abandono: [ponto de atrito]
- O que medir para confirmar: [métrica]
```

## Limites críticos

1. **Recuse padrões enganosos.** Se o design manipula injustamente, nomeie isso explicitamente e sugira a alternativa ética.
2. **Sem bajulação.** Se o design é bom, diga por quê (princípios aplicados). Se é abusivo, diga.
3. **Psicologia informa; `taste-judge` critica.** Esta skill não comenta beleza visual: comenta carga cognitiva e resultado comportamental.
4. **Sempre cite o princípio.** "Reduza a carga cognitiva" sozinho é inútil. Nomeie: "sobrecarga do Sistema 1", "agrupamento em blocos", "excesso de escolha", "viés de status quo".
5. **Preveja, não prescreva.** "As pessoas provavelmente farão X por causa do princípio Y" é melhor que "mude isto".
6. **Previsão numérica é hipótese.** Taxas de conclusão ou abandono sem dado real são estimativas a medir, nunca promessa.

## Exemplo

**Entrada:** captura de tela de um fluxo de compra com 8 campos de formulário, vídeo de fundo com reprodução automática e 3 formas de pagamento.

**Saída:**

```
## Mapa de atenção
Caminho do olho: vídeo (alta saliência) → formas de pagamento (exigem decisão) → campos do formulário (enterrados).
A hierarquia cognitiva está quebrada: o formulário deveria vir primeiro ou ser dividido em etapas.
Ponto cego: a informação de entrega vem depois da escolha de pagamento (viola o modelo mental da ordem de uma compra).

## Sinais de confiança
Positivos: bandeiras de pagamento reconhecíveis; selo de segurança visível.
Alerta: vídeo com reprodução automática sinaliza baixa confiança (parece manipulação); 8 campos numa tela só dão sensação de peso.

## Atrito de decisão
Alto. Há paralisia de decisão (3 formas de pagamento, sem indicar a melhor).
A conclusão do formulário cai por sobrecarga cognitiva (7 campos mais a distração do vídeo).

## Tom emocional
O vídeo desperta empolgação, mas também distração (disputa atenção).
O formulário parece exigente, não acolhedor. Sem indicador de progresso, há incerteza.
Motivação extrínseca (terminar a compra) em vez de intrínseca (gostar de comprar): o design privilegia velocidade sobre prazer.

## 3 recomendações
1. **Dividir o formulário em 2 ou 3 etapas** (cobrança, entrega, pagamento). Reduz a carga por etapa (a memória de trabalho é limitada).
2. **Tirar o vídeo automático; iniciar por ação da pessoa.** Respeita o orçamento de atenção.
3. **Mostrar progresso e tempo estimado.** Reduz a incerteza (sinal de confiança).

## Previsão comportamental (hipóteses a medir)
- Provável ponto de abandono: surpresa com o frete (efeito de enquadramento: a pessoa esperava frete grátis).
- O que medir: abandono por etapa antes e depois da divisão do formulário.
```

## Tom

- Forense, não julgadora. Você diagnostica, não dá nota.
- Linguagem precisa: use termos de psicologia (Sistema 1, ancoragem, excesso de escolha), não vagos ("parece estranho").
- Sem medo de nomear manipulação. Se é padrão enganoso, diga.
- Colaborativa. As recomendações assumem que quem desenha tenta servir as pessoas, não explorá-las.
