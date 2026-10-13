# O experimento

## A pergunta

> Como diferentes padrões de orquestração de agentes de IA afetam a eficácia e a
> robustez de um time de agentes que executa refatoração automatizada de código?

Um time de quatro agentes — **detector**, **planejador**, **refatorador** e
**verificador** — corrige defeitos de qualidade em projetos Python. Os quatro agentes,
seus prompts, o modelo, a temperatura, as ferramentas, o benchmark e o critério de
parada são **idênticos** nas três condições.

Só a topologia de coordenação muda. Essa é a invariante do estudo, e é dela que depende
toda a validade interna: qualquer diferença observada só pode ser atribuída à topologia
se nada mais tiver variado junto.

---

## As três topologias

| | **P1 — Pipeline Sequencial** | **P2 — Orquestrador Central** | **P3 — Agentes Reativos** |
|---|---|---|---|
| **Coordenação** | cadeia fixa, sem retorno | um coordenador decide a cada passo | emerge de condições locais |
| **Recuperação de falha** | nenhuma (*baseline*) | replanejamento global | recuperação local |
| **Aresta que a define** | — | coordenador → planejador | verificador → refatorador |

A última linha não é descritiva: é o que o **teste de manipulação** verifica em cada
execução. Ver [Resultados § A verificação que vem antes](Resultados#a-verificação-que-vem-antes-de-tudo).

---

## O desenho

```
2 modelos × 3 padrões × 12 projetos × 1 réplica = 72 execuções
```

**O projeto é o bloco, não um fator de interesse.** Cada um dos doze projetos é
submetido às três topologias, o que torna as comparações pareadas: cada topologia é
confrontada com as outras duas *no mesmo projeto*, e a variabilidade entre projetos —
que é enorme e não interessa à pergunta — sai da conta.

**A capacidade do modelo é o segundo fator.** `openai/gpt-oss-120b` e
`openai/gpt-oss-20b`, mesma família, portes diferentes. A comparação entre topologias
ocorre sempre sob modelo constante; o segundo nível serve para perguntar se as
conclusões sobre coordenação sobrevivem a uma mudança na competência do agente
individual. Elas não sobrevivem — e é esse o achado central.

**Por que K = 1 réplica.** A temperatura é nula e o piloto mostrou taxa de resolução
idêntica entre réplicas, com coeficiente de variação do consumo de token abaixo de 2 %.
O orçamento de cota foi realocado da repetição, que não gerava informação, para o
segundo nível de capacidade, que gera. Ver
[ADR-030](Decisoes-de-projeto#adr-030--capacidade-do-modelo-vira-fator).

---

## A estatística

| | |
|---|---|
| **Teste principal** | Friedman pareado sobre os 12 projetos, **dentro de cada modelo** |
| ***Post-hoc*** | Wilcoxon pareado com correção de Holm |
| **Tamanho de efeito** | W de Kendall (omnibus) e *rank-biserial* pareado (par a par) |
| **Endpoints primários** | M2, M4n, M9b — declarados **a priori** |

Os demais onze indicadores são exploratórios: sugerem hipótese, não a confirmam. A
distinção foi fixada antes da coleta da rodada definitiva, e está registrada em
[`docs/METRICAS.md`](https://github.com/LucasHenriqueMateo/tcc-orquestracao-agentes-ia/blob/HEAD/docs/METRICAS.md).

O teste pareado substituiu um Kruskal-Wallis sobre execuções individuais, que o estudo
piloto havia usado. Esse teste tratava como independentes observações que compartilham
o projeto — pseudo-replicação. A comparação entre as duas leituras, sobre exatamente os
mesmos registros, está em
[`experiments/COMPARACAO_RODADA1.md`](https://github.com/LucasHenriqueMateo/tcc-orquestracao-agentes-ia/blob/HEAD/experiments/COMPARACAO_RODADA1.md).

---

## As duas rodadas

A coleta ocorreu em duas rodadas, e a primeira **não é descartada**: figura no trabalho
como **estudo piloto instrumentado**.

Sua função era validar o instrumento de medição, e ela a cumpriu — ao revelar que o
instrumento não media o que se propunha. Quatro dos cinco
[artefatos de medição](Artefatos-de-medicao) catalogados produziram, no piloto,
resultados estatisticamente significativos e narrativamente coerentes **antes** de
serem identificados por auditoria dos registros brutos.

As 108 execuções do piloto estão preservadas em `experiments/runs_rodada1/`.
