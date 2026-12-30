# Detecção de fraude em cartão de crédito

## O problema

Este projeto busca detectar fraudes em transações de cartão de crédito.
As fraudes são raras, apenas 0,17% das transações, e por isso a acurácia
engana: um modelo que responde "não é fraude" para tudo acerta 99,83% das
vezes, mas não encontra nenhuma fraude. Por isso, avaliei os modelos pelo
recall, pela precisão e pelo F1 da classe de fraude.

Notebook: [deteccao_fraude.ipynb](deteccao_fraude.ipynb)

Base de dados (lida direto pelo link):
https://storage.googleapis.com/download.tensorflow.org/data/creditcard.csv

## Preparação dos dados

- Removi 1.081 linhas repetidas, para evitar cópias no treino e no teste.
- Apliquei logaritmo em `Amount` (`log1p`), para reduzir o efeito de
  valores muito altos.
- Separei 80% para treino e 20% para teste, com `stratify` para manter a
  proporção de fraudes.
- Padronizei os dados dentro de um Pipeline nos modelos que usaram essa
  etapa, ajustando a escala só com o treino.

## Comparação dos modelos

Resultados da classe de fraude no teste (95 fraudes):

| Modelo | Recall | Precisão | F1 |
|---|---|---|---|
| Regressão logística | 0,589 | 0,848 | 0,696 |
| Random Forest | 0,705 | 0,971 | 0,817 |
| XGBoost | 0,779 | 0,974 | 0,865 |

Escolhi o XGBoost pelo equilíbrio entre fraudes detectadas e alarmes
falsos: encontrou 74 das 95 fraudes, com apenas 2 alarmes falsos.

Na validação cruzada (3 divisões do treino), ele também teve o maior
recall (0,807) e F1 (0,851). O Random Forest teve a maior precisão (0,949).

Também testei um XGBoost ajustado com GridSearchCV. No teste, ele detectou
5 fraudes a mais, mas gerou 40 alarmes falsos a mais. Só compensaria se
cada alarme custasse menos de 11,09 (na unidade de `Amount`). Como esse
custo é desconhecido, mantive o XGBoost sem ajuste.

## Impacto financeiro

Em valor, o XGBoost detectou cerca de 74% do montante fraudado no teste
(10.973,75 de 14.766,31). As 21 fraudes não detectadas somam 3.792,56.

## Limiar de decisão e SHAP

Testei baixar o limiar de 0,5 para 0,3 em um modelo XGBoost de validação,
mas mantive 0,5: o recall não mudou (0,855) e os alarmes falsos subiram
de 3 para 6.

Na transação analisada com SHAP, o que mais empurrou para fraude foi a
V14, seguida da V10 e da V12. Não é possível dizer o que elas representam
porque foram transformadas por PCA para proteger a privacidade.

Na curva ROC, o XGBoost teve a maior AUC (0,97), seguido da regressão
logística (0,95) e do Random Forest (0,92). Na importância geral das
variáveis, a V14 se destacou, seguida da V4 e da V12.

## O que mudei em relação à aula

- Removi as linhas repetidas.
- Padronizei depois de separar os dados, para o teste não influenciar
  o treino.
- Comparei os limiares em uma validação, preservando o teste.
- Usei validação cruzada, para não depender de uma única divisão.
- Calculei o valor das fraudes detectadas e o custo de equilíbrio dos
  alarmes falsos.

## Limitações e próximos passos

- A escolha final do modelo considerou o resultado no teste, então o
  desempenho em dados novos pode ser pior.
- Não conheço o custo real de um alarme falso.
- Próximos passos: testar undersampling e oversampling, e investigar as
  fraudes de maior valor que escaparam.
