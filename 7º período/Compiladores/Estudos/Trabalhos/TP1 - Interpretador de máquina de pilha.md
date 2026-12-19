---
tipo: trabalho
matéria: Compiladores
prazo: 2026-08-17
peso: 4 pontos extras
status: fazendo
tags:
  - trabalho
---

# TP1 — Interpretador de máquina de pilha

**Matéria:** [[Compiladores]]
**Prazo:** 17/08/2026
**Peso:** 4 pontos (extra)
**Individual** — do PA2 em diante pode ser em grupo

## O que o enunciado pede

Escrever, **em Cool**, um interpretador para uma linguagem de máquina de pilha.
Comandos, um por linha, com prompt `>`:

| Comando | Significado |
|---|---|
| `int` | empilha o inteiro |
| `+` | empilha o símbolo `+` |
| `s` | empilha o símbolo `s` |
| `e` | avalia o topo da pilha |
| `d` | exibe a pilha, do topo para a base, um por linha |
| `x` | encerra |

Semântica do `e`:
- `+` no topo → desempilha o `+`, soma os dois inteiros seguintes, empilha o resultado
- `s` no topo → desempilha o `s`, troca os dois seguintes de lugar
- inteiro no topo, ou pilha vazia → nada muda

Sem verificação de erro. Sair sem chamar `abort()`. Referência de tamanho: ~200 linhas.

## O que precisa ser entregue

- [ ] `stack.cl` compilando e rodando
- [ ] as 3 perguntas do fim do `README` respondidas
- [ ] subir `PA1.u` no SGA

## Ambiente

Ver a receita completa em [[Compiladores]]. Resumo do que travou:

- WSL desativado nesta máquina → usei GitHub Codespace
- O material tem que ir para `/var/tmp/cool`, senão o SPIM não funciona
- `uudecode` vem do pacote `sharutils`

## Desenho da solução

Orientada a objetos, como o enunciado recomenda:

- `StackCommand` — classe raiz, declara as operações genéricas
- `IntCommand`, `PlusCommand`, `SwapCommand` — uma subclasse por tipo de item
- `StackNode` + `Stack` — lista encadeada; `void` marca o fim
- `Main` — laço de leitura e despacho

**A sacada:** o comando `e` não precisa de cadeia de `if`. Pergunta-se ao
elemento do topo (`stack.peek().eval(stack)`) e o despacho dinâmico resolve.
O caso "inteiro no topo → nada muda" sai de graça como comportamento padrão
da raiz.

Pegadinhas de Cool que apareceram:
- **herança simples** — `Stack` teve que herdar `IO` só para poder imprimir
- **sem lista na biblioteca padrão** — lista encadeada na mão
- **sem genéricos** — `value()` teve que ser declarado já na classe base
- `A2I` (de `atoi.cl`) converte string ↔ inteiro; como não dá para herdar de
  duas classes, guardar um `A2I` como atributo

## Como testei

`make test` compila com `coolc stack.cl atoi.cl` e roda no `spim` usando
`stack.test` como entrada. Comparei a saída com o gabarito impresso no PDF
usando `diff` — bateu byte a byte. O exemplo interativo (`1 + 2 s d e e d x`)
também reproduziu o esperado.

## Pendências

- [ ] **Reescrever sozinho** (quinta 20/08 e sexta 21/08). O ambiente já está
      de pé, que era a parte difícil — falta a parte que ensina.
      Referência para comparar **depois** de escrever a minha:
      `C:\Users\kserf\Documentos\Compiladores-referencia\stack.cl`
