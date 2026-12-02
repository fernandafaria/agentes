# Voz, microcopy e formulário - contrato de referência

> Página de referência, **não lente**. Consolida o que os SOULs de `@safo`
> (`teams/design-ux/agents/kinneret-yifrah/SOUL.md`) e `@mercurio`
> (`teams/design-ux/agents/luke-wroblewski/SOUL.md`) já afirmam, mais o que
> a WCAG 2.2 e a especificação HTML decidem sozinhas. Cada linha diz de onde
> vem. O que nenhuma das três fontes decide fica marcado como **lacuna** - não
> foi completado de memória.

## Por que não é lente (trava de `iza/souls/README.md`)

Lente nova exige: 5 camadas preenchidas, ≥3 fontes citadas, ≥5 quotes diretas
e uso em `references/` de uma skill. Contagem no repo (2026-10-28):

| Critério | Voz/microcopy (`@safo`) | Formulário/mobile (`@mercurio`) |
|---|---|---|
| Arquivo em `iza/souls/` com as 5 camadas | não existe | não existe |
| Fontes no repo | 1 livro listado (`knowledge/kinneret-yifrah/books/`), índice marcado `stub_awaiting_verification` | 3 livros listados + índice de blog/podcast (`knowledge/luke-wroblewski/`), sem trecho dos livros |
| Quotes diretas verificadas | 0 | 1 epígrafe no SOUL + 5 trechos de pesquisa automática, todos sobre IA, nenhum sobre formulário; nenhum com URL de origem conferida |
| Usada em `references/` de skill | não (até esta página) | não (até esta página) |

**Lacuna de citação registrada:** para virar lente, falta ingerir o livro de
deles ≥5 frases com página ou URL. Até lá, esta página é a única fonte e não
fala em nome de ninguém.

## As duas perguntas (já no SOUL de `@safo`, "How You Think")

1. **O que a pessoa está tentando fazer agora?**
2. **O que ela precisa saber para fazer isso?**

Toda string da tela responde às duas antes de ganhar forma. A terceira - "qual
é o jeito mais claro e curto de dizer?" - é a escrita, não a pergunta.

## Microcopy

| Peça | Regra | Origem |
|---|---|---|
| Botão | Diz a ação e o resultado, não o mecanismo: "Começar a pesquisa", nunca "Enviar"/"Submit" | SOUL `@safo` (Invitation-over-command; "Submit" vs. "Create your account") |
| Erro | Problema + solução + empatia. Nunca culpa a pessoa, nunca código ("Erro 500") | SOUL `@safo` (Error Message Formula) |
| Erro | Não depende só de cor; o texto identifica o campo e o que fazer | SOUL `@safo` (Accessibility Writing Guidelines, 7) + WCAG 2.2 1.4.1 e 3.3.1 |
| Estado vazio | Não é beco sem saída: diz por que está vazio e qual o próximo passo | SOUL `@safo` (Step 3 do audit: "Are empty states dead ends?") |
| Estado vazio, erro, espera, sucesso | Mesmo tom nos quatro | `interface-as-relationship` (Voice consistency) |
| Humor | Raramente em erro e carregamento; às vezes em vazio e onboarding | SOUL `@safo` (Humor is strategic) |
| Link | Texto descritivo, nunca "clique aqui" | SOUL `@safo` + WCAG 2.2 2.4.4 |

### Atributos de voz

- 3 a 5 adjetivos, cada um com exemplo antes/depois; voz é fixa, tom varia por
  contexto (erro, sucesso, onboarding). - SOUL `@safo` (Voice & Tone Design Process)
- Os cinco critérios de cada string: clareza, concisão, utilidade, consistência,
  personalidade. - SOUL `@safo` (Five Elements)
- **Lacuna:** os adjetivos da voz do produto não estão escritos em lugar nenhum
  do repo. Decisão de produto, não desta página.

### Dizer / não dizer

| Dizer | Não dizer | Origem |
|---|---|---|
| "Não conseguimos salvar. Confira a conexão e tente de novo." | "Erro 500: Internal server error" | SOUL `@safo` |
| "Começar a pesquisa" | "Enviar" | SOUL `@safo` |
| Um termo por conceito em todo o produto ("Entrar") | "Entrar" / "Login" / "Acessar" misturados | SOUL `@safo` ("Sign in" vs. "Log in" vs. "Login") |
| "você", voz ativa | voz passiva, jargão de marketing | SOUL `@safo` (Conversational Writing Principles) |
| O e-mail precisa ter @ | "Você digitou um e-mail inválido" (culpa) | SOUL `@safo` (Step 3) |

## Formulário e mobile

O SOUL de `@mercurio` nomeia as dimensões (Form Pattern Matrix: posição do
rótulo, momento da validação, tratamento de erro, `input type` no mobile;
alcance do polegar como contexto) mas **não registra qual escolha faz em cada
uma**. O que segue é o que a norma decide e, nas três linhas que eram lacuna,
o que a pesquisa citada abaixo decide (com o limite de cada estudo).

| Dimensão | Regra | Origem |
|---|---|---|
| Rótulo | Visível e associado ao campo (`<label for>` ou envolvendo). Placeholder não é rótulo | WCAG 2.2 1.3.1, 3.3.2, 4.1.2 - o validador reprova (`scripts/validate_iza_delivery.py`) |
| Posição do rótulo | Acima do campo, fora dele, sempre visível. No mobile o campo ocupa a largura toda. Rótulo flutuante não é o padrão: só mitiga parte dos problemas do placeholder. Exceção do estudo: formulário de 1–2 campos (ex.: só e-mail) pode ter rótulo à esquerda | [B1], [N1] |
| Momento da validação | Erro é anunciado em texto quando ocorre e não some sozinho | WCAG 2.2 3.3.1, 4.1.3 |
| Momento da validação (blur, envio, tempo real) | Validar ao sair do campo, nunca antes de a pessoa terminar de digitar. Depois que um erro aparece, revalidar enquanto ela corrige: o erro some assim que o valor fica certo, sem esperar sair do campo. Campo complexo (senha nova) mostra o critério enquanto digita. Erro que só o servidor confirma aparece no envio, ao lado do campo | [B2], [N2] |
| Dado já informado | Não pedir de novo no mesmo fluxo (preencher ou oferecer escolha) | WCAG 2.2 3.3.7 |
| Login | Sem teste cognitivo; colar senha e gerenciador de senha funcionam | WCAG 2.2 3.3.8 |
| `input type` | O tipo do dado: `email`, `tel`, `url`, `number` só para quantidade, `date`; `autocomplete` com o propósito do campo | HTML (tipos de `input`) + WCAG 2.2 1.3.5 |
| Alcance do polegar / alvo | Alvo ≥ 24×24 CSS px (ou espaçamento equivalente); arrastar sempre tem alternativa de toque | WCAG 2.2 2.5.8, 2.5.7 |
| Alcance do polegar (zona da tela) | Não desenhar para uma pegada só: em 780 observações de toque, 49% usavam uma mão, 36% apoiavam o aparelho numa mão e tocavam com a outra, 15% usavam as duas, e as pessoas trocam de pegada no meio da tarefa. Conteúdo e ação principal no centro da tela; ações secundárias nas bordas de cima e de baixo; terciárias em menu, a partir dos cantos. Alvo de canto maior que alvo central (~12 mm contra ~7 mm). **Diverge** de `hig-fluency`, que põe a ação primária embaixo, na "zona do polegar", seguindo a Apple: em app iOS nativo vale a HIG; fora dele, esta linha | [H1], [H2] |
| Foco | Campo focado não fica escondido por teclado virtual, barra fixa ou banner | WCAG 2.2 2.4.11 |

## Como usar

- Na corrida da Iza (`workco-ui-ux` → `frontend-design` → protótipo →
  `taste-judge` → auditoria de acessibilidade), esta página entra no protótipo:
  todo texto da tela é real e passa pelas duas perguntas.
- Onde a linha diz **lacuna**, a entrega declara a escolha como decisão própria
  em `decisions_after`, sem atribuí-la a ninguém.
