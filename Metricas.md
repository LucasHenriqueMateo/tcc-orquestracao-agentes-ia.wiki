# Métricas

Treze indicadores, organizados por GQM. **Três são endpoints primários**, declarados
antes da coleta da rodada definitiva; os demais são exploratórios e assim rotulados na
coluna `papel` de `testes_estatisticos.csv`.

A lista canônica vive em `METRICAS_PRIMARIAS`, em `experiments/analise.py`, e um teste
automatizado falha se ela divergir da documentação.

> Sem essa declaração prévia, testar treze métricas e reportar as que deram
> significativas é garimpo de *p*-valor. O estudo piloto testava dez sem correção entre
> elas.

---

## Notação

Para uma execução — 1 padrão × 1 projeto × 1 *seed*:

| | |
|---|---|
| `V_plant` | violações plantadas (do gabarito) |
| `V_resolv` | violações marcadas resolvidas ao final |
| `V_tent` | violações efetivamente **tentadas** (`tentativas > 0`) |
| `T` · `I` · `H` | tokens · iterações até parada · *handoffs* |
| `H_s` / `H_s_ok` | *handoffs* em arestas **substantivas**, total e bem-sucedidos |
| `V_revisit` | violações tocadas mais de uma vez |

---

## Os três endpoints primários

### M2 — Eficácia entregue ⭐

```
M2 = V_resolv / V_plant   se o estado final está verde
   = 0                    caso contrário
```

O condicionamento é o critério de valor entregue: **se o projeto não compila ao final,
nada ali é utilizável**. Uma taxa de resolução alta sobre um projeto quebrado não é
eficácia.

*A definição do piloto descontava o veredicto vermelho final das resolvidas. Como esse
veredicto valia exatamente 1 em 100 % das execuções vermelhas, aquilo era uma penalidade
fixa de `1/V_plant` — sem significado.*

### M4n — Falha por trabalho tentado ⭐

```
M4n = [estado final vermelho ? 1 : 0] / max(1, V_tent)
```

Normaliza pelo trabalho efetivamente tentado. **Sem a normalização, um padrão que não
tenta nada termina verde e "vence" em robustez** — foi exatamente o que ocorreu com P3
nos doze projetos difíceis do piloto.

→ [Artefato 3](Artefatos-de-medicao#3-métricas-de-robustez-que-premiam-inatividade)

### M9b — Coordenação em arestas substantivas ⭐

```
M9b = H_s_ok / H_s
```

Restrito às arestas que carregam **veredito real**: `refatorador→verificador` e
`verificador→planejador`.

O critério de inclusão é verificável no código: **entra apenas a aresta cujo campo
`sucesso` pode ser `False`**. Ficam de fora:

| Aresta | Padrão | Por que não entra |
|---|---|---|
| `coordenador→refatorador`, `coordenador→verificador` | P2 | despacho — só encaminha trabalho |
| `coordenador→planejador` | P2 | reabertura de violação |
| `verificador→refatorador` | P3 | reabertura de violação |

As duas últimas são a **mesma primitiva compartilhada** (`reabrir_violacao`), que grava
`sucesso = True` fixo, rotulada apenas por quem a invocou. Excluir a de P2 e incluir a
de P3 seria assimetria: a métrica premiaria a topologia que mais recupera, não a que
recupera melhor.

→ [Artefato 4](Artefatos-de-medicao#4-métricas-de-coordenação-que-medem-volume)

---

## Exploratórias

| | Métrica | Definição | Nota |
|---|---|---|---|
| M1 | taxa de resolução | `V_resolv / V_plant` | sem condicionamento ao estado final |
| M3 | taxa de eventos de falha | vermelhos / `V_plant` | ler junto de M11 e M12 |
| M4a | estado final vermelho | binária | **não** é contagem de regressões |
| M4b | falhas de asserção finais | contagem | regressões comportamentais genuínas |
| M5 | tokens | `T` | custo direto |
| M7 | iterações | `I` | réguas diferentes entre grafos — ver M7n |
| M7n | iterações por violação tentada | `I / max(1, V_tent)` | unidade comparável |
| M8 | volume de *handoffs* | `H` | |
| M9a | taxa sobre **todas** as arestas | `H_ok / H` | mantida para **exibir** o artefato |
| M10 | retrabalho | `V_revisit / max(1, V_resolv)` | |
| M11 | taxa de build quebrado | | separa os modos de falha |
| M12 | falha atribuída a nomenclatura | fração | quantifica a contaminação do oráculo |

### M6 — tempo: descritiva e contaminada

O executor impõe um marca-passo de tokens por minuto, com janela global que atravessa
execuções. O tempo de parede mede sobretudo a espera do limitador de taxa.

**Não usar como métrica de custo de topologia.** O nome da coluna nos CSVs carrega o
sufixo `_CONTAMINADO` justamente para que ninguém a use por engano.

---

## A classificação do estado final

Um veredicto vermelho do `pytest` tem dois significados muito diferentes:

| Modo | Significado | É regressão? |
|---|---|---|
| **build quebrado** | a suíte não foi coletada — o módulo não importa | **Não** |
| **regressão** | a suíte rodou e um teste que passava falhou | **Sim** |

A distinção vem de `classificar_saida_pytest`, **função pura** sobre a saída do
`pytest`. Ser pura é o que permitiu aplicá-la retroativamente aos registros do piloto —
uma definição só, de modo que as duas rodadas sejam comparáveis.

→ [Artefato 1](Artefatos-de-medicao#1-oráculo-que-confunde-modos-de-falha)

---

## Protocolo estatístico

| | |
|---|---|
| Unidade de análise | o **projeto** (bloco), não a execução |
| Teste omnibus | Friedman pareado sobre 12 blocos, **dentro de cada modelo** |
| *Post-hoc* | Wilcoxon pareado com correção de Holm |
| Efeito | W de Kendall · *rank-biserial* pareado |

Agregar por projeto antes de testar evita a **pseudo-replicação** do piloto, que tratava
como independentes execuções que compartilham o projeto.
