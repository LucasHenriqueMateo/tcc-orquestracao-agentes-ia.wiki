# Decisões de projeto

Trinta e cinco decisões não triviais, registradas em formato ADR e **append-only** em
[`docs/DECISOES.md`](https://github.com/LucasHenriqueMateo/tcc-orquestracao-agentes-ia/blob/HEAD/docs/DECISOES.md).

*Append-only* importa aqui: várias decisões foram **revertidas** por decisões
posteriores, e o registro mantém as duas. O erro faz parte do artefato — é dele que sai
a contribuição metodológica do trabalho.

---

## As que explicam o estado atual do código

| ADR | Decisão | Por quê |
|---|---|---|
| **004** | *seed* é rótulo de repetição, não semente de API | o provedor não aceita semente; chamar de *seed* o que é réplica confunde |
| **008** | fonte anotada + gabarito **derivado** e auto-verificado | o gabarito não pode ser escrito à mão: divergiria do código |
| **010** | interdependências reais entre defeitos | é onde a variável independente morde |
| **011** | priorização determinística no planejador | se o LLM ordenasse, a ordem variaria entre topologias |
| **020** | marca-passo de tokens por minuto no executor | *free tier*; sem ele, metade do lote morre em 429 |

## As que nasceram de erro — o núcleo metodológico

| ADR | O que corrigiu |
|---|---|
| **021** | o oráculo confundia **build quebrado** com regressão de comportamento |
| **022** | M2, M4 e M9 mediam artefato; redefinidas para resistir a ele |
| **023** | Kruskal-Wallis sobre execuções era **pseudo-replicação**; virou Friedman pareado sobre projetos |
| **024** | o estudo piloto comparou um P2 cujo mecanismo **nunca foi acionado** |
| **025** | dez dos doze projetos continham defeitos **insolúveis por construção** |
| **032** | M9b excluía o despacho de P2 mas **incluía** o de P3 — a mesma primitiva |
| **033** | a verificação de entrega cobria só P2, o padrão que havia falhado |
| **034** | 267 caminhos absolutos em 112 dos 180 JSONs que seriam publicados |

Cada um desses foi detectado **depois** de ter produzido resultados plausíveis. É a
origem da [contribuição C5](Artefatos-de-medicao).

---

## Três decisões que merecem leitura

### ADR-026 — Tornar o replanejamento de P2 alcançável

O estudo piloto registrou **zero replanejamentos em 362 decisões do coordenador**.

Três causas somadas: o anti-loop encerrava a execução antes que o estado que justifica
replanejar surgisse; a condição no prompt era estreita demais; e o *fallback* preferia
`refatorar`. A correção expôs as falhas no resumo de estado, declarou ordem de
precedência entre as ações e limitou a reabertura pelo mesmo orçamento de não-progresso
usado pelas outras topologias.

**A dúvida que o ADR registra:** mexer no prompt do coordenador é mexer no único
componente exclusivo de P2. Fazê-lo depois de ver os resultados é um risco à
imparcialidade — e o registro diz isso explicitamente, em vez de apagá-lo.

### ADR-030 — Capacidade do modelo vira fator

Réplicas caem de K = 3 para K = 1, e o orçamento vai para um **segundo nível de
capacidade**.

A justificativa é empírica: o piloto mostrou taxa de resolução idêntica entre réplicas
e coeficiente de variação do consumo de token abaixo de 2 %. A repetição não gerava
informação; o segundo nível de capacidade, sim.

Foi essa decisão que produziu o achado mais restritivo do trabalho — as diferenças
entre topologias aparecem no modelo **menor**, não no maior.

### ADR-031 vs ADR-034 — quando reescrever o dado bruto

As duas decisões parecem tratar do mesmo problema e concluem o oposto. A diferença é de
natureza:

| | ADR-031 | ADR-034 |
|---|---|---|
| **Problema** | um rótulo mal escolhido no registro | caminhos do ambiente gravados no registro |
| **Decisão** | manter o dado, traduzir na análise | **reescrever** os JSONs |
| **Por quê** | trata-se de **interpretar uma medição**; reescrever destruiria a correspondência com o que o instrumento registrou | trata-se de **remover metadado que não deveria ter sido gravado**; interpretar não resolveria — o dado continuaria sendo publicado |

---

## Índice completo

<details>
<summary><b>Os 35 ADRs</b></summary>

| | |
|---|---|
| 000 | Modelo do registro |
| 001 | LangGraph como base de orquestração |
| 002 | Defeitos de qualidade, não bugs funcionais |
| 003 | Modelo LLM fixado *(revisto por 017, 019, 028)* |
| 004 | Semântica de "seed": repetições, não parâmetro de API |
| 005 | *Waiver* do teto de custo da Fase 4 |
| 006 | Detecção de duplicação por bloco de função normalizado |
| 007 | Contrato de invocação do *toolchain* |
| 008 | Fonte anotada + gabarito derivado e auto-verificado |
| 009 | Convenção de plantio de defeitos C3 vs C4 |
| 010 | Interdependências reais entre defeitos |
| 011 | Política única de priorização do Planejador |
| 012 | Modelo de *patch* e contrato de contagem de tokens |
| 013 | Mecânica de aresta compartilhada: recuperação e anti-loop |
| 014 | Prompt do Coordenador de P2 — o único componente exclusivo |
| 015 | *Runner*: split entrada/saída de tokens |
| 016 | Extração de R_total, R_final e V_resolv_ok |
| 017 | Troca de provedor para Google Gemini *(revisto por 019)* |
| 018 | Modelo Gemini e parada-limpa por cota *(revisto por 019)* |
| 019 | Provedor final: Groq *free tier* |
| 020 | Marca-passo de tokens/minuto no *runner* |
| **021** | **Separar build quebrado de regressão comportamental** |
| **022** | **Redefinição de M2, M4 e M9** |
| **023** | **Friedman pareado sobre projetos** |
| **024** | **Verificação de entrega do tratamento** |
| **025** | **Todo defeito plantado tem de ser corrigível — critério (f)** |
| 026 | Tornar o replanejamento de P2 alcançável |
| 027 | Sanitizar caminhos absolutos na gravação |
| 028 | Modelo da rodada 2: `openai/gpt-oss-120b` |
| 029 | Marca-passo com reserva; 429 transitório não aborta o lote |
| **030** | **Capacidade vira fator; réplicas caem para K=1** |
| 031 | `continuar` num registro final significa fila exaurida |
| **032** | **M9b excluía o despacho de P2 mas incluía o de P3** |
| **033** | **A verificação de entrega vale para todas as topologias** |
| **034** | **Sanitização retroativa, e por que a da origem falhou** |

</details>
