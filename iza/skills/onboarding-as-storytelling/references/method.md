# Método - o arco narrativo do onboarding

Onboarding é a travessia entre "sei o que quero" e "consegui fazer" - a distância entre intenção e execução na primeira sessão. O produto no dia 1 não significa nada para quem chega; o significado é despejado pelo uso. O arco abaixo estrutura o primeiro despejo. Os capítulos são sequenciais na experiência da pessoa, mas o design começa pelo fim: primeiro se define o aha moment, depois se corta o caminho até ele.

## Capítulo 1 - Promessa

A primeira tela reafirma o motivo pelo qual a pessoa veio - o resultado, não a ferramenta. Quem instala um app de finanças não quer "conhecer o dashboard"; quer saber para onde o dinheiro vai.

- **Uma promessa por onboarding.** Produto que faz 30 coisas escolhe UMA para a primeira sessão. As outras 29 se descobrem em uso.
- **Promessa honesta.** Só prometa o que a primeira sessão entrega. Se o valor completo depende de dados que demoram (integração, acúmulo, processamento), a promessa da primeira sessão é o passo verificável ("conecte e veja suas 3 maiores despesas do mês"), não o resultado final ("controle total das suas finanças"). Promessa quebrada na primeira sessão custa mais que promessa modesta cumprida - a pessoa não volta para conferir se melhorou.
- **Teste do capítulo:** a primeira tela responde "o que eu ganho?" ou "o que isso faz?". A segunda é tour.

## Capítulo 2 - Primeiro valor no menor caminho

Cada passo entre a promessa e o primeiro valor passa por um filtro binário: **ou coleta algo indispensável para entregar o valor, ou é cortado** (ou adiado para depois do aha).

- **Contar os passos.** O caminho atual tem N passos; para cada um, escrever a justificativa "sem isso o valor não existe porque…". Passo sem justificativa cai. É comum o caminho encolher pela metade só com o filtro.
- **Dados e permissões entram em contexto.** O pedido acontece no momento em que gera valor visível, com o ganho declarado no pedido ("ative notificações para saber quando o relatório ficar pronto" - depois de pedir o relatório). Nunca em lote na porta de entrada. Cada pedido prematuro tem taxa de recusa que vira dívida permanente (permissão negada raramente é re-concedida).
- **Signup depois do gosto, quando possível.** Deixar a pessoa experimentar o núcleo antes de criar conta (o padrão consagrado pelo Duolingo: a primeira lição vem antes do cadastro). Quando o signup é inevitável antes (dado sensível, colaboração), reduzi-lo ao mínimo indispensável e adiar todo campo de perfil.
- **Métrica do capítulo:** time-to-first-value - tempo e passos até o primeiro valor real. É a métrica-mãe do onboarding; funil de conclusão de tour não mede nada que importe.

## Capítulo 3 - Aha moment

O instante em que a promessa é **provada com o contexto da própria pessoa** - dado dela, conteúdo dela, resultado dela. Demo genérica prova que o produto funciona para o vídeo de marketing; aha prova que funciona para ela.

- **Definir com precisão.** "Entendeu o produto" não é aha. Aha é observável: viu o primeiro relatório com os números dela, enviou a primeira mensagem e recebeu resposta, publicou e viu no ar. Se o time não sabe apontar o aha, essa é a primeira tarefa - antes de desenhar qualquer tela.
- **Ponte quando o valor demora.** Se o aha real depende de tempo (dados acumulando, time entrando, integração processando): dado de exemplo explicitamente rotulado como exemplo, resultado parcial imediato com o que já existe, e expectativa honesta de quando o valor completo chega. Nunca tela vazia com "volte amanhã".
- **Teste do capítulo:** descrever o aha em uma frase com sujeito, verbo e o dado da pessoa. Se a frase é sobre o produto ("ela conhece os recursos"), não há aha.

## Capítulo 4 - Hábito

A primeira sessão termina; a história continua se existir motivo para voltar - ancorado no **valor entregue**, nunca em medalha.

- **Gancho de segunda sessão.** O que ficou em andamento, o que vai mudar, o que a pessoa começou e quer ver crescer. O reengajamento (push, email, badge de app) referencia esse valor concreto ("seu relatório de outubro está pronto"), não o produto ("sentimos sua falta").
- **Loop, não evento.** Onboarding bom desemboca no uso normal: a última tela do first-run é a primeira tela do dia a dia, já populada com o que a pessoa fez. Se a transição exige "agora explore por conta própria", o capítulo 4 não foi escrito.
- **Progresso real, celebração proporcional.** Comemorar o primeiro valor entregue, sim - uma vez, curto, proporcional. Confete por criar conta é celebrar o nada (ver anti-padrões).

## Transversais ao arco

### Skip sempre disponível

- Toda etapa de onboarding tem saída visível, e pular **não pune**: quem pula cai num produto utilizável com empty states que ensinam (ver abaixo), não num vazio hostil que força a volta ao tour.
- Skip é dado, não derrota: taxa de skip alta num passo específico diz que o passo não justificou a própria existência.
- Onboarding que sequestra a tela sem saída trata a pessoa como suspeita de incompetência. Quem já conhece o padrão da categoria atravessa direto.

### Empty state como primeiro capítulo

- Toda tela que nasce vazia é página 1 da história daquela tela: diz **o que existirá ali, por que vale a pena, e qual é a primeira ação** - com o convite embutido ("Crie seu primeiro projeto" com o botão ali, não "Nenhum projeto encontrado").
- O empty state é o onboarding permanente: alcança quem pulou o first-run, quem voltou depois de semanas, quem abriu uma área nova. Por isso ele é desenhado com o mesmo rigor do fluxo principal - é o capítulo que mais gente lê.
- Padrão canônico: o empty state que mostra um exemplo do resultado (miniatura, template, dado de amostra rotulado) encurta a distância entre "tela vazia" e "sei o que fazer aqui".

## Ordem de projeto (modo desenhar)

1. Definir o aha moment (capítulo 3) - sem ele, nada se corta com critério.
2. Cortar o caminho até ele (capítulo 2) - filtro binário passo a passo.
3. Escrever a promessa que esse caminho cumpre (capítulo 1) - honesta por construção.
4. Desenhar empty states e skip (transversais).
5. Desenhar o gancho de hábito (capítulo 4).
6. Instrumentar time-to-first-value e o evento de ativação.
