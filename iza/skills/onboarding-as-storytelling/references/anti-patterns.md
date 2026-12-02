# Anti-padrões - onboarding-as-storytelling

Os quatro modos clássicos de falha. Todos compartilham a mesma raiz: tratar o first-use como apresentação do produto em vez de entrega da promessa. Em auditoria, cada achado é classificado num destes (ou declarado fora deles).

## 1. Tour de features de 9 telas

O carrossel de boas-vindas que apresenta o produto tela a tela ("Aqui é o dashboard… Aqui você configura… Deslize para continuar"). Cronologia de telas não é narrativa: não há promessa, não há valor, não há aha - há inventário.

- **Por que falha:** a pessoa não tem contexto para reter nada (não fez nada ainda), então desliza sem ler até o botão final. O tour consome o momento de maior motivação da jornada - a chegada - sem entregar valor nenhum.
- **Sintoma diagnóstico:** métricas do tour mostram avanço rápido e uniforme entre telas (ninguém lê) e o suporte recebe as mesmas dúvidas que o tour "cobria".
- **O que fazer:** cortar o tour; a primeira ação real da pessoa ensina mais que nove telas sobre ela. Feature relevante se apresenta **no momento de uso** (disclosure progressiva), não na porta.
- **Caso-limite:** se o tour existe porque "os usuários se perdem sem ele", o problema é estrutural - navegação que precisa de tour é navegação que falhou. Guardrail: recusar e apontar `workco-ui-ux`.

## 2. Tooltip storm

A primeira tela abre com uma tempestade de balões apontando para cada elemento ("Este é o menu", "Clique aqui para criar", "Aqui ficam as configurações"), às vezes em sequência forçada de "próximo → próximo → próximo".

- **Por que falha:** instrução colada em cima é confissão de que a interface não sinaliza sozinha. Quando algo simples precisa de rótulo explicativo, o design falhou - e sete tooltips são sete confissões simultâneas. A pessoa fecha tudo sem ler para alcançar a tela que veio usar.
- **Sintoma diagnóstico:** os tooltips explicam ícones ambíguos, gestos secretos ou navegação - ou seja, explicam exatamente o que a interface deveria tornar descobrível.
- **O que fazer:** no máximo UM apontamento contextual por momento, disparado pela ação da pessoa (não pelo load da tela), dispensável, e apenas para ação não-óbvia de alto valor. Todo o resto é problema de sinalização da própria interface.
- **Caso-limite:** tooltip storm é quase sempre sintoma estrutural. Se a lista de tooltips desejados passa de dois, aplicar o guardrail: recusar e apontar `workco-ui-ux`.

## 3. Pedir permissões (e dados) antes de dar valor

Notificação, localização, contatos, câmera - pedidos em rajada no primeiro launch. Ou o formulário de cadastro de 12 campos antes de mostrar qualquer coisa. O produto cobra pedágio antes de provar que a viagem vale.

- **Por que falha:** sem valor demonstrado, a pessoa não tem base para decidir - e o custo é assimétrico: permissão negada no sistema raramente é re-concedida (o produto perde o canal para sempre), e cada campo de formulário na porta corta uma fatia do funil.
- **Sintoma diagnóstico:** prompts de permissão do sistema disparando no primeiro segundo; taxa de negação alta; abandono concentrado no cadastro.
- **O que fazer:** cada pedido migra para o contexto em que gera valor visível, com o ganho declarado no momento ("ative notificações para saber quando o relatório ficar pronto" - depois de pedir o relatório). Signup mínimo, campos de perfil adiados para depois do aha; quando possível, experimentar antes de cadastrar.
- **Caso-limite legítimo:** produto cujo núcleo exige o dado (app de banco precisa de autenticação). Aí o pedido vem com a promessa reafirmada no próprio pedido e o menor lote possível - pedir o indispensável para o primeiro valor, não o desejável para o perfil completo.

## 4. Gamificação vazia

Confete por criar conta. Badge "Primeiros passos!" por abrir o app. Barra "perfil 60% completo" empurrando campos opcionais. Streak no dia 1. Celebração e mecânica de progresso aplicadas a etapas que não entregaram valor nenhum.

- **Por que falha:** celebração é moeda - celebrar o nada desvaloriza a moeda inteira. Quando o produto comemora a criação de conta com o mesmo entusiasmo do primeiro resultado real, a pessoa aprende que as comemorações não significam nada. Barra de progresso de perfil é interesse do produto (coleta de dados) fantasiado de conquista da pessoa.
- **Sintoma diagnóstico:** a mecânica de progresso mede passos do produto (conta criada, perfil preenchido, tour concluído) e não valor da pessoa (primeiro resultado, primeira entrega, primeiro insight).
- **O que fazer:** celebrar UMA vez, curto e proporcional, o primeiro valor real entregue (o aha), e ancorar toda mecânica de retorno em valor concreto ("seu relatório está pronto"), não em métrica de vaidade. Se não há valor para celebrar, a correção é entregar valor - não decorar a ausência dele.

## Meta-anti-padrão: onboarding como band-aid

Os quatro acima têm uma versão terminal comum: o onboarding que cresce a cada release para compensar um produto que ninguém quer consertar. Tour mais longo, mais tooltips, mais checklists - instrução acumulando em cima de estrutura quebrada. O crescimento do onboarding ao longo do tempo é métrica de dívida estrutural. Resposta única: parar de escrever manual e consertar a porta (`workco-ui-ux`).
