---
type: reference
date: 2026-10-10
status: active
tags: [rubinot, leonardo, perfil]
---

# Perfil de programação do Leonardo

Levantado em 2026-10-10. Só o que tem evidência no trabalho dele neste app. Nada de dado pessoal: só jeito de trabalhar.

## Quem é no GitHub

- Usuário: **`leonardox`** (não confundir com `leonardocx`, outra conta). Foi quem abriu o PR #2.
- Base técnica ampla (C++ com testes, Java, Python, TypeScript), mas o método abaixo vem do que ele fez aqui.

## O que o trabalho dele no app mostra (PR #2 — Vitest + CI)

- 103 testes de lógica pura em 4 arquivos, usando exports reais do RubinOT como exemplo.
- CI no PR: typecheck + testes + build + `wrangler deploy --dry-run`, sem segredo e sem publicar.
- Deixou o lint de fora do CI e **escreveu o motivo** (milhares de erros de formatação antigos).
- Atualizou `AGENTS.md` junto, pra regra nova ficar documentada.
- PR de 1 commit, 9 arquivos, descrição objetiva, seções do template que não se aplicavam ficaram em branco.
- Mensagem de commit em português, com bullets, dizendo o que cada teste cobre.
- Regra dele pro fluxo: **ninguém empurra direto no `main`; antes de aceitar PR confere Testes e Build verdes**.

## Princípios que o agente `rubinot` herda

1. Teste antes de confiar, com dado real.
2. Verificação automática em todo PR, sem depender de memória de ninguém.
3. Mudança pequena, com o que ficou de fora dito de forma explícita.
4. Documentar regra nova no `AGENTS.md`.
5. Segurança por padrão: sem segredo no CI, sem publicar sem querer, sem push direto no `main`.

## Lacunas (preencher com o tempo)

- Preferências de nomes, estrutura de pastas e abstrações dele não aparecem em repos públicos recentes.
- Não há comentários de review dele em PRs. Quando houver, extrair o padrão e atualizar aqui.
- O Lucas pode contar como o Leonardo gosta de trabalhar. Anotar nesta lista.
