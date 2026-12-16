# Modelo de issue (inglês, etiqueta `ideia`)

```
## Problem
<o que atrapalha o jogador hoje, com exemplo concreto>

## Wanted
<comportamento esperado, em bullets>

## Notes / Where
<arquivos prováveis (src/lib/..., src/components/...), dependências ("after #14"), cuidados>
```

Título: "NEW QoL in <Tela>: <ideia>" para QoL; "<Tela>: <erro>" para bug (`--label bug` também).

Issues de referência no repo `lbfpalmieri/hunt-tracker-rubinot`:
- #13 colar do analyser some ao trocar de aba (QoL)
- #14 novo design system (importante, vem antes de #15 e #16)
- #15 tutorial passo a passo nas páginas
- #16 juntar páginas com abas (rendimento; calculadoras)
- #17 conselho da Linked Task com set de fim de jogo pra criatura iniciante (bug)

Comando: `gh issue create --label ideia --title "..." --body "..."`
