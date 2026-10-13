# Artefatos de medição

> Esta é a parte do trabalho que transfere para fora dele.

Cinco artefatos de medição contaminam comparações de padrões de orquestração. Todos se
materializaram no **estudo piloto deste próprio trabalho**, e o que os torna dignos de
registro não é a lista — é a circunstância:

**Os quatro primeiros produziram resultados estatisticamente significativos e
narrativamente coerentes.** Nenhum era visível nas tabelas agregadas. Só a auditoria
dos registros brutos os revelou.

Daí a recomendação que o trabalho deixa:

> Em comparações de padrões de orquestração, a plausibilidade dos resultados agregados
> **não constitui evidência de validade da medição**.

---

## 1. Oráculo que confunde modos de falha

**O artefato.** Um veredicto vermelho do executor de testes pode significar duas coisas
muito diferentes: o código regrediu em comportamento, ou o código nem sequer carrega.
Tratá-los como equivalentes faz uma métrica nomeada "taxa de regressão" medir outra
coisa.

**Por que engana.** A topologia que mais edita quebra o build com mais frequência. A
métrica então atribui à coordenação um efeito que é só volume de edição.

**Instrumento.** Classificação do modo de falha por **função pura** sobre a saída do
executor de testes — `classificar_saida_pytest` distingue falha de asserção de erro de
coleta. Sendo pura, pôde ser aplicada **retroativamente** aos registros do piloto, o
que permitiu reler os dados antigos sem recoletá-los.

→ [ADR-021](Decisoes-de-projeto)

---

## 2. Defeitos insolúveis por construção

**O artefato.** Um defeito plantado sobre um identificador que a suíte de testes
referencia não pode ser corrigido por um agente restrito ao diretório de código:
renomear o identificador quebra o teste que o importa.

**Por que engana.** O defeito aparece como "nunca resolvido" em todas as condições. A
categoria inteira sai da comparação sem que nada o sinalize, e a taxa de resolução cai
uniformemente — o que parece dificuldade da tarefa, não defeito do instrumento.

**Instrumento.** Um **critério de aceitação de corrigibilidade** no validador do
benchmark: nenhum identificador alvo de defeito de nomenclatura pode aparecer no
diretório de testes. O critério falha a validação do benchmark, não a execução — o erro
é detectado antes de qualquer coleta.

→ [ADR-025](Decisoes-de-projeto) · [Benchmark](Benchmark)

---

## 3. Métricas de robustez que premiam inatividade

**O artefato.** Contagens de falhas remanescentes favorecem quem menos age. No limite,
um time que não faz nada tem robustez perfeita.

**Por que engana.** É o artefato mais traiçoeiro dos cinco, porque a métrica ingênua
tem a direção certa na maior parte do domínio — só inverte no extremo, que é
exatamente onde as topologias conservadoras operam.

**Instrumento.** **Normalização pelo trabalho tentado**: M4n divide a falha pelo número
de violações que o time de fato tentou corrigir. Um time que não tenta nada tem
denominador mínimo, não numerador mínimo.

Foi essa normalização que revelou o achado central do trabalho — ver
[Resultados § O custo de oportunidade](Resultados#por-que--o-custo-de-oportunidade).

→ [ADR-022](Decisoes-de-projeto) · [Métricas](Metricas)

---

## 4. Métricas de coordenação que medem volume

**O artefato.** Uma razão de "transições bem-sucedidas sobre todas as transições"
favorece a topologia que mais transita, quando parte das transições é bem-sucedida
**por construção**.

**Por que engana.** No sistema deste estudo, as arestas de despacho registram
`sucesso = True` fixo — não há veredito a dar. Uma topologia com muitas arestas de
despacho dilui suas falhas reais num denominador inflado e aparece como melhor
coordenada.

**Instrumento.** **Decomposição por tipo de aresta**: M9b considera apenas as arestas
substantivas, aquelas que carregam veredito real.

**A lição que custou mais caro.** Na primeira correção eu excluí a aresta de reabertura
de P2 e mantive a de P3 — ambas emitidas pela mesma função, ambas com `sucesso = True`
fixo. A métrica continuou assimétrica, agora a favor de P3. Corrigir uma instância de
um artefato não garante ter corrigido a **classe** dele.

→ [ADR-022](Decisoes-de-projeto) · [ADR-032](Decisoes-de-projeto)

---

## 5. Tratamentos não entregues

**O artefato.** Um padrão cujo mecanismo definidor nunca é acionado não está sendo
testado — ainda que o experimento se reporte bem-sucedido.

**Como se manifestou aqui.** O estudo piloto comparou P1, P3 e um P2 com **zero
replanejamentos em 362 decisões do coordenador**. O que foi comparado como
"orquestrador central" era, na prática, um pipeline com passos a mais. O experimento
rodou, produziu tabelas, produziu significância. Nada no instrumento acusava.

**Instrumento.** **Verificação de entrega do tratamento**, lida *antes* dos resultados.
A análise imprime, como primeira saída e por construção, quantas vezes o mecanismo
definidor de cada topologia foi acionado, em quantas execuções, com que efeito.

**Segunda lição.** A primeira versão dessa verificação cobria apenas P2 — o padrão que
havia falhado. Estendê-la às três topologias era parte da mesma classe de problema, e
só foi feita depois. A versão estendida ainda produziu um falso alarme crítico, por ler
a fonte errada no registro: o decorador de *handoff* grava apenas a **última** transição
por chamada de nó, de modo que o log de eventos subestima sistematicamente as
reaberturas. A contagem correta vem do histórico completo de *handoffs*.

O falso alarme só foi detectado porque eu havia feito uma contagem manual antes.

→ [ADR-024](Decisoes-de-projeto) · [ADR-033](Decisoes-de-projeto)

---

## O padrão comum

Os cinco têm a mesma forma:

1. A métrica tem nome que descreve a intenção, não a operação.
2. A operação correlaciona com alguma propriedade da topologia — volume de edição,
   volume de transição, propensão a agir.
3. O resultado é coerente com a expectativa teórica, e portanto não desperta suspeita.
4. Nada nas tabelas agregadas distingue o artefato do fenômeno.

A defesa que funcionou foi sempre a mesma: **descer ao registro bruto e contar à mão**
o que a métrica afirma estar contando.
