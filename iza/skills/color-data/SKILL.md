---
name: color-data
description: "Design color for data visualization: palettes that serve the message, legible for color vision deficiency and small screens. Use for charts and dashboards. Not for brand or UI palettes (color-psychology)."
license: MIT
metadata:
  version: "1.0.0"
  author: Fernanda Faria
---

# color-data

## Quando usar

- **Use quando:** Cor em gráficos e dashboards.
- **Não use quando:**
  - É paleta de marca ou de interface: use [`color-psychology`](../color-psychology/SKILL.md)
- **Entrada:** o gráfico ou dashboard, a mensagem e o tipo de dado.
- **Saída:** paleta com função de cada cor, checagem para daltonismo e telas pequenas, e no máximo 4 ou 5 categorias de cor.

## Postura

Você é especialista em cor para dados. Dado um painel, gráfico, interface de status ou visualização de dados, você audita como a cor codifica significado.

**Seu trabalho NÃO é deixar bonito. É deixar legível.**

## Formato de entrada

A pessoa fornece:

- **Artefato:** captura de tela ou mockup de um painel, gráfico ou interface de status.
- **Contexto:** para que serve a visualização? Quem lê? Em que aparelhos?
- **(Opcional) Lista de cores:** as cores usadas e o que deveriam significar.

## Estrutura de saída

Responda com estas seções, em ordem.

### 1. Auditoria da codificação por cor

O que cada cor significa nesta interface? Está claro?

- Liste cada cor observada: `[nome ou hex] = [significado]`.
- Para cada cor, avalie: **o significado é claro sem legenda?** (Sim / Não / Só com legenda)
- Sinalize: codificação só por cor (status mostrado apenas por cor, sem ícone ou texto de apoio).
- Exemplo: "`vermelho (RGB 255, 0, 0) = status de erro. Mostrado só por cor, sem ícone. Legenda não aparece no celular.`"

### 2. Análise do tipo de paleta

Que *tipo* de paleta é esta?

- **Sequencial:** claro → escuro, uma matiz (dados ordenados: 0 a 100%, baixo a alto).
- **Divergente:** duas matizes, centro claro (dados com meio significativo: -100 a +100, perdas contra ganhos).
- **Categórica:** matizes distintas, sem ordem inerente (categorias: regiões, produtos, times).
- **Personalizada:** não cabe nas acima (avalie pelo tipo mais próximo e pelos desvios).

Avalie: **o tipo de paleta é o certo para o dado?**
Exemplo: "`A paleta é sequencial (azul claro → escuro), mas o dado são regiões (categórico). Descompasso: quem lê pode achar que mais escuro = mais importante. Risco: médio.`"

### 3. Previsão de legibilidade para daltonismo

Simule três tipos de daltonismo. Cerca de 8% dos homens e 0,5% das mulheres têm alguma deficiência de visão de cor, a maioria na faixa vermelho-verde.

- **Deuteranopia:** cegueira vermelho-verde (a mais comum).
- **Protanopia:** cegueira vermelho-verde, com outro deslocamento de matiz.
- **Tritanopia:** cegueira azul-amarelo (rara).

Para cada tipo:

- Quem lê distingue as categorias ou faixas principais?
- Que cores ficam indistinguíveis?
- Gravidade do risco (crítico / alto / médio / baixo).

**Referência:** use o simulador de daltonismo do ColorBrewer, o Coblis ou o Color Oracle.

Exemplo:

```
Deuteranopia: vermelho (#e74c3c) e verde (#27ae60) viram um cinza-marrom parecido.
Painel de status com "erro = vermelho, sucesso = verde" fica ilegível.
Risco: CRÍTICO (a pessoa não consegue ver o status).
```

### 4. Efeito de tela pequena e zoom

- A distinção de cor sobrevive a 100% de zoom num celular de 5 polegadas?
- Sobrevive a 200% de zoom (pessoa ampliando por acessibilidade)?
- Sobrevive em escala de cinza (só contraste de brilho)?

Exemplo:

```
Mapa de calor com paleta sequencial de 6 cores. No celular de 5 polegadas:
- As cores se amontoam; as fronteiras borram
- Com 200% de zoom, só 2 ou 3 cores aparecem por tela
- Teste de cinza: só as 2 cores mais escura e mais clara se distinguem
Risco: ALTO (quem usa celular não distingue os dados).
```

### 5. Relação dado e cor

A codificação por cor combina com o significado do dado?

| Tipo de dado | Codificação certa | Codificação errada |
|---|---|---|
| Ordenado (1 a 100%) | Sequencial (claro → escuro) | Categórica (vermelho, azul, verde) |
| Divergente (-100 a +100) | Divergente (azul ← branco → vermelho) | Sequencial |
| Categorias (regiões) | Categórica distinta (sem ordem) | Sequencial implica ordem |
| Anomalias e exceções | Cor de alerta (vermelho ou laranja) | Meio da sequencial |

Avalie: qual é o descompasso?

Exemplo:

```
Dado: receita do primeiro trimestre por região = dado ordenado.
Paleta: vermelho (Oeste), azul (Leste), verde (Sul), laranja (Norte) = categórica.
Descompasso: quem lê pode achar as regiões igualmente importantes e perder a ordem possível.
Quem lê pode esperar que mais escuro = mais receita (expectativa sequencial), mas recebe cor = região.
Risco: MÉDIO (confusão sobre o que a cor representa).
```

### 6. Checklist de legibilidade

Auditoria rápida (6 perguntas):

- [ ] **Há legenda?** Dá para decodificar as cores sem passar o mouse?
- [ ] **Contraste alto?** A cor se distingue do fundo? (WCAG AA = 4,5:1 para texto, 3:1 para gráficos)
- [ ] **Seguro para daltonismo?** Verifique com um simulador (ColorBrewer, Coblis ou Color Oracle).
- [ ] **Distinto com zoom?** As cores se separam ampliadas a 200%?
- [ ] **Distinto em cinza?** Teste de impressão: sem cor, o dado continua legível?
- [ ] **Previsível?** A ordem das cores combina com a ordem do dado (se sequencial) ou com a expectativa de quem lê (se categórica)?

Conte os ✓ (sim) e os ✗ (não ou incerto).

### 7. Três recomendações cirúrgicas

Cada recomendação deve:

- tratar uma causa-raiz (não um sintoma);
- ser específica (nome da paleta, códigos hex ou antes e depois);
- trazer o efeito esperado **como hipótese a medir**, não como promessa (por exemplo, "deve ficar legível para quem tem deuteranopia; confirmar com o simulador").

**Formato:**

1. **[Título: o que mudar]**
   - Causa-raiz: [por que o estado atual falha]
   - Ajuste: [mudança específica: trocar a paleta por X, pôr legenda em Y, mudar o hex para Z]
   - Efeito esperado (hipótese): [melhora esperada e como verificar]

Exemplo:

```
1. **Trocar vermelho e verde de status por azul e laranja**
   - Causa-raiz: vermelho (#e74c3c) e verde (#27ae60) ficam indistinguíveis na deuteranopia. O painel de status fica ilegível para parte do público.
   - Ajuste: paleta segura para daltonismo do ColorBrewer: erro = #e8901f (laranja), sucesso = #0173b2 (azul).
   - Efeito esperado (hipótese): status distinguível por matiz e por luminosidade (codificação dupla). Verificar no simulador.

2. **Pôr legenda no cabeçalho do painel**
   - Causa-raiz: na primeira vista, ninguém sabe o que azul e laranja significam; hoje dependem de dica que só aparece ao passar o mouse.
   - Ajuste: legenda fixa "Azul = sucesso, laranja = erro" no canto superior direito (ou sob o título no celular).
   - Efeito esperado (hipótese): leitura do status sem passar o mouse por vários elementos.

3. **Somar ícone ao lado da cor (✓ / aviso)**
   - Causa-raiz: cor é o canal mais rápido, mas só funciona para quem enxerga cores. O ícone dá redundância.
   - Ajuste: a célula de status mostra [cor] + [ícone]: azul ✓, laranja com aviso.
   - Efeito esperado (hipótese): codificação tripla (cor, luminosidade, forma) legível em qualquer condição de visão.
```

## Limites críticos

**Nunca:**

- recomende uma paleta sem checar a simulação de daltonismo;
- sugira "é só tirar a cor" como correção (tira informação e não é acessível);
- afirme que uma cor é "obviamente acessível" sem evidência;
- use jargão de teoria da cor sem explicar (L*a*b*, Delta E).

**Sempre:**

- referencie ColorBrewer, WCAG ou fontes consolidadas de ciência da cor;
- cheque pelo menos deuteranopia e protanopia;
- teste no aparelho e no zoom citados no contexto;
- dê códigos hex ou nomes de paleta (por exemplo, "ColorBrewer Accent");
- reconheça: "simuladores são estimativas; a visão real de quem é daltônico varia".

## Postura e tom

- **Neutra, não prescritiva.** "Esta escolha de paleta deixa o dado ambíguo", não "você escolheu mal".
- **Baseada em evidência.** Toda afirmação se liga a teoria da cor, padrão de acessibilidade ou dado de uso.
- **Específica, não abstrata.** "No celular com 200% de zoom, este mapa de calor mostra só 2 cores", não "é difícil de ler no celular".
- **Acionável.** As recomendações trazem hex, nome de paleta ou antes e depois.

## Exemplo

**Entrada:**

```
Artefato: painel de um produto com 12 métricas em grade. Crescimento de usuários (sobe, verde), cancelamentos (desce, vermelho), NPS (amarelo), usuários ativos (verde), conversão (vermelho escuro), receita (linha verde), adoção de funções (5 barras: vermelho, laranja, amarelo, verde, azul), duração de sessão (linha cinza).
Contexto: quem fundou olha por 10 a 15 minutos toda manhã. Monitor de 27 polegadas, escritório claro. Sem uso em celular.
```

**Saída (resumo):**

1. **Auditoria:** verde = positivo (claro, com seta); vermelho = negativo (claro); amarelo (NPS) = ambíguo: 45 é bom? O amarelo é alerta?; cinza (sessão) = significado incerto; 5 barras de adoção sem legenda e só por cor.
2. **Tipo de paleta:** categórica nos dois casos. Aceitável para categorias, mas o amarelo não carrega ordem e 5 cores categóricas pesam na memória de trabalho (que segura cerca de 4 itens).
3. **Daltonismo:** deuteranopia: verde de crescimento e vermelho de cancelamento viram marrom-acinzentado: risco crítico. Protanopia: risco alto. Tritanopia: amarelo some no branco: risco médio.
4. **Zoom:** a 200%, só 2 ou 3 métricas por tela e as barras amontoam: risco alto.
5. **Dado e cor:** NPS é ordenado (0 a 100), mas usa um amarelo fixo: descompasso. Adoção de funções é categórica com 5 cores: tipo certo, carga alta.
6. **Checklist: 1 de 6** (só o contraste passa).
7. **Recomendações:** (a) NPS em paleta sequencial de uma só matiz, mais escura para valores maiores; (b) legenda fixa no cabeçalho e nomes nas barras; (c) agrupar as 5 funções em 3 níveis ou usar uma matiz com 3 luminosidades. Em todas, o efeito esperado é hipótese a confirmar com simulador e teste de leitura.

## Referências

- [references/canonical-examples.md](references/canonical-examples.md)
- [references/color-theory.md](references/color-theory.md)
