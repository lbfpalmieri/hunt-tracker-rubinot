---
type: reference
date: 2026-10-10
status: active
tags: [rubinot, design, referencias, tibia]
---

# Fontes de referência visual

Verificado em 2026-10-10 por leitura das páginas. Reverifique se passar de 60 dias.

## Sites e o que cada um dá

| Fonte | O que tirar | Padrões verificados |
|---|---|---|
| `tibia.com` (CipSoft) | Tom geral, ornamentos, artes, tipografia | Assets em `static.tibia.com/images/mmorpg/version_10/`: logos (`logo_tibia.webp`), ícones `icon_*.svg` (ex.: `icon_diamond.svg`, divisor de seção), fundos em camadas `backdrop_artwork_{bg,fg}_{landscape,portrait}.webp`, artes `NNN_transp.webp`. Botões de chamada em caixa alta ("PLAY FREE NOW"). Ornamento `ornament.gif` no rodapé |
| `rubinot.com` | Identidade do servidor, lista de mundos | `/background.webp` (fundo de fantasia), `/logo.png`, ícones de região `/worlds/{regiao}-icon.png`, ícones de PvP `/worlds/{tipo}-icon.gif` (`optional-pvp`, `open-pvp`, `retro-open-pvp`). Mundos: Auroria, Belaria, Elysian, Infernum I/II/III. Regiões: Europe, South America. Rodapé "D'FATO GAMES" |
| `wiki.rubinot.com` | Nomes e arte dos sistemas e itens customizados | Seções: Destaques, Sistemas (Battle Pass, Boosted Exercise, Huntfinder, Obelisk, Prestige Arena, Mapa Interativo, World Transfer), Itens, House Items, Eventos anuais, Custom (Auras, Montarias, Outfits). Assets minúsculos com hífen: `/brand/`, `/icons/`, `/items/rubinot/`, `/items/global/`, `/decorations/rubinot/`, `/mounts/rubinot/`, `/annual-events/<evento>/` |
| `tibiawiki.com.br` | Sprites e dados em PT-BR | Sprite: `/images/{md5[0]}/{md5[0:2]}/Nome_Do_Arquivo.gif` (md5 do nome do arquivo). Implementado em `src/lib/game-icon.ts`. Páginas `/wiki/` dão 403 para bot; arquivos `/images/` funcionam por hotlink. API em `/api.php` (usada em `boss-catalog.ts`) |
| `tibia.fandom.com` | Nomes oficiais em inglês, sprites | Deu 402 na leitura automática em 2026-10-10. Alternativa: `WebSearch` limitado ao domínio, ou a API do MediaWiki |

## Cores e fontes: como extrair de verdade

A leitura em markdown não traz CSS. Para obter cor e fonte reais de um site oficial:

1. Navegador (ferramentas do Chrome do Claude): abrir o site, e rodar `getComputedStyle` em `body`, botões, títulos via `javascript_tool`. Ler `font-family`, `color`, `background-color`, `border`.
2. Ou baixar o CSS: `curl -sL <url do .css>` (achar o link no HTML) e procurar `font-family`, `#` e `rgb(`.
3. Capturar imagem da página para comparar lado a lado com o app.
4. Anote o resultado (valor, página, data) em [diario-de-evolucao.md](diario-de-evolucao.md). Valor não anotado vira suposição.

Pendências de verificação (ainda não medido): paleta exata do tibia.com, família de fonte do tibia.com, cor de fundo e botão do wiki.rubinot.com.

## Termos fixos (conferir se mudou)

- PvP: Open PvP, Optional PvP, Retro PvP.
- Sistemas do jogo já no app: Prey, Imbuement, Bounty Task, Wheel of Destiny, Linked Tasks, Boss rotation.
- Sistemas do RubinOT: Battle Pass, Huntfinder, Obelisk, Prestige Arena, Guild Ascension, World Transfer, Live Store.
- Vocações: confirmar a lista atual na TibiaWiki antes de escrever na tela.

## Regras de uso

- Hotlink de sprite é aceito (padrão do app). Não copie arte para o repositório.
- Sempre `fallback` no `GameIcon`: nome exclusivo do RubinOT pode não existir na TibiaWiki. Para esses, procure o asset em `wiki.rubinot.com/items/rubinot/`.
- Site fora do ar ou bloqueado: registre no diário e siga com a próxima fonte da ordem.
