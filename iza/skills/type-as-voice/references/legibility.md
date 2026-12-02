# Legibilidade inclusiva - contraste, fontes e leitura para todas as idades

Consulte sempre que o público incluir idosos, crianças, baixa visão, dislexia ou baixo letramento - e por padrão em produtos de saúde, governo, finanças e educação. Princípio: o que melhora a leitura para quem tem dificuldade melhora para todos (ninguém nunca reclamou de texto legível demais).

## Contraste - a regra e os detalhes

| Situação | Mínimo | Recomendado |
|---|---|---|
| Texto normal (<24px) | 4.5:1 (AA) | 7:1 (AAA) para públicos 60+ ou baixa visão |
| Texto grande (≥24px ou ≥19px bold) | 3:1 | 4.5:1 |
| Texto secundário/placeholder | 4.5:1 TAMBÉM | "Secundário" não é licença para ilegível |
| UI (bordas de input, ícones informativos) | 3:1 | - |

Detalhes que os checkers não pegam:
- Preto puro (#000) sobre branco puro (#FFF) causa brilho excessivo para alguns leitores (astigmatismo, sensibilidade); ~#1A1A1A sobre #FFF ou off-white mantém AAA com menos vibração.
- Texto claro sobre escuro: engorda opticamente - desça meio peso e evite fino (<400) em dark mode.
- Texto sobre imagem/gradiente: meça o contraste no PONTO mais fraco, não na média; scrim resolve.
- Estados de hover/disabled também precisam passar (disabled é isento por WCAG, mas se carrega informação, trate como texto).

## Idades e dificuldades - o que a evidência sustenta

### 60+ / presbiopia
Corpo ≥16px (ideal 18px), contraste alto (mire AAA), pesos regular+ (nunca light), line-height ≥1.5, alvos e links generosos. Acima de tudo: respeite o ajuste de tamanho do sistema - é o recurso de acessibilidade mais usado do mundo.

### Crianças / leitores iniciantes
Tamanhos maiores (18–24px), formas de letra "infantis" (a e g de andar único - Lexend e Andika têm variantes), frases curtas, uma ideia por linha. Evite ALL CAPS (leitores iniciantes decodificam pela forma da palavra).

### Dislexia - separando evidência de mito
- **Mito**: fontes "para dislexia" (OpenDyslexic etc.). Estudos controlados (ex.: estudos de 2013 e 2017 sobre fontes para dislexia) não encontraram ganho de velocidade ou compreensão vs fontes comuns - algumas pioram. Não recomende como solução.
- **Evidência real**: espaçamento entre letras levemente maior (+0.02–0.035em), espaçamento entre palavras generoso, linhas curtas (~45–60ch), line-height ≥1.5, parágrafos curtos, esquerda-alinhado sem justificar, fundo off-white. Ou seja: bom design tipográfico É a intervenção.
- Ofereça controle: deixar o usuário aumentar espaçamento/tamanho ajuda mais que qualquer fonte especial.

## Checklist inclusivo (soma ao checklist principal)

1. Corpo ≥16px e o layout sobrevive a 200% de zoom/Dynamic Type?
2. Contraste 7:1 no texto principal se o público inclui 60+?
3. "Il1 0O" distinguíveis na fonte escolhida?
4. Nenhum peso light em texto informativo?
5. Linhas ≤70ch, line-height ≥1.5, sem justificado?
6. O usuário consegue aumentar o texto sem quebrar nada?
7. A mensagem mais importante do produto está em linguagem que um leitor de 12 anos entende?
