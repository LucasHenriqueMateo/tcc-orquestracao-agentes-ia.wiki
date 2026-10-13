# Reprodução

Três níveis, do mais barato ao mais caro. **Os dois primeiros não consomem API.**

---

## Preparo

```bash
python -m venv .venv
.venv\Scripts\activate          # Windows
source .venv/bin/activate       # macOS / Linux
pip install -r requirements.txt
```

Requer Python 3.11 ou superior. A chave de API só é necessária para o nível 3.

---

## Nível 1 — Regenerar a análise · sem API

Os dados brutos das duas rodadas estão versionados no repositório. Para regenerar
**todas as tabelas e figuras** do trabalho:

```bash
python experiments/analise.py
```

A primeira coisa que a análise imprime é a **verificação de entrega dos tratamentos** —
por construção, antes de qualquer resultado. Se um mecanismo definidor não tiver sido
acionado, você vê isso antes de ver números.

**A análise é determinística.** Duas execuções sucessivas produzem saídas idênticas;
uma forma de confirmar:

```bash
python experiments/analise.py && git diff --stat experiments/tabelas/
```

Saída esperada: vazia.

### O que ela produz

| Arquivo | Conteúdo |
|---|---|
| `manipulation_check.csv` | entrega do tratamento, por modelo e padrão |
| `resumo_por_padrao.csv` | média ± desvio de cada métrica |
| `por_projeto.csv` | unidade de análise — 1 linha por bloco |
| `por_dificuldade.csv` | recorte fácil / médio / difícil |
| `testes_estatisticos.csv` | Friedman e Wilcoxon-Holm, com a coluna `papel` |
| `efeito_modelo.csv` | comparação entre os dois níveis de capacidade |
| `testes_estatisticos_rodada1_kruskal.csv` | a leitura **antiga** do piloto, preservada |
| `figuras/analise/*.png` | *boxplots* e dispersão de compromisso, facetados por modelo |

---

## Nível 2 — Validar benchmark e sistema · sem API

```bash
python benchmark/validar.py
```

Esperado: **12/12 projetos aprovados** nos seis critérios de aceitação. Ver
[Benchmark](Benchmark#os-seis-critérios-de-aceitação).

```bash
python -m pytest tests/ -q
```

A suíte inclui testes de **coerência entre código e documentação** — falham se a lista
de endpoints primários no código divergir da documentada, se uma métrica deixar de ser
documentada, ou se o modelo configurado sair do catálogo da coleta.

---

## Nível 3 — Re-executar o experimento · consome cota

```bash
python coletar.py            # roda as duas pernas até a cota do dia acabar
python coletar.py --status   # só mostra o progresso, sem gastar cota
```

Requer uma chave do [Groq](https://console.groq.com) (*free tier*) em `.env`:

```
GROQ_API_KEY=...
```

### O que esperar

O provedor limita o consumo **diário de token por modelo**. O executor é idempotente:
rode o mesmo comando uma vez por dia até a coleta fechar. Execuções já concluídas são
puladas pelo nome do arquivo, que inclui o modelo.

> **As duas pernas não devem rodar em paralelo.** Ambas restauram e modificam os mesmos
> diretórios do benchmark.

O ciclo completo de 72 execuções levou vários dias de cota gratuita.

### Reprodução exata não é garantida

Temperatura zero reduz a variabilidade, mas não a elimina: o provedor não garante
determinismo entre chamadas. Os **dados brutos** no repositório é que são a referência
canônica — a análise sobre eles, essa sim, é reprodutível bit a bit.

---

## Privacidade dos dados brutos

Os 180 arquivos JSON publicados passam por sanitização: caminhos do ambiente de execução
viram marcadores (`<REPO>`, `<PYTHON>`, `<HOME>`) antes da gravação.

Para conferir que nada escapou:

```bash
python experiments/sanitizar_runs.py --conferir
```

O script, quando aplica a limpeza, **regenera a análise e aborta se qualquer número
mudar** — a garantia de que a sanitização tocou apenas campos de log.

> **Duas falhas que essa verificação já pegou.** A primeira varredura procurava `C:\Users`
> enquanto o JSON grava `C:\Users` escapado, e devolveu um falso "limpo". E o
> sanitizador cobria a raiz do repositório e o interpretador do ambiente virtual, mas
> não a biblioteca padrão do interpretador **base**, que é a que aparece nos
> *tracebacks*. Ver [ADR-034](Decisoes-de-projeto).
