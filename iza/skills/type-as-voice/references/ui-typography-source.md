---
name: ui-typography
description: Aplica tipografia com craft de UI - hierarquia por tipo (não por caixas), escalas modulares, escolha e pareamento de fontes, line-height/tracking corretos por tamanho, números tabulares, ajustes ópticos e Dynamic Type. Use sempre que o usuário escolher fonte para app/site/marca, pedir hierarquia de texto, reclamar que a interface "parece amadora" ou "o texto está estranho", montar design system (tokens de tipo), criar landing/dashboard/protótipo com texto denso, ou mencionar "tipografia", "fonte", "type scale", "legibilidade", "contraste de texto", fontes para idosos/crianças/dislexia/baixa visão ou fontes simples de sistema - a tipografia é 90% da UI, então na dúvida, use.
---

# UI Typography - a interface É o texto

Numa UI típica, quase tudo que o usuário olha é texto. Tipografia bem resolvida elimina a necessidade da maioria das caixas, bordas e cores - hierarquia tipográfica clara É o layout (o padrão que separa Linear, Stripe e Apple de produtos comuns). Quando uma interface "parece amadora" sem razão óbvia, a causa é tipografia em ~70% dos casos: tamanhos demais, line-height errado, pesos tímidos, números que dançam.

Detalhes de execução e valores CSS: `references/execution.md`. Escolha e pareamento de fontes: `references/typefaces.md`. Contraste, legibilidade e leitura inclusiva (idosos, crianças, baixa visão, dislexia - com o que a evidência sustenta e o que é mito): `references/legibility.md` - leia SEMPRE que o público for amplo ou incluir qualquer dessas condições, e por padrão em saúde, governo, finanças e educação.

## As 7 decisões (em ordem)

### 2. Escala fechada, não tamanhos soltos
Defina 5–7 tamanhos e proíba valores fora deles. Escala prática para produto: 12, 14, 16, 20, 24, 32, 48 (não precisa ser matematicamente modular - precisa ter saltos perceptíveis). Cada tamanho da escala tem UM papel nomeado (caption, body, subtitle...). Se dois tamanhos disputam o mesmo papel, corte um. Sintoma clássico de amadorismo: 11 tamanhos diferentes numa tela.

### 3. Hierarquia por contraste de peso e cor, não só tamanho
Dois níveis adjacentes precisam de diferença INEQUÍVOCA: mude 2 propriedades juntas (tamanho + peso, ou peso + cor). 16px/regular vs 17px/medium não é hierarquia, é ruído. Paleta de texto: 2–3 cores no máximo (primária ~90% de opacidade sobre o fundo, secundária ~60%, desabilitada ~38%) - cinza claro demais em texto informativo é o erro de contraste mais comum.

### 4. Line-height inverso ao tamanho
Corpo (14–16px): 1.5–1.6. Subtítulos (20–24px): 1.3. Títulos grandes (32px+): 1.1–1.2. Título com line-height de corpo parece flutuando; corpo com line-height de título vira tijolo ilegível. Botões e labels de uma linha: line-height 1 e centragem por padding.

### 5. Tracking (letter-spacing) inverso ao tamanho
Display grande: negativo (-0.01 a -0.03em) - fontes ficam "largas" ampliadas. Corpo: zero. Caps pequenos e labels ≤12px: positivo (+0.04 a +0.08em). ALL CAPS sem tracking positivo é sempre erro.

### 6. Largura de linha e alinhamento
Texto corrido: 45–75 caracteres por linha (ideal ~66); em telas largas isso significa limitar o container, não esticar o texto. Esquerda alinhado, sem justificar (justificado na web cria rios). Centralizado só para 1–2 linhas de display.

### 7. Números são interface
Dados que mudam ou se comparam (preços, métricas, timers, tabelas): `tabular-nums` sempre - números proporcionais "dançam" ao atualizar e desalinham colunas. Valores monetários grandes: considere reduzir os centavos (padrão fintech). Alinhe números à direita em tabelas.

## Ajustes ópticos (o que separa craft de template)

- Centragem óptica ≠ matemática: ícones e glifos assimétricos precisam de deslocamento manual de 1–2px.
- Alinhe texto ao lado de ícone pela altura-x, não pela caixa da fonte.
- Aspas e bullets penduradas fora da margem em citações (hanging punctuation).
- Título sobre imagem: reforce contraste com scrim, não com stroke.
- Corte de descendentes: padding vertical de botões parece desigual porque a fonte tem espaço interno - compense a olho, não confie no box model.

## Workflow de entrega

1. Defina os tokens: família(s), escala com papéis nomeados, pesos, cores de texto, line-heights - como tabela ou CSS custom properties.
2. Aplique numa tela real com conteúdo real (título longo, nome de 40 caracteres, número de 7 dígitos).
3. Rode o checklist de `references/execution.md` (inclui Dynamic Type/zoom 2× e contraste AA).
4. Na entrega, justifique as 2–3 decisões principais em uma linha cada ("tracking -0.02em no display porque Inter alarga acima de 32px").

## Teste rápido

Tire a cor e as imagens da tela (mentalmente ou de fato): a hierarquia sobrevive só com o texto? Se sim, a tipografia está fazendo o trabalho. Se não, nenhuma cor vai salvar.
