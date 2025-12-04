Projeto: Daily Climate

Resumo:
Foi realizada uma análise de previsão utilizando dados climáticos diários do dataset Daily Climate Time Series Data (Kaggle). Foram testados os modelos ARIMA, SARIMA, Naive, Historic Average, Window Average e Seasonal Naive, avaliados pelas métricas MAE e MAPE.

Entre os modelos, o Seasonal Naive apresentou o melhor desempenho, com MAE = 4.801 e MAPE = 0.2639, superando inclusive modelos mais complexos. Isso ocorre porque a série possui forte sazonalidade anual, e o método Seasonal Naive replica exatamente o valor da mesma data do ano anterior.

Os modelos ARIMA e SARIMA apresentaram desempenho semelhante entre si, porém inferior ao Seasonal Naive.
Além disso, o modelo SARIMA não apresentou resultados satisfatórios porque não foi possível ajustar o parâAmetro season_length = 365, que seria o valor ideal para capturar a sazonalidade anual da série.

Conclusão:
Devido à forte sazonalidade anual do conjunto de dados e às limitações práticas do SARIMA com período 365, o Seasonal Naive foi o modelo com melhor desempenho geral e o mais apropriado para a série analisada.

Link Kaggle: https://www.kaggle.com/datasets/sumanthvrao/daily-climate-time-series-data/data
