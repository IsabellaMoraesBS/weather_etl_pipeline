# 🌦️ Weather ETL Pipeline (scraping → bronze → silver → gold → dashboard)
Projeto de web scraping com Python + Selenium para coletar dados climáticos do Climatempo. As informações são processadas através das camadas Bronze, Silver e Gold, formando um pipeline ETL completo. No final, os dados consolidados são apresentados em um dashboard.

🏗️ Arquitetura geral:

Selenium → Bronze → Silver → Gold → Dashboard



🧩 1. Ingestão de Dados (Web Scraping com Selenium)

Objetivo: Coletar temperatura, condição do tempo e cidade a cada uma hora.

Fonte: https://www.climatempo.com.br/previsao-do-tempo

Dados a coletar:

  - Cidade;
  - Data e Hora;
  - Temperatura atual;
  - Sensação térmica;
  - Umidade;
  - Condição do tempo (ex: “Ensolarado”, “Nublado”, “Chuva fraca”).

Saída: tabela com dados crus, sem limpeza.


🥉 2. Camada Bronze

Armazenamento dos dados crus do scraping no PostgreSQL.


🥈 3. Camada Silver

Transformações e limpeza dos dados:
  - Remoção de caracteres (“°C”, “%”) e conversão para número;
  - Padronização dos nomes de cidades;
  - Criação de coluna de dia (data);
  - Criação de coluna de hora;
  - Tratamento de valores faltantes;
  - Remoção de outliers (ex: temperatura negativa absurda).


🥇 4. Camada Gold

Métricas e Agregações:
  - Média diária da temperatura por cidade;
  - Média diária de umidade;
  - Contagem de condições do tempo (ex: quantos dias choveu);
  - Classificação do clima do dia: quente, frio, agradável.

Saída: tabela com dados tratados


📊 5. Dashboard (Power BI / Tableau)

Visualizações:
  - Gráfico de linha (evolução da temperatura ao longo dos dias);
  - Mapa por cidade;
  - Card de KPIs: temperatura média do dia, umidade média e condição mais frequente;
  - Distribuição da condição do tempo (pizza ou barras);
  - Classificação do clima (quantos dias quentes, frios etc.).
