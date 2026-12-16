---
name: rubinot-dominio
description: "Conhecimento do Hunt Tracker: cálculos por hora, parser do Hunting Analyser, Solo e Grupo, Prey, Bounty, Wheel e banco Supabase. Use quando: 'corrigir cálculo', 'lucro por hora', 'xp por hora', 'parser do analyser', 'tabela do banco'. Sempre antes de mexer em src/lib, src/data ou supabase."
allowed-tools: "Read, Write, Edit, Glob, Grep, Bash, PowerShell, WebFetch"
metadata:
  version: 1.0.0
---

> [!warning] Projeto descontinuado em 16/12/2026. O site público mostra só um aviso; antes de mexer, leia `docs/ia/README.md` (história, decisões, como religar e pendências).

# Rubinot Domínio — como o app pensa

Evita estragar regra de negócio. Antes de mexer em número, parser ou dado do jogo, lê as regras permanentes e acha o arquivo certo. Esta skill é um mapa; a verdade completa está no `AGENTS.md` do app.

## Antes de Começar

1. Leia `AGENTS.md` do app (raiz deste repositório). Ele manda. Esta skill pode estar atrasada.
2. Ache o arquivo na tabela de [mapa-do-app.md](references/mapa-do-app.md).
3. Rode o teste do arquivo antes de mexer (`npx vitest run src/lib/__tests__/<arquivo>.test.ts`) pra saber que parte já está verde.

## Regras que não podem quebrar

1. **"/h" é sempre total ÷ duração da própria sessão.** Nunca copie o "/h" do Hunting Analyser do jogo (a janela dele é maior).
2. **Média da hunt = média das sessões** (`aggregateByHunt` em `compare.ts`).
3. **Corrigir tempo** (`DurationAdjust` + `withDuration` em `parser.ts`) troca só a duração; totais ficam, "/h" e `endedAt` são recalculados. Em grupo também `party.sessionSec`.
4. **Raw XP** (`huntRawXp`): usa Raw XP do analyser, cai em XP com bônus, desconta a XP da Bounty (sem ficar negativo). Sessão de grupo sem Hunting Analyser = `null`, fora das médias.
5. **Modo Grupo:** nomes de membros nunca vão pra Comunidade (só `size` e divisão). Com analyser da party, o hunting é salvo já dividido; números pessoais ficam em `party.personal`.
6. **Observações (notes) são privadas.** Nunca mostrar texto livre na Comunidade. Renderizar com elementos React, nunca `innerHTML`.
7. **Boss:** não usar lucro/h (boss tem cooldown). Lucro de execução só conta itens que caem apenas de boss.
8. **Imbuements:** `keyOf = gearSlot::label`. Tipos diferentes coexistem no item; mesmo tipo = renovação.
9. **Wheel of Destiny:** dados em `src/data/wheel-data.ts`, regras em `src/lib/wheel.ts`. O código de compartilhamento do planejador oficial é fechado e NÃO é importado.
10. **Dados do jogo são extraídos da TibiaWiki BR** (armas 530, equipamentos 825, criaturas 1458). Item novo = refazer a extração. A `api.php` da wiki bloqueia servidor, então sync de bosses roda no navegador do admin.

## Banco (Supabase)

- Query sempre filtrada por `user_id`. `community.functions.ts` usa allowlist de colunas.
- **Estrutura do banco só com o ok do Lucas na conversa.** Se a mudança precisa de tabela ou coluna, escreva o SQL pronto (com `GRANT` + RLS + policies na mesma entrega), peça o ok do Lucas na conversa e aplique você mesmo (workflow "Aplicar migration", com backup antes). O Lucas não aplica SQL.
- Roles ficam em `public.user_roles` via `has_role` (schema `private`). Nunca em perfil ou usuário.
- Projeto Supabase: `kapozquqbdfurncgqdnd` (São Paulo). Não use chaves secretas em código nem em CI.

## Passos pra mudança de cálculo ou parser

1. Reproduza com um texto real em `src/lib/__tests__/fixtures.ts` (copie o export do jogo; troque nomes de pessoas por nomes fictícios).
2. Escreva o teste que falha, rode e veja falhar.
3. Corrija em `src/lib/`.
4. Rode `npm test` (tudo) e `npm run typecheck`.
5. Se o número muda pro jogador, entrada no `WHATS_NEW` explicando a diferença.
6. Siga o fluxo `rubinot-fluxo`.

## Checklist de Qualidade

- [ ] Li o `AGENTS.md` e rodei o teste do arquivo antes de mexer?
- [ ] A regra de "/h" continua sendo total ÷ duração da própria sessão?
- [ ] O teste novo falhou antes da correção e passa depois?
- [ ] Nenhum nome de membro, e-mail ou observação privada vaza pra tela pública?
- [ ] Mudança de banco virou SQL pronto e só foi aplicada depois do ok do Lucas (com backup)?
- [ ] Fixture nova usa nomes fictícios?

## Formato de Saída

```
Regra: <qual regra do app foi tocada>
Causa: <por que estava errado, em 1 linha>
Teste: <arquivo e caso novo>
Impacto pro jogador: <o que muda nos números>
SQL (aplicado após o ok do Lucas): <nenhum | bloco>
```

## Exemplos Concretos

**Input:** "o XP por hora da sessão de grupo tá diferente do jogo"
**Output:** explica a regra 1 (o app usa a duração da party), confere `mergePartyHunting` e `party.test.ts`; corrige só se o número divergir da regra, com teste.

**Input:** "quero salvar a meta de gold por semana"
**Output:** vê se existe tabela (`level_snapshots` + goals em `rendimento.tsx`); se precisar de coluna nova, entrega SQL com RLS e, com o ok do Lucas, aplica (backup antes).

**Input:** "adiciona a arma nova do patch"
**Output:** refaz a extração da TibiaWiki BR em `src/data/weapons-data.ts`, roda os testes, entrada no `WHATS_NEW`.

**Input:** "muda a cor do card de lucro"
**Output:** fora do escopo. Redireciona para `rubinot-design`.

## Fora do Escopo

- Visual, fontes e cores (use `rubinot-design`).
- Git, PR e deploy (use `rubinot-fluxo`).
- Aplicar SQL em produção sem o ok do Lucas (com o ok, a IA aplica).

## Skills Relacionadas

- **rubinot-fluxo**: fluxo de PR e testes.
- **rubinot-design**: padrão visual.

## Referências

| Arquivo | Conteúdo | Quando carregar |
|---|---|---|
| [mapa-do-app.md](references/mapa-do-app.md) | Mapa de arquivos: telas, `src/lib`, `src/data`, tabelas e testes | Antes de localizar onde mexer |
