# Início

Painel de estudos — Ciência da Computação, PUC Minas.

## Matérias do 7º período

- [[Compiladores]]

> Crie uma nota por matéria dentro de `Matérias/` usando o template
> [[Matéria]]. Depois é só linkar aqui.

## Em aberto

```dataview
TABLE matéria AS "Matéria", prazo AS "Prazo", status AS "Status"
FROM "Trabalhos"
WHERE status != "entregue"
SORT prazo ASC
```

## Próximas provas

```dataview
TABLE matéria AS "Matéria", data AS "Data"
FROM "Provas"
WHERE data >= date(today)
SORT data ASC
```

---

## Como este vault funciona

Quatro tipos de nota, cada um com um template:

| Pasta | O que vai nela | Template |
|---|---|---|
| `Matérias/` | uma nota-hub por disciplina: professor, horário, como é avaliado | [[Matéria]] |
| `Aulas/` | uma nota por aula assistida | [[Aula]] |
| `Trabalhos/` | um por TP, com prazo e status | [[Trabalho]] |
| `Provas/` | uma por prova, com o conteúdo e o plano de revisão | [[Prova]] |

A ideia é não organizar por pasta e sim por **link**: toda nota de aula,
trabalho e prova aponta pra nota da matéria com `[[Compiladores]]`. Aí a nota
da matéria mostra tudo que se liga a ela no painel de backlinks (canto
inferior direito), sem você precisar mover arquivo nenhum.

### Setup inicial no Obsidian

1. Instala o Obsidian: <https://obsidian.md/download>
2. **Open folder as vault** → aponta pra esta pasta
3. Configurações → *Templates* (plugin interno) → ativa e define a pasta de
   templates como `Templates`
4. Configurações → *Daily notes* → opcional, se quiser diário de estudo
5. Para os painéis acima funcionarem, instala o plugin da comunidade
   **Dataview** (Configurações → Community plugins → Browse → Dataview).
   Sem ele, os blocos aparecem como texto — o resto do vault funciona igual.

Atalho útil: `Ctrl+P` → "Insert template".
