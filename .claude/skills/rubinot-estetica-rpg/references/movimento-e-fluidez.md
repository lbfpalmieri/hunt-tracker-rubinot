---
type: reference
date: 2026-10-10
status: active
tags: [rubinot, design, motion, ux]
---

# Receitas de movimento e fluidez

Todas usam os tokens do app (`--rubi-*`, `color-mix`) e o formato `@utility` do Tailwind v4 de `src/styles.css`. Copie o padrão de `nudge-attention` e `animate-notice-in`, que já existem lá.

## Easing e tempos

| Uso | Duração | Curva |
|---|---|---|
| Feedback de botão | 120–180ms | `ease-out` |
| Entrada de painel, diálogo, página | 200–320ms | `cubic-bezier(0.22, 1, 0.36, 1)` |
| Brilho de destaque (raro) | 2–3s em loop, só em coisa especial | `ease-in-out` |

## Botão com 4 estados (no `ui/button.tsx`, um lugar só)

```css
/* idéia: classes no cva do Button, não CSS solto */
transition: transform 150ms ease-out, background-color 150ms ease-out,
            box-shadow 150ms ease-out;
/* hover */   translate-y -px + brilho leve (shadow-glow-*)
/* active */  scale(0.98) + escurece 6%
/* focus-visible */ ring-2 ring-ring ring-offset-2 ring-offset-background
```

Alterar o `Button` base reflete no app todo. Prefira isso a estilizar botão por tela.

## Botão principal "dourado" (ação de prêmio)

Fundo `bg-rubi-gold`, texto `text-primary-foreground`, filete interno claro (`inset 0 1px 0 white/25%`), hover com `--shadow-glow-gold`. Use em uma ação por tela.

## Moldura de painel (estilo pedra do cliente)

```css
@utility panel-frame {
  border: 1px solid var(--color-border);
  border-radius: var(--radius-md);
  box-shadow:
    inset 0 1px 0 color-mix(in oklab, white 6%, transparent),
    inset 0 0 0 1px color-mix(in oklab, black 25%, transparent),
    var(--shadow-card);
}
```

Filete dourado no topo para painel de destaque: `border-top-color: color-mix(in oklab, var(--rubi-gold) 40%, transparent)`.

## Divisor ornamental (losango, como no tibia.com)

Linha `border-border` com um losango de 8px ao centro (`rotate-45`, `bg-rubi-gold-soft`, borda `rubi-gold`). Use entre seções, não entre itens de lista.

## Entrada de página

```css
@keyframes page-in { from { opacity: 0; transform: translateY(10px); } to { opacity: 1; transform: none; } }
@utility animate-page-in { animation: page-in 0.26s cubic-bezier(0.22, 1, 0.36, 1) both; }
```

Use só na troca de rota (resposta à ação do jogador). Sem entrada animada em cada seção ou card e sem escalonar lista: movimento solto vira ruído (regra da `frontend-design`). Reserve um único momento de destaque por tela.

## Skeleton com formato do conteúdo

Use `ui/skeleton.tsx` com a altura e a largura reais do que vai aparecer (StatCard = altura do StatCard). Isso evita salto de layout. Sprite carregando: quadrado do mesmo tamanho do `GameIcon`.

## Movimento reduzido (obrigatório)

```css
@media (prefers-reduced-motion: reduce) {
  .animate-page-in, .animate-float-pop, .nudge-attention { animation: none; }
  * { transition-duration: 0.01ms !important; }
}
```

## Armadilhas

- Animar `width`/`height`/`top` trava no celular: use `transform`.
- `backdrop-filter: blur` em muitos elementos pesa: só em 1 camada (cabeçalho ou diálogo).
- Brilho pulsante em tudo vira ruído e desvaloriza o destaque real.
- Hover não existe no toque: nada essencial pode depender dele.
- Animação que roda na troca de aba ou em listas longas: limite aos itens visíveis.
