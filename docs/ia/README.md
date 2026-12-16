# Hunt Tracker: guia para quem (ou qual IA) pegar o projeto

> **Status: descontinuado em 16/12/2026.** Decisão do Lucas, dono do app e do canal É Sobre RubinOT. O código fica aqui, aberto, porque o Leonardo (`leonardox`) construiu o app junto. O site público mostra só um aviso de descontinuado. O banco não foi apagado.

Este arquivo reúne o que o "segundo cérebro" do Lucas sabia sobre o app: decisões, regras de trabalho, armadilhas e o que ficou por fazer. Junto com ele vieram as skills e os agentes que a IA usava, em `.claude/skills/rubinot-*` e `.claude/agents/`. Com o Claude Code, eles carregam sozinhos quando o repositório é aberto.

## Por que parou

- O RubinOT mudou demais depois do último ajuste do app (PR #57, 25/11/2026):
  - Linked Tasks refeitas (110 tasks e progresso resetado);
  - Bounty Elite e Platinum;
  - instâncias com regra própria de loot e XP;
  - Daily Reward novo;
  - VIP e Plus novas;
  - monstros e bosses novos.
- O próprio cliente do jogo ganhou ferramentas que cobrem boa parte do app:
  - HuntFinder, com XP e loot por hora da média dos jogadores;
  - Bonus Analyser e Kill Tracker;
  - fora do jogo, um site da comunidade que já calcula builds e parte das hunts.
- Acompanhar tudo deixou de compensar, e o app ficou obsoleto.

## Como foi desligado (16/12/2026)

Nada foi apagado. Para voltar, veja "Como religar" abaixo.

| Peça | Antes | Depois |
|---|---|---|
| Worker `lbfpalmieri-hunt-tracker-rubinot` (o app) | versão `48357e5b-615a-48c4-ae83-c8b8db2254a2` | página de aviso, versão `8542d862-cfef-4448-b541-9812d4ec1d09`; sem endereço `workers.dev` nem prévias |
| Pages `rubinothunt` (`rubinothunt.pages.dev`, repasse para o Worker) | repassava para o app | publica a mesma página de aviso; endereços antigos de deploy (`<hash>.rubinothunt.pages.dev`) caem no aviso |
| Workflow `Deploy Cloudflare` (`deploy-cloudflare.yml`) | publicava a cada push no `main` | desativado no GitHub (merge no `main` não publica mais) |
| Banco Supabase `kapozquqbdfurncgqdnd` | em uso | intocado, com os dados dos jogadores |
| Backup semanal do banco (`backup-banco.yml`, criptografado) | ativo | segue ativo |
| Endereço antigo da Lovable (`hunt-tracker-rubinot.lovable.app`) | já estava fora desde a migração | responde 404 |

No canal do YouTube, as 46 descrições que tinham o link do app e o comentário fixado com o link antigo agora trazem um aviso de descontinuado.

A página de aviso e o Worker que a serve estão em `docs/ia/aviso/` (`index.html`, `worker.js` e `wrangler.toml`). Para publicar de novo: `npx wrangler deploy --keep-vars` dentro dessa pasta.

### Como religar

1. Reative o workflow: `gh workflow enable deploy-cloudflare.yml`.
2. Publique o app:
   - rode o workflow à mão (`gh workflow run deploy-cloudflare.yml`) ou faça um merge no `main`;
   - ou volte a versão anterior do Worker com `npx wrangler rollback 48357e5b-615a-48c4-ae83-c8b8db2254a2`.
3. Republique o repasse do Pages a partir de `pages-proxy/`, conforme `pages-proxy/wrangler.toml`. O aviso está publicado por cima dele.
4. Antes de abrir pro público, confira as pendências do jogo (seção "Se o projeto voltar"). A calculadora de Linked Tasks quase certamente quebrou.
5. Se o Supabase grátis tiver pausado por inatividade, reative o projeto no painel antes de testar.

## Onde roda (infra)

- **Hospedagem:** Cloudflare Worker `lbfpalmieri-hunt-tracker-rubinot`. O endereço curto era `https://rubinothunt.pages.dev`, um projeto Pages que repassa ao Worker por ligação interna (pasta `pages-proxy/`). O app saiu da Lovable em 05/10/2026.
- **Banco e login:** Supabase próprio (projeto `kapozquqbdfurncgqdnd`, plano grátis), login Google. Não usa D1.
- **Segredos do GitHub (só os nomes):**
  - `CLOUDFLARE_API_TOKEN`;
  - `SUPABASE_SECRET_KEY`, que vira `SUPABASE_SERVICE_ROLE_KEY` no Worker. O deploy usa `--keep-vars` para não apagá-la.
- **Workflows:**
  - `CI`: typecheck, testes, build e `wrangler deploy --dry-run`, em todo PR;
  - `Deploy Cloudflare`: desativado;
  - `Backup do banco`: semanal, criptografado com a senha do banco, porque o repositório é público;
  - `Aplicar migration`, `Migrar banco` e `Verificar backup`.
- **Risco conhecido:** o Supabase grátis pausa por inatividade e não tem backup do plano; o backup semanal cobre isso. Em 25/11/2026 uma trava de cobrança da conta do GitHub parou todos os Actions, até os deste repositório público. Destravou recadastrando o cartão.

## Como a IA trabalhava aqui

- **Agente `rubinot`** (`.claude/agents/rubinot.md`): o dev do app. Programa no jeito do Leonardo: teste com dado real, mudança pequena, um assunto por PR, commit em português.
- **Agente `rubinot-ideias`**: só analisa o app como game designer e registra ideias como issues com a etiqueta `ideia`.
- **Skills** (`.claude/skills/`):

| Skill | Para quê |
|---|---|
| `rubinot-fluxo` | branch, testes, `WHATS_NEW`, commit, PR e checks; inclui o perfil do Leonardo |
| `rubinot-dominio` | cálculos por hora, parser do Hunting Analyser, Solo e Grupo, Prey, Bounty, Wheel, banco |
| `rubinot-design` | tokens visuais (azul e dourado no escuro, Cinzel, modo Grupo roxo) |
| `rubinot-estetica-rpg` | cara de Tibia/RPG e fluidez, com diário de evolução |
| `rubinot-engenharia` | refatoração segura, testes, TypeScript estreito |
| `rubinot-seguranca` | RLS, GRANT, segredos, privacidade, migrations |
| `rubinot-qualidade-web` | velocidade, acessibilidade, celular, gráficos |
| `rubinot-tickets` | caixa de Sugestões e bugs do app (`/feedback`): ler, fazer, responder, marcar Resolvido |
| `rubinot-ideias` | análise do app e issues de ideia |

O agente `rubinot` também cita a `frontend-design`. É uma skill pública da Anthropic (`anthropics/skills`) e não vem neste repositório; instale à parte se quiser.

### Regras combinadas com o Lucas

1. **Sempre branch + PR.** Nunca push direto no `main`. Vale até para mudança do próprio dono: o push dele só passa por bypass e pula a verificação. O ruleset do `main` exige os checks **Testes** e **Build e deploy (simulação)** e 1 aprovação.
2. **Merge com checks verdes:** `gh pr merge --squash --admin`, autorizado pelo Lucas em 10/10/2026. Com check vermelho, não junta.
3. **Antes de começar, veja o que o Leonardo está fazendo.** Ele implementava e fazia merge por conta própria. Confira PRs abertos, branches não mescladas e os últimos merges; se for a mesma área, combine antes.
4. **O Lucas é leigo.** A IA faz sozinha o que é seguro: editar, testar, abrir PR, juntar com checks verdes. Pergunta só antes de:
   - apagar algo;
   - mexer na estrutura do banco. Quem aplica a migration é a IA, pelo workflow `Aplicar migration`, com backup antes;
   - gastar dinheiro.
5. **Teste de tela logado de verdade.** Primeiro em `localhost:8080`, depois no site publicado, na conta do Lucas. O dev local usa o banco real: abra diálogos e confira o visual, mas não salve dado de teste na conta dele.
6. **Nunca copiar ou guardar token de login do navegador**, nem com autorização.
7. **Na tela e nas respostas, jogador é sempre pelo nome do personagem**, nunca pelo e-mail.
8. **Ideias viram issues** com a etiqueta `ideia`; também existem as etiquetas `melhoria` e `fazendo` e um formulário "Ideia". "Puxa a ideia X" = ler a issue, branch, PR; a issue fecha no merge.
9. **Tickets do `/feedback`:** digitar a resposta, Enviar, conferir que a resposta chegou e só então marcar **Resolvido**. O botão de status muda na hora e leva o ticket pro histórico; texto não enviado se perde.
10. **Banco local com Docker** (`npm run db:start`): ao terminar, `npm run db:stop` e feche o Docker Desktop.
11. **Commits e PRs só no nome do Lucas**, sem linha de co-autor de IA.
12. **Lint (eslint) fica fora do CI**: tem milhares de erros de formatação antigos.

## Armadilhas que já custaram caro

- **Exportar PDF do comparativo** (`src/components/compare/ExportPdfButton.tsx`, PRs #43, #44, #47 e #48):
  - **Como captura:** html-to-image (`toJpeg`) + jsPDF, página única, JPEG 95%. PNG era reencodado e ficava lento.
  - **Chrome novo:** devolve o `cssText` inteiro do estilo calculado. Com 2,4 mil elementos o SVG passava de 21 MB e travava uns 25 s. Solução:
    - proxy de `window.getComputedStyle` com `cssText` vazio;
    - lista curta de propriedades (`STYLE_PROPS`);
    - filtro de elementos com `display:none`.
  - **Imagens sem CORS** (roda em SVG e ícones externos): baixar pelo servidor (`fetchImagesAsDataUrls`, só 3 hosts permitidos) e trocar o `href` antes de capturar.
  - **Fontes do Google:** `skipFonts: true`.
  - **Teste confiável:** puppeteer-core + Chrome do sistema, com o servidor Vite numa pasta sem acento. A prova final é sempre na conta logada do dono.
- **Imagens do jogo:**
  - Desde 25/11/2026 a TibiaWiki BR pede desafio do Cloudflare até pras imagens.
  - Ícones fixos ficam em `public/img/wiki` (PR #56).
  - Item e monstro vêm de fontes com link direto (PR #57):
    - item: `static.tibia.com/images/charactertrade/objects/<id>.gif`;
    - monstro: `outfit-images.ots.me` com o `lookType`.
  - Os ids saem do `items.xml` e dos `.lua` de monstro do Canary (`opentibiabr/canary`) e do Crystal Server (`zimbadev/crystalserver`).
- **Linked Tasks:** a calculadora (PR #50) raspa a `wiki.rubinot.com` (`linked-tasks.functions.ts`) e guarda o progresso pela chave "sala-task". Se a wiki mudar, ela cai.

## Fontes de dados do jogo

- **Sistemas próprios do RubinOT** (Linked Tasks, Instâncias, Daily Reward, Live Store, World Transfer): `wiki.rubinot.com` e o changelog em `rubinot.com.br/changelog`.
- **O resto segue o Tibia oficial** (Bounty Elite, Wheel, Gem Atelier). O `tibia.com` bloqueia acesso automático com desafio anti-robô; use o comunicado de imprensa da CipSoft e o `tibia.gg`.
- **Nomes e imagens em português:** TibiaWiki BR (`tibiawiki.com.br`), lida pelo navegador quando o desafio aparece.

## Se o projeto voltar: o que o jogo pede do app

Levantamento de 16/12/2026, em ordem de urgência. Nada foi feito.

1. **Linked Tasks (provável quebra):**
   - com 110 tasks e salas novas, a raspagem pode falhar e mostrar a lista velha;
   - o progresso salvo ficou errado, porque o jogo resetou. Zerar ou migrar mexe no banco;
   - atualizar salas e moedas, recompensa da 1ª vez × repetição, custo e tempo com Double Kills.
2. **Bounty Elite e Platinum** no registro da sessão e no Painel de Bounty (PR #52):
   - `bounty.ts` só tem normal, silver e gold;
   - falta o tier Platinum (8×) e a opção Elite (XP 2×, Elite Bounty Points);
   - Master só a partir do Lv 400;
   - na Ficha (PR #55): os 50 Promotion Points extras da Wheel e o Talisman nas Weekly.
3. **Instâncias:** loot e XP menores dentro da instância. Marcar "instância" na sessão evita comparar com a hunt normal. Uma calculadora pode dizer se vale tirar o debuff ou restaurar as horas.
4. **Daily Reward:** Bonus Loot de 50% e XP Boost (30 a 90 min) inflam o por hora. Uma opção "bônus ativos na sessão" deixa a comparação justa.
5. **Monstros e bosses novos:**
   - sem sprite: Rattica e Omega (o `gerar-sprites.mjs` precisa de fonte nova);
   - fora do catálogo de bosses: Greedking, Rattila, as três Aristocrats e Banner's Nemesis.
6. **Wheel:** se o RubinOT adotar o Gem Atelier 2.0 (8 gemas, sem Domain Affinity), o planejador muda. Conferir no jogo antes.
7. **Diferencial:** o HuntFinder do cliente mostra a média dos outros. A força do app passaria a ser o histórico do próprio jogador, a party e a comparação.

## Linha do tempo

- **2026 (Lovable):** nasce o app, feito pelo canal É Sobre RubinOT. Hospedado em `hunt-tracker-rubinot.lovable.app`.
- **05/10/2026:** sai da Lovable para Cloudflare + Supabase próprio.
- **10/10/2026:**
  - PR #2 do Leonardo: Vitest + CI, 103 testes;
  - ruleset no `main` e backup semanal criptografado (PR #6).
- **16/10/2026:** PR #40, landing nova; login volta pra página pedida (`/?redirect=...`, validado em `auth-redirect.ts`).
- **19–20/10/2026:** botão Exportar PDF do comparativo (PRs #43, #44, #47, #48).
- **26/10/2026:** Objetivos (marcar conquistado, editar) (PR #49); cobertura de testes de 42% para 56% (PR #46).
- **09/11/2026:** calculadora de Linked Tasks (PR #50).
- **25/11/2026:** último dia de mudanças no app:
  - Painel de Bounty (PR #52);
  - loot por categoria com preço editável (PR #53);
  - imbuements em 2 armas (PR #54);
  - Ficha do personagem e Otimizador de charms (PR #55);
  - ícones guardados no próprio site (PR #56);
  - imagens de itens e monstros sem depender da TibiaWiki (PR #57).
- **16/12/2026:** descontinuado. Site trocado pelo aviso, deploy desativado, avisos no YouTube; o conhecimento do cérebro veio para esta pasta.
