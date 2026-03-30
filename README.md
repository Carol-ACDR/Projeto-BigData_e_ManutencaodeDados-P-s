# 📊 Projeto de Mineração de Dados

Este projeto tem como objetivo analisar a relação entre o desenvolvimento socioeconômico dos municípios de Santa Catarina e os níveis de violência, com foco nas taxas de homicídio.

Foram utilizados dados públicos oficiais para investigar possíveis correlações entre indicadores sociais e criminalidade, além da proposta de um pipeline de dados em AWS para automatizar a coleta e o processamento das informações.

## 🎯 Objetivo
- Analisar a relação entre IFDM e homicídios
- Explorar padrões nos municípios de Santa Catarina
- Realizar análises estatísticas e correlacionais
- Gerar insights para políticas públicas
- Propor pipeline de dados em AWS

## 🛠️ Tecnologias utilizadas
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- AWS (S3, Lambda, Glue, Athena, QuickSight)

## 📁 Fontes de dados
- Atlas da Violência (IPEA)
- IFDM (FIRJAN)
- Estimativas Populacionais (IBGE)

## 📊 Análises realizadas
- Tratamento e integração dos datasets
- Análise exploratória de dados
- Correlação de Spearman
- Avaliação por grupos específicos
- Análise temporal (2013–2022)
- Pipeline de dados em nuvem

## ☁️ Pipeline proposto
- EventBridge Scheduler
- AWS Lambda
- S3 Raw (Bronze)
- AWS Glue
- S3 Curated (Silver)
- Data Catalog + Crawler
- Athena + QuickSight

## 📌 Principais insights
- Correlações fracas entre IFDM e homicídios
- Educação e saúde sem associação forte
- Emprego e renda com leve correlação positiva
- Diferenças relevantes entre grupos analisados

## 🚀 Resultado
O projeto mostra como técnicas de mineração de dados e análise estatística podem apoiar a compreensão de fenômenos sociais complexos e auxiliar na formulação de políticas públicas.
