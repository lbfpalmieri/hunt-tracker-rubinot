---
name: rubinot-qualidade-web
description: "Garante velocidade, acessibilidade e boa experiência no celular do Hunt Tracker. Use quando: 'tá lento', 'travando no celular', 'carrega devagar', 'acessibilidade', 'botão pequeno', 'gráfico confuso'. Sempre antes de mexer em lista grande, gráfico ou imagem."
allowed-tools: "Read, Write, Edit, Glob, Grep, Bash, PowerShell"
metadata:
  version: 1.0.0
---

> [!warning] Projeto descontinuado em 16/12/2026. O site público mostra só um aviso; antes de mexer, leia `docs/ia/README.md` (história, decisões, como religar e pendências).

# Rubinot Qualidade Web — rápido, acessível, claro no celular

Complementa `rubinot-design`: lá fica o visual; aqui ficam as metas mensuráveis. Regra de ouro do Ousterhout/Osmani: **meça antes de otimizar**.

## Antes de Começar

1. Leia `roadmap.md` e `AGENTS.md` do app (listas paginadas e imagens lazy já são regra do projeto).
2. Descreva o sintoma com número: "lista de sessões leva X s", "botão tem Y px". Sem sintoma, não mexa.
3. Carregue [metas-e-fontes.md](references/metas-e-fontes.md) pra tabela de metas.

## Regras

1. **Metas (percentil 75 de usuários reais):** LCP ≤ 2,5 s, INP ≤ 200 ms, CLS ≤ 0,1.
2. **Carregar só o que precisa.** Rota pesada (Wheel, Bosses, gráficos) carrega sob demanda. Imagem abaixo da dobra usa `loading="lazy"`; a principal da tela não. Imagens com `width` e `height` pra não pular o layout (CLS).
3. **Listas longas:** paginar no servidor (padrão do app: 20 por página) ou virtualizar. Nunca renderizar milhares de linhas.
4. **Interações rápidas.** Cálculo pesado fora do caminho do clique; memoize só depois de medir. Debounce em busca digitada.
5. **Alvos de toque:** mínimo 24×24 px (WCAG 2.2 AA), ideal 44×44 px no celular, com 8 px de espaço entre alvos vizinhos.
6. **Contraste:** texto normal ≥ 4,5:1, texto grande ≥ 3:1. O `muted-foreground` já foi clareado; não escureça.
7. **Foco e leitor de tela:** ordem de foco segue a ordem visual, `focus-visible` sempre aparente, botão só com ícone leva `aria-label`, modal prende o foco (os componentes Radix já fazem isso; não reimplemente).
8. **Não depender só de cor.** Ganho e perda mostram sinal (+/−) ou ícone além do verde e vermelho.
9. **Gráficos e números (Tufte, Few):** sem decoração que não informa (3D, sombra, grade pesada); no máximo 3–4 séries por gráfico; mesma escala e unidade em gráficos que se comparam; número importante em destaque com `StatCard`. Gráfico ganha `aria-label` descritivo.
10. **Estados de espera:** skeleton ou texto de carregando no lugar do conteúdo, com a mesma altura (evita pulo).

## Passos

1. Reproduza o sintoma e anote o número (DevTools → Performance/Lighthouse, ou largura 390 px no modo celular).
2. Ache a causa (rede, render, lista grande, imagem).
3. Aplique a menor correção que resolve (regra 2, 3 ou 4).
4. Meça de novo e registre antes e depois na descrição do PR.
5. Se mexeu em layout: confira 390 px, 430 px e tablet, sem rolagem horizontal.
6. Siga `rubinot-fluxo`.

## Checklist de Qualidade

- [ ] Tem número de antes e depois no PR?
- [ ] Imagens novas têm `width`/`height` e lazy quando abaixo da dobra?
- [ ] Lista nova é paginada ou virtualizada?
- [ ] Alvos de toque têm ao menos 44 px no celular (nunca menos de 24)?
- [ ] Botão de ícone tem `aria-label`?
- [ ] Informação não depende só de cor?
- [ ] Gráfico tem título, unidade e `aria-label`?

## Formato de Saída

```
Sintoma: <medida antes>
Causa: <1 linha>
Correção: <o que mudou>
Depois: <medida depois> | Celular 390px: ok | Contraste/toque: ok
```

## Exemplos Concretos

**Input:** "a lista de sessões trava no celular"
**Output:** mede, confirma paginação de 20 por página, vê imagens e cálculos por linha, corrige o gargalo e mostra antes e depois.

**Input:** "esses botões estão pequenos pra tocar"
**Output:** ajusta para 44 px com 8 px de espaço, usa os tokens do tema, confere em 390 px.

**Input:** "o gráfico de lucro tá poluído"
**Output:** tira grade e decoração, limita séries, põe unidade e rótulo direto, `aria-label`.

**Input:** "cria uma tabela nova no banco"
**Output:** fora do escopo. Redireciona para `rubinot-seguranca`.

## Fora do Escopo

- Cores e fontes (use `rubinot-design`).
- Segurança e SQL (use `rubinot-seguranca`).
- Regras de cálculo (use `rubinot-dominio`).

## Skills Relacionadas

- **rubinot-design**, **rubinot-engenharia**, **rubinot-fluxo**.

## Referências

| Arquivo | Conteúdo | Quando carregar |
|---|---|---|
| [metas-e-fontes.md](references/metas-e-fontes.md) | Metas numéricas, técnicas por sintoma e fontes | Ao diagnosticar lentidão ou revisar acessibilidade |
