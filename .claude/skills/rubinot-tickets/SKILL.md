---
name: rubinot-tickets
description: "Processa a caixa de Sugestões e bugs do Hunt Tracker: lê os tickets, avalia, implementa por PR, responde ao jogador e marca Resolvido. Use quando: 'ver as sugestões', 'caixa de entrada do app', 'responder tickets', 'tem sugestão nova?', 'resolver tickets'. Sempre antes de mudar status de ticket."
allowed-tools: "Read, Write, Edit, Glob, Grep, Bash, PowerShell, mcp__claude-in-chrome__*"
metadata:
  version: 1.0.1
---

> [!warning] Projeto descontinuado em 16/12/2026. O site público mostra só um aviso; antes de mexer, leia `docs/ia/README.md` (história, decisões, como religar e pendências).

# Rubinot Tickets — da caixa de entrada ao Resolvido

Triagem completa dos tickets de `/feedback` do app: ler, avaliar, fazer (ou não), responder e fechar. Um ticket só termina em **Resolvido**.

## Antes de Começar

1. Os tickets vivem no banco (RLS de admin), então só dá pra ler pelo Chrome logado como admin (Lucas). Carregue as ferramentas `mcp__claude-in-chrome__*` com UMA chamada de ToolSearch e rode `tabs_context_mcp`.
2. Abra `<endereço do app>/feedback` (desde 16/12/2026 o `rubinothunt.pages.dev` só mostra o aviso de descontinuado) e a aba **Caixa de entrada**. Tickets abertos ficam ali; fechados em "Histórico de resolvidos".
3. Leia o `AGENTS.md` do app (raiz deste repositório) pra saber o que já existe antes de julgar viabilidade.

## Processo

1. **Ler cada ticket.** Clique no título e use `get_page_text`. Anote autor, tipo (sugestão ou bug) e o pedido real.
2. **Avaliar.** Para cada um: já existe? é viável? exige banco? Confira o código (Grep) antes de opinar.
   - QoL (qualidade de vida, sem risco): faça direto.
   - Dúvida de comportamento, mudança de banco ou algo grande: pergunte ao Lucas (AskUserQuestion) antes.
3. **Implementar** pelo `rubinot-fluxo` (branch, testes, WHATS_NEW, PR, checks). Um PR por ticket. Cite o autor no WHATS_NEW.
4. **Testar logado** quando for tela: o Lucas escolhe a conta Google na aba aberta (o Chrome não me deixa agir em accounts.google.com); depois teste em `localhost:8080`. O dev usa o banco real: abra diálogos e confira o visual, mas não salve dado de teste na conta do Lucas.
5. **Responder** (a ordem importa, ver Armadilhas): clique no campo "Responder...", digite com a ação `type`, clique **Enviar**. PT-BR, direto: o que foi feito, o que ficou de fora, PR e estado.
6. **Marcar Resolvido** no botão "Resolvido" do ticket. Vale para ticket feito E para o não feito (a resposta explica o motivo). Não deixe em "Respondido".
7. **Conferir:** recarregue a página e confirme que (a) o ticket está no Histórico com "1 resposta(s)" e (b) o status é Resolvido. Só então diga que acabou.
8. **Registrar** no daily e avisar o Lucas dos PRs pendentes de merge.

## Armadilhas (aprendidas na prática)

- O botão de status muda o status NA HORA do clique e leva o ticket pro histórico. Texto digitado e não enviado se perde. Sempre: digitar, Enviar, e só depois Resolvido.
- `form_input` não registra no textarea (o React não vê). Use `computer` com `type`.
- Resposta enviada não é resposta confirmada: recarregue e veja a contagem de respostas.
- Só diga "no ar" depois do merge. Com PR aberto, escreva "entra no ar assim que for aprovado".
- Nunca exiba e-mail do jogador; fale pelo nome do personagem (ex.: Lodrak).
- Se aparecer alert ou dialog do navegador, pare e avise o Lucas.

## Checklist de Qualidade

- [ ] Li o texto completo de cada ticket aberto?
- [ ] Verifiquei no código se a sugestão já existia?
- [ ] Perguntei ao Lucas nos casos de dúvida ou banco, e fiz direto só o QoL?
- [ ] Cada ticket tem resposta confirmada (contagem de respostas maior que 0 depois de recarregar)?
- [ ] Cada ticket respondido está em Resolvido?
- [ ] A resposta cita o PR e não afirma "já está no ar" antes do merge?
- [ ] Registrei no daily e listei os PRs pendentes pro Lucas?

## Formato de Saída

```
Tickets: <N> avaliados
- <título> (<autor>): <feito | não feito: motivo> | PR #<n> | Resposta ✅ · Resolvido ✅
Pendente: <merge dos PRs | decisão do Lucas | nada>
```

## Exemplos Concretos

**Input:** "vê as sugestões novas do app e responde"
**Output:** abre a Caixa de entrada, lê, avalia, abre PRs via rubinot-fluxo, responde cada ticket e deixa todos em Resolvido, depois lista os PRs esperando merge.

**Input:** "tem bug reportado? se for pequeno já corrige"
**Output:** lê os bugs, corrige os pequenos em PR, pergunta sobre os que mexem em banco, responde e resolve.

**Input:** "essa sugestão não faz sentido, responde que não vai rolar"
**Output:** responde explicando o motivo com educação e marca Resolvido (sem PR).

**Input:** "faz um post sobre as novidades do app"
**Output:** fora do escopo: "isso é conteúdo, use `/escrever`".

## Fora do Escopo

- Escrever a mudança em código (use `rubinot-fluxo`)
- Aplicar SQL no banco sem o ok do Lucas (com o ok, a IA aplica)
- Conteúdo e posts (use `/escrever`)

## Skills Relacionadas

- **rubinot-fluxo**: branch, testes, PR e checks de cada ticket
- **rubinot-dominio**: regras de cálculo ao avaliar bugs de números
- **rubinot-seguranca**: quando o ticket envolve dado de outros jogadores ou banco

## Referências

| Arquivo | Conteúdo | Quando carregar |
|---|---|---|
| [modelos-resposta.md](references/modelos-resposta.md) | Modelos de resposta (feito, parcial, não feito, bug) | No passo 5 |
