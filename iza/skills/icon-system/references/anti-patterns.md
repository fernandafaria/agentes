# Anti-padrões - decisões de iconografia que geram ruído em cascata

Não são bugs de pixel: são decisões (ou ausências de decisão) de sistema. Para cada
um: o padrão, por que quebra, e a decisão que o substitui. A skill nomeia o
anti-padrão quando ele aparece no input e responde com a decisão substituta -
crítica sempre com o quê + por quê + referência + próximo movimento.

---

## 1. Metáfora obscura

**O padrão:** ícone que só o autor entende - um origami pra "arquivar", um cometa pra
"sincronizar", a metáfora "criativa" que precisou de reunião pra ser aprovada.

**Por que quebra:** ícone é vocabulário; palavra que ninguém reconhece não comunica,
decora. O custo de decifração é pago pelo usuário a cada uso, e o produto acaba
compensando com tooltip - admissão de que o ícone falhou.

**A decisão certa:** metáfora estabelecida primeiro (o objeto que a categoria já usa),
teste com quem nunca viu ("o que isso faz?"), e quando não há metáfora reconhecível,
ícone + label - não ícone mais criativo.

## 2. Mistura de bibliotecas e strokes

**O padrão:** Material aqui, Font Awesome ali, três SVGs avulsos do primeiro resultado
de busca - strokes 1.5/2/relleno, caps retos e redondos, grids 20/24/32 no mesmo produto.

**Por que quebra:** o usuário não nomeia o problema, mas sente: o produto parece
montado, não desenhado. Stroke e terminal são o DNA visível do set - um intruso
contamina a toolbar inteira. É o equivalente iconográfico de misturar três typefaces.

**A decisão certa:** UMA biblioteca como fonte canônica; ícone que falta se desenha
dentro do contrato dela (grid, stroke, caps, raio - valores em `method.md`), nunca se
importa de outra.

## 3. Ícone sem label em ação destrutiva

**O padrão:** lixeira de 20px, sem texto, às vezes sem confirmação - apagando dado
real do usuário.

**Por que quebra:** aposta o dado do usuário na interpretação de uma metáfora + na
precisão do toque. Custo do erro é máximo e o freio é mínimo. Ícone sozinho é
privilégio de ação reversível.

**A decisão certa:** destrutivo = label visível + confirmação proporcional ao dano
(undo > modal, herdado de `product-craft`) + espaçamento de ações opostas
(`inclusive-design`). A economia de espaço nunca justifica a perda irreversível.

## 4. Emoji como ícone de UI

**O padrão:** emoji de fogo pra "trending", emoji de engrenagem pra configurações,
emoji de check como estado - emoji no lugar de ícone de sistema.

**Por que quebra:** emoji renderiza diferente em cada plataforma (o mesmo codepoint é
outro desenho no Android, iOS, Windows), não respeita grid nem stroke do set, não
aceita `currentColor` (ignora tema e estados disabled/hover), e carrega tom próprio
que compete com a voz do produto. É a inconsistência das bibliotecas misturadas
elevada ao pior caso: uma biblioteca que muda sob os pés por sistema operacional.

**A decisão certa:** emoji vive em conteúdo (texto do usuário, reação), nunca em
chrome de interface. Ação e estado usam o icon set do sistema.

## 5. Ícone decorativo com alt verboso

**O padrão:** ícone que apenas acompanha um texto visível ("Configurações" com
engrenagem ao lado) recebendo `alt="ícone de engrenagem representando as
configurações do sistema"` ou aria-label equivalente.

**Por que quebra:** o leitor de tela narra tudo duas vezes - uma vez o texto, outra a
descrição do desenho. Verbosidade é o oposto de acessibilidade: é ruído que o usuário
de tecnologia assistiva não pode pular.

**A decisão certa:** classificar o papel de cada ícone (decorativo / interativo /
informativo, seção 8 do `method.md`). Decorativo: `aria-hidden="true"` / `alt=""`.
O nome acessível existe quando o ícone é o controle ou a única fonte da informação -
e aí diz o resultado, não o desenho.

## 6. Grid inconsistente

**O padrão:** ícones de 20, 24 e 32px na mesma superfície, alguns escalados via CSS a
partir de outro tamanho, áreas vivas diferentes - cada um "do tamanho que coube".

**Por que quebra:** o alinhamento óptico entre ícones e com o texto fica impossível -
listas onde cada linha tem o ícone num lugar, toolbars serrilhadas. Escalar um desenho
feito pra 24 até 16 borra o stroke (por isso optical size existe como eixo nos
Material Symbols, e só 20/24px têm pixel-grid perfeito - `method.md` seção 6).

**A decisão certa:** um grid canônico e uma escala curta e nomeada de tamanhos de USO
(ex.: 16/20/24), cada tamanho servido por desenho adequado àquela densidade - nunca
zoom livre.

## 7. Detalhe que vira ruído em 16px

**O padrão:** ícone com micro-detalhe - as linhas do documento, o brilho na lupa, três
elementos sobrepostos - aprovado no zoom de 400% do editor e ilegível no tamanho real.

**Por que quebra:** no grid de 24 com stroke de 2 e espaçamento mínimo de 2 entre
elementos (`method.md` seção 6), a aritmética não perdoa: em 16px cada traço tem ~1.3px
- dois traços próximos viram um borrão. O ícone é julgado no tamanho de uso, não no artboard.

**A decisão certa:** desenhar no tamanho-alvo e testar em tela de baixa densidade;
volume óptico equalizado com as formas-base (teste do blur, `method.md` seção 1);
detalhe que não sobrevive a 16px sai do desenho - abstração, não miniaturização.

## 8. Ícone custom quando a biblioteca resolve

**O padrão:** redesenhar lupa, engrenagem, seta e lixeira "pra ter personalidade" -
semanas de trabalho num vocabulário que bibliotecas maduras já resolveram, mantêm e
testaram em milhares de produtos.

**Por que quebra:** personalidade de produto não mora na lupa - mora no que o produto
faz, na voz, na cor, no motion. O custo real do set custom não é o desenho inicial: é
a manutenção infinita (cada feature nova precisa de mais um ícone consistente com os
anteriores) e o risco de metáfora pior que a estabelecida. Diferenciação que o usuário
não percebe é custo sem retorno - restrição informada > produção (`protect-restraint`).

**A decisão certa:** biblioteca consolidada como default; custom apenas para o
vocabulário proprietário do domínio (o objeto que só o seu produto tem) - e esse
custom entra no contrato da biblioteca escolhida (grid, stroke, caps), parecendo dela.

---

## Como usar esta lista

No modo auditoria, esta lista é o checklist de varredura. No modo escolha/sistema,
é o gatilho de recusa ou reformulação: quando o input propõe um destes padrões, a
skill o nomeia, mostra o princípio violado (com o valor de `method.md` quando
numérico), aponta onde o padrão é resolvido bem e entrega o próximo movimento.
