---
name: rubinot-engenharia
description: "Boas práticas de código no app RubinOT: design simples, refatoração segura, testes, TypeScript estreito. Use quando: 'melhorar o código', 'refatorar', 'ficou bagunçado', 'adicionar teste', 'tipar', 'arrumar bug difícil'. Sempre antes de criar hook, mexer em estado ou escrever teste no app."
allowed-tools: "Read, Write, Edit, Glob, Grep, Bash, PowerShell"
metadata:
  version: 1.0.1
---

> [!warning] Projeto descontinuado em 16/12/2026. O site público mostra só um aviso; antes de mexer, leia `docs/ia/README.md` (história, decisões, como religar e pendências).

# Rubinot Engenharia — o conselho dos mestres

Dá ao agente `rubinot` o olhar de programadores de referência. Não é imitar ninguém: é usar a regra certa na hora certa. Cada regra abaixo vem de fonte publicada, listada em [mestres.md](references/mestres.md).

## Antes de Começar

1. Leia `AGENTS.md` do app. As regras do projeto vencem qualquer princípio geral.
2. Identifique o tipo de tarefa na tabela abaixo e carregue só as regras dela.
3. Veja como o app já resolve algo parecido (`Grep` em `src/`). Siga o padrão existente antes de trazer um novo.

## Qual mestre consultar

| Situação | Lente | Regra de bolso |
|---|---|---|
| Bug ou feature de cálculo | Beck, Dodds | Escreva o teste que falha primeiro. Teste o comportamento, não a implementação |
| Código repetido ou confuso | Beck, Fowler | Passa nos testes → revela a intenção → sem duplicação → o mínimo de peças. Refatore em passo pequeno, com teste verde |
| Função enorme ou arquivo que mistura coisas | Ousterhout, Metz | Módulo "profundo": interface pequena, muito trabalho por dentro. Uma responsabilidade por peça |
| Dado que vem de fora (analyser colado, banco, wiki) | Pocock | Converta em tipo seguro na entrada (zod) e use união discriminada para estados. Evite `any` |
| Dados do servidor na tela | Linsley | Server state no TanStack Query, com chave previsível. Estado de UI fica no componente |
| `useEffect` | Time do React (react.dev) | Se dá pra calcular durante a renderização, não use effect. Effect é só pra sincronizar com o mundo de fora |
| Formulário e salvar | React 19 | Estado de "salvando" e atualização otimista com as primitivas do React 19 quando couber |
| Dúvida entre "fácil" e "simples" | Hickey | Prefira o que tem menos coisas entrelaçadas, mesmo que dê mais trabalho agora |
| Otimizar | Ousterhout, Osmani | Meça antes. Sem número ruim, não otimiza |

## Regras

1. **Teste primeiro nas contas.** Mexeu em `src/lib/` (parser, "/h", party, prey): teste novo com fixture real, que falha antes e passa depois.
2. **Teste comportamento.** Nome do teste diz o que o jogador percebe ("desconta a XP da Bounty, sem ficar negativo"), não o nome da função interna. Pure logic fica em `src/lib/__tests__`; fluxos críticos entram só se o custo for baixo.
3. **Refatorar e mudar comportamento não andam juntos.** Faça a arrumação num commit (ou PR) separado, com os testes verdes antes e depois. É o "tidy first" do Beck.
4. **Sem abstração prematura.** Só extraia função ou hook quando a duplicação aparecer de fato (3ª vez). Antes disso, copiar é mais barato que errar a abstração.
5. **Módulo profundo.** Uma função com nome claro que esconde a complexidade é melhor que 5 funções pequenas que obrigam quem chama a entender a ordem. Evite parâmetros em fila: agrupe em objeto tipado.
6. **Tipos estreitos.** Estados como `{ status: "ok", data } | { status: "erro", message }`, não `data?: X; erro?: Y`. Dado externo passa por `zod` (já usado no app) antes de entrar na lógica.
7. **Effect é exceção.** O app tem `useEffect` em 35 arquivos; não adicione mais um sem checar se um valor derivado, um evento de clique ou o TanStack Query resolve. Dependências do effect completas e limpeza quando assinar algo.
8. **Server state ≠ UI state.** Dado do Supabase vai por TanStack Query (`useQuery`/`useMutation`) ou `createServerFn`. Não copie pra `useState` pra "controlar". Invalide a query depois de salvar.
9. **Comente o porquê.** Regra de negócio e decisão não óbvia ganham comentário em português ao lado do código. O que o código já diz, não comente.
10. **Medir antes de otimizar.** Sem sintoma real (lista travando, tela lenta no celular), não complique o código. Veja `rubinot-qualidade-web` pra metas.

## Passos pra uma mudança de código

1. Descreva em uma frase o comportamento novo ou corrigido.
2. Escreva ou ajuste o teste (regra 1). Rode e veja falhar.
3. Implemente o mínimo que passa.
4. Rode `npm test` e `npm run typecheck`.
5. Se a leitura ficou ruim, refatore em passo separado com os testes verdes (regra 3).
6. Releia o diff como revisor: nome claro? duplicação? efeito desnecessário? tipo frouxo?
7. Siga o fluxo `rubinot-fluxo`.

## Checklist de Qualidade

- [ ] Existe teste que falha sem a mudança e passa com ela?
- [ ] O diff mistura refatoração com mudança de comportamento? (se sim, separe)
- [ ] Algum `any`, `as` ou `!` novo sem justificativa em comentário?
- [ ] Entrou `useEffect` novo? Dá pra trocar por valor derivado ou evento?
- [ ] Dado do servidor foi copiado pra `useState`?
- [ ] Criei abstração com menos de 3 usos reais?

## Formato de Saída

```
Princípio aplicado: <mestre e regra, em 1 linha>
O que mudou: <resultado pro jogador>
Prova: teste <nome> falhava antes e passa agora; typecheck ok
Arrumação separada: <sim, no commit X | não precisou>
```

## Exemplos Concretos

**Input:** "o código do parser tá uma bagunça, organiza"
**Output:** confirma testes verdes, refatora em passos pequenos sem mudar comportamento, commit separado "Arrumar parser" e prova que os 103 testes seguem verdes.

**Input:** "essa tela carrega os dados e depois copia pra um estado, tá dando bug de desatualizado"
**Output:** troca a cópia em `useState` pelo dado do TanStack Query, invalida a query após salvar, testa o caso.

**Input:** "adiciona teste pra Wheel of Destiny"
**Output:** escreve testes de comportamento em `src/lib/__tests__` com casos reais (fatia só libera com vizinha cheia), nomes em português.

**Input:** "deixa a tela de metas mais bonita"
**Output:** fora do escopo. Redireciona para `rubinot-design`.

## Fora do Escopo

- Visual, cores e fontes (use `rubinot-design`).
- Segurança e banco (use `rubinot-seguranca`).
- Performance e acessibilidade (use `rubinot-qualidade-web`).
- Branch, PR e deploy (use `rubinot-fluxo`).
- Regras de negócio do jogo (use `rubinot-dominio`).

## Skills Relacionadas

- **rubinot-fluxo**, **rubinot-dominio**, **rubinot-design**, **rubinot-seguranca**, **rubinot-qualidade-web**.

## Referências

| Arquivo | Conteúdo | Quando carregar |
|---|---|---|
| [mestres.md](references/mestres.md) | Cada programador: regras, fonte, como aplicar no app, lacunas da pesquisa | Quando precisar justificar uma decisão ou escolher entre duas abordagens |
