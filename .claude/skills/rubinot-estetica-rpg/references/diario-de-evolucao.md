---
type: reference
date: 2026-10-10
status: active
tags: [rubinot, design, evolucao, diario]
---

# Diário de evolução da skill rubinot-estetica-rpg

Memória viva. O agente lê no começo e atualiza no fim de todo trabalho estético. Entrada nova no topo de "Histórico".

## Regras aprendidas (correções do Lucas e do uso real)

- (vazio. Cada correção do Lucas entra aqui como regra permanente, com a data.)

## Medições de fontes oficiais (valores reais)

| Data | Fonte | O que foi medido | Valor |
|---|---|---|---|
| (a preencher) | tibia.com | cor de fundo, cor de botão, font-family | pendente |
| (a preencher) | wiki.rubinot.com | cor de fundo, cor de destaque, font-family | pendente |

## Fontes bloqueadas ou instáveis

- 2026-10-10: `tibia.fandom.com` respondeu 402 à leitura automática. `tibiawiki.com.br/wiki/` responde 403 a bot (arquivos em `/images/` funcionam).

## Receitas que viraram componente

- 2026-10-16: `components/landing/LandingParts.tsx` (GoogleButton dourado com reflexo `btn-shine`, SecondaryLink azul, DiamondDivider, LandingBackdrop) e utilitários `game-window` (janela de bronze do cliente com tokens frame-*), `panel-gilded` (filete dourado no topo), `animate-landing-rise` e molas `--mola-suave`/`--mola-viva` em `styles.css`. Reusar em outras telas públicas.

## Histórico

- 2026-10-16: landing (`/`) e `/auth` repaginadas (PR #40). Elemento memorável: Hunting Analyser real em janela de bronze virando a sessão do app, números contando (único movimento automático). Recursos com sprites do menu (TibiaWiki) e uma cor `cat-*` por área, pedido do Lucas por visual colorido e vivo. Avatar do canal fora (tem rosto). Aprendido: o painel do navegador em segundo plano atrasa animações `both` com atraso, então a prévia parece sumir no print; tirar o print de novo antes de concluir que quebrou.
- 2026-10-10: `frontend-design` (anthropics/skills) instalada e ligada. Precedência: tokens do app > esta skill > `frontend-design`. Receita de entrada escalonada de lista removida de `movimento-e-fluidez.md`.
- 2026-10-10: skill criada. Pesquisa inicial feita em tibia.com, rubinot.com e wiki.rubinot.com (estrutura de assets e seções). Cores e fontes exatas ainda por medir no primeiro trabalho real.
