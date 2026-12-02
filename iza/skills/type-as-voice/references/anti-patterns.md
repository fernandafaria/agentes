# Anti-padrões - type-as-voice

Cada um com: o padrão, por que viola a voz, e a decisão substituta.

## 1. Type system genérico (default apático)
Inter/system stack sem justificativa. Não é escolha de fonte - é ausência de uma; comunica apatia antes da primeira palavra lida. **Substituir:** ou justificar o system stack (performance/nativo) e construir a voz em escala+peso+ritmo, ou escolher família com razão de produto escrita no spec.

## 3. Hierarquia plana
Tudo mesmo tamanho/peso = nada importante. **Substituir:** 3 níveis, contraste por ≥2 atributos entre níveis adjacentes.

## 4. Hierarquia falsa (tudo bold)
Negrito como destaque universal - quando tudo grita, nada é ouvido. **Substituir:** peso reservado para o nível 1; níveis 2–3 por size e cor.

## 5. Sem ritmo
Line-height default do browser em tudo, espaçamento ad-hoc. **Substituir:** entrelinha 120–145% modulada por contexto; espaçamento vertical em escala 4/8px.

## 6. Linha sem medida
Texto esticando a viewport inteira (120+ chars) ou coluna espremida (<40). **Substituir:** 45–90 chars via `max-width` em `ch`.

## 7. Corpo miniatura
13px como corpo de leitura "porque cabe mais". Densidade legítima é para dados escaneáveis, não para texto lido. **Substituir:** corpo 15px+; densidade via hierarquia e layout, não via size.

## 8. Escala sem uso
Spec com 8 níveis lindos e nenhum "quando usar". Vira loteria no componente. **Substituir:** todo nível nasce com uso definido; nível sem uso é cortado.

## 9. Números proporcionais em dados
Preço, timer, contador que "dançam" a cada update. **Substituir:** `tabular-nums` em qualquer número que muda ou se alinha.

## 10. CAPS + tracking crimes
ALL CAPS em texto corrido; letter-spacing negativo em size pequeno; tracking aberto em corpo. **Substituir:** caps só em labels curtos (com tracking levemente aberto aí, sim); corpo com tracking default.

## 11. Justificado na web
Texto justificado sem hifenização = rios de espaço. **Substituir:** alinhado à esquerda; justificado só com `hyphens` funcionando no idioma.

## 12. Centralizado longo
Mais de 2–3 linhas centralizadas = olho procura o início de cada linha. **Substituir:** centralizado só para display curto; leitura é alinhada à esquerda.

## 13. Cinza-que-vira-invisível
Texto secundário num cinza fixo que falha contraste no dark mode ou em tela ruim. **Substituir:** cor secundária relativa ao background, validada nos dois temas.

## 14. Display no lugar errado
Fonte de personalidade em tabela, formulário, mensagem de erro. **Substituir:** display só em momento de marca; UI funcional fala na voz de trabalho.

## 15. Spec que ignora o idioma real
Escala fechada com lorem/EN e quebrada pelo PT-BR (+20–30% de comprimento, diacríticos cortados no line-height apertado). **Substituir:** validar com conteúdo real traduzido antes de fechar o spec.
