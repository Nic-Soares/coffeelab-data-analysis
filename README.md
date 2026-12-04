# Problema Comercial 1 — CoffeeLab

Repositório do trabalho de **Laboratório de Análise de Dados** (Prof. Bruno Mascaro) — Problema Comercial 1.

## Contexto

A CoffeeLab é uma rede de cafeterias com diferentes unidades na cidade de São Paulo. Nos últimos meses, a diretoria percebeu que o desempenho das lojas não tem sido homogêneo: algumas unidades apresentam faturamento elevado, enquanto outras operam abaixo do esperado. A empresa realiza promoções, trabalha com delivery, possui diferentes níveis de movimento ao longo do dia e enfrenta variações nas avaliações dos clientes.

A diretoria possui uma base de dados sobre a operação das lojas, mas não tem uma equipe especializada para transformar esses registros em informações úteis para a tomada de decisão. Este grupo foi "contratado" para realizar essa análise e apresentar um diagnóstico da operação.

## Objetivo

Analisar a base de dados fornecida e produzir um diagnóstico capaz de responder à questão central:

> Quais são os principais fatores relacionados ao desempenho das unidades da CoffeeLab e quais decisões a empresa deveria tomar a partir das evidências encontradas?

A análise não deve se limitar à apresentação de números ou gráficos — o objetivo é identificar padrões, relações, diferenças entre unidades e possíveis problemas presentes nos dados.

## A base de dados

Cada registro corresponde à operação de uma unidade em uma data e período do dia. A base contém:

- unidade
- data e dia da semana
- período do dia
- número de clientes
- pedidos de delivery
- ticket médio
- faturamento
- tempo médio de espera
- avaliação dos clientes
- número de funcionários
- realização de promoções
- descontos
- custos promocionais
- ocorrência de chuva
- temperatura

Um dicionário de variáveis acompanha a base (ver `docs/dicionario_variaveis.md`).

## Perguntas norteadoras

A diretoria não determinou previamente quais análises devem ser feitas — cabe ao grupo decidir quais informações, comparações, medidas e visualizações são necessárias. Questões a considerar:

1. **Desempenho geral da rede** — quais são os principais padrões presentes nos dados e como o desempenho varia entre lojas, períodos e dias?
2. **Unidades que merecem atenção especial** — existem lojas com comportamento diferente das demais? Quais possíveis explicações?
3. **Fatores relacionados ao faturamento** — quais características da operação parecem estar associadas ao desempenho financeiro?
4. **Efeito das promoções** — os períodos com promoção têm resultados melhores que os sem promoção? Diferentes indicadores podem se comportar de forma distinta.
5. **Problemas operacionais** — há relação entre atendimento, demanda e avaliação dos consumidores?
6. **Fatores externos** — chuva, temperatura, dia da semana ou período do dia afetam vendas ou avaliação dos clientes?

## Qualidade dos dados

Bases reais nem sempre estão perfeitamente organizadas. Antes das análises, é preciso verificar valores ausentes, registros suspeitos, valores extremos ou outras inconsistências, decidir como tratá-los e **justificar no relatório** qualquer alteração feita na base. Um valor incomum não deve ser automaticamente tratado como erro.

## Entrega

O grupo deve entregar um **relatório de análise de dados** contendo, no mínimo:

1. **Diagnóstico inicial** — visão geral da base e características mais importantes observadas.
2. **Preparação dos dados** — problemas encontrados e decisões tomadas na preparação.
3. **Análise exploratória** — medidas, comparações e visualizações (gráficos com título, eixos identificados e interpretação).
4. **Relações relevantes** — relações entre variáveis relevantes para o desempenho, distinguindo associação de causa e efeito.
5. **Principais descobertas** — resultados mais importantes, cada um com evidência da análise.
6. **Recomendações** — três recomendações prioritárias para a diretoria, cada uma respondendo: qual ação, qual evidência a sustenta, qual resultado esperado.
7. **Limitações** — pelo menos duas limitações da análise.

### Arquivos a entregar

1. Relatório final, em PDF.
2. Notebook (ou arquivo) utilizado na análise dos dados.
3. Quando necessário, a versão da base após o tratamento realizado pelo grupo.

O código deve permitir reproduzir as análises apresentadas no relatório.

## Critério central da atividade

Não existe uma única resposta correta. Uma análise de qualidade constrói uma argumentação coerente baseada nos dados. Portanto:

- Gráficos sem interpretação não constituem uma análise.
- Cálculos sem relação com o problema não constituem uma análise.
- Recomendações sem evidências não constituem uma solução.

## Pergunta final

Se o grupo tivesse apenas cinco minutos diante da diretoria da CoffeeLab, quais seriam as três descobertas apresentadas e quais decisões seriam recomendadas a partir delas?

## Estrutura do repositório

Ver seção de estrutura no enunciado original (`docs/enunciado.pdf`) e a organização de pastas deste repositório abaixo.

---
*Laboratório de Análise de Dados – Prof. Bruno Mascaro*