---
name: rubinot-design
description: "Aplica o visual do RubinOT Hunt Tracker (azul e dourado em tema escuro, Cinzel, cards, botões, modo Grupo roxo, mobile). Use quando: 'mudar cor', 'trocar fonte', 'nova tela', 'novo botão', 'responsivo no celular'. Sempre antes de criar ou editar CSS do app. Estética RPG: rubinot-estetica-rpg."
allowed-tools: "Read, Write, Edit, Glob, Grep, Bash, PowerShell"
metadata:
  version: 1.0.0
---

> [!warning] Projeto descontinuado em 16/12/2026. O site público mostra só um aviso; antes de mexer, leia `docs/ia/README.md` (história, decisões, como religar e pendências).

# Rubinot Design — o visual do app

Garante que toda tela, botão ou cor nova pareça parte do mesmo app: tema escuro com azul e dourado, títulos medievais em Cinzel, números em Space Grotesk. Nada de cor ou fonte inventada no meio do componente.

## Antes de Começar

1. Leia `src/styles.css` do app (raiz deste repositório). Os tokens de verdade moram lá e podem ter mudado desde a última versão desta skill.
2. Leia [tokens.md](references/tokens.md) pra tabela de cores, fontes e utilitários.
3. Ache um componente parecido com o que vai criar (`Grep` em `src/components/` e `src/routes/`). Copie o padrão dele, e não invente outro.

## Regras

1. **Só token, nunca cor solta.** Use classes do tema (`bg-card`, `text-muted-foreground`, `text-rubi-gold`, `border-border`). Proibido hex, `rgb()` e cores padrão do Tailwind como `bg-blue-500`. Por quê: o modo Grupo troca o azul por violeta mudando só as variáveis; cor fixa quebra isso.
2. **Fontes por papel.** `font-brand` (Cinzel) em título de página (`h1`) e título de seção do menu. `font-display` (Space Grotesk) em números e título de card. O resto é Inter (`font-body`, padrão). Não importe fonte nova.
3. **Cores por significado.** Azul = destaque e ação principal. Dourado = prêmio, lucro, boss. Verde (`rubi-success`) = ganho. Vermelho (`rubi-danger`) = perda, morte, erro. Cinza (`muted`) = secundário.
4. **Cards:** use o utilitário `card-surface` ou o `Card` de `ui/`. Números de resumo usam `StatCard` com `accent`.
5. **Ícones:** `lucide-react` pra interface. Itens, criaturas e armas do jogo usam `GameIcon` (sprite da TibiaWiki, com fallback).
6. **Modo Grupo:** `html[data-play-mode="party"]` já troca azul por violeta. Se criar cor de destaque nova, derive de `--rubi-blue` pra acompanhar.
7. **Controles nativos** (`select`, calendário) já são escuros por `color-scheme: dark`. Não force fundo claro.
8. **Mobile primeiro.** Abaixo de 1024px o menu vira barra inferior. Teste em 390px de largura: nada transborda na horizontal, alvos de toque com 44px (mínimo absoluto 24px, ver `rubinot-qualidade-web`), diálogos rolam por dentro.
9. **Acessibilidade mínima:** contraste do texto secundário já foi ajustado (`muted-foreground` 0.76). Não escureça. Botão só com ícone leva `aria-label` e `title`.
10. **Texto da interface em português do Brasil.** Nunca e-mail de usuário na tela.

## Passos

1. Defina o que muda (cor, fonte, componente novo, tela nova) e a qual token cada coisa corresponde, usando `tokens.md`.
2. Se for cor ou fonte global: altere só em `src/styles.css`, nos tokens. O resto do app acompanha. Antes de mexer, rode `Grep` pelo token em `src/` pra saber o que muda junto.
3. Se for componente novo: crie em `src/components/` (ou em subpasta temática), props tipadas, variantes por `Record`.
4. Se for tela nova: crie a rota em `src/routes/` (autenticada em `_authenticated/`), use `SiteShell` nas públicas, e registre no menu **só** em `src/lib/nav-items.ts`.
5. Suba o app (`npm run dev`, porta 8080) e olhe em desktop e em 390px. Capture imagem se o navegador estiver disponível.
6. Siga o resto pelo fluxo `rubinot-fluxo` (testes, WHATS_NEW, PR).

## Checklist de Qualidade

- [ ] Nenhuma cor hex/rgb ou `bg-<cor>-500` no diff? (`Grep` por `#[0-9a-fA-F]{3,6}` e `-500` nos arquivos tocados)
- [ ] Título de página usa `font-brand` e números usam `font-display`?
- [ ] Mudou algo em Modo Grupo e conferi o visual violeta?
- [ ] Vi a tela em 390px sem rolagem horizontal?
- [ ] Botão só com ícone tem `aria-label`?
- [ ] Página nova entrou só em `nav-items.ts`?

## Formato de Saída

```
Visual: <o que o jogador vai ver>
Tokens usados: <lista>
Conferido em: desktop ✅ · 390px ✅ · Modo Grupo ✅/n.a.
```

## Exemplos Concretos

**Input:** "quero o botão de salvar mais chamativo"
**Output:** usa `bg-rubi-gold text-primary-foreground` com hover derivado, sem hex, confere em desktop e celular, segue o fluxo de PR.

**Input:** "troca a fonte dos títulos pra algo mais moderno"
**Output:** avisa que `font-brand` é a fonte do site oficial do RubinOT, altera só `--font-brand` em `styles.css` e no link de fontes em `__root.tsx`, mostra antes e depois.

**Input:** "cria a tela de metas"
**Output:** rota em `_authenticated/`, entrada só em `nav-items.ts`, `StatCard` para números, `EmptyState` para lista vazia.

**Input:** "calcula o lucro por hora das sessões de grupo"
**Output:** fora do escopo do visual. Redireciona para `rubinot-dominio`.

## Fora do Escopo

- Regras de cálculo, parser e banco (use `rubinot-dominio`).
- Git, testes e PR (use `rubinot-fluxo`).
- Logo, thumbnail e arte de YouTube (conteúdo do canal, não do app).

## Skills Relacionadas

- **rubinot-estetica-rpg**: decide o que melhorar na estética e fluidez, com referências oficiais de Tibia/RubinOT. Esta skill executa com os tokens.
- **frontend-design**: processo anti-genérico para tela nova. Os tokens desta skill vencem quando divergirem.
- **rubinot-fluxo**: leva a mudança até o PR.
- **rubinot-dominio**: o que os números e telas significam.

## Referências

| Arquivo | Conteúdo | Quando carregar |
|---|---|---|
| [tokens.md](references/tokens.md) | Cores, fontes, raios, sombras, utilitários e componentes-base | Sempre que mexer em visual |
