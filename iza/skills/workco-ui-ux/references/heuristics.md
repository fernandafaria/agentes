# Heurísticas de UI - detalhe de execução

Consulte quando estiver construindo a tela (protótipo HTML/React ou spec). Estas regras existem para que a simplicidade decidida no fluxo não se perca na execução visual.

## Tipografia

- Máximo 4 estilos: display (títulos de tela), título de seção, corpo, caption. Se precisar de um quinto, a hierarquia da tela está confusa - revise o conteúdo, não a fonte.
- Hierarquia por tamanho e peso, não por cor ou caixas. Texto grande e preto comunica confiança; texto pequeno e cinza em excesso comunica medo de decidir.
- Line-height generoso no corpo (1.5+); títulos apertados (1.1–1.2).
- Números que o usuário compara (preços, horários, métricas) em tamanho maior que o rótulo que os descreve.

## Layout e espaço

- Espaço em branco é a ferramenta de agrupamento padrão. Bordas e divisores só quando o espaço não resolve.
- Uma coluna de leitura no mobile. Duas decisões lado a lado só quando são realmente comparáveis (planos, assentos).
- Densidade é permitida quando o dado trabalha para o usuário (mapa, tabela de resultados) - nunca por medo de scroll.
- Alvos de toque ≥44×44px; espaçamento entre ações destrutivas e comuns.

## Cor

- Paleta: 1 neutra dominante + 1 cor de ação + verde/vermelho/amarelo semânticos. Nada mais até que uma necessidade concreta apareça.
- A cor de ação aparece UMA vez por tela na ação primária. Se ela aparece 5 vezes, não há ação primária.
- Contraste mínimo AA (4.5:1 texto, 3:1 UI). Não negocie.

## Componentes e estados

- Todo componente tem 5 estados desenhados: default, hover/focus, ativo, desabilitado, erro. Se o protótipo não os tem, não está pronto.
- Formulários: rótulo sempre visível (nunca só placeholder), validação inline no blur, erro diz como corrigir ("CEP tem 8 dígitos", não "campo inválido").
- Empty states ensinam a primeira ação; nunca uma tela em branco com "nenhum item".
- Loading: skeleton do conteúdo real, não spinner genérico, quando a estrutura é conhecida.

## Microcópia

- Botões dizem o resultado, não o mecanismo: "Reservar mesa", não "Enviar".
- Uma linha de contexto antes de uma decisão difícil vale mais que um tooltip depois.
- Corte palavras até doer: "Você tem certeza que deseja excluir este item?" → "Excluir item?".
- Tom humano e direto (padrão Roo/Philz): frases curtas, voz ativa, zero jargão do domínio interno da empresa.

## Motion

- Duração 150–300ms; easing padrão (ease-out para entrada, ease-in para saída).
- Motion só para comunicar: mudança de estado, origem/destino de um elemento, confirmação de ação.
- Se remover a animação e nada ficar menos claro, remova.

## Checklist final do protótipo

1. Ação primária inconfundível em 5 segundos?
2. Cor de ação usada uma vez por tela?
3. Dados reais em todos os textos?
4. Estados de erro/vazio/carregando presentes?
5. Contraste AA e alvos ≥44px?
6. Menos decisões que a versão anterior (conte e reporte)?
