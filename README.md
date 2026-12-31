💳 Detecção de Fraudes em Cartões de Crédito
📌 Sobre o projeto

Projeto de Machine Learning desenvolvido para detectar transações fraudulentas em cartões de crédito, utilizando algoritmos de classificação e técnicas para lidar com dados desbalanceados.

O principal desafio é que as fraudes representam apenas uma pequena parcela das transações. Por isso, a acurácia isoladamente não é suficiente para avaliar um modelo.

O objetivo é identificar o maior número possível de fraudes, mantendo um equilíbrio entre precisão e recall.

📊 Base de dados

Dataset: Credit Card Fraud Detection

A base contém 284.807 transações e 31 colunas.

Time: tempo decorrido desde a primeira transação.
Amount: valor da transação.
Class: variável-alvo.
V1 a V28: variáveis transformadas por PCA.

Classes:

0: transação normal.
1: transação fraudulenta.

Distribuição aproximada:

99,83% de transações normais.
0,17% de transações fraudulentas.
🛠️ Preparação dos dados

Foram realizadas as seguintes etapas:

Carregamento dos dados diretamente pela URL utilizando Pandas.
Análise exploratória.
Transformação do valor com np.log1p.
Padronização com StandardScaler.
Separação entre treino e teste utilizando train_test_split com stratify.
🤖 Modelos utilizados

Foram treinados e comparados três algoritmos:

Regressão Logística.
Random Forest.
XGBoost.

Também foram exploradas técnicas de otimização e balanceamento:

Ajuste do limiar de decisão.
GridSearchCV com seleção pelo recall.
Oversampling.
Undersampling.
📈 Primeira comparação dos modelos

Resultados obtidos na avaliação inicial:

Modelo	Acurácia	Precisão	Recall	F1-score
Regressão Logística	97,41%	5,77%	91,84%	10,86%
XGBoost	99,67%	32,58%	87,76%	47,51%
Random Forest	99,95%	96,10%	75,51%	84,57%
Interpretação

A Regressão Logística apresentou o maior recall, identificando uma proporção maior das fraudes reais.

O Random Forest apresentou a maior precisão e o melhor F1-score na comparação inicial, demonstrando maior equilíbrio entre precisão e recall.

O XGBoost apresentou resultados intermediários.

Esses resultados mostram que a escolha do modelo depende do objetivo da análise e do custo associado aos falsos positivos e às fraudes não identificadas.

⚙️ Otimização

Foi utilizado GridSearchCV para testar diferentes configurações do Random Forest.

Configuração selecionada:

n_estimators: 50.
max_depth: 10.
Critério de seleção: recall.
Validação cruzada: 2 divisões.

Recall médio obtido na validação: 76,14%.

🔍 Explicabilidade

Foi explorada a biblioteca SHAP para interpretar a influência das variáveis nas previsões do modelo.

A análise busca identificar quais atributos mais contribuíram para as classificações de fraude.

As variáveis V1 a V28 são componentes transformados por PCA, portanto não possuem interpretação financeira direta.

📏 Métricas utilizadas
Precisão: proporção de alertas de fraude que realmente eram fraudes.
Recall: proporção de fraudes reais identificadas.
F1-score: equilíbrio entre precisão e recall.
Acurácia: proporção total de classificações corretas.

O recall recebeu atenção especial devido ao alto desbalanceamento da base.

💻 Tecnologias utilizadas
Python
Google Colab
Pandas
NumPy
Matplotlib
Seaborn
Scikit-learn
XGBoost
Imbalanced-learn
SHAP
📚 Aprendizados

Durante o desenvolvimento do projeto, foram praticados:

Análise de dados desbalanceados.
Treinamento de modelos de classificação.
Comparação de métricas.
Ajuste de hiperparâmetros.
Técnicas de balanceamento.
Explicabilidade de modelos de Machine Learning.
📁 Arquivos do projeto
deteccao_fraudes_cartao_credito.ipynb: notebook com o desenvolvimento e os experimentos.
comparacao_modelos.csv: tabela de comparação dos modelos.
👩‍💻 Conclusão

O projeto demonstrou que, em problemas de detecção de fraudes, a acurácia não deve ser utilizada isoladamente.

A análise de precisão, recall e F1-score permite compreender melhor o comportamento dos modelos e tomar decisões mais adequadas para problemas com classes desbalanceadas.
