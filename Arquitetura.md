# Arquitetura

Quatro agentes, um estado compartilhado, três grafos. O que muda entre as condições é
**apenas a ligação de arestas**.

---

## A invariante de comparação justa

> **Entre os três padrões, só a topologia de coordenação varia.**

Os quatro agentes, seus prompts, o modelo, a temperatura, as ferramentas, o benchmark e
o critério de parada são idênticos nas três condições. Nada em `src/` pode ser
parametrizado por padrão, exceto a própria ligação de arestas em `src/graphs/`.

Esta é a condição de validade interna do experimento: só sob ela uma diferença
observada pode ser atribuída à topologia. Os comentários no código que citam "a
invariante de comparação justa" apontam para `docs/ARCHITECTURE.md` §0.

---

## Os quatro agentes

| Agente | Papel | Oráculo que usa |
|---|---|---|
| **Detector** | encontra violações no código | ruff + radon — objetivo, sem LLM |
| **Planejador** | ordena as violações a atacar | LLM |
| **Refatorador** | edita o código | LLM, com escrita restrita a `<projeto>/src` |
| **Verificador** | julga se a correção vale | ruff/radon + `pytest` |

Os prompts vivem em `src/prompts/` e são **compartilhados** pelos três grafos. A única
exceção é o prompt do coordenador, que existe apenas em P2 — porque o papel coordenador
é, por definição, o que distingue aquela topologia.

### Os dois oráculos

| | Pergunta que responde | Ferramenta |
|---|---|---|
| **Oráculo de violação** | o defeito ainda está lá? | ruff + radon, mesmas regras do gabarito |
| **Oráculo de regressão** | a edição quebrou alguma coisa? | `pytest` |

Nenhum dos dois usa LLM. É o que torna o gabarito objetivo e a medição auditável.

---

## Os três grafos

```
P1 — Pipeline Sequencial
   detector → planejador → refatorador → verificador → (fim)
   cadeia fixa, sem retorno

P2 — Orquestrador Central
   detector → planejador → coordenador ⇄ {refatorador, verificador}
                               ↘ planejador   (replanejamento global)

P3 — Agentes Reativos
   detector → planejador → refatorador ⇄ verificador
                                ↖──────────┘   (recuperação local)
```

| | Aresta que define a topologia | O que o teste de manipulação conta |
|---|---|---|
| **P1** | — (ausência de recuperação **é** o tratamento) | nada a contar |
| **P2** | `coordenador → planejador` | replanejamentos globais |
| **P3** | `verificador → refatorador` | recuperações locais |

A última coluna não é documentação: é o que a análise verifica, por construção, **antes
de imprimir qualquer resultado**. Ver
[Artefato 5](Artefatos-de-medicao#5-tratamentos-não-entregues).

---

## Critério de parada — idêntico nos três

A execução encerra quando ocorre o primeiro de:

| | Condição |
|---|---|
| 1 | todas as violações em estado terminal e testes passando |
| 2 | teto de iterações — `MAX_ITERACOES = 25` |
| 3 | teto de orçamento — `MAX_TOKENS = 200 000` por execução |
| 4 | anti-loop — nenhum progresso em `SEM_PROGRESSO_LIMITE = 2` iterações |

**A condição 4 é onde o achado central se origina.** O orçamento de não-progresso é
finito e compartilhado: as topologias com recuperação o consomem reabrindo violações
que falharam, e encerram antes de alcançar defeitos que conseguiriam corrigir.

Fosse o critério parametrizado por padrão, a comparação não valeria — e o achado seria
um artefato do desenho, não do fenômeno.

---

## O executor

`src/runner.py` garante, igualmente para os três padrões:

| Propriedade | Como |
|---|---|
| **Idempotência** | execuções já concluídas são puladas pelo nome do arquivo, que inclui o modelo |
| **Isolamento** | o projeto é restaurado do instantâneo `_original/` antes de cada execução |
| **Marca-passo de cota** | janela de tokens por minuto, com reserva para a maior chamada já vista |
| **Retentativa 429** | distingue esgotamento **diário** (encerra) de transitório (reexecuta, sem gravar JSON parcial) |
| **Sanitização na origem** | caminhos do ambiente viram marcadores antes de gravar |

A sanitização existe porque os registros brutos são publicados: os *tracebacks* do
`pytest` carregam nome de usuário e estrutura de pastas de quem executou. Ver
[ADR-027 e ADR-034](Decisoes-de-projeto).

---

## Instrumentação

Um decorador registra cada transição entre nós. **Ele só observa** — não introduz
assimetria entre as topologias.

> **Uma armadilha documentada.** O decorador grava apenas a **última** transição por
> chamada de nó. Contar reaberturas a partir do log de eventos as subestima
> sistematicamente; a contagem correta vem do histórico completo de *handoffs*. Essa
> confusão produziu um falso alarme crítico na verificação de entrega do tratamento,
> detectado só porque havia uma contagem manual para confrontar.
