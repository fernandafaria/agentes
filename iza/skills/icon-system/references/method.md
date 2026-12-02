# Método - anatomia de um icon system

Este documento é a fonte de valores da skill. Todo número aqui tem origem anotada
(seção Fontes no fim). O que as fontes não confirmam está marcado como
**não confirmado** - a skill não afirma esses valores, e ao operar não se inventa
número fora dos listados aqui.

Convenção de unidades: Material especifica em **dp**, Apple em **pt**, Lucide em
**px** sobre canvas de 24. Em web, na prática, 1dp/1pt ≈ 1px CSS no tamanho base.

---

## 1. Grid e keylines - o contrato geométrico do set

O grid é o que faz 200 ícones desenhados por mãos diferentes parecerem uma família.
Valores das guidelines reais:

- **Material (system icons):** desenhados e exibidos em **24×24dp**; em layouts densos
  de desktop podem ser reduzidos para **20dp** [M2-SYS]. O conteúdo fica na **área viva
  de 20×20dp** dentro do canvas de 24dp (a fonte descreve "4dp of padding around the
  perimeter"; aritmética: 24−20 = 4dp no total, 2dp por lado) [M2-SYS]. Na versão densa
  de 20dp, área viva de **16×16dp** com **2dp** de padding [M2-SYS].
- **Material (keylines):** as formas-keyline padronizadas são **círculo, quadrado,
  retângulo (vertical e horizontal), ortogonais e diagonais**, usadas para manter
  proporção visual consistente entre formas de silhuetas diferentes [M2-SYS].
  **Não confirmado:** as dimensões dp exatas de cada forma-keyline (ex.: lado do
  quadrado, diâmetro do círculo) não foram verificadas em fonte primária - não afirmar.
- **Lucide:** canvas de **24×24px**, com **pelo menos 1px de padding** interno;
  elementos distintos com **2px de espaçamento** entre si; alinhamento pixel-perfect
  (elementos e centros de arco no grid) para nitidez em telas de baixa densidade [LUCIDE].

Regra de sistema: escolher UM grid (24 é o denominador comum das três fontes) e uma
área viva, e todo ícone novo entra nele. Ícone "quase do tamanho" é o começo da
inconsistência - volume óptico se equaliza com as keylines/formas-base, não no olho
caso a caso (Lucide formaliza: o ícone deve ter volume óptico similar ao círculo e ao
quadrado base; teste do blur - borrado, não pode ficar mais escuro que a forma-base)
[LUCIDE].

## 2. Stroke consistente - o DNA visível

Stroke é o traço de caligrafia do set: basta um ícone com stroke diferente para o
conjunto parecer colado de fontes distintas.

- **Material:** stroke de **2dp** no peso regular (400), cantos com raio de **2dp**
  [M3-DESIGN†]. Nos Material Symbols o stroke é eixo variável: **weight de 100 (Thin)
  a 700 (Bold), regular = 400** [GMDI].
- **Lucide:** stroke de **2px**, **centralizado** (não inner/outer), **round caps** e
  **round joins**; raio de borda **2px** em formas ≥8px e **1px** em formas <8px [LUCIDE].
- **Material Symbols - grade:** eixo de ajuste fino de espessura sem mudar o corpo,
  de **-50 a 200**, default **0**; **-50** é o sugerido para contraste invertido
  (ícone claro sobre fundo escuro, que engorda opticamente) [GMDI].

Regra de sistema: um único stroke width, um único estilo de terminal (cap/join), uma
única regra de raio. Misturar biblioteca de stroke 1.5 com biblioteca de stroke 2 é
detectável a olho nu em qualquer toolbar.

## 3. Metáfora - reconhecimento > originalidade

Um ícone funciona quando o usuário o reconhece sem legenda e sem aprendizado. A
metáfora reconhecível (mesmo que "batida": lupa, engrenagem, lixeira) vale mais que a
metáfora original que precisa ser decifrada - originalidade em iconografia é custo
cognitivo transferido pro usuário.

- Nomear/desenhar pelo que o ícone **retrata**, não pelo caso de uso: a convenção da
  Lucide é explícita - `floppy-disk` em vez de `save`, `circle-slash` em vez de `ban`
  [LUCIDE]. O objeto é estável; o significado que o produto atribui pode variar.
- Teste de metáfora: mostrar o ícone isolado (sem label, sem contexto) a alguém que
  nunca viu o produto e pedir "o que isso faz?". Acerto abaixo do óbvio = a metáfora
  falhou; a resposta é trocar a metáfora ou adicionar label - nunca "o usuário aprende".
- Verbos abstratos ("sincronizar", "arquivar", "publicar") raramente têm metáfora
  universal - são os primeiros candidatos a ícone + label permanente (seção 7).

## 4. Pares outline/filled como estados

Outline e filled não são dois estilos concorrentes - são um mecanismo de estado
(inativo/ativo, não selecionado/selecionado) quando usados como par sistemático.

- **Material Symbols:** o **fill é eixo variável de 0 a 100, default 0** (outline);
  o mesmo símbolo transita para a versão preenchida, inclusive com transição animada
  de fill para indicar seleção do usuário [GMDI]. Os três estilos da família
  (outlined, rounded, sharp) têm todos acesso ao eixo fill - não existe fonte
  "Filled" separada nos Symbols [GMDI].
- **SF Symbols:** variantes de um mesmo símbolo compartilham características de design;
  o Variable Color anima a opacidade de camadas em sequência para comunicar progresso
  ou intensidade [SF-WWDC22].

Regra de sistema: decidir UMA semântica pro par (ex.: outline = disponível,
filled = ativo/selecionado) e aplicá-la em todo o produto. Filled usado como "ícone
mais bonito" em telas aleatórias destrói o mecanismo.

## 5. Alinhamento com texto - ícone é tipografia

Ícone ao lado de texto se comporta como caractere: alinha por métrica tipográfica,
não por bounding box.

- **SF Symbols:** nove pesos - de **ultralight a black** - cada um correspondendo a um
  peso da fonte San Francisco, para casar exatamente com o texto adjacente [SF-HIG].
  Três escalas (**small, medium, large**) definidas **relativas à cap height** da San
  Francisco; os símbolos são **centralizados verticalmente na cap height** e assentam
  na **mesma baseline** do texto [SF-HIG][SF-WWDC19]. Escolher a escala ajusta a ênfase
  do símbolo sem quebrar o casamento de peso com texto do mesmo point size [SF-HIG].
- Tradução pra sistemas web sem symbol font: alinhar o centro óptico do ícone ao
  centro da cap height (ou x-height, conforme o caso) da linha - nunca `vertical-align`
  default do inline SVG, que assenta na baseline e deixa o ícone "flutuando" alto.
  Casar o peso visual do stroke com o peso do texto ao lado (stroke 2 ao lado de
  texto bold; stroke fino ao lado de texto light).

## 6. Tamanho mínimo legível

Todo grid tem um piso abaixo do qual o desenho vira mancha.

- **Material:** ícones de sistema em **24dp**; **20dp** apenas em layouts densos de
  desktop [M2-SYS]. Nos Material Symbols, o eixo **optical size vai de 20 a 48px**
  (default 24) - o desenho se ajusta ao tamanho de exibição em vez de só escalar
  [GMDI]. Só as versões de **20 e 24px** são desenhadas com alinhamento perfeito ao
  pixel grid [GMDI].
- **Lucide:** com stroke de 2px e espaçamento mínimo de 2px entre elementos num canvas
  de 24px [LUCIDE], a aritmética limita a densidade: cabem poucos traços. Detalhe que
  exige mais resolução que isso não sobrevive ao tamanho real de uso.
- Alvo de toque é problema separado do tamanho visual: ícone de 24px pode (e deve)
  ter área de toque maior - **≥44×44pt** (Apple HIG) com piso absoluto WCAG 2.5.8 de
  **24×24px** [A11Y].

Teste: renderizar o ícone no menor tamanho real de uso (16px é comum em web densa) em
tela de baixa densidade. Se dois traços viram um borrão, o desenho tem detalhe demais
para o sistema - simplificar o desenho, não torcer pelo retina.

## 7. Ícone + label - quando o ícone anda sozinho

Ícone sem label é privilégio de metáfora universalmente estabelecida (lupa = buscar,
engrenagem = configurações, lixeira = excluir - e mesmo essas se beneficiam de label
em ações de consequência). Todo o resto anda com label visível.

- Verbo abstrato, ação nova do produto, metáfora que falhou no teste da seção 3:
  label permanente, não tooltip (tooltip não existe em touch).
- **Ação destrutiva nunca é ícone sozinho.** Lixeira sem label e sem confirmação
  proporcional é dado do usuário apostado na interpretação de 24px.
- Toolbar de ícones sem label é densidade comprada com carga de memória do usuário -
  aceitável apenas em ferramenta profissional de uso diário, e mesmo assim com labels
  disponíveis (modo expandido, customização).

## 8. Acessibilidade

Três papéis, três tratamentos - decidir o papel de cada ícone é parte do sistema:

- **Decorativo** (redundante com texto adjacente): escondido de tecnologia assistiva -
  `aria-hidden="true"` no SVG inline (ou `alt=""` em img). Alt verboso em ícone
  decorativo é ruído narrado.
- **Interativo** (botão de ícone): nome acessível que diz o resultado da ação
  ("Excluir contato", não "lixeira") - via texto visível, `aria-label` ou equivalente.
  Ícone interativo sem nome é botão mudo no leitor de tela.
- **Informativo** (único portador de uma informação - status, tipo): precisa de
  alternativa textual E de **contraste ≥3:1** contra o fundo (WCAG 2.2, critério
  1.4.11, non-text contrast) [A11Y]. E informação nunca só por cor do ícone -
  segundo canal sempre (forma, texto), regra herdada de `inclusive-design`.

## 9. Exportação - o formato é parte do sistema

- **SVG otimizado**: paths limpos, sem metadata de editor, sem grupos vazios.
- **`currentColor` no stroke/fill** para o ícone herdar a cor do texto do contexto -
  o padrão dos atributos globais da Lucide: `viewBox="0 0 24 24"`, `fill="none"`,
  `stroke="currentColor"`, `stroke-width="2"` [LUCIDE]. Cor hardcoded no SVG quebra
  temas (dark mode) e estados (disabled, hover).
- ViewBox consistente em todo o set (o grid da seção 1); nunca width/height fixos
  incompatíveis com o uso - tamanho é decisão do contexto de uso, não do arquivo.
- Symbol fonts (SF Symbols, Material Symbols como font) trazem os eixos variáveis e o
  alinhamento tipográfico de graça nas plataformas que os suportam - em web, avaliar
  custo do font file vs. SVG por ícone.

---
