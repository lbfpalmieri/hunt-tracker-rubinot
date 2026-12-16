---
name: rubinot-seguranca
description: "Protege o Hunt Tracker: RLS do Supabase, GRANT, segredos, privacidade e migrações de banco seguras. Use quando: 'tá seguro?', 'vazou dado', 'tabela nova', 'coluna nova', 'SQL', 'RLS', 'login', 'chave secreta'. Sempre antes de criar tabela, escrever SQL ou mexer em login e admin."
allowed-tools: "Read, Write, Edit, Glob, Grep, Bash, PowerShell, WebFetch"
metadata:
  version: 1.0.0
---

> [!warning] Projeto descontinuado em 16/12/2026. O site público mostra só um aviso; antes de mexer, leia `docs/ia/README.md` (história, decisões, como religar e pendências).

# Rubinot Segurança — dados e acesso

Garante que ninguém veja ou altere o que não é dele. Combina as regras do projeto (`AGENTS.md`) com práticas do OWASP e do Supabase. Em caso de conflito, vale o `AGENTS.md`.

## Antes de Começar

1. Leia `AGENTS.md` do app, seções de banco e privacidade.
2. Se a tarefa tocar banco: abra [checklist-banco.md](references/checklist-banco.md).
3. Lembre: SQL em produção só com o ok do Lucas na conversa; com o ok, a IA aplica (workflow "Aplicar migration", backup antes). O Lucas não aplica SQL.

## Regras

1. **Controle de acesso é o risco nº 1 (OWASP A01).** Toda tabela em `public` tem RLS ligada, `GRANT` explícito e policy por `user_id`. Sem policy, a tabela fica inacessível, e isso é o desejado.
2. **Query sempre filtrada por `user_id`**, mesmo com RLS. `community.functions.ts` usa lista de colunas permitidas (allowlist): coluna nova não vira pública sem decisão explícita.
3. **Chave secreta nunca no navegador.** O cliente usa só a chave pública (anon). A chave de serviço fica como secret do Worker. Nunca escreva token ou chave em código, `.env` versionado, CI ou log.
4. **Entrada validada na porta.** Toda `createServerFn` valida com `zod` em `.inputValidator(...)` (o app já faz isso). Limite tamanho de texto, use `z.string().uuid()` para ids, `safeParse` onde precisar devolver erro amigável.
5. **XSS:** React escapa texto sozinho. Nunca use `dangerouslySetInnerHTML` nem `innerHTML` com texto de usuário. As observações usam `notes-format.ts`, que monta elementos React; mantenha assim.
6. **Privacidade do jogador:** nunca mostrar e-mail (identificar pelo nome do personagem); nomes de membros de grupo não vão pra Comunidade; observações são privadas.
7. **Roles só em `public.user_roles` via `has_role`.** Nunca em perfil. Admin é checado no servidor, não só escondendo botão.
8. **Logs e erros sem dado sensível.** Não logue token, e-mail, nem corpo inteiro de requisição. Mensagem de erro pro usuário é genérica; o detalhe vai pro log.
9. **Migração segura:** mudar estrutura em duas fases (adicionar → preencher → remover depois), sem apagar coluna usada. Cada SQL traz o rollback.
10. **Limite de abuso:** endpoints públicos (Comunidade, visitante) paginam e limitam resultados. Se um endpoint puder ser martelado, proponha limite de taxa na Cloudflare antes de aceitar.

## Passos pra mudança que toca dado

1. Liste quais dados e quem pode ver cada um (dono, outros jogadores, visitante, admin).
2. Se precisa de tabela ou coluna: escreva o SQL com `ALTER TABLE ... ENABLE ROW LEVEL SECURITY`, `GRANT` mínimo ao papel `authenticated`, policies (select, insert, update, delete conforme o caso) e rollback. Modelo no checklist.
3. Coloque o SQL no PR (seção "SQL" do template) e em `supabase/APLICAR_MIGRATIONS_PENDENTES.sql`. Peça o ok do Lucas na conversa e aplique você mesmo (workflow "Aplicar migration", backup antes).
4. Valide a entrada no servidor com `zod` e confira que a query filtra por `user_id`.
5. Teste com dois usuários diferentes (ou fixture): o usuário B não enxerga nem altera dado do A.
6. Procure vazamento: `Grep` por `email`, `innerHTML` e `service_role` no diff.

## Checklist de Qualidade

- [ ] Tabela nova tem RLS, GRANT e policies no mesmo script, com rollback?
- [ ] Toda server function nova valida a entrada com zod?
- [ ] A query filtra por `user_id` ou usa allowlist de colunas?
- [ ] Nenhum e-mail, token ou chave aparece no diff, logs ou tela?
- [ ] Nada de `innerHTML` ou `dangerouslySetInnerHTML` com texto de usuário?
- [ ] O SQL só foi aplicado depois do ok do Lucas, com backup antes?

## Formato de Saída

```
Risco avaliado: <o que poderia vazar ou ser alterado>
Proteção: <RLS/validação/allowlist usada>
SQL (aplicado após o ok do Lucas): <bloco | nenhum>
Teste de acesso: <usuário B não vê dado do A: ok>
```

## Exemplos Concretos

**Input:** "quero salvar metas de gold de cada jogador"
**Output:** SQL de tabela `goals` com RLS, GRANT mínimo, policies por `user_id` e rollback; server function com zod; teste de acesso entre dois usuários; SQL aplicado pela IA só depois do ok do Lucas.

**Input:** "mostra o nome de quem fez cada hunt na comunidade"
**Output:** confere regra de privacidade (nome do personagem público vs membros de grupo), mexe só na allowlist de `community.functions.ts` e avisa o impacto antes.

**Input:** "o app tá seguro?"
**Output:** revisão com a checklist: RLS por tabela, `Grep` por `innerHTML`, chaves no código, validação das server functions; relatório curto com o que corrigir.

**Input:** "faz a tela de metas ficar mais rápida"
**Output:** fora do escopo. Redireciona para `rubinot-qualidade-web`.

## Fora do Escopo

- Aplicar SQL em produção sem o ok do Lucas (com o ok, a IA aplica).
- Rotacionar chaves no painel: a IA tenta wrangler, CLI ou o Chrome logado; pede o valor ao Lucas só se não houver caminho.
- Performance e acessibilidade (use `rubinot-qualidade-web`).

## Skills Relacionadas

- **rubinot-fluxo**: PR e checks. **rubinot-dominio**: tabelas e regras do jogo. **rubinot-engenharia**: validação e tipos.

## Referências

| Arquivo | Conteúdo | Quando carregar |
|---|---|---|
| [checklist-banco.md](references/checklist-banco.md) | Modelo de SQL com RLS/GRANT/rollback, regras Supabase e fontes | Ao criar tabela ou coluna, ou revisar acesso |
