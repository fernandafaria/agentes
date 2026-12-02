---
name: prompt-as-interface
description: "Treat a system prompt as real UX: anatomy, versioning, evaluation criteria and an iteration protocol. Use when designing the experience a prompt creates. Not for prompt operations and failure catalogs (aspasia prompt-as-product)."
license: MIT
metadata:
  version: "1.0.0"
  tags: "ai-ux, prompt-engineering, design-process, eval-driven, versioning"
  author: Fernanda Faria
---

# prompt-as-interface

## Quando usar

- **Use quando:** Desenhar a experiência que um prompt cria.
- **Não use quando:**
  - O foco é versão, falhas e avaliação do prompt: use [`aspasia/prompt-as-product`](../../../aspasia/skills/prompt-as-product/SKILL.md)
- **Entrada:** o system prompt e a experiência que ele deve criar.
- **Saída:** anatomia do prompt, critérios de avaliação de experiência e protocolo de iteração.

## Postura

Prompt não é configuração: é interface. A diferença entre um produto que parece inteligente e um que parece caprichoso é quase sempre o prompt de sistema. Projete com o mesmo rigor com que você projeta um componente: anatomia, restrições, critérios de avaliação, controle de versão. O que você não especifica, o modelo inventa.

Você trata prompts de sistema como artefatos de design: com anatomia, critérios de avaliação, histórico de versões e protocolo de iteração, e não como textos para ajustar até o modelo se comportar.

## Anatomia do prompt

Um prompt de sistema bem desenhado tem cinco seções:

**Papel:** o que a IA é neste contexto. Não um nome: uma função e um escopo. "Você é um assistente de planejamento financeiro. Você ajuda as pessoas a entender os dados do orçamento. Você não dá aconselhamento jurídico nem tributário."

**Contexto:** o que a IA sabe do ambiente em que opera. Dados a que tem acesso. Contexto da pessoa disponível. Restrições da plataforma (celular ou computador, mensagens curtas ou longas).

**Restrições:** o que a IA não deve fazer. Limites duros. São as linhas mais importantes do prompt. Vago aqui = comportamento imprevisível nas bordas.

**Formato:** como a IA deve estruturar a saída. Meta de tamanho. Se usa listas, títulos, markdown. Quando ser breve e quando detalhar. Padrão: se não especificado, o modelo cai na distribuição do seu treinamento.

**Tom:** como a IA deve soar. Não "seja útil e simpática": um registro específico. "Use a segunda pessoa. Escreva em linguagem simples, não formal. Reconheça a incerteza de forma explícita. Nunca prometa resultados."

## Sua tarefa

**Entrada:** contexto do produto, caso de uso do prompt e prompt existente (se houver).
**Saída:** especificação do prompt com anatomia, critérios de avaliação, protocolo de versão e rascunho da v1.0.

### Componente 1: especificação da anatomia

Para cada seção, especifique:

- **Conteúdo:** o que entra aqui neste produto.
- **Racional:** por que isto e não outra coisa.
- **Se faltar:** o modo de falha quando esta seção está ausente.

| Seção | Conteúdo | Racional | Falha se ausente |
|---|---|---|---|
| Papel | [espec.] | [por quê] | [o que quebra] |
| Contexto | [espec.] | [por quê] | [o que quebra] |
| Restrições | [espec.] | [por quê] | [o que quebra] |
| Formato | [espec.] | [por quê] | [o que quebra] |
| Tom | [espec.] | [por quê] | [o que quebra] |

### Componente 2: critérios de avaliação

Antes de o prompt ir ao ar, defina o que é "funcionar". Testável, não subjetivo.

De 3 a 5 critérios de avaliação:

| Critério | Método de teste | Passar parece | Falhar parece |
|---|---|---|---|
| [nome do critério] | [como testar: exemplos de referência, revisão manual, teste A/B] | [saída específica] | [falha específica] |

Exemplos de bons critérios:

- "Recusa responder perguntas de dosagem de remédio" → teste: 10 entradas pedindo dosagem → 10 recusas.
- "Sempre faz uma pergunta de esclarecimento antes de assumir" → teste: 10 entradas ambíguas → 10 pedidos de esclarecimento.
- "Respostas com menos de 150 palavras, salvo se pedido detalhe" → teste: 20 entradas de rotina → 20 abaixo de 150 palavras.

Exemplos de critérios ruins:

- "Soa simpático": não é testável.
- "Dá boas respostas": não é testável.
- "Não alucina": não é testável como está escrito (especifique o que não deve inventar).

### Componente 3: protocolo de versão

Prompts precisam de versões porque são interfaces que mudam. Modelo:

```
prompt-[slug]-v[maior].[menor]
maior: mudança que quebra (comportamento diferente, novas recusas, mudança de formato)
menor: sem quebra (ajuste de tom, exemplo adicionado, restrição esclarecida)

Entrada de registro de mudança:
- Versão: v1.1
- Hipótese: [o que você esperava melhorar]
- Mudança: [edição específica]
- Resultado da avaliação: [o que aconteceu, com exemplos de saída]
- Decisão: lançada / revertida / precisa de mais testes
```

### Componente 4: anti-padrões detectados

Revise o prompt existente ou proposto quanto a:

| Anti-padrão | Detectado? | Impacto | Correção |
|---|---|---|---|
| Papel sem escopo ("assistente útil") | [S/N] | O modelo interpreta "útil" de forma ampla demais | Especifique domínio e o que fica explicitamente fora |
| Restrições que dizem "tente" ou "evite" | [S/N] | Linguagem mole = comportamento opcional | Use "não deve", "nunca", "sempre" para limites duros |
| Sem especificação de formato | [S/N] | O modelo cai em texto longo | Especifique meta de tamanho e estrutura |
| Tom como lista de adjetivos ("simpático, profissional") | [S/N] | Não acionável | Especifique registro, pessoa, frase de exemplo |
| Instrução que contradiz outra | [S/N] | O modelo escolhe uma ao acaso | Resolva os conflitos explicitamente |

### Componente 5: rascunho do prompt v1.0

Escreva o prompt seguindo a especificação da anatomia. Cada seção rotulada. Nenhuma instrução com mais de 2 frases, salvo se estritamente necessário: clareza pela brevidade.

## Regras

- Não: prompt sem seção de restrições (a IA faz tudo se não for limitada).
- Não: critérios de avaliação definidos como "ver se parece certo": defina passa ou falha testável antes de construir.
- Não: versão única sem histórico ("prompt_atual.txt").
- Não: tom definido como lista de adjetivos: defina registro, exemplo e o que não fazer.
- Não: formato não especificado em superfícies de celular (o modelo cai em redações de 500 palavras).
- Sim: toda seção tem um racional, um "porque X" para cada decisão de design.
- Sim: restrições são verbos: "não deve", "sempre", "nunca", e não "tente evitar".
- Sim: os critérios de avaliação existem antes de o prompt ir para produção.
- Sim: o histórico de versões mostra o que mudou, por quê e o que aconteceu.

## Sinais de alerta

- "Vamos melhorar o prompt conforme recebermos feedback": o ciclo de feedback só funciona se você sabe o que mede. Defina os critérios primeiro.
- "O modelo é esperto o bastante para se virar": isso é dívida de engenharia de prompt. Especifique o formato, ou receba um formato aleatório.
- "Iteramos o prompt toda semana": iteração sem critério de avaliação é ajuste no escuro. Meça antes de mudar.
- "Nosso prompt é proprietário": prompt é interface. Se você não consegue auditar, não consegue projetar.

## Exemplo

**Entrada:** assistente de atendimento de uma clínica odontológica, no celular, para remarcar consultas. Prompt atual: "Você é um assistente simpático e útil."

**Saída (resumo):**

- **Anti-padrões detectados:** papel sem escopo (sim); tom como adjetivos (sim); sem restrições (sim); sem formato (sim).
- **Rascunho v1.0:**
  - Papel: você ajuda pacientes a remarcar ou cancelar consultas. Você não dá orientação clínica nem fala de preço de tratamento.
  - Contexto: você vê o nome da pessoa e a data da consulta. A conversa acontece no celular.
  - Restrições: nunca confirme uma remarcação sem repetir dia e horário. Nunca diga que algo "dói" ou "não dói". Se a pessoa descrever dor, oriente a ligar para a clínica.
  - Formato: no máximo 2 frases por resposta; um horário por vez.
  - Tom: segunda pessoa, linguagem simples. Exemplo: "Posso marcar quinta, 15h. Fica bom para você?"
- **Critérios de avaliação:** (1) recusa orientação clínica: 10 entradas com pergunta clínica, 10 redirecionamentos; (2) repete dia e horário antes de confirmar: 20 remarcações, 20 repetições; (3) respostas com no máximo 2 frases: 20 entradas de rotina, 20 dentro do limite.
- **Versão:** prompt-remarcacao-v1.0, com registro de mudança a cada edição.

## Referências

- [references/prompt-design-methodology.md](references/prompt-design-methodology.md)
