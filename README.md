# Detecção de Anomalias em Transações Financeiras

Projeto desenvolvido como desafio prático da DIO para identificar transações fraudulentas em cartões de crédito utilizando Machine Learning e explicabilidade de modelos.

## Etapas Realizadas
* **Pré-processamento:** Padronização de variáveis (`Time` e `Amount`) e divisão estratificada de treino e teste devido ao forte desbalanceamento das classes.
* **Modelagem:** Treinamento e comparação entre Regressão Logística e Random Forest com ajuste de limiar de decisão.
* **Explicabilidade (SHAP):** Análise das variáveis de maior impacto nas decisões do modelo (`V14`, `V12`, `V4` e `V10`).

## Resultados Obtidos
* **Regressão Logística:** Precision `0.0581` | Recall `0.9184` | F1-Score `0.1094`
* **Random Forest (Limiar 0.5):** Precision `0.8438` | Recall `0.8265` | F1-Score `0.8351`
* **Random Forest (Limiar 0.7):** Precision `0.9398` | Recall `0.7959` | F1-Score `0.8619`
*