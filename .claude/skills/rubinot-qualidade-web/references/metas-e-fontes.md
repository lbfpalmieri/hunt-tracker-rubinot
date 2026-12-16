---
type: reference
date: 2026-10-10
status: active
tags: [rubinot, performance, acessibilidade, ux]
---

# Metas e técnicas

Pesquisado em 2026-10-10 (Tavily). Fontes oficiais: web.dev e W3C. Os números abaixo são os limites "bom" publicados.

## Metas

| Medida | Meta | Como melhorar |
|---|---|---|
| LCP (maior elemento visível) | ≤ 2,5 s | Imagem principal com `fetchpriority="high"` e sem lazy; tamanhos exatos; menos JS bloqueando |
| INP (resposta ao toque) | ≤ 200 ms | Quebrar tarefa longa; carregar modal e gráfico sob demanda; não calcular no clique |
| CLS (pulos de layout) | ≤ 0,1 | `width` e `height` em imagens; reservar espaço de banners e avisos; skeleton com a mesma altura |
| Alvo de toque | ≥ 24×24 px (AA), ideal 44×44 | Padding no botão, 8 px entre alvos |
| Contraste | 4,5:1 texto normal, 3:1 grande | Usar os tokens do tema |

## Técnicas por sintoma

| Sintoma | Primeira tentativa |
|---|---|
| Primeira tela demora | Dividir por rota (`React.lazy` ou rota preguiçosa do TanStack Router), tirar dependência pesada do início |
| Lista pesada | Paginar no servidor; senão virtualizar (react-window) |
| Imagem lenta | WebP/AVIF, `srcset`, lazy abaixo da dobra, servir pelo próprio site (como o app já faz) |
| Gráfico lento | Menos pontos (agregar), memoizar dados derivados, carregar o gráfico só quando a aba abre (Recharts já está no app) |
| Tela pula ao carregar | Reservar altura (skeleton), dimensões nas imagens |
| Busca trava | Debounce na digitação, filtrar no servidor |

## Acessibilidade (WCAG 2.2 AA) em uma olhada

- Nome, função e valor em todo controle (`aria-label`, `role`, `aria-pressed`); preferir elemento nativo (`button`, `a`).
- Ordem de foco = ordem visual; `focus-visible` sempre aparente.
- Não usar só cor pra passar significado.
- Texto redimensionável sem quebrar o layout.

## Clareza de dados (Tufte e Few)

- Maximizar tinta de dado, cortar decoração (3D, sombra, grade pesada).
- Eixo honesto (barra começa em zero), unidades visíveis.
- Poucas séries, cores com contraste, mesma escala entre gráficos comparáveis.
- Destaque o ponto de interesse com cor ou espessura, sem ruído.

## Limites da pesquisa

- Parte das fontes são blogs de terceiros; as metas de Core Web Vitals e WCAG batem com web.dev e W3C, que são a referência.
- Sem medição real do app ainda. Primeira tarefa útil: rodar Lighthouse em `/community` (pública) e anotar a linha de base aqui.

## Fontes

- web.dev/articles/vitals
- web.dev/articles/color-and-contrast-accessibility
- web.dev/articles/accessible-tap-targets
- web.dev/learn/performance/image-performance
- addyosmani.com/blog/performance-budgets
- W3C WCAG 2.2, critérios 2.5.8 e 4.1.2
