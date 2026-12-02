# Plano: Aspasia e Iza públicas

## Já decidido (Fernanda)
- Conta: GitHub pessoal `fernandafaria`, repositório proposto `fernandafaria/agentes`.
- Licença: MIT, © 2026 Fernanda Faria. Skills de terceiros mantêm o MIT original com atribuição.
- Todas as skills da Iza e da Aspasia entram, revisadas uma a uma. As exceções estão em `AUDITORIA.md`, com o motivo.
- Lentes (souls) entram anonimizadas: arquétipos escritos do zero, sem nomes, citações ou biografias.
- Sem menções a marcas de clientes ou empregadores anteriores. A lente pessoal virou a lente genérica "Orquestradora".
- Lenny's Podcast entra com atribuição e links em `CREDITS.md` e `fontes/lennys-podcast/`, fora da MIT.
- Sem código interno. Autoria nos metadados: só "Fernanda Faria".

## Como publicar (quando aprovado)
1. Criar o repositório novo `fernandafaria/agentes`, público, **sem histórico anterior** (nunca tornar público o repositório privado de origem: o histórico git dele tem tudo).
2. Copiar o conteúdo desta pasta, fazer um único commit inicial e enviar.
3. Testar a instalação: `/plugin marketplace add fernandafaria/agentes` no Claude Code e a adição pelo repositório no Grok Bot e no Cursor.
4. Rodar de novo a auditoria (`AUDITORIA.md`) antes de cada nova versão.

## Depois (fora desta versão)
- Modelo (template) do Grok Bot com a Aspasia e a Iza já configuradas.
- Servidor MCP para expor as skills a clientes que não leem `SKILL.md`.

## Status
- Publicado em https://github.com/fernandafaria/agentes (histórico reescrito; main = b5684de).
- v0.3.0 (revisão de qualidade e sistemas multiagentes) publicado no commit b5684de, com o histórico reescrito.
- v0.4.0 (exemplos em todas as skills próprias e corpo em português) em commit local, aguardando revisão antes do envio.

## Em aberto
1. Aprovar o envio da v0.4.0.
2. Enviar (ou não) o pedido de limpeza do commit antigo 59ff004 ao suporte do GitHub (texto pronto em `github-purge-request.md`).
3. Decidir se os arquivos de `references/` também passam para português.
4. Template do Grok Bot e servidor MCP: versão futura.
