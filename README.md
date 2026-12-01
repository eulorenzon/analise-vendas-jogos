# Análise de vendas de videogames

Projeto pessoal de aprendizado em Python (pandas e matplotlib), feito no Google Colab.

## Pergunta
Quais gêneros de videogames vendem mais e isso mudou ao longo das décadas?

## Dados
Conjunto de dados de vendas de videogames do Kaggle, com cerca de 16 mil jogos, de 1980 a 2020.
As vendas globais estão em milhões de unidades. O arquivo não tem o nome dos jogos nem vendas por região.

## O que fiz
- Li o arquivo CSV com pandas
- Somei as vendas globais por gênero
- Criei uma coluna de década e comparei os gêneros em cada uma
- Gerei um gráfico de linhas com os 4 gêneros que mais venderam

## O que descobri
- Action, Sports e Shooter são os gêneros que mais venderam no total
- Nos anos 2000, Action e Sports dominavam as vendas
- Nos anos 2010, Shooter passou Sports
- A década de 2020 tem quase nenhum dado, então ficou fora da comparação

## O que aprendi
Foi minha primeira análise completa em Python, da pergunta até o gráfico. Aprendi a ler um CSV, agrupar e somar dados, criar tabelas por década e gerar gráficos.

## Como abrir
O notebook `analise_vendas_jogos.ipynb` pode ser aberto no Google Colab pelo botão no topo do arquivo.
