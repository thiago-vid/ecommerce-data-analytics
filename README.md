# Análise de entregas e avaliações — e-commerce Olist

## Objetivo

Investigar o desempenho das entregas do e-commerce Olist e sua relação com as avaliações dos clientes.

## Pergunta de negócio

Pedidos entregues depois da data estimada tendem a receber avaliações mais baixas?

## Dados

O projeto utiliza o conjunto público de comércio eletrônico brasileiro da Olist. Para esta análise, foram usadas as tabelas de pedidos, avaliações e clientes.

Coloque os arquivos CSV necessários em `data/raw`. Os dados brutos não devem ser alterados durante a análise.

## Método

- Analisei pedidos com status `delivered` e datas real e estimada disponíveis.
- Calculei a diferença entre a data real e a estimada: valores positivos indicam atraso; negativos, antecipação.
- Para pedidos com mais de uma avaliação, usei a primeira avaliação registrada.
- Comparei avaliações por prazo de entrega e examinei diferenças por estado do cliente.

## Principais resultados

- Foram analisados 96.470 pedidos; 6.534 (6,77%) chegaram depois da previsão.
- Pedidos atrasados tiveram nota média 2,27 e mediana 1; pedidos entregues antes do prazo tiveram média 4,29 e mediana 5.
- Notas 1 ou 2 apareceram em 62,4% das avaliações de pedidos atrasados, contra 9,2% das avaliações de pedidos antecipados.
- São Paulo teve o maior número de atrasos (1.820). O Rio de Janeiro teve 1.495 atrasos e taxa de 12,1%.

Os resultados indicam uma associação entre atrasos e avaliações baixas, mas não demonstram causalidade.

## Limitações

- Oito pedidos entregues não tinham data real de entrega e ficaram fora do cálculo de atraso.
- Seiscentos e quarenta e seis pedidos elegíveis não tinham avaliação.
- A primeira avaliação registrada foi usada quando havia mais de uma por pedido.
- Valores extremos foram mantidos, pois não havia evidência suficiente para classificá-los como erros.
- O estado cadastrado do cliente é uma aproximação do destino da entrega.

## Como reproduzir

1. Baixe os arquivos públicos da Olist e coloque os CSVs necessários em `data/raw`.
2. Abra `notebooks/01_analise_exploratoria.ipynb` no VS Code.
3. Selecione o ambiente Python do projeto e execute as células de cima para baixo.

