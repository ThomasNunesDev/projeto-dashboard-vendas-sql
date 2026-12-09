# Dashboard de Vendas com SQL

Projeto de análise de dados para acompanhar o desempenho de vendas de uma empresa de veículos, mês a mês: **leads, vendas, receita, conversão e ticket médio**, além dos estados, marcas, lojas e dias da semana que mais se destacam. As consultas foram feitas em SQL e o dashboard foi montado no Excel.

## Dashboard

![Dashboard de vendas](dashboard(1).png)

## Perguntas de negócio

- Como evoluíram leads, vendas, receita, conversão e ticket médio ao longo dos meses?
- Quais estados mais venderam?
- Quais marcas mais venderam?
- Quais lojas mais venderam?
- Em quais dias da semana o site recebe mais visitas?

## Principais insights

- **Crescimento forte:** de setembro/2020 a agosto/2021, os leads passaram de 26 para 6.353 por mês e as vendas de 5 para 1.254.
- **Receita:** em agosto/2021 a receita chegou a cerca de R$ 68,3 milhões no mês.
- **Conversão em alta:** a taxa de conversão saiu de cerca de 3% no início de 2021 para quase 20% em agosto/2021.
- **Ticket médio estável:** nos últimos cinco meses, ficou entre R$ 52 mil e R$ 56 mil.
- **São Paulo domina:** em agosto/2021, SP respondeu por 734 das 1.254 vendas (cerca de 59%), seguido por MG (142), SC (110), RS (98) e RJ (66).
- **Marcas líderes:** Fiat (248), Chevrolet (237) e Volkswagen (193) lideraram as vendas no mês.
- **Dias de maior tráfego:** segunda (1.301) e terça (1.238) concentram mais visitas ao site, e o domingo é o dia mais fraco (67).

## Ferramentas e técnicas

- **SQL:** CTEs (`WITH`), `LEFT JOIN`, `GROUP BY`, funções de data (`date_trunc`, `extract`), `CASE WHEN` e conversão de tipos
- **Excel:** tabelas de resultados e dashboard com gráficos

## Regras de negócio

- **Leads** são as visitas ao site registradas no mês.
- **Vendas** são os pagamentos realizados no mês.
- **Receita** considera o preço do veículo com o desconto aplicado.
- **Conversão** é vendas divididas por leads no mês.
- **Ticket médio** é a receita dividida pelo número de vendas.

## Estrutura do projeto

| Arquivo | Descrição |
|---|---|
| [`Projeto_Dashboard_de_vendas.xlsx`](Projeto_Dashboard_de_vendas.xlsx) | Arquivo completo com 3 abas: **Dashboard**, **Resultados** (tabelas prontas) e **Queries** |
| [`queries/analise_vendas.sql`](queries/analise_vendas.sql) | As 5 consultas SQL usadas na análise, comentadas |
| [`dashboard.png`](dashboard.png) | Imagem do dashboard |

## Como explorar

1. Veja o dashboard acima para ter a visão geral.
2. Abra o arquivo [`analise_vendas.sql`](queries/analise_vendas.sql) para conferir o código de cada gráfico.
3. Baixe o Excel para explorar o dashboard e as tabelas completas.

## Autor

**Thomas Nunes**
[LinkedIn](https://www.linkedin.com/in/thomas-nunes-5675101b2/)
