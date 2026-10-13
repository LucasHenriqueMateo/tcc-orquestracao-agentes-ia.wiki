# Padrões de Orquestração de Agentes de IA na Refatoração Automatizada de Código

Artefato experimental de um Trabalho de Conclusão de Curso — Especialização em Gerência
de Projetos de Software na Era de Dados de Sensores e IA, **UFJF / PPG-CC**.

> **Pergunta de pesquisa**
> Como diferentes padrões de orquestração de agentes de IA afetam a eficácia e a
> robustez de um time de agentes que executa refatoração automatizada de código?

---

## O resultado em um parágrafo

A topologia de orquestração **não determina a eficácia** da refatoração automatizada.
Determina, de forma grande e previsível, o **custo**. E afeta a robustez apenas quando
o agente individual é limitado — caso em que, contrariando a expectativa, **o pipeline
sem mecanismo de recuperação é o mais robusto**. O que articula os três achados é que
*recuperar de uma falha pressupõe que a nova tentativa possa ser melhor que a anterior*;
quando essa pressuposição não se sustenta, a recuperação compete com o progresso pelo
mesmo orçamento finito.

---

## Por onde começar

| Se você quer… | Vá para |
|---|---|
| Entender o experimento em cinco minutos | [O experimento](O-experimento) |
| Ver os resultados e o que eles significam | [Resultados](Resultados) |
| Reproduzir a análise na sua máquina | [Reprodução](Reproducao) |
| Entender por que o código é como é | [Decisões de projeto](Decisoes-de-projeto) |
| Aprender com os erros deste estudo | [Artefatos de medição](Artefatos-de-medicao) ← *a parte mais transferível* |

---

## Números do artefato

| | |
|---|---|
| Execuções da rodada definitiva | 72 (2 modelos × 3 padrões × 12 projetos) |
| Execuções do estudo piloto | 108, preservadas e publicadas |
| Projetos do benchmark | 12, com 96 defeitos plantados em 7 categorias |
| Decisões registradas | 35 ADRs, *append-only* |
| Testes automatizados | 71 |
| Reprodutibilidade | análise determinística, verificada por execuções sucessivas |

---

## Licença e citação

Código sob licença MIT. Para citar o artefato, use o `CITATION.cff` na raiz do
repositório.
