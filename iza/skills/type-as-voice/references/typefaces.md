# Escolha e pareamento de fontes

## Critérios de escolha para UI (nesta ordem)

1. **Legibilidade em tamanho pequeno**: formas abertas, altura-x generosa, "Il1" e "0O" distinguíveis (teste sempre).
2. **Gama de pesos**: mínimo 4 úteis (regular, medium, semibold, bold). Hierarquia sem pesos vira malabarismo de tamanho.
3. **Números tabulares** disponíveis (feature `tnum`) - eliminatório para produto com dados.
4. **Variable font**: um arquivo, todos os pesos - melhor performance e microajustes.
5. Licença e idiomas do público (acentos completos do pt-BR são o mínimo; cirílico/árabe se o produto for global).

## Regras de pareamento

- Par clássico que sempre funciona: serif de display para títulos + sans neutra para UI/corpo.
- Contraste claro entre as famílias (serif+sans, geométrica+humanista) - duas sans parecidas parecem erro, não escolha.
- As duas precisam de altura-x compatível; se os tamanhos "iguais" parecem diferentes, ajuste com `font-size-adjust` ou manualmente.
- O papel de cada família deve ser mecânico: display SÓ em títulos de nível 1–2 e hero; todo o resto na workhorse. Exceção vira bagunça.

## Onde buscar

- Google Fonts (filtre por "variable"): https://fonts.google.com
- Fontshare (grátis, qualidade alta): https://www.fontshare.com
- Uso no mundo real por site/app: https://fontsinuse.com
- Pareamentos testados: https://fontpair.co

## Cânone para aprofundar

- Tipógrafo Prático's Practical Typography (o essencial em 2h): https://practicaltypography.com
- Thinking with Type (Tipógrafa Didática) - fundamentos
- The Elements of Typographic Style - a bíblia
- Refactoring UI, capítulos de texto - tipografia utilitária de produto
