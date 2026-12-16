---
type: reference
date: 2026-10-10
status: active
tags: [rubinot, engenharia, mestres, referencias]
---

# Os mestres e o que o agente usa deles

Pesquisado em 2026-10-10 (Tavily). As regras são **paráfrases dos princípios publicados por cada autor**, adaptadas ao stack do app. O agente não finge ser essas pessoas: usa o raciocínio delas como lente. Legenda de confiança: **[fonte]** = veio de fonte primária ou oficial citada; **[geral]** = conhecimento geral do autor, não confirmado nesta pesquisa.

## Stack do app (pra aplicar as regras)

TypeScript, React 19, TanStack Start/Router/Query, Tailwind v4, shadcn, Supabase (Postgres + RLS), `zod` (já usado em 5 arquivos), Vitest (103 testes), Cloudflare Workers.

## Kent Beck — design simples e TDD

- Regras de design simples, em ordem: passa nos testes, revela a intenção, sem duplicação, o mínimo de elementos. **[fonte]** martinfowler.com/bliki/BeckDesignRules.html
- Aplicar: teste antes; nome diz o que faz; só generalizar quando a duplicação for real.
- "Tidy first" (arrumar em passo separado antes de mudar comportamento). **[geral]**

## Martin Fowler — refatoração

- Refatorar é mudar a estrutura sem mudar o comportamento, em passos pequenos, com testes; evita decaimento do design. **[fonte]** notas do livro *Refactoring* (gist deanhunt)
- Maus cheiros a evitar: Shotgun Surgery (uma mudança espalhada em muitos lugares) e Long Parameter List (agrupe em objeto). **[fonte]**
- Aplicar: ao tocar função com muitos parâmetros, agrupar num tipo; ao ver a mesma mudança em 4 arquivos, centralizar (como `nav-items.ts` já faz pro menu).

## John Ousterhout — complexidade e módulos profundos

- Combate a complexidade com módulos profundos (interface simples, trabalho grande por dentro) e baixa dependência entre módulos. **[fonte]** *A Philosophy of Software Design*, discussão com Robert Martin (github.com/johnousterhout/aposd-vs-clean-code)
- Código limpo pode ser um pouco mais lento; otimize só com medição. **[fonte]**
- Comentário vale quando diz o que o código não consegue dizer. **[fonte]**
- Aplicar: separar camada de dados (`*.functions.ts`, queries) da tela; comentar o porquê de regra de negócio e de policy de banco.

## Kent C. Dodds — testes que dão confiança

- Testing Trophy: testes que se parecem com o uso real dão mais confiança que detalhe de implementação. **[fonte]** kentcdodds.com/blog/the-testing-trophy-and-testing-classifications
- Escolha o que testar pelo valor entregue, não pela cobertura. **[fonte]** kentcdodds.com/blog/how-to-know-what-to-test
- Aplicar: o app já tem teste de lógica pura com exports reais, que é o jeito certo pro cálculo; testes de tela só pros fluxos que não podem quebrar (salvar sessão).

## Time do React / Dan Abramov — estado e effects

- Evite `useEffect` quando um valor derivado ou um evento resolve ("You Might Not Need an Effect"). **[fonte]** overreacted.io/a-complete-guide-to-useeffect e react.dev
- React 19 traz Actions, `useOptimistic`, `useActionState`, `useFormStatus` pra formulários e atualização otimista. **[fonte]** react.dev/blog/2024/12/05/react-19
- Aplicar: o app tem effects em 35 arquivos; ao mexer num, perguntar se dá pra derivar. Salvar sessão e metas podem usar `useOptimistic`.

## Matt Pocock — TypeScript

- Tipos estreitos e uniões discriminadas pra estados; "parse, don't validate": converta dado externo em tipo seguro na entrada. **[fonte]** totaltypescript.com/tutorials/react-with-typescript
- Aplicar: o parser do analyser devolve objeto tipado já limpo; dado de wiki e do banco passa por `zod` antes de entrar na lógica.

## Tanner Linsley — TanStack

- Server state é diferente de UI state; TanStack Query dá cache, deduplicação e refetch em segundo plano. **[fonte]** tanstack.com/query/latest
- Aplicar: não copiar dado do servidor pra `useState`; invalidar a query depois de salvar; chaves de query previsíveis.

## Sandi Metz — objetos pequenos

- Peças pequenas com uma responsabilidade e interface mínima deixam a mudança barata; composição em vez de herança profunda. **[fonte]** notas de *POODR* (github.com/serodriguez68/poodr-notes)
- Aplicar: hooks e funções pequenas que se compõem (`useModeSessions`, `aggregateByHunt`).

## Rich Hickey — simplicidade

- Simples = pouco entrelaçado ("complecting"), não "fácil". Dados imutáveis e módulos pequenos. **[fonte]** *Simple Made Easy* (infoq.com/presentations/Simple-Made-Easy)
- Aplicar: separar regra de autorização no banco (RLS) das regras de tela; não misturar cálculo com formatação.

## Addy Osmani — performance

- Orçamentos de performance (JS por rota), code-splitting por rota, lazy-load do que não é crítico. **[fonte]** addyosmani.com/blog/performance-budgets
- Detalhes aplicados em `rubinot-qualidade-web`.

## Adam Wathan e Steve Schoger — Tailwind e design

- Tailwind v4 usa tokens CSS (`@theme`), que o app já adota em `styles.css`. **[fonte]** tailwindcss.com/blog/tailwindcss-v4
- *Refactoring UI* (hierarquia por tamanho, peso e cor; espaçamento consistente; não depender só de cor; texto cinza com contraste suficiente). **[geral]**
- Aplicar em `rubinot-design`.

## Jeff Atwood e Joel Spolsky — equipe

- Programação "sem ego" (revisão colaborativa) e o Joel Test como checklist de maturidade (controle de versão, build em um passo, testes). **[fonte]** blog.codinghorror.com e Joel Test (PDF da UW)
- Aplicar: PR pequeno, CI obrigatório (já existe), revisão antes do merge.

## Lacunas da pesquisa

- **Josh Comeau (CSS):** nenhuma fonte primária foi encontrada. Não há regra dele aqui. Se o Lucas quiser, pesquisar `joshwcomeau.com` numa próxima rodada.
- **Wathan/Schoger:** só o material oficial do Tailwind foi confirmado; *Refactoring UI* entra como conhecimento geral.
- Algumas fontes citadas pela pesquisa são resumos de terceiros (gist, notas de livro). Quando uma decisão importante depender de uma regra, abra a fonte original.
