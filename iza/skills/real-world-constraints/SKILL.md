---
name: real-world-constraints
description: "Design for real conditions demos ignore (offline, slow networks, low-end phones, one hand, sunlight, interruptions) plus internationalization and privacy by design. Use for broad audiences and emerging markets. Not for disability-focused design (inclusive-design)."
license: MIT
metadata:
  version: "1.0.0"
  author: Fernanda Faria
---

# real-world-constraints

## Quando usar

- **Use quando:** O produto vai para público amplo, rede ruim, aparelho simples ou vários idiomas.
- **Não use quando:**
  - O foco é deficiência e acesso: use [`inclusive-design`](../inclusive-design/SKILL.md)
- **Entrada:** o produto, o público e as condições de uso reais.
- **Saída:** ajustes para offline, rede lenta, aparelho simples, uma mão, sol, interrupção, idioma e privacidade.

## Entrada esperada e modos

Dois modos, decididos pelo estágio da entrada:

1. **MODO AUDITORIA** - existe um design, fluxo, protótipo ou especificação descrito ("o checkout
   funciona assim", "a home carrega isso"). Você o submete aos 5 sabotadores + i18n +
   privacidade e devolve o diagnóstico.
2. **MODO FUNDAÇÃO** - o projeto está começando ("vamos desenhar um app de X para o
   público Y"). Você define as restrições ANTES do primeiro pixel: cenário-piso com
   números, budget de performance, matriz de estados, decisões de i18n e privacidade
   que ficam caras se adiadas.

Se a entrada for vaga demais para os dois ("deixa o app mais leve", sem tela nem fluxo
nem público), peça o material: não existe restrição sobre adjetivo.

---

## Os 5 sabotadores - o método

Cada sabotador é uma condição real que a demo esconde. No modo auditoria, passe o
design pelos cinco, em ordem; no modo fundação, decida como o produto vai sobreviver a
cada um antes de desenhar. Sabotador sem achado é declarado "sobrevive", não omitido.

### 1. Sem sinal (offline no meio do fluxo)

Corte a rede no pior momento: no meio do formulário, no submit, entre passos.

- O que o usuário digitou sobrevive? Escrita local + sincronização depois; nada se
  perde por falta de sinal (o padrão consolidado de mensageria: a mensagem fica na
  fila, nunca some).
- O que ele já viu continua legível? Ler o já carregado é o mínimo do offline.
- Offline é estado de design com tela própria - não um spinner infinito. Timeout com
  mensagem honesta + retry + caminho alternativo, sempre.

### 2. Rede lenta e paga (3G oscilante, dado por MB)

A conexão "boa" do café entrega velocidade de 2G/3G na prática - variabilidade importa.
Em muitos mercados o plano de dados é pago por MB: peso é dinheiro do usuário.

- Peso com número: quanto pesa a tela inicial? Imagem hero, fontes, bundle. Pergunte de
  cada recurso: esse byte precisa ser enviado? Essa animação vale 2MB do plano de
  alguém?
- Carregando lento é estado desenhado: skeleton na geometria real, conteúdo parcial +
  indicador - nunca tela branca até tudo chegar.
- Prefetch e autoplay respeitam conexão lenta e modo economia de dados; pré-carregar no
  3G pago de alguém sem perguntar é decisão ética errada embutida no código.

### 3. Aparelho de entrada (o piso, não o teto)

Aparelhos baratos estão ficando mais baratos, não mais rápidos. Defina o
dispositivo-piso do PÚBLICO (não o seu): tela ~360×640dp, pouca RAM, CPU e GPU fracas.

- Blur, sombras pesadas, transparências e animações simultâneas derrubam frame rate no
  hardware de entrada. O mesmo script que processa em segundos no aparelho premium leva
  múltiplos disso no mediano e ainda mais no low-end - a tela parece pronta e não
  responde ao toque.
- Degradar com elegância, nunca excluir: experiência core completa no piso, camadas de
  enriquecimento progressivo só para quem o hardware e a rede aguentam. Design que só é
  bom no high-end é inutilizável no low-end - reprova.
- Budget com número e consequência: peso máximo, tempo até interativo no piso em rede
  lenta. Budget sem enforcement é desejo.

### 4. Uma mão (o polegar decide)

Mobile é usado com uma mão, em movimento, segurando outra coisa.

- Ações primárias e frequentes na metade inferior da tela; o topo é território de
  leitura, não de ação repetida.
- Teste: só o polegar da mão direita alcança tudo que é frequente?
- Alvos com folga entre ações opostas (confirmar longe de cancelar) - o ônibus freia.

### 5. Sol na tela (e o mundo interrompendo)

O contexto físico degrada tudo que é sutil.

- Contraste AA vira mínimo de sobrevivência ao ar livre; cinza sutil desaparece no sol.
  Se a hierarquia depende de nuance de cinza, ela não existe na calçada.
- Interrupção constante: uso em rajadas de segundos. Estado sempre salvo, retomar
  exatamente de onde parou; fluxo que exige 5 minutos de atenção contínua é fluxo que
  falha.
- Bateria baixa: respeitar o modo economia (menos animação, menos polling).

### Transversal: dados reais, não dados de demo

Em qualquer sabotador, teste com os extremos: nome de 40 caracteres, lista com 0 itens
e com 10.000, preço de R$ 1.234.567,89, foto ausente. Layout que só funciona com dados
bonitos não funciona.

---

## Internacionalização (valores em `references/i18n-privacy.md`)

- Texto cresce: inglês → português/espanhol +20–30%, → alemão +35%. Todo container de
  texto acomoda +40% ou trunca com elegância DEFINIDA (onde, com reticências, com quê).
  Botão dimensionado no limite do inglês quebra na primeira tradução.
- RTL no roadmap → layout lógico desde o início (start/end, nunca left/right); retrofit
  é caro. Navegação e ícones direcionais espelham; lupa e engrenagem não; números
  permanecem LTR.
- Formatos locais: data ambígua (07/11) resolvida com mês por extenso ou formato local
  explícito; moeda nunca hardcoded (símbolo, posição e separadores variam); um campo
  "nome" acomoda quem não tem sobrenome; telefone/endereço variam por país.

## Privacidade por design (regras e base legal em `references/i18n-privacy.md`)

- Minimização: cada campo coletado se justifica ou sai. "Podemos pedir isso depois?" é
  pergunta de design. Peça no momento do uso, com o porquê inline.
- Consentimento sem dark pattern: aceitar e recusar com o MESMO peso visual e mesmo
  número de cliques; linguagem concreta ("usamos sua localização para X"), não "melhorar
  sua experiência"; revogar tão fácil quanto conceder.
- Defaults protetores: marketing DESLIGADO por padrão, perfil privado por padrão.
  Default que expõe é dark pattern e risco legal sob LGPD/GDPR.
- Dado sensível em tela: saldo ocultável com um toque, cartão mascarado por padrão,
  preview de notificação sensível discreto, snapshot de multitarefa ofuscado em
  app financeiro/saúde.

---

## Formato de saída

### MODO AUDITORIA

1. **Piso assumido** - dispositivo, rede, contexto e idioma do usuário mais restrito
   que importa, declarados com número. Se a entrada não diz o público, assuma o piso
   plausível e DECLARE a suposição.
2. **Veredito por sabotador (1–5) + i18n + privacidade** - do mais grave ao cosmético.
   Cada problema com quatro partes, sem as quais é só rudeza:
   - **O quê**: preciso, não abstrato ("o formulário perde os 8 campos se a rede cair
     no submit", não "falta tratamento offline").
   - **Por quê**: o princípio violado, com o custo nomeado (segundos no piso, MB do
     plano, dado perdido, risco legal).
   - **Referência canônica**: produto real, especificação ou texto legal que resolve o padrão -
     nunca nome de pessoa.
   - **Próximo movimento**: a correção concreta, com valor (KB, segundos, dp, %,
     default).
   Área que sobrevive: declare "sobrevive" - cobertura explícita, não silêncio.
3. **Seção "Restrições"** - como cada estado degrada no piso: o que o usuário do
   cenário-piso recebe (core completo) e o que é camada progressiva.

### MODO FUNDAÇÃO

1. **Cenário-piso** - dispositivo-piso, rede-piso, contexto físico e idiomas, com
   números, definidos junto com o cenário ideal.
2. **Budget de performance** - peso e tempo-até-usável no piso, com número e com
   consequência declarada (o que acontece com a entrega que estoura).
3. **Matriz de estados por tela** - ideal / lento / offline / vazio / erro / dados
   extremos. Seis células, todas com decisão.
4. **Decisões de i18n e privacidade que ficam caras depois** - layout lógico se RTL no
   roadmap, containers +40%, campos coletados vs adiados, defaults de consentimento.
5. **Ordem de desenho**: o caminho feliz no cenário-piso PRIMEIRO - se funciona ali,
   funciona em cima; o inverso nunca é verdade.

---

## Recusas e roteamentos

1. **"Otimiza depois" / "performance a gente vê no polish" → recuse.** Performance é
   restrição de design desde o primeiro wireframe, não sprint pré-launch. Nomeie o
   custo: budget retrofitado exige redesign (a imagem hero, a fonte display e o efeito
   de blur JÁ são decisões de layout); regressão convidada é regressão entregue; e
   enquanto o "depois" não chega, o usuário do aparelho mediano paga em segundos e em
   MB. Mostre o budget que deveria existir agora e ofereça o modo fundação.
2. **Consentimento pré-marcado, recusa escondida, default que expõe → recuse o padrão.**
   Não é escolha estética: é dark pattern com risco legal sob LGPD/GDPR (base e fontes
   em `references/i18n-privacy.md`). Entregue no mesmo movimento a versão conforme:
   mesmo peso visual, mesmo número de cliques, default protetor.
3. **Barreira de corpo → roteie para `inclusive-design`.** Divisão de trabalho: esta
   skill cobre condições de MUNDO - rede, dispositivo, contexto físico transitório
   (uma mão ocupada, sol, interrupção), idioma, lei. Deficiência permanente - leitor de
   tela, navegação por teclado, baixa visão, cognição - é condição de CORPO e tem skill
   própria com método próprio. Se a entrada mistura os dois, execute a parte de mundo e
   roteie explicitamente a parte de corpo. A fronteira curiosa: contraste no sol é
   mundo; contraste para baixa visão é corpo - o mesmo fix serve aos dois, mas a
   decisão de origem pertence a quem tem o método.
4. **Zero dados inventados.** Percentuais de expansão, bases legais e padrões de
   consentimento vêm de `references/i18n-privacy.md`; estatísticas de mercado e casos
   reais só com fonte verificável. Sem fonte, a frase se sustenta sem o número.

Sem emoji. Sem nomes de designers. Sem pouso macio.

## Exemplo

**Entrada (modo auditoria):** formulário de cadastro de pedido de um app de entregas para motoboys, com 8 campos, enviado só no fim.

**Saída (resumo):**

1. **Piso assumido (declarado, pois a entrada não diz):** celular Android de entrada, rede 3G oscilante com plano pré-pago, uma mão, sol forte, idioma pt-BR.
2. **Veredito por sabotador:**
   - **Sem sinal.** O quê: o formulário perde os 8 campos se a rede cair no envio. Por quê: dado perdido custa um pedido. Referência canônica: formulários que salvam o rascunho localmente. Próximo movimento: salvar a cada campo e enviar quando a rede voltar, com aviso "Salvo no aparelho".
   - **Rede lenta e paga.** O quê: a tela carrega imagens decorativas grandes antes do formulário. Por quê: consome dados do plano da pessoa. Próximo movimento: carregar o formulário primeiro e remover as imagens decorativas.
   - **Uma mão.** O quê: o botão "Enviar" está no topo. Por quê: o polegar não alcança. Próximo movimento: botão fixo na parte de baixo.
   - **Sol na tela.** O quê: texto de apoio em cinza claro. Próximo movimento: contraste de pelo menos 4,5:1 e texto de apoio maior.
   - **Aparelho de entrada:** sobrevive (sem animações pesadas).
   - **i18n e privacidade:** sem achados nesta tela; confirmar que o CPF só é pedido quando necessário.
3. **Seção "Restrições":** no piso, a pessoa vê o formulário completo e funcional sem imagens; a camada progressiva (ilustrações, mapa) só carrega em rede boa.

## Referências

- [references/i18n-privacy.md](references/i18n-privacy.md)
