---
type: reference
date: 2026-10-10
status: active
tags: [rubinot, design, tokens]
---

# Tokens visuais do app

Fonte: `src/styles.css` do app em 2026-10-10. Se divergir do arquivo, vale o arquivo.

## Cores (tema escuro, oklch)

| Token | Classe Tailwind | Valor | Uso |
|---|---|---|---|
| `--background` | `bg-background` | `oklch(0.16 0.02 260)` | Fundo da página |
| `--foreground` | `text-foreground` | `oklch(0.96 0.01 250)` | Texto principal |
| `--surface` / `--card` | `bg-surface` `bg-card` | `oklch(0.20 0.025 260)` | Cards |
| `--surface-elevated` | `bg-surface-elevated` | `oklch(0.235 0.03 260)` | Cards elevados, topo do gradiente |
| `--popover` | `bg-popover` | `oklch(0.22 0.028 260)` | Menus e listas |
| `--primary` / `--rubi-blue` | `bg-primary` `text-rubi-blue` | `oklch(0.72 0.16 240)` | Azul de ação e destaque |
| `--rubi-blue-soft` | `bg-rubi-blue-soft` | azul a 15% | Fundo suave de destaque |
| `--rubi-gold` | `text-rubi-gold` `bg-rubi-gold` | `oklch(0.80 0.16 75)` | Dourado: lucro, prêmio, boss |
| `--rubi-gold-soft` | `bg-rubi-gold-soft` | dourado a 15% | Fundo suave dourado |
| `--rubi-success` | `text-rubi-success` | `oklch(0.76 0.17 155)` | Ganho, ok |
| `--rubi-danger` / `--destructive` | `text-rubi-danger` | `oklch(0.68 0.22 20)` | Perda, erro, morte |
| `--secondary` | `bg-secondary` | `oklch(0.28 0.03 260)` | Botão secundário |
| `--muted` | `bg-muted` | `oklch(0.26 0.025 260)` | Fundo apagado |
| `--muted-foreground` | `text-muted-foreground` | `oklch(0.76 0.025 260)` | Texto secundário |
| `--accent` | `bg-accent` | `oklch(0.30 0.04 260)` | Hover |
| `--border` | `border-border` | `oklch(0.36 0.03 260 / 0.75)` | Bordas |
| `--input` | `bg-input` | `oklch(0.28 0.03 260)` | Campos |
| `--ring` | `ring-ring` | igual ao primary | Foco |

### Modo Grupo (`html[data-play-mode="party"]`)

Fundo e superfícies puxam para roxo (matiz 285) e o azul vira violeta (`oklch(0.72 0.17 300)`). Qualquer coisa que usa `rubi-blue`/`primary` muda sozinha.

## Fontes

| Papel | Classe | Fonte | Onde |
|---|---|---|---|
| Marca | `font-brand` | Cinzel 600–800 (serifada medieval, igual ao site oficial) | `h1` de página e títulos de seção do menu. `h1.font-brand` tem `letter-spacing: 0.02em` |
| Display | `font-display` | Space Grotesk 500–700 | Números e títulos de card; `h2`–`h5` por padrão |
| Corpo | `font-body` | Inter 400–700 | Todo o resto |

Carregadas por Google Fonts em `src/routes/__root.tsx` (linha do `fonts.googleapis.com/css2`). Fonte nova = alterar essa linha e o `--font-*` correspondente em `styles.css`.

## Forma e profundidade

- Raio base `--radius: 0.75rem` (`rounded-lg`); `rounded-xl` = +4px, `rounded-2xl` = +8px.
- Sombras: `--shadow-card`, `--shadow-glow-blue`, `--shadow-glow-gold`.
- Fundo: gradiente radial azul no topo e dourado no canto inferior direito, fixo.
- Scrollbar fina temática (10px, thumb `border`).

## Utilitários próprios

| Classe | Efeito |
|---|---|
| `card-surface` | Card com gradiente sutil, borda e sombra |
| `text-gradient-brand` | Texto em gradiente dourado → azul |
| `animate-float-pop` | Flutuação leve (mascotes, selos) |
| `nudge-attention` | Faixa animada dourado/azul pra chamar atenção (RendimentoNudge, SetsNudge) |
| `animate-notice-in` | Entrada do aviso de topo |

## Componentes-base (reusar antes de criar)

`src/components/ui/` (shadcn: button, dialog, sheet, tabs, select, tooltip, table, badge, ...), `StatCard` (`accent`: blue/gold/success/danger/muted), `EmptyState`, `Pagination`, `InfoHint`, `GameIcon`, `LevelBadge`, `SiteShell`, `AppShell`, `nav/SidebarNav`, `nav/MobileNav`, `nav/NavIcon`, `wheel/*`, `bosses/*` (tema próprio carmesim + dourado).

## Breakpoints

- Desktop a partir de 1024px: menu lateral (recolhido, hover ou fixado).
- Abaixo de 1024px: barra inferior com os 4 primeiros fixados + folha "Menu".
- Validar em 390px (iPhone pequeno), ~430px e tablet.
