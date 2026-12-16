---
type: reference
date: 2026-10-10
status: active
tags: [rubinot, codigo, estilo]
---

# Estilo de código do app

Extraído do código atual do app (`src/`), `.prettierrc` e dos testes do Leonardo.

## Formatação (Prettier)

- `printWidth` 100, ponto e vírgula, aspas duplas, vírgula final em tudo (`trailingComma: "all"`).
- `npm run format` formata o projeto inteiro. Não rode no projeto todo: gera diff enorme. Formate só os arquivos que você tocou (`npx prettier --write <arquivo>`).
- Lint (`eslint`) fica fora do CI por ter milhares de erros antigos de formatação. Não tente zerar.

## Stack

- TanStack Start v1 + React 19 + Tailwind v4 + shadcn (Radix). Rotas em `src/routes/`, autenticadas em `src/routes/_authenticated/`.
- Lógica de servidor: `createServerFn` em arquivos `*.functions.ts` dentro de `src/lib/`.
- Banco/login: Supabase próprio. Queries sempre filtradas por `user_id`.
- Ícones: `lucide-react`. Ícones do jogo: `GameIcon` (sprites da TibiaWiki).
- Package manager: `npm` (o CI usa `npm install`). Existe `bun.lock`, mas não use `bun` pra rodar o que o CI roda.

## Componentes

- Props em `interface Props`, comentário JSDoc em pt-BR explicando o porquê do campo (ver `StatCard.tsx`).
- Variantes por `Record<Variante, string>` com classes Tailwind, e não cadeia de `if`.
- Reuse antes de criar: `src/components/ui/` (shadcn), `StatCard`, `EmptyState`, `Pagination`, `InfoHint`, `GameIcon`, `SiteShell`.
- Menu: página nova entra só em `src/lib/nav-items.ts`. Nunca recrie arrays de nav no `AppShell`.
- Nunca use `innerHTML` pra texto do usuário. Renderize elementos React.

## Comentários

- Em português, explicando o **porquê** ("sem isso a lista aberta de um select ficava ilegível"), não o quê.
- Comentário de regra de negócio fica junto do código que a aplica.

## Testes (Vitest)

- Local: `src/lib/__tests__/*.test.ts`. Só lógica pura, sem banco nem navegador.
- Exemplos reais do jogo em `fixtures.ts` (`makeSession(...)` monta sessão de teste).
- Estrutura: `describe("função — o que ela faz")` e `it("comportamento em português")`.
- Cubra o caso normal, o de borda (zero, negativo, `null`) e o caso que quebrou antes.
- Rodar: `npm test` (tudo) ou `npx vitest run src/lib/__tests__/parser.test.ts` (um arquivo).

## Commits e PR

- Português, imperativo curto na primeira linha ("Corrigir tempo do analyser ao colar").
- Corpo: o que mudou pro jogador, depois bullets técnicos, depois o que ficou de fora e por quê.
- PR segue `.github/pull_request_template.md`. Seção "SQL" só preenchida quando houver SQL.
- Seções que não se aplicam ficam em branco e não são apagadas (é o que o Leonardo fez).

## Texto da interface

- Português do Brasil, tom direto, tratando o jogador por "você".
- Termos do jogo ficam em inglês quando o jogador os usa assim (Prey, Bounty, Wheel of Destiny, Imbuement, Charm, Hunting Analyser).
- Nunca exibir e-mail; identificar pelo nome do personagem ativo.
