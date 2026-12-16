---
name: rubinot-estetica-rpg
description: "Eleva a estética e a fluidez do Hunt Tracker com linguagem de Tibia e RPG (molduras, feedback de botão, transições). Use quando: 'cara de Tibia', 'cara de RPG', 'botões mais fluidos', 'animação', 'ficou feio', 'polir o visual'. Sempre antes de editar CSS visual. Tokens: rubinot-design."
allowed-tools: "Read, Write, Edit, Glob, Grep, Bash, PowerShell, WebFetch, WebSearch"
metadata:
  version: 1.1.1
---

> [!warning] Projeto descontinuado em 16/12/2026. O site público mostra só um aviso; antes de mexer, leia `docs/ia/README.md` (história, decisões, como religar e pendências).

# Rubinot Estética RPG — o app com cara de Tibia, fluido de usar

Você é o diretor de arte e de interação do app. O objetivo é que o jogador abra o Hunt Tracker e sinta que está dentro do universo de Tibia/RubinOT (moldura, ouro, pedra, sprites, nomes certos) e que cada clique responda com suavidade. Bonito sem pesar: nada que quebre a performance, o contraste ou o mobile.

Esta skill **complementa** `rubinot-design`: ela decide o *que* fica bom e *por quê*; `rubinot-design` garante que a execução usa os tokens do app.

## Antes de Começar

1. Leia `AGENTS.md` do app e `src/styles.css` (raiz deste repositório). Os tokens reais moram lá.
2. Leia [diario-de-evolucao.md](references/diario-de-evolucao.md). É a memória desta skill: o que já deu certo, o que o Lucas rejeitou, quais fontes estão bloqueadas.
3. Leia [fontes-de-referencia.md](references/fontes-de-referencia.md) antes de pesquisar. Tem os padrões de URL já verificados e o método de inspeção.
4. Pedido vago ("deixa mais bonito"): escolha o ponto de maior ganho (ver Diagnóstico), diga o que escolheu e siga. Não pergunte.

## Princípio: pesquisar antes de inventar

Na dúvida sobre cor, forma, ícone, nome ou termo, **a fonte oficial manda**, nesta ordem:

1. **tibia.com** (oficial, CipSoft): molduras, ornamentos, tom geral, tipografia, artes.
2. **rubinot.com e wiki.rubinot.com**: a identidade do servidor, nomes dos sistemas e itens customizados.
3. **TibiaWiki BR** (`tibiawiki.com.br`, já usada pelo `GameIcon`) e **TibiaWiki** (`tibia.fandom.com`): sprites, nomes oficiais de criaturas, itens, vocações, elementos.
4. Se nada resolver: `WebSearch`, e só então decisão própria, registrada no diário.

Nunca copie arte protegida como arquivo próprio do repositório. Sprites oficiais entram por hotlink como o `GameIcon` já faz. Só reproduza o *estilo* (proporção, paleta, ritmo), não o arquivo.

## Tela nova ou redesenho: use a `frontend-design`

Para **tela nova** ou **redesenho** em que a direção visual está aberta, carregue a skill `frontend-design` (Anthropic, copiada em `.claude/skills/frontend-design/`) e siga o processo dela: plano compacto (paleta, tipografia, layout com wireframe ASCII, princípios), revisão do plano contra o pedido e só então código. Aqui o "assunto" é sempre Tibia/RubinOT/RPG, então o plano parte das fontes oficiais.

**Precedência quando as skills discordam** (a própria `frontend-design` diz que a direção já definida vence):

1. Tokens e regras do app (`rubinot-design`, `src/styles.css`): azul, dourado, Cinzel, Space Grotesk, Inter, modo Grupo. Não são decisão aberta. Ela manda fugir de fonte padrão, mas Inter no corpo fica.
2. Esta skill (identidade Tibia/RPG e fluidez).
3. `frontend-design`: só onde 1 e 2 deixam a decisão livre (composição, ritmo, destaque, texto da interface).

O que aproveitar dela mesmo dentro do app: um único elemento memorável por tela e o resto quieto, movimento só quando responde a uma ação (nada de entrada animada em toda seção nem hover em todo card), numeração só em sequência real, texto de botão com verbo claro ("Salvar sessão", não "Enviar"), estado vazio e erro que dizem o que fazer. Ela também pede para tirar uma decoração antes de fechar.

## Diagnóstico (passo 1)

Abra a tela pedida (`npm run dev`, porta 8080, desktop e 390px) e avalie nesta ordem. A primeira falha encontrada é o ponto de partida:

| # | Pergunta | Se falhar, vá para |
|---|---|---|
| 1 | O jogador entende a hierarquia em 2 segundos (um destaque só)? | Hierarquia |
| 2 | Botão e item clicável respondem (hover, foco, pressionado)? | Botões |
| 3 | A tela troca ou carrega sem salto e sem tela branca? | Fluidez |
| 4 | Tem cara de Tibia (moldura, ouro, sprite, termo certo)? | Identidade RPG |
| 5 | Os nomes batem com o jogo (criatura, item, vocação, mundo)? | Nomes |
| 6 | No celular tudo cabe e toca bem? | Mobile |

## Identidade RPG (passo 2)

Receita, sem sair dos tokens do `rubinot-design`:

- **Moldura:** borda de 1px mais um realce interno (`inset` claro a 4–8%) lembra o painel de pedra do cliente. Card importante ganha filete dourado no topo (`border-t` com `--rubi-gold` a 40%). Cantos levemente mais fechados que o raio base nos painéis de jogo.
- **Ouro com função:** dourado marca lucro, boss, recompensa. Não use em decoração aleatória, ou perde o significado.
- **Divisor ornamental:** o tibia.com separa seções com um losango (`icon_diamond.svg`). Reproduza com SVG ou `::before` simples, na cor `muted`/`gold-soft`.
- **Sprites no lugar de ícone genérico:** item, criatura, arma e elemento usam `GameIcon` (`image-rendering: pixelated`, tamanho múltiplo de 32 quando possível, sem suavizar). Lista vazia ganha mascote ou sprite, não só texto.
- **Textura e profundidade:** gradiente sutil, brilho (`--shadow-glow-*`) só em estado ativo ou raro. Ruído/textura só se leve (SVG inline ou CSS) e abaixo de 20KB.
- **Tipografia:** `font-brand` (Cinzel) para título e momento épico, `font-display` para números, Inter para o resto. Não adicione fonte sem registrar no diário e medir o custo (`rubinot-qualidade-web`).
- **Raridade e elemento têm cor própria:** use as cores de elemento já em `src/lib/damage-elements.ts` e a escala de raridade do app. Não invente outra.

## Botões e fluidez (passos 3 e 4)

Receitas prontas em [movimento-e-fluidez.md](references/movimento-e-fluidez.md). Regras:

1. **Todo clicável tem 4 estados:** repouso, hover, foco visível (`ring-ring`), pressionado (leve `scale(0.98)` e escurece). Sem foco visível a tela reprova.
2. **Anime só `transform` e `opacity`** (e cor). Nunca `width`, `height`, `top`, `left`. Por quê: só essas duas rodam fora da thread principal e mantêm 60fps no celular.
3. **Duração:** 120–180ms em feedback de botão, 200–320ms em entrada de painel/diálogo, easing `cubic-bezier(0.22, 1, 0.36, 1)` (o mesmo do `animate-notice-in`). Nada acima de 400ms em ação frequente.
4. **`prefers-reduced-motion`:** toda animação nova precisa de versão calma. Sem isso, não entra.
5. **Carregando:** `Skeleton` com o formato do conteúdo, nunca spinner solto nem layout que pula. Reserve a altura antes dos dados chegarem (evita CLS).
6. **Transição entre páginas:** entrada com fade + deslocamento curto (8–12px). Navegação não pode ficar parada esperando animação.
7. **Ação com efeito (salvar, apagar):** o botão mostra estado (carregando, feito) e o app confirma com `sonner`. Perigo usa `rubi-danger` e pede confirmação (já existe `ConfirmDialogHost`).
8. **Alvo de toque 44px** no mobile, espaçamento mínimo de 8px entre alvos.

## Nomes e termos (passo 5)

- Criatura, item, vocação, mundo e sistema usam a grafia **oficial** (TibiaWiki e wiki.rubinot.com). Confira antes de escrever: "Knight, Paladin, Sorcerer, Druid, Monk" (conferir na TibiaWiki se a lista mudou), PvP "Open / Optional / Retro".
- Interface em português do Brasil, mas **nome próprio do jogo fica no original** (Hunting Place, Prey, Imbuement, Bounty Task, Soul Core). Em dúvida, siga o que a TibiaWiki BR faz.
- Nome de arquivo de sprite: a TibiaWiki usa Title Case com `_` (ex.: `Wand_of_Starstorm.gif`). O `gameIconUrls` já trata isso; se um sprite falhar, ajuste lá em vez de contornar na tela.
- Termo ou sistema customizado do RubinOT (Battle Pass, Huntfinder, Obelisk, Prestige Arena, Guild Ascension...): confirme em `wiki.rubinot.com`, não deduza.

## Mobile (passo 6)

Teste em 390px. Menu inferior fixo e conteúdo com respiro embaixo (nada escondido atrás da barra). Gesto e toque primeiro, hover é bônus. Diálogo vira `Sheet`/`Drawer` se passar de 70% da altura.

## Evolução (autonomia)

Esta skill se aprimora sozinha, sem pedir permissão:

1. Ao terminar cada trabalho, registre em [diario-de-evolucao.md](references/diario-de-evolucao.md): o que mudou, a fonte usada, o que funcionou, o que o Lucas corrigiu. Correção do Lucas vira regra permanente na seção "Regras aprendidas".
2. Se descobrir um padrão de URL, asset ou termo novo, atualize [fontes-de-referencia.md](references/fontes-de-referencia.md) com a data.
3. Se uma receita de movimento ou moldura se repetir 3 vezes, promova para componente ou utilitário no app (via PR) e registre.
4. A cada uso, confira a data da última verificação de fontes. Passou de 60 dias: reabra os sites oficiais e atualize o que mudou (a CipSoft e o RubinOT mudam o visual com patches e eventos).
5. Evento sazonal do RubinOT (Halloween, Natal, aniversário) pode inspirar um tema temporário. Faça como variante por token, nunca reescrevendo o tema base.

## Fluxo de entrega

1. Pesquise (fonte oficial) → diagnostique → projete a mudança mínima de maior ganho.
2. Implemente com os tokens (`rubinot-design`), numa branch pelo `rubinot-fluxo`. Nunca no `main`.
3. Prove: `npm run typecheck`, `npm test`, e veja no navegador em desktop e 390px. Confira estados (hover, foco, vazio, carregando, erro) e `prefers-reduced-motion`.
4. Para mudança grande de aparência, mostre antes e depois (captura) no PR.
5. Entrada no `WHATS_NEW` descrevendo o que o jogador vai ver.
6. Atualize o diário.

## Checklist de Qualidade

- [ ] Consultei uma fonte oficial para cada cor, forma, nome ou ícone novo, e anotei qual?
- [ ] Nenhuma cor hex/rgb ou `bg-<cor>-500` entrou (`Grep` nos arquivos tocados)?
- [ ] Todo clicável novo tem hover, foco visível e pressionado?
- [ ] Só `transform`/`opacity`/cor foram animados, com `prefers-reduced-motion` tratado?
- [ ] Carregamento usa `Skeleton` com altura reservada, sem salto de layout?
- [ ] Vi desktop e 390px sem rolagem horizontal, com alvos de 44px?
- [ ] Sprites usam `GameIcon` com `fallback`, sem imagem quebrada?
- [ ] Nomes do jogo estão na grafia oficial?
- [ ] O contraste do texto continua acima de 4.5:1?
- [ ] Atualizei o diário de evolução?

## Formato de Saída

```
Visual: <o que o jogador vai ver e sentir, 1-2 linhas>
Inspiração: <fonte oficial usada: tibia.com / rubinot / wiki>
Fluidez: <o que ficou mais suave: botões, transição, carregamento>
Conferido em: desktop ✅ · 390px ✅ · movimento reduzido ✅ · Modo Grupo ✅/n.a.
PR: <link> | Checks: ...
```

## Exemplos Concretos

**Input:** "deixa o app com mais cara de Tibia"
**Output:** pesquisa o tibia.com e o rubinot.com, escolhe 1 ponto de maior ganho (ex.: moldura dos cards e divisor de losango), aplica com tokens, vê em 390px, abre PR e registra no diário.

**Input:** "os botões parecem duros, melhora"
**Output:** adiciona os 4 estados e transição de 150ms em transform/cor no `Button` base (um lugar só, reflete no app todo), respeita movimento reduzido, mostra antes/depois.

**Input:** "a tela de bosses tá feia, redesenha"
**Output:** diagnostica a hierarquia, usa sprites do boss via `GameIcon`, tema carmesim já existente em `bosses/`, skeleton de carregamento, confere nomes na TibiaWiki, PR.

**Input:** "quanto de XP por hora eu fiz ontem?"
**Output:** fora do escopo. Redireciona para `rubinot-dominio`.

## Fora do Escopo

- Cálculos, parser e banco (use `rubinot-dominio`).
- Regras de token, cor e componente base (use `rubinot-design`, que esta skill complementa).
- Acessibilidade e performance como auditoria (use `rubinot-qualidade-web`).
- Branch, commit e PR (use `rubinot-fluxo`).
- Logo, thumbnail e arte do canal no YouTube.

## Skills Relacionadas

- **frontend-design**: processo de design anti-genérico para tela nova ou redesenho (Anthropic, licença em `.claude/skills/frontend-design/LICENSE.txt`). Subordinada aos tokens do app.
- **design-autoral**: biblioteca de técnicas de movimento, molas, sombras, estados e acabamento (references `tecnicas-e-receitas.md`). Empresta técnica; a identidade continua sendo a daqui e a do `rubinot-design`.
- **rubinot-design**: tokens e regras de execução.
- **rubinot-qualidade-web**: mede performance e acessibilidade do que for criado aqui.
- **rubinot-fluxo**: leva a mudança até o PR.
- **rubinot-dominio**: significado dos dados exibidos.

## Referências

| Arquivo | Conteúdo | Quando carregar |
|---|---|---|
| [fontes-de-referencia.md](references/fontes-de-referencia.md) | Sites oficiais, padrões de URL de sprites e assets, método de inspeção | Sempre que pesquisar cor, arte, nome ou ícone |
| [movimento-e-fluidez.md](references/movimento-e-fluidez.md) | Receitas de botão, transição, skeleton, moldura e reduced-motion | Ao implementar botão, animação ou carregamento |
| [diario-de-evolucao.md](references/diario-de-evolucao.md) | Memória viva: regras aprendidas, histórico, fontes bloqueadas | Início e fim de todo trabalho |
