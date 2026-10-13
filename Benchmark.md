# O benchmark

Doze projetos Python com **96 defeitos de qualidade plantados**, gabarito conhecido e
suíte de testes que passa 100 % no estado inicial.

O benchmark é a fundação da validade do estudo: se o gabarito não for confiável, nenhum
número acima dele é.

---

## O que é cada projeto

```
PNN_nome/
├── src/                 código Python com os defeitos plantados
├── tests/               suíte pytest — passa 100 % no estado inicial
├── _original/           instantâneo para restauração entre execuções
├── gabarito.json        lista canônica dos defeitos
└── README.md            descrição do mini-domínio
```

**A invariante crítica:** `pytest` passa 100 % antes da refatoração. Os defeitos
plantados são problemas de **qualidade**, não bugs funcionais — o código funciona, está
apenas malfeito.

É isso que habilita a suíte de testes a servir de **oráculo de regressão**: se uma
refatoração quebra um teste, a quebra é real, não herdada.

---

## Distribuição dos defeitos

| Categoria | Regras | Descrição | Defeitos |
|---|---|---|---:|
| C1 | F401 | *import* não utilizado | 16 |
| C2 | F841 | variável local não utilizada | 13 |
| C3 | C901 · PLR0915 | função longa demais | 5 |
| C4 | radon CC | complexidade ciclomática alta | 6 |
| C5 | N802 · N806 | nomes fora da PEP 8 | 24 |
| C6 | duplicação | blocos duplicados | 19 |
| C7 | PLR2004 | números mágicos | 13 |
| | | **Total** | **96** |

**32 dos 96 defeitos são interdependentes** — corrigir um afeta outro. Extrair uma
função longa pode criar variáveis não usadas; renomear algo presente em código
duplicado exige propagar a mudança; remover um *import* aparentemente ocioso pode
quebrar o bloco duplicado que o usa.

São esses casos que separam uma topologia sem retorno de uma com recuperação. É onde a
variável independente morde.

---

## Dificuldade

| Faixa | Projetos | Defeitos por projeto |
|---|---|---:|
| Fácil | P01 – P04 | 3 – 5 |
| Médio | P05 – P08 | 8 |
| Difícil | P09 – P12 | 11 – 13 |

O recorte por dificuldade não era um fator do desenho, mas tornou-se a lente que
mostrou o mecanismo do achado central — ver
[Resultados](Resultados#por-que--o-custo-de-oportunidade).

---

## Os seis critérios de aceitação

`python benchmark/validar.py` — esperado **12/12 aprovados**.

| | Critério |
|---|---|
| **(a)** | `pytest` passa 100 % no estado inicial |
| **(b)** | todo defeito do gabarito é detectado por ruff/radon |
| **(c)** | nenhum defeito **fora** do gabarito é detectável |
| **(d)** | existe `README.md` descrevendo o mini-domínio |
| **(e)** | existe mecanismo de restauração (`_original/`) |
| **(f)** | **todo defeito de nomenclatura é corrigível** |

### Por que (f) existe

Os critérios (a)–(e) olham apenas o estado **inicial**. Todos passavam enquanto o
benchmark continha defeitos que **nenhum agente poderia corrigir**.

Um defeito de nomenclatura plantado sobre um identificador que a suíte de testes
importa é insolúvel por construção: o agente só pode escrever em `<projeto>/src`, e
renomear o identificador quebraria o teste que o importa. Nos dez projetos afetados, a
categoria inteira saía da comparação sem que nada sinalizasse.

O critério (f) falha a **validação do benchmark**, não a execução. O erro passa a ser
detectado antes de qualquer coleta.

A correção preservou os números de linha do gabarito: foram reescritos os **arquivos de
teste**, não o código-fonte.

→ [ADR-025](Decisoes-de-projeto) · [Artefato 2](Artefatos-de-medicao#2-defeitos-insolúveis-por-construção)

---

## Detector compartilhado

O detector do agente (`src/agents/detector.py`) e o validador do benchmark
(`benchmark/deteccao.py`) enxergam **exatamente o mesmo conjunto de regras**, fixado em
`benchmark/config_regras.toml`.

Se divergissem, o gabarito não bateria com o que o time de agentes vê — e a taxa de
resolução mediria o desacordo entre duas ferramentas, não o trabalho dos agentes.
