# Bank Marketing Segmentation Analysis

## Live Notebook

[https://nbviewer.org/github/wswebmarketing/bank-marketing-segmentation-analysis/blob/main/bank_marketing_segmentation_analysis.ipynb]

## Customer Conversion Intelligence and Marketing Analytics

Strategic exploratory data analysis focused on understanding customer conversion behavior in banking marketing campaigns.

This project combines exploratory analysis, customer segmentation, clustering, and predictive modeling to identify behavioral, demographic, and operational factors associated with customer conversion.

The analysis aims to support data-driven marketing decisions, campaign optimization, and customer segmentation strategies.

# [PT-BR]

## Resumo

Este projeto apresenta uma análise exploratória de dados (EDA) voltada para compreensão dos fatores que influenciam a conversão de clientes em campanhas de marketing bancário.

A análise combina:

- estatística aplicada;
- segmentação de clientes;
- clusterização;
- modelagem preditiva;
- inteligência orientada a marketing.

O objetivo é transformar dados comportamentais e financeiros em insights acionáveis para campanhas de marketing mais eficientes.

## Problema de Negócio

Instituições financeiras frequentemente enfrentam dificuldades para identificar quais perfis de clientes possuem maior probabilidade de conversão.

Campanhas mal segmentadas aumentam:

- custos operacionais;
- desperdício de contatos;
- baixa eficiência comercial;
- baixa taxa de conversão.

Este projeto busca identificar padrões relacionados à conversão para auxiliar:

- segmentação de clientes;
- otimização de campanhas;
- priorização de leads;
- melhoria da eficiência comercial.

## Objetivo da Análise

A análise busca responder perguntas estratégicas como:

- Quais perfis possuem maior taxa de conversão?
- Como fatores demográficos influenciam campanhas?
- Qual canal de contato possui maior eficiência?
- Como saldo bancário e duração do contato impactam a conversão?
- Quais grupos apresentam maior potencial comercial?
- É possível identificar padrões de conversão através de clusterização?

## Estrutura dos Dados

A base contém informações relacionadas a:

- perfil demográfico;
- comportamento financeiro;
- campanhas de marketing;
- duração de contatos;
- canais de comunicação;
- conversão de clientes.

## Principais Análises Realizadas

### Taxa Geral de Conversão

A análise identificou um cenário típico de desbalanceamento:

- 88,30% → não converteram;
- 11,70% → converteram.

### Conversão por Profissão

Os grupos com maior taxa de conversão foram:

- estudantes;
- aposentados;
- administradores.

Os segmentos com menor conversão foram:

- blue-collar;
- empreendedores;
- donas de casa.

### Conversão por Estado Civil

Clientes solteiros apresentaram maior taxa de conversão em comparação aos demais grupos.

### Conversão por Escolaridade

Clientes com ensino superior apresentaram maior probabilidade de conversão.

### Conversão por Meio de Contato

O canal mobile apresentou melhor desempenho de conversão.

### Duração das Ligações

Clientes convertidos apresentaram duração média significativamente maior nas ligações.

### Número Médio de Contatos

Clientes convertidos exigiram menor quantidade média de contatos.

### Relação entre Saldo Bancário e Conversão

Clientes com maior saldo apresentaram maior probabilidade de conversão.

## Clusterização de Clientes

Foi aplicada clisterização utilizando K-Means para identificação de padrões comportamentais.

### Principais Resultados

O cluster com maior taxa de conversão apresentou:

- maior duração média de contato;
- maior engajamento;
- maior potencial comercial.

## Modelagem Preditiva

Foi desenvolvido um modelo de regressão logística para previsão de conversão.

### Variáveis Utilizadas

- idade;
- saldo bancário;
- duração do contato;
- quantidade de campanhas.

## Performance do Modelo

Accuracy: 88,58%

### Principais Insights do Modelo

As variáveis com maior impacto na conversão foram:

- quantidade de contatos;
- idade;
- duração das ligações.

## Lead Scoring

O projeto também implementa um modelo simples de classificação de leads:

| Categoria | Interpretação |
|:---:|:---:|
| High Priority | Alta probabilidade de conversão |
| Medium Priority | Potencial moderado |
| Low Priority | Baixa probabilidade de conversão |

## Tecnologias Utilizadas

- Python
- Pandas
- Matplotlib
- Seaborn
- Scikit-Learn

## Estrutura Analítica

O projeto combina múltiplas abordagens analíticas:

- análise exploratória;
- segmentação;
- clusterização;
- modelagem preditiva;
- lead scoring.

Essa abordagem permite transformar dados em inteligência orientada a decisão.

## Principais Insights

Os principais fatores associados à conversão foram:

- perfil profissional;
- estado civil;
- escolaridade;
- saldo bancário;
- canal de comunicação;
- frequência de contatos.

## Conclusão

A análise identificou padrões relevantes relacionados à conversão de clientes em campanhas bancárias.

Os resultados demonstram como técnicas de análise de dados e modelagem podem auxiliar:

- otimização de campanhas;
- segmentação de clientes;
- melhoria da eficiência comercial;
- priorização de leads;
- aumento da conversão.

## Sobre a WS - Web Marketing

A WS - Web Marketing atua na interseção entre marketing, dados e tecnologia (MarTech), desenvolvendo soluções analíticas orientadas a inteligência de mercado, crescimento sustentável e tomada de decisão baseada em dados.

Este projeto representa um case de Marketing Analytics e Customer Intelligence.

# [EN]

## Summary

This project presents an exploratory data analysis (EDA) focused on understanding customer conversion behavior marketing campaigns.

The analysis combines:

- applied statistics;
- customer segmentation;
- clustering;
- predictive modeling;
- marketing-oriented intelligence.

The objective is to transform behavioral and financial data into actionable marketing insights.

## Business Problem

Financial institutions often struggle to identify which customer profiles present the highest probability of conversion.

Poorly segmented campaigns increase:

- operational costs;
- contact inefficiency;
- low campaign performance;
- low conversion rates.

This project aims to identify conversion-related patterns to support:

- customer segmentation;
- campaign optimization;
- lead prioritization;
- commercial efficiency improvement.

## Analysis Objective

The analysis seeks to answer strategic questions such as:

- Which customer profiles convert the most?
- How do demographic factors influence campaigns?
- Which communication channel performs better?
- How do financial balance and call duration impact conversion?
- Can behavioral patterns be identified through clustering?

## Main Analyses

### Overall Conversion Rate

The dataset presents a class imbalance scenario:

- 88,30% → non-converted;
- 11,70% → converted.

### Conversion by Job

The highest conversion groups were:

- students;
- retired clients;
- administrators.

### Conversion by Marital Status

Single customers showed higher conversion rates.

### Conversion by Contact Method

Mobile communication showed better conversion performance.

### Call Duration Analysis

Converted customers presented significantly longer average call durations.

## Customer Clustering

K-Means clustering was applied to identify behavioral patterns.

The highest-performing cluster showed:

- longer call duration;
- higher engagement;
- stronger conversion potential.

## Predictive Modeling

A logistic regression model was developed to predict conversion probability.

**Model Accuracy**: 88,58%

## Lead Scoring

The project also implements a simple lead scoring model:

| Category | Interpretation |
|:---:|:---:|
| High Priority | High conversion probability |
| Medium Priority | Moderate potential |
| Low Priority | Low conversion probability |

## Technologies Used

- Python
- Pandas
- Matplotlib
- Seaborn
- Scikit-Learn

## Key Insights

The main factors associated with conversion were:

- professional profile;
- marital status;
- education level;
- call duration;
- financial balance;
- communication channel;
- contact frequency.

## Conclusion

The analysis identified relevant behavioral and operational patterns associated with customer conversion.

The generated insights may support:

- campaign optimization;
- customer segmentation;
- lead prioritization;
- conversion improvement;
- operational efficiency.

## About WS - Web Marketing

WS - Web Marketing operates at the intersection of marketing, data, and technology (MarTech), developing analytical solutions focused on market intelligence, sustainable growth, and data-driven decision-making.

This repository represents a Marketing Analytics and Customer Intelligence showcase project.