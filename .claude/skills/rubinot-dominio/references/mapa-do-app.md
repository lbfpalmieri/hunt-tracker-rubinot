---
type: reference
date: 2026-10-10
status: active
tags: [rubinot, mapa, arquivos]
---

# Mapa do app

Raiz: raiz deste repositório. Levantado em 2026-10-10; confira com `Glob` se algo não for achado.

## Telas (`src/routes/`)

| Rota | Arquivo | O que é |
|---|---|---|
| `/` | `index.tsx` | Entrada pública |
| `/auth` | `auth.tsx` | Login Google |
| `/about`, `/privacidade` | `about.tsx`, `privacidade.tsx` | Páginas públicas |
| `/community`, `/community/$id` | `community.index.tsx`, `community.$id.tsx` | Feed público de hunts |
| `/tools/compare` | `tools.compare.tsx` | Comparar até 4 hunts (público) |
| `/dashboard` | `_authenticated/dashboard.tsx` | Resumo, nudges |
| `/sessions`, `/sessions/$id` | `sessions.tsx`, `sessions.$id.tsx` | Lista (20/pág) e detalhe |
| `/import` | `import.tsx` | Nova sessão: colar analyser, assistente Hunt → Bounty → Prey → Setup → Finalizar |
| `/sessions/compare`, `/tools/comparisons` | `sessions.compare.tsx`, `tools.comparisons.tsx` | Comparações e salvas |
| `/equipamentos` | `equipamentos.tsx` | Meus sets (presets de setup) |
| `/imbuements` | `imbuements.tsx` | Imbuements (20h) |
| `/rendimento`, `/overview`, `/characters` | idem | Meu rendimento, visão geral, personagens |
| `/bosses`, `/bosses/$id` | `bosses.index.tsx`, `bosses.$id.tsx` | Rotação de bosses |
| `/tools/linked-tasks`, `/tools/ranking`, `/tools/monster-calculator`, `/tools/rubini-coins` | idem | Ferramentas |
| `/feedback`, `/wiki` | idem | Tickets e guia de funções |
| `/admin/hunts`, `/admin/notes` | idem | Admin |

Raiz do app e layout: `__root.tsx` (fontes, meta), `_authenticated/route.tsx` (guarda de login).

## Lógica (`src/lib/`)

| Assunto | Arquivos | Teste |
|---|---|---|
| Parser do analyser, Corrigir tempo | `parser.ts` | `parser.test.ts` |
| Grupo (party, LootSplitter, divisão) | `party.ts`, `play-mode.ts` | `party.test.ts` |
| Raw XP, bounty | `bounty.ts`, `bounty-draft.ts` | `calculos.test.ts` |
| Médias, "/h", comparar | `compare.ts`, `performance.ts`, `period.ts` | `calculos.test.ts` |
| Mortes | `deaths.ts` | `calculos.test.ts` |
| Imbuements | `imbuements.ts`, `imbuement-types.ts`, `use-low-imbuements.ts` | `calculos.test.ts` |
| Level | `level.ts` | `calculos.test.ts` |
| Prey | `prey.ts` | `calculos.test.ts` |
| Wheel of Destiny | `wheel.ts` | — |
| Setup, equipamentos, armas, forge | `session-setup.ts`, `setup-presets.ts`, `equipment.ts`, `weapons.ts`, `forge.ts`, `gear-slots.ts` | — |
| Conselho da linked task | `hunt-advisor.ts`, `monsters.ts`, `monster-weakness.ts`, `damage-elements.ts` | — |
| Bosses | `boss-catalog.ts`, `boss-rotations.ts`, `use-bosses.ts`, `item-prices.ts` | — |
| Exportar analyser | `analyser-export.ts` | `utilitarios.test.ts` |
| Formatação, gold/RC | `format.ts`, `rc-calc.ts` | `utilitarios.test.ts` |
| Sugestão de hunt | `hunt-suggest.ts` | `utilitarios.test.ts` |
| Menu | `nav-items.ts`, `nav-prefs.ts` | — |
| Notas | `notes-format.ts` | — |
| Novidades | `whats-new.ts`, `whats-new-announcement.ts`, `patches.ts`, `patch-announcement.ts` | — |
| Server functions | `*.functions.ts` (community, admin, linked-tasks, rc-prices, saved-comparisons, monster-weakness) | — |
| Auth, erros, sessões | `use-auth-state.ts`, `errors.ts`, `error-capture.ts`, `store.ts` | — |

Exemplos reais do jogo: `src/lib/__tests__/fixtures.ts`. Testes ficam em `src/lib/__tests__/`.

## Dados do jogo (`src/data/`)

`equipment-data.ts` (825 itens), `weapons-data.ts` (530 armas), `monsters-data.ts` (1458 criaturas, sem loot), `wheel-data.ts` (fatias, pontos, perks, mods). Todos extraídos da TibiaWiki BR ou do planejador oficial do tibia.com. Não edite à mão item por item; refaça a extração.

## Componentes por tema (`src/components/`)

`wheel/`, `bosses/` (tema carmesim), `setup/` (EquipmentDoll, SetupEditor), `party/`, `advisor/` (LinkedTaskAdvice), `nav/`, `charts/`, `compare/`, `notes/`, `ui/` (shadcn).

## Banco

- `supabase/migrations/` tem o histórico. `supabase/APLICAR_MIGRATIONS_PENDENTES.sql` é onde se junta o SQL que o Lucas ainda precisa aplicar.
- Tabelas citadas no `AGENTS.md`: `hunt_sessions` (com `setup` e `party` em jsonb), `setup_presets`, `user_nav_prefs`, `user_item_prices`, `boss_catalog_cache`, `boss_rotations`, `boss_rotation_runs`, `user_boss_prefs`, `level_snapshots`, `linked_task_progress`, `user_roles`.

## Deploy

- Push no `main` roda `.github/workflows/deploy-cloudflare.yml` e publica o Worker `lbfpalmieri-hunt-tracker-rubinot`.
- PR roda `.github/workflows/ci.yml` (Testes + Build e deploy (simulação)).
- `.github/workflows/migrar-banco.yml` é manual (migração do Lovable Cloud para o Supabase novo). Não rodar sem pedido.
- Endereço curto: `rubinothunt.pages.dev` (repasse via `pages-proxy/`).
