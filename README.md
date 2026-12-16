# Dashboard de Produtividade de Obras vs. Precipitação (Power BI)

Painel interativo desenvolvido no **Power BI** para acompanhar o desempenho de frentes de obras (`Obra Norte`, `Obra Leste` e `Obra Sul`) e analisar o impacto direto das chuvas na produtividade e nos dias improdutivos em **Chapecó (SC)**, **Salvador (BA)** e **Uberaba (MG)**.

## Visão Geral do Dashboard
![Dashboard Power BI](dashboard.png)

## Principais Indicadores e Análises
- **% Atingimento Médio:** comparação entre a produtividade planejada e a executada (m²).
- **Produtividade Executada (m²):** volume total de área efetivamente entregue e executada nas frentes de obra no período filtrado.
- **Chuva Total (mm):** monitoramento do volume acumulado de precipitação por cidade e estado.
- **Dias Improdutivos Estimados:** cálculo do impacto climático nas horas paradas de cada frente de obra.
- **Tendência Diária:** evolução da produtividade executada ao longo do período analisado.
- **Letreiro Dinâmico (Scroller):** podendo ser o acompanhamento rápido dos indicadores e informações principais no topo do painel.

## Tecnologias e Recursos Aplicados
- **Power BI Desktop:** construção do layout, storytelling visual e paleta de cores corporativa.
- **Modelagem de Dados:** estruturação em Star Schema com tabelas dimensão (`Dim_Calendario` e `Dim_Cidades`) e tabelas fato (`obras` e `precipitacao`).
- **DAX (Data Analysis Expressions):** criação de medidas personalizadas com `CALCULATE`, `KEEPFILTERS`, `VALUES`, arredondamentos e cálculos de desvio de meta.

## Como Visualizar
1. Baixe o arquivo `.pbix` disponível neste repositório.
2. Abra no **Power BI Desktop** (gratuito) para interagir com todos os filtros de cidade, obra e data.
