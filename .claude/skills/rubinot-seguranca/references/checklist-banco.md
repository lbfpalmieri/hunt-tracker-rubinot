---
type: reference
date: 2026-10-10
status: active
tags: [rubinot, seguranca, banco, supabase]
---

# Checklist de banco (Supabase / Postgres)

Pesquisado em 2026-10-10. As fontes são guias de terceiros e docs do Supabase; confirme na doc oficial (supabase.com/docs) antes de decisão grande. O que vem de `AGENTS.md` do app tem prioridade.

## Modelo de SQL para tabela nova

```sql
-- 1. Tabela
create table public.goals (
  id uuid primary key default gen_random_uuid(),
  user_id uuid not null references auth.users(id) on delete cascade,
  target_gold bigint not null check (target_gold >= 0),
  created_at timestamptz not null default now()
);

-- 2. RLS ligada (sem policy, ninguém acessa)
alter table public.goals enable row level security;

-- 3. GRANT mínimo (só o que o app usa)
grant select, insert, update, delete on public.goals to authenticated;

-- 4. Policies por dono. (select auth.uid()) é avaliado uma vez por consulta, mais rápido que auth.uid() solto
create policy "goals_select_own" on public.goals
  for select to authenticated using ((select auth.uid()) = user_id);
create policy "goals_insert_own" on public.goals
  for insert to authenticated with check ((select auth.uid()) = user_id);
create policy "goals_update_own" on public.goals
  for update to authenticated
  using ((select auth.uid()) = user_id) with check ((select auth.uid()) = user_id);
create policy "goals_delete_own" on public.goals
  for delete to authenticated using ((select auth.uid()) = user_id);

-- 5. Índice na coluna da policy
create index goals_user_id_idx on public.goals (user_id);

-- ROLLBACK (guardar junto do script)
-- drop table public.goals;
```

Ajuste os nomes e o `references` ao padrão das tabelas existentes em `supabase/migrations/`. Antes de escrever, leia uma migração recente pra copiar o estilo.

## Regras Supabase confirmadas pela pesquisa

- Habilite RLS em toda tabela exposta; sem policy a tabela fica inacessível.
- Use `(select auth.uid())` nas policies pra não reavaliar por linha.
- `GRANT` por papel e, quando possível, por coluna, como segunda camada.
- Chave de serviço (service role) nunca vai pro navegador; só o Worker usa, como secret.
- Edge/server functions precisam verificar o JWT e a permissão em toda chamada. No app isso fica nas `createServerFn` com `.inputValidator(...)` e checagem de usuário.
- Roles em tabela própria (`user_roles` + `has_role`), nunca em perfil.

## OWASP aplicável

- **A01 Controle de acesso quebrado:** RLS mal feita deixa um usuário ler ou alterar a linha de outro. Teste com dois usuários.
- **A03 Injeção:** valide entrada com zod; use query parametrizada do cliente Supabase, nunca monte SQL concatenando texto.
- **A05 Configuração insegura:** tabela nova sem RLS, função pública sem checagem.
- **A07 Falhas de autenticação:** chaves no lugar errado, sessão não verificada no servidor.

## Armadilhas

- Policy `using (true)` em tabela com dado pessoal = público pra todos.
- `grant ... to anon` só quando o dado é realmente público (Comunidade); e a view ou coluna deve expor só o necessário.
- Coluna nova numa tabela pública: confira a allowlist de `community.functions.ts` antes de liberar.
- Mudar tipo ou apagar coluna em uso quebra o app no ar: faça em duas fases (adicionar e migrar; remover depois que o código novo estiver no ar).
- Exemplos de código de blogs podem ter erro de sintaxe (ex.: `z.string.min` sem parênteses). Confira com a doc antes de copiar.

## Fontes consultadas

- makerkit.dev/blog/tutorials/supabase-rls-best-practices
- precursorsecurity.com/blog/row-level-recklessness-testing-supabase-security
- supabase.com/docs (RLS e auth)
- OWASP Top 10
