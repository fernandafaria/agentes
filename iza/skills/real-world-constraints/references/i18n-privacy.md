# Internacionalização e Privacidade por design

## Internacionalização (i18n)

### Texto cresce - projete para isso
- Inglês → português/espanhol: +20–30%; → alemão: +35%; → francês: +20%. Botões, tabs e labels dimensionados no limite quebram na primeira tradução.
- Regra: todo container de texto acomoda +40% ou trunca com elegância definida (onde, com reticências, com tooltip?).
- Alemão cria palavras compostas gigantes sem espaço para quebra; teste "Zahlungsbestätigung" no seu botão.

### RTL (árabe, hebraico)
- O layout espelha: navegação, ícones direcionais (setas, voltar), progresso. Ícones não-direcionais (lupa, engrenagem) não espelham.
- Números permanecem LTR dentro do texto RTL.
- Se RTL está no roadmap, use layout lógico desde o início (start/end, não left/right) - retrofit é caro.

### Cultura
- Cores: consulte a skill color-psychology (variações culturais mapeadas lá).
- Imagens e gestos: mãos, feriados e símbolos carregam significados diferentes - para mercados-alvo específicos, valide com alguém local.
- Tom: o casual americano pode ler como desrespeito em mercados mais formais (Japão, Alemanha corporativa).

## Privacidade por design (LGPD/GDPR aplicada a UI)

### Princípios que viram decisões de tela
- **Minimização**: cada campo do formulário precisa se justificar; todo dado a mais é atrito a mais + passivo regulatório. "Podemos pedir isso depois?" é pergunta de design.
- **Progressive disclosure de dados**: peça no momento do uso, com o porquê inline ("seu CEP calcula o frete"), não tudo no cadastro.
- **Padrões protetores por default**: o toggle de marketing vem DESLIGADO; o perfil vem privado. Default que expõe é dark pattern e, sob LGPD/GDPR, risco legal.

### Consentimento sem dark patterns
- Aceitar e recusar com o MESMO peso visual e mesmo número de cliques. "Aceitar tudo" gigante + "opções" escondido em cinza é padrão punido por reguladores europeus e criticado pela ANPD.
- Linguagem concreta: "usamos sua localização para X" - não "melhorar sua experiência".
- Revogar tão fácil quanto conceder, no mesmo lugar.

### Dados sensíveis em tela
- Saldo/valores: opção de ocultar com um toque (padrão de apps de banco brasileiros - o olho por cima do ombro é ameaça real).
- Mascare por padrão o que não precisa estar visível (cartão: •••• 4242); revele por ação explícita.
- Notificações: preview de conteúdo sensível (mensagem, valor, saúde) configurável e discreto por default.
- Telas de troca de contexto (multitarefa): apps financeiros/saúde ofuscam o snapshot.

### Checklist de entrega
1. Todo campo coletado tem justificativa de uso visível ou óbvia?
2. Recusar é tão fácil quanto aceitar?
3. Defaults protegem o usuário?
4. Dado sensível é ocultável/mascarado por padrão?
5. Excluir conta/dados é encontrável sem busca no Google?

Fontes: LGPD (Lei 13.709/2018) e guias da ANPD: https://www.gov.br/anpd · GDPR: https://gdpr.eu · Catálogo de dark patterns: https://www.deceptive.design
