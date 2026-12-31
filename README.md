Detecção de Fraudes em Cartões de Crédito
Sobre o projeto

Projeto de Machine Learning desenvolvido para identificar transações fraudulentas em cartões de crédito.

O principal desafio é o desbalanceamento dos dados: aproximadamente 99,83% das transações são normais e apenas 0,17% são fraudulentas.

Por isso, a acurácia não é suficiente para avaliar os modelos. O foco está principalmente no recall, na precisão e no F1-score da classe fraude.

Base de dados

Dataset: Credit Card Fraud Detection

A base contém 284.807 transações.

Class = 0: transação normal.
Class = 1: transação fraudulenta.
Time: momento da transação.
Amount: valor da transação.
V1 a V28: variáveis transformadas por PCA.
Preparação dos dados
Carregamento com Pandas diretamente pela URL.
Análise exploratória.
Transformação do valor com np.log1p.
Padronização com StandardScaler.
Separação entre treino e teste com stratify.
Modelos utilizados
Regressão Logística.
Random Forest.
XGBoost.
Técnicas exploradas
Classificação com pesos para classes desbalanceadas.
Ajuste do limiar de decisão.
GridSearchCV.
Oversampling.
Undersampling.
Explicabilidade com SHAP.
Métricas de avaliação
Precisão.
Recall.
F1-score.
Acurácia.
Curva ROC.
Curva Precision-Recall.
Resultados

Os resultados numéricos e os gráficos estão documentados no notebook do projeto.

A comparação dos modelos considera principalmente a capacidade de identificar transações fraudulentas.

Tecnologias
Python
Pandas
NumPy
Scikit-learn
XGBoost
Imbalanced-learn
SHAP
Google Colab
Aprendizados

O projeto permitiu praticar o tratamento de dados desbalanceados, treinamento de modelos de classificação, comparação de métricas e explicabilidade de Machine Learning.
