---
name: rubinot-fluxo
description: "Fluxo de mudança no app RubinOT Hunt Tracker: branch, testes, WHATS_NEW, commit, PR e checks. Use quando: 'mudar o app', 'atualizar o app', 'corrigir bug do app', 'adicionar no app', 'abrir PR do rubinot', 'mexer no hunt tracker'. Sempre antes de editar 'Tibia - é sobre rubinot/APP'."
allowed-tools: "Read, Write, Edit, Glob, Grep, Bash, PowerShell, WebFetch"
metadata:
  version: 1.1.1
---

> [!warning] Projeto descontinuado em 16/12/2026. O site público mostra só um aviso; antes de mexer, leia `docs/ia/README.md` (história, decisões, como religar e pendências).

# Rubinot Fluxo — da ideia ao PR

Leva uma mudança pedida pelo Lucas até um PR com checks verdes, sem ele precisar saber de git. Segue o método do Leonardo: mudança pequena, teste com dado real, nada de push direto no `main`.

## Antes de Começar

1. Leia `AGENTS.md` do app. Ele é a fonte das regras e muda toda semana.
2. Rode `git -C "<APP>" status -sb` e `git -C "<APP>" log --oneline -5`. `<APP>` = raiz deste repositório.
3. Rode `git fetch` e depois `gh pr list --state open` e `git branch -r --no-merged origin/main`. Por quê: outras sessões do Claude (web, celular) abrem branch e PR direto no GitHub, e o clone local não mostra isso. Branch remota não mergeada ou PR aberto = trabalho existente. Olhe também os merges recentes na `main` (`git log origin/main -10`): o Leonardo implementa e faz merge por conta própria, e mexer na mesma área ao mesmo tempo dá conflito (Lucas, 2026-10-14). Se ele estiver mexendo no mesmo lugar, avise o Lucas antes de começar. Nunca diga "não tem PR" olhando só o `git status` local. Se o Lucas citar um PR ("subir um PR", "confere o PR"), procure o PR dele primeiro.
4. Se houver alteração solta no working tree que não é sua (ex.: `src/routeTree.gen.ts`), não inclua no commit. Esse arquivo é gerado pelo roteador e só entra se você criou ou removeu rota.
5. Se o pedido for vago ("deixa mais bonito"), escolha uma interpretação razoável, diga qual escolheu e siga. Pergunte só se a dúvida mudar o resultado de forma grande.

## Passos

1. **Atualizar a base.** `git checkout main`, `git pull`. Verifique: `git status` limpo.
2. **Criar a branch.** `feat/<nome-curto>` ou `fix/<nome-curto>`, em kebab-case, descritivo. Nunca trabalhe em cima do `main`. Por quê: push no `main` publica o site na Cloudflare na hora e o GitHub bloqueia push direto.
3. **Implementar.** Se o pedido é estético (layout, design, visual, fluidez de botão ou página), ative antes a skill `rubinot-estetica-rpg`. Mudança mínima que resolve o pedido. Reuse componente existente em `src/components/` e `src/components/ui/`. Siga o estilo de `references/estilo-codigo.md`.
4. **Teste junto.** Se mexeu em `src/lib/` (parser, cálculos, party, prey, imbuements, compare): crie ou ajuste teste em `src/lib/__tests__/`. Use exports reais do jogo em `fixtures.ts`. Se for só visual, teste no navegador (passo 6).
5. **Verificar.** Rode `npm run typecheck` e `npm test`. Os dois precisam passar. Se falhar, corrija e rode de novo. Não abra PR com falha.
6. **Ver no navegador** quando a mudança for visível. Suba com `npm run dev` (porta 8080), confira desktop e celular (largura 390px). O login é Google, então páginas autenticadas pedem a sessão do Lucas. Se não der pra logar, teste as páginas públicas (`/community`, `/about`, `/tools/compare`) e diga o que ficou sem ver.
7. **WHATS_NEW.** Mudança visível pro jogador ganha entrada no topo de `src/lib/whats-new.ts` (id kebab-case com data, `date` de hoje, título curto, descrição em português dizendo o que o jogador vai ver). Correção interna sem efeito visível não leva.
8. **Commit.** Mensagem em português: primeira linha = o que mudou pro jogador; corpo em bullets com o porquê. Sem Co-Authored-By e sem "Generated with Claude Code": commit e PR só no nome do Lucas.
9. **Subir e abrir PR.** `git push -u origin <branch>`. Abra com `gh pr create` usando `.github/pull_request_template.md` (O que muda / Como testar / Checklist / SQL). O `gh` fica em `C:\Program Files\GitHub CLI\gh.exe`, já logado.
10. **Conferir os checks.** `gh pr checks <n> --watch`. Precisam estar verdes: **Testes** e **Build e deploy (simulação)**. Se um falhar, leia o log, corrija na mesma branch, suba de novo.
11. **Avisar o Lucas.** Link do PR, o que mudou pro jogador em até 3 bullets, estado dos checks, e que o merge foi feito (ou o que falta pra poder fazer).

## Merge (autorizado com checks verdes)

Merge no `main` publica o site pra todos os jogadores. Sempre branch + PR, nunca push direto no `main`. Checks verdes (Testes e Build): junte com `gh pr merge --squash --admin` e avise (autorizado pelo Lucas em 10/10). Depois confirme em `gh run list --limit 3` que o deploy do Cloudflare rodou. Com check vermelho, não junte.

## Pede confirmação antes de

- Apagar arquivo, branch (local ou remota) ou dado.
- Mudar estrutura do banco. Escreva o SQL no PR (tabela nova em `public` leva GRANT + RLS + policies), peça o ok do Lucas na conversa e aplique você mesmo (workflow "Aplicar migration", com backup antes). O Lucas não aplica SQL.
- `git push --force`, `git reset --hard` ou reescrever histórico publicado. Em regra, não faça.

## Checklist de Qualidade

- [ ] Li o `AGENTS.md` e o `git status` antes de mexer?
- [ ] Rodei `git fetch` e `gh pr list --state open` pra ver PR e branch de outras sessões?
- [ ] Estou numa branch `feat/` ou `fix/`, e não no `main`?
- [ ] `npm run typecheck` e `npm test` passaram na última rodada?
- [ ] Mexi em cálculo ou parser e criei ou ajustei teste?
- [ ] Mudança visível tem entrada no topo do `WHATS_NEW`?
- [ ] Nenhum e-mail de usuário aparece na tela (só nome do personagem)?
- [ ] O commit só tem arquivos do pedido (sem `routeTree.gen.ts` sem motivo)?
- [ ] Os dois checks do PR estão verdes?

## Formato de Saída

```
Feito: <o que o jogador vai ver, 1 linha>
- <ponto 1>
- <ponto 2>
PR: <link> | Checks: Testes ✅ · Build e deploy (simulação) ✅
Falta: <nada | decisão do Lucas | SQL pra aplicar (com o ok dele)>
Merge: <feito com --admin | aguardando checks>
```

## Exemplos Concretos

**Input:** "muda a cor do botão de salvar sessão pra dourado"
**Output:** branch `feat/botao-salvar-dourado`, troca via classes `bg-rubi-gold` (usando `rubinot-design`), vê no navegador, entrada no WHATS_NEW se for notado pelo jogador, PR com checks verdes, merge com `--admin` e aviso ao Lucas.

**Input:** "o lucro por hora tá errado quando a sessão é de grupo"
**Output:** lê `rubinot-dominio`, reproduz com fixture real em `__tests__`, corrige em `src/lib/`, teste novo cobrindo o caso, PR com a explicação do porquê.

**Input:** "apaga a tela de comparações salvas"
**Output:** pede confirmação (apaga código e pode afetar dados do usuário), só segue com o OK.

**Input:** "faz um post no LinkedIn sobre o app"
**Output:** fora do escopo. Redireciona: "isso é conteúdo, use `/escrever`".

## Fora do Escopo

- Escrever conteúdo e posts sobre o app (use `/escrever`).
- Aplicar SQL no banco de produção sem o ok do Lucas na conversa (com o ok, a IA aplica, com backup antes).
- Migração de hospedagem (use `lovable-para-cloudflare`).
- Criar ou revisar skills (use `skill-forge`).

## Skills Relacionadas

- **rubinot-design**: cores, fontes, componentes e telas.
- **rubinot-estetica-rpg**: pedido de melhorar layout, design, "cara de Tibia/RPG" ou fluidez. Ative no passo 3, antes de implementar, e atualize o diário dela no fim.
- **frontend-design**: chamada pela `rubinot-estetica-rpg` em tela nova ou redesenho.
- **rubinot-dominio**: regras de cálculo, parser, banco e dados do jogo.
- **skill-forge**: criar novas skills para o agente `rubinot`.

## Referências

| Arquivo | Conteúdo | Quando carregar |
|---|---|---|
| [estilo-codigo.md](references/estilo-codigo.md) | Estilo de código, commits e testes do app | No passo 3 e no passo 4 |
| [perfil-leonardo.md](references/perfil-leonardo.md) | O que se sabe do jeito de programar do Leonardo e de onde vem | Ao ajustar a personalidade do agente |
