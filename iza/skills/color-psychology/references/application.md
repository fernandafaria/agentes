# Aplicação prática - receitas e ferramentas

## Semântica de UI (fixa, independente da marca)

| Papel | Convenção | Nota |
|---|---|---|
| Sucesso | Verde | Sempre com ícone/texto junto (daltonismo) |
| Erro/destrutivo | Vermelho | Nunca reutilize o tom exato da marca se ela for vermelha |
| Alerta | Amarelo/âmbar | Fundo claro + texto escuro (amarelo puro não segura texto branco) |
| Informação | Azul | Diferencie da cor de ação se a ação for azul |
| Ação primária | Cor de marca | 1× por tela |
| Desabilitado | Neutro médio | Contraste reduzido mas ainda legível (não fantasma) |

## Escala de tons (por cor da paleta)

Gere 8–10 tons (50, 100, 200 … 900):
- 50–100: fundos suaves, hover de itens
- 200–300: bordas, divisores, estados secundários
- 500–600: a cor "de verdade" - botões, links
- 700–800: hover/pressed de botões, texto colorido acessível sobre claro
- 900: texto sobre fundos 50–100 da mesma família
Em dark mode: reduza saturação e luminosidade dos fundos; aumente luminosidade das cores de ação (o 500 do light vira ~400 no dark). Nunca inverta mecanicamente.

## Proporção 60/30/10

- 60% neutra dominante (fundo, superfícies, texto)
- 30% cor secundária/superfícies de apoio
- 10% cor de ação e acentos
Se a cor de marca ocupa 60% da tela, ela deixa de destacar o que importa - marcas fortes em UI aparecem pouco e nos momentos certos.

## Cor e conversão - o que dizer ao usuário

- O clássico "botão vermelho vs verde" (HubSpot/Performable): o vermelho ganhou naquele teste porque contrastava com a página verde - efeito isolamento, não poder do vermelho.
- Recomendação honesta: CTA na cor de MAIOR contraste com o entorno, coerente com a paleta; depois A/B se o volume justificar.
- Urgência (vermelho/laranja em countdown) funciona mas desgasta - reserve para urgência real.

## Acessibilidade - checklist executável

1. Contraste: texto normal ≥4.5:1; texto grande (≥24px ou 19px bold) ≥3:1; componentes de UI ≥3:1.
2. Verifique programaticamente (fórmula WCAG de luminância relativa) - o olho erra em telas diferentes.
3. Simule protanopia/deuteranopia/tritanopia; pares de risco: vermelho×verde (o pior), verde×marrom, azul×roxo.
4. Informação nunca só por cor: estado de erro = borda + ícone + mensagem; gráficos = padrões/formas além da cor.
5. `prefers-contrast` e modo de alto contraste: teste se a paleta degrada bem.

## Ferramentas

- Contraste: https://webaim.org/resources/contrastchecker/
- Paletas acessíveis com escala: https://www.radix-ui.com/colors e https://uicolors.app
- Simulador de daltonismo: Sim Daltonism (macOS) ou https://www.color-blindness.com/coblis-color-blindness-simulator/
- Teoria aplicada a UI: capítulo de cor do Refactoring UI (Refatoradores de UI)

## Paletas de partida por tipo de produto (hipóteses, não leis)

| Produto | Partida sugerida |
|---|---|
| Fintech B2C | Neutros frios + 1 cor de ação fora do azul (diferenciar) OU azul (converter confiança) - decisão consciente |
| Saúde/wellness | Neutros quentes + verde suave ou lavanda; evitar vermelho fora de alertas |
| Produtividade/SaaS | Neutro dominante + 1 ação vibrante; semânticas discretas (padrão Linear) |
| E-commerce | Neutra + ação de alto contraste; vermelho/laranja só para promoção real |
| Educação/kids | Multi-cor com regras rígidas de papel por cor; saturação alta, fundos claros |
| Luxo | Preto/off-white; cor quase ausente; material (foto) carrega a emoção |
