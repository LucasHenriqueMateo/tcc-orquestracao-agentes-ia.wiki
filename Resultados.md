# Resultados

Todos os números desta página saem de `experiments/tabelas/`, regenerável com
`python experiments/analise.py`. A análise é determinística: execuções sucessivas
produzem saídas idênticas.

---

## A verificação que vem antes de tudo

A primeira coisa que a análise imprime não é um resultado — é a **verificação de entrega
do tratamento**. Por construção, antes de qualquer número.

A razão é que o estudo piloto reportou com sucesso a comparação de uma topologia cujo
mecanismo definidor **nunca havia sido acionado**: zero replanejamentos em 362 decisões
do coordenador. O experimento comparou P1, P3 e um P2 que, na prática, era um P1 com
passos a mais. Nada no instrumento acusava o problema.

| Modelo | Padrão | Mecanismo acionado | Execuções em que acionou | Violações reabertas |
|---|---|---:|---:|---:|
| gpt-oss-120b | P2 | 10 | 7 / 12 | 10 |
| gpt-oss-120b | P3 | 9 | 6 / 12 | 9 |
| gpt-oss-20b | P2 | 11 | 8 / 12 | 11 |
| gpt-oss-20b | P3 | 11 | 8 / 12 | 11 |

*Fonte: `experiments/tabelas/manipulation_check.csv`.*

P1 não aparece porque não tem mecanismo de recuperação — essa ausência **é** o seu
tratamento. Nas demais quatro condições o mecanismo disparou, e a comparação é legítima.

---

## Endpoints primários

Três, declarados antes da coleta:

| | Métrica | O que mede |
|---|---|---|
| **M2** | eficácia entregue | violações resolvidas sobre plantadas, **condicionada** à integridade do estado final |
| **M4n** | falha por trabalho tentado | falha normalizada pelo que o time de fato tentou |
| **M9b** | coordenação em arestas substantivas | transições que carregam veredito real, não despacho |

As três normalizações existem porque as versões ingênuas são
[artefatos de medição](Artefatos-de-medicao) conhecidos.

### Sob o modelo maior — `gpt-oss-120b`

| Endpoint | P1 | P2 | P3 | Friedman | *p* | W |
|---|---:|---:|---:|---:|---:|---:|
| M2 | 0,573 | 0,659 | 0,583 | χ² = 0,400 | 0,819 | 0,017 |
| M4n | 0,050 | 0,053 | 0,062 | χ² = 0,900 | 0,638 | 0,038 |
| M9b | 0,949 | 0,924 | 0,933 | χ² = 2,516 | 0,284 | 0,105 |

**Nenhum endpoint primário difere.** Os efeitos são desprezíveis — o maior W de Kendall
é 0,105. As médias estão bem dentro de um desvio-padrão umas das outras.

### Sob o modelo menor — `gpt-oss-20b`

| Endpoint | P1 | P2 | P3 | Friedman | *p* | W |
|---|---:|---:|---:|---:|---:|---:|
| M2 | 0,333 | 0,333 | 0,333 | *inaplicável* | — | — |
| M4n | **0,130** | 0,274 | 0,274 | χ² = 14,77 | **0,0006** | 0,615 |
| M9b | 0,863 | 0,836 | 0,818 | χ² = 7,30 | **0,026** | 0,304 |

M2 é idêntico nas três topologias, em todos os doze projetos: as quatro execuções em
projetos fáceis entregam valor nas três, nenhuma das oito restantes entrega em nenhuma.
Sem variância entre condições, o teste não chega a ser aplicável.

**M4n — *post-hoc* de Wilcoxon com Holm:**

| Comparação | *p* ajustado | *r* pareado | |
|---|---:|---:|---|
| P1 vs P2 | 0,023 | −1,000 | **P1 falha menos** |
| P1 vs P3 | 0,023 | −1,000 | **P1 falha menos** |
| P2 vs P3 | 1,000 | 0,000 | indistinguíveis |

O *r* de −1,000 significa que **P1 falhou menos em todos os doze projetos**, sem uma
única inversão.

**M9b:** o teste omnibus é significativo, mas **nenhuma comparação par a par sobrevive à
correção de Holm** (menor *p* ajustado = 0,188). O achado é de existência de diferença
entre as três, não de qual par a produz.

---

## O achado central

> A topologia **não determina a eficácia**. Determina o **custo**. E afeta a robustez
> apenas quando o agente individual é limitado — caso em que o pipeline **sem**
> mecanismo de recuperação é o mais robusto.

As duas últimas partes contrariam a expectativa com que o estudo começou.

### Por que — o custo de oportunidade

A leitura imediata seria que a recuperação apenas reaplica a mesma correção
malsucedida. Os registros mostram outra coisa:

| Padrão | Violações tentadas | Resolvidas | **Nunca tentadas** | Em estado *falhou* |
|---|---:|---:|---:|---:|
| P1 | **66** | 48 | **30** | 18 |
| P2 | 44 | 36 | **52** | 8 |
| P3 | 44 | 36 | **52** | 8 |

*Fonte: agregação sobre os registros brutos das doze execuções de cada condição sob
`gpt-oss-20b`.*

O pipeline **tenta mais**, não menos. As topologias com recuperação deixam cinquenta e
duas violações sem nenhuma tentativa, contra trinta do pipeline. A taxa de acerto sobre
o que tentam é semelhante — 50 % contra 43 % —, o que localiza a diferença não na
qualidade de cada correção, mas em **quantas correções o time chega a tentar antes de
parar**.

O critério de parada por estagnação é consumido pelas retentativas. Ao reabrir a
violação que falhou, a topologia gasta orçamento insistindo em um defeito que o agente
não consegue corrigir, e encerra antes de alcançar os defeitos que conseguiria.

**A recuperação compete com o progresso pelo mesmo recurso finito.**

Nos projetos difíceis sob o modelo menor o efeito é extremo:

| Padrão | M1 — taxa de resolução | M4n — falha por trabalho |
|---|---:|---:|
| P1 | 0,237 ± 0,230 | 0,244 ± 0,174 |
| P2 | 0,063 ± 0,042 | 0,625 ± 0,250 |
| P3 | 0,063 ± 0,042 | 0,625 ± 0,250 |

---

## O que a topologia determina de fato: custo

Aqui as diferenças são grandes, consistentes e presentes nos dois modelos.

| Modelo | Indicador | P1 | P2 | P3 | Friedman *p* | W |
|---|---|---:|---:|---:|---:|---:|
| 120b | tokens | 22 781 | 31 715 | 25 881 | 0,0004 | 0,646 |
| 120b | iterações | 7,3 | 16,3 | 8,3 | 0,00002 | 0,899 |
| 120b | *handoffs* | 15,8 | 33,3 | 17,4 | 0,00004 | 0,839 |
| 20b | tokens | 16 466 | 17 712 | 13 403 | 0,0005 | 0,632 |
| 20b | iterações | 6,1 | 11,1 | 5,6 | 0,00005 | 0,818 |
| 20b | *handoffs* | 13,0 | 23,1 | 12,1 | 0,00004 | 0,839 |

O orquestrador central custa aproximadamente o **dobro** do pipeline em iterações e
*handoffs*, nos dois níveis de capacidade, sem entregar mais.

---

## Hipóteses

| | Enunciado | Veredito |
|---|---|---|
| **H1** | P2 e P3 superam P1 em eficácia | **não corroborada** — nenhum modelo mostra diferença em M2 |
| **H2** | P2 e P3 são mais robustos que P1 | **contradita** — sob capacidade limitada, P1 é mais robusto |
| **H3** | o ganho de robustez vem com mais custo | **parcialmente** — o custo existe; o ganho, não |
| **H5** | as diferenças crescem com a capacidade do modelo | **corroborada na direção oposta** — aparecem no modelo **menor** |

H5 é o resultado que mais restringe a generalização do trabalho: conclusões sobre
coordenação obtidas num nível de capacidade **não transferem** para outro.

---

## Leitura prática

Se o agente individual é competente para a tarefa, a orquestração elaborada é **custo
sem retorno**. Se não é, ela **piora** o resultado, porque gasta um orçamento finito
insistindo onde o agente não melhora.

A condição sob a qual a recuperação ajudaria — um agente cuja segunda tentativa seja
melhor que a primeira — não foi observada em nenhum dos dois níveis de capacidade
testados. Testá-la diretamente é a continuação natural deste trabalho.
