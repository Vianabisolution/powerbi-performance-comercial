
# Dashboard de Performance Comercial — Power BI

## Sobre o projeto

Projeto educacional de Business Intelligence desenvolvido em Power BI, utilizando dados fictícios para simular um ambiente empresarial de análise de vendas e desempenho comercial.

## Objetivo

Transformar dados comerciais em informações gerenciais para apoiar a tomada de decisão, permitindo identificar tendências, acompanhar metas e avaliar o desempenho das vendas.

## Indicadores analisados

- Faturamento anual.
- Metas comerciais de 2022 a 2025.
- Crescimento percentual de vendas.
- Ranking de vendedores.
- Vendas faturadas e canceladas.
- Faturamento por forma de pagamento.
- Faturamento dos últimos 10 dias.

## Tecnologias utilizadas

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-F2C811?style=for-the-badge)
![Power Query](https://img.shields.io/badge/Power%20Query-217346?style=for-the-badge)

## Competências aplicadas

- Tratamento e transformação de dados.
- Processos de ETL.
- Modelagem de dados.
- Criação de medidas DAX.
- Desenvolvimento de indicadores de desempenho (KPIs).
- Análise temporal.
- Visualização de dados.
- Segmentação e filtros interativos.


## Visualização do dashboard

![Dashboard de Performance Comercial](./Dashboard_Vendas_LinkedIn.png)


## Aplicação de negócio

O dashboard permite acompanhar o desempenho comercial, comparar resultados entre períodos, identificar vendedores com melhor desempenho e analisar diferentes formas de pagamento.

## Sobre os dados

Os dados utilizados neste projeto são fictícios e destinados exclusivamente ao estudo e à demonstração de competências técnicas.


## Arquitetura e modelagem de dados

O projeto utiliza uma tabela consolidada de vendas, uma dimensão calendário, tabelas de vendas anuais e tabelas destinadas à organização das medidas DAX.

### Características da modelagem

- Relacionamentos com cardinalidade de um para muitos (1:N).
- Propagação unidirecional de filtros.
- Dimensão calendário para análise temporal.
- Consolidação de vendas de diferentes períodos.
- Organização de medidas DAX em tabelas específicas.

## Processo de ETL — Power Query

O processo de tratamento e transformação dos dados foi desenvolvido utilizando a linguagem M no Power Query.

### Etapas de transformação

- Anexação das tabelas de vendas.
- Filtragem de registros.
- Criação de colunas personalizadas.
- Conversão de tipos de dados.
- Tratamento e padronização de textos.
- Seleção de colunas relevantes.
- Substituição de valores.

### Consolidação dos dados

As tabelas de vendas de 2022 a 2025 foram reunidas utilizando a função Table.Combine.

```powerquery
Fonte = Table.Combine({
    META_2022,
    META_2023,
    META_2024,
    META_2025
})
```

Essa operação permite consolidar os registros de diferentes períodos em uma única base para análise.

### Funções da linguagem M utilizadas

| Função | Finalidade |
|---|---|
| Table.Combine | Anexação de tabelas |
| Table.SelectRows | Filtragem de registros |
| Table.AddColumn | Criação de colunas |
| Table.TransformColumnTypes | Conversão de tipos |
| Table.SelectColumns | Seleção de colunas |
| Table.ReplaceValue | Substituição de valores |
| Text.Trim | Tratamento de textos |
| Text.PadStart | Padronização textual |

## Medidas DAX

A seguir, são apresentados exemplos de medidas existentes no projeto.

### 1. Faturamento

Calcula o somatório dos valores de vendas de acordo com o contexto de filtro.

```dax
FATURAMENTO =
SUM(CONSOLIDADA[TOTAL_VENDA])
```

### 2. Crescimento percentual

Calcula a variação percentual do faturamento entre 2018 e 2019.

```dax
CRESCIMENTO PORC =
DIVIDE(
    [FAT 2019] - [FAT 2018],
    [FAT 2018]
)
```

A função DIVIDE permite tratar divisões por zero de maneira segura.

### 3. Total de cancelamentos

Calcula o valor total registrado como cancelamento.

```dax
TT CANCELADO =
SUM(CONSOLIDADA[VALOR_CANCELADO])
```

### 4. Seleção dinâmica de vendedor

Apresenta o nome do vendedor quando existe um único valor no contexto de filtro.

```dax
FILTRO VENDEDOR =
SELECTEDVALUE(
    CONSOLIDADA[VENDEDOR],
    "SELECIONE UM VENDEDOR"
)
```

### 5. Formatação condicional

Utiliza uma comparação lógica entre períodos para retornar uma cor.

Exemplo da medida original:

```dax
2017 X 2018 =
IF(
    [FAT 2017] >= [FAT 2018],
    "118DFF",
    "YELLOW"
)
```

## Oportunidades de evolução

- Avaliar a otimização da modelagem para Star Schema.
- Revisar relacionamentos entre tabelas anuais.
- Desenvolver medidas dinâmicas de inteligência temporal.
- Revisar medidas vinculadas a períodos históricos.
- Eliminar etapas redundantes no Power Query.
- Validar regras de negócio e indicadores financeiros.
- Padronizar códigos de cores utilizados na formatação condicional.

## Aprendizados do projeto

- Modelagem e relacionamento de dados.
- Desenvolvimento de processos de ETL.
- Aplicação da linguagem M.
- Contexto de filtro em DAX.
- Funções de agregação.
- Lógica condicional.
- Cálculos percentuais.
- Construção de indicadores gerenciais.
- Identificação de oportunidades de melhoria na arquitetura de dados.

O projeto possui caráter educacional e está sujeito a aprimoramentos técnicos contínuos.


## Autor

Daniel Viana dos Santos

Business Intelligence | Análise de Dados | Power BI | SQL

[LinkedIn](https://www.linkedin.com/in/daniel-viana-powerbi/)

---

Viana BI Solutions
