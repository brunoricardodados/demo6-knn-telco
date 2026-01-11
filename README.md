# KNN aplicado à Previsão de Churn — Guia Orientado a Negócios

## Visão Geral (PT-BR)

Este repositório apresenta a aplicação do algoritmo **K-Nearest Neighbors (KNN)** em um **cenário realista de churn de clientes no setor de telecomunicações**, com foco em **análise comportamental**, **proximidade entre perfis** e **apoio à decisão de retenção**.

O objetivo é demonstrar como a similaridade entre clientes pode ser usada para **identificar risco de cancelamento** e **priorizar ações comerciais**, sem depender de modelos complexos ou pouco interpretáveis.

---

## Como o KNN é usado para Churn

Neste contexto, o KNN classifica um cliente comparando-o com **outros clientes historicamente semelhantes**, considerando variáveis como:

- Perfil contratual  
- Uso de serviços  
- Tempo de relacionamento  
- Comportamento de consumo  

O churn é inferido a partir do **comportamento dominante entre os vizinhos mais próximos**.

---

## Quando Usar KNN para Previsão de Churn

O KNN é indicado quando:

- Há histórico consistente de clientes
- Clientes semelhantes tendem a ter comportamentos semelhantes
- A empresa precisa entender churn por **perfil**, não só por score
- Interpretabilidade local é relevante para a ação comercial

Aplicações típicas:
- Priorização de retenção
- Ofertas personalizadas
- Identificação de clusters de risco
- Análise exploratória de churn

---

## Quando NÃO Usar

Evite KNN para churn quando:

- O volume de clientes é muito grande
- É necessária predição em tempo real
- As variáveis não estão normalizadas
- O problema exige alta generalização global

---

## Impacto no Negócio

O uso de KNN permite:

- Entender **quem se parece com quem**
- Identificar clientes cercados por perfis de alto churn
- Apoiar decisões de retenção baseadas em comportamento real
- Reduzir ações genéricas e melhorar foco comercial

---

## Perguntas de Negócio que Este Modelo Ajuda a Responder

- Este cliente se parece com outros que cancelaram?
- Quais perfis concentram maior risco de churn?
- Onde concentrar esforços de retenção?
- O churn está associado a comportamento ou contrato?

---

## Observações de Implementação

O notebook aborda:

- Preparação e normalização dos dados
- Aplicação do KNN para classificação de churn
- Avaliação dos resultados
- Interpretação orientada ao negócio

O foco está em **decisão prática**, não apenas em performance técnica.

---

## Referência de Código

- `Demo6_KNN_Telco.ipynb`

---

## Contexto Acadêmico

Material reorganizado e documentado com foco em **aplicação prática em negócios**, como parte de um **Playbook pessoal de Data Science & A.I.**.

---

# KNN Applied to Churn Prediction — Business-Oriented Guide

## Overview (EN)

This repository presents the application of the **K-Nearest Neighbors (KNN)** algorithm in a **realistic customer churn scenario within the telecommunications sector**, focusing on **behavioral analysis**, **profile similarity**, and **decision support for retention strategies**.

The goal is to demonstrate how customer similarity can be used to **identify churn risk** and **prioritize commercial actions**, without relying on complex or low-interpretability models.

---

## How KNN Is Used for Churn

In this context, KNN classifies a customer by comparing them to **historically similar customers**, considering variables such as:

- Contract profile  
- Service usage  
- Customer tenure  
- Consumption behavior  

Churn is inferred based on the **dominant behavior among the nearest neighbors**.

---

## When to Use KNN for Churn Prediction

KNN is recommended when:

- There is a consistent customer history
- Similar customers tend to exhibit similar behaviors
- The business needs to understand churn by **profile**, not just by score
- Local interpretability is important for commercial action

Typical applications include:
- Retention prioritization
- Personalized offers
- Risk cluster identification
- Exploratory churn analysis

---

## When NOT to Use

Avoid using KNN for churn when:

- The customer base is very large
- Real-time prediction is required
- Features are not properly normalized
- The problem demands strong global generalization

---

## Business Impact

Using KNN allows the business to:

- Understand **who resembles whom**
- Identify customers surrounded by high-churn profiles
- Support retention decisions based on real behavior
- Reduce generic actions and improve commercial focus

---

## Business Questions This Model Helps Answer

- Does this customer resemble others who churned?
- Which profiles concentrate the highest churn risk?
- Where should retention efforts be focused?
- Is churn driven more by behavior or by contract structure?

---

## Implementation Notes

The notebook covers:

- Data preparation and normalization
- KNN-based churn classification
- Model evaluation
- Business-oriented interpretation

The focus is on **practical decision-making**, not just technical performance.

---

## Code Reference

- `Demo6_KNN_Telco.ipynb`

---

## Academic Context

Material reorganized and documented with a focus on **business application**, as part of a **personal Data Science & A.I. Playbook**.
