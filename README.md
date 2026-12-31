💳 DETECÇÃO DE FRAUDES EM CARTÕES DE CRÉDITO
Projeto de Machine Learning | Python | Scikit-learn | XGBoost | SHAP
📌 1. APRESENTAÇÃO DO PROJETO

Este projeto tem como objetivo desenvolver modelos de Machine Learning capazes de identificar transações fraudulentas em cartões de crédito.

A detecção de fraudes é um desafio importante na área financeira, principalmente porque as transações fraudulentas representam uma parcela muito pequena do total de operações realizadas.

O grande desafio deste projeto é trabalhar com uma base de dados altamente desbalanceada, na qual aproximadamente 99,83% das transações são normais e apenas 0,17% são fraudulentas.

Por esse motivo, a acurácia não pode ser utilizada como única métrica de avaliação.

O foco principal é identificar o maior número possível de fraudes, analisando principalmente o recall, a precisão e o F1-score.

📊 2. BASE DE DADOS

Foi utilizado o dataset público Credit Card Fraud Detection, disponibilizado pelo TensorFlow.

🔗 Acessar dataset

Características da base:

Característica	Descrição
Total de transações	284.807
Total de colunas originais	31
Transações normais	99,83%
Transações fraudulentas	0,17%
Variável-alvo	Class

Descrição das principais variáveis:

Time: tempo decorrido desde a primeira transação.
Amount: valor da transação.
Class: classificação da transação.
V1 até V28: variáveis transformadas por PCA para preservar a privacidade dos dados.

Classificação:

0 = Transação normal.
1 = Transação fraudulenta.
🔎 3. ANÁLISE EXPLORATÓRIA

Na primeira etapa, foi realizada a exploração dos dados utilizando Pandas e ferramentas de visualização.

Foram analisados:

Estrutura e dimensões da base.
Primeiras linhas do dataset.
Distribuição das classes.
Quantidade de transações fraudulentas e normais.
Proporção das fraudes em relação ao total.

A análise confirmou o forte desbalanceamento da base.

Esse cenário demonstra por que um modelo que classifica todas as transações como normais pode apresentar uma acurácia elevada, mas ser completamente ineficiente na identificação de fraudes.

⚙️ 4. PREPARAÇÃO DOS DADOS

Foram realizadas as seguintes etapas de preparação:

1. Transformação do valor

Foi aplicada a transformação logarítmica utilizando np.log1p na variável Amount, reduzindo a assimetria da distribuição dos valores.

2. Padronização

Foi utilizado o StandardScaler, do Scikit-learn, para padronizar as variáveis numéricas.

3. Separação dos dados

A base foi dividida em treinamento e teste utilizando train_test_split.

Foi utilizado stratify=y para preservar a proporção de fraudes nas duas divisões.

4. Prevenção de vazamento de dados

O scaler foi ajustado com os dados de treinamento e posteriormente aplicado aos dados de teste.

🤖 5. MODELOS DE MACHINE LEARNING

Foram utilizados três algoritmos principais:

Regressão Logística

Utilizada como modelo baseline para estabelecer uma referência inicial de desempenho.

Random Forest

Modelo baseado em conjunto de árvores de decisão, utilizando class_weight='balanced' para dar maior importância à classe minoritária.

XGBoost

Algoritmo de boosting utilizado para comparar o desempenho com os demais modelos, considerando o desbalanceamento por meio de scale_pos_weight.

📈 6. COMPARAÇÃO DOS MODELOS

Resultados da primeira avaliação realizada no conjunto de teste:

Modelo	Acurácia	Precisão	Recall	F1-score
Regressão Logística	97,41%	5,77%	91,84%	10,86%
XGBoost	99,67%	32,58%	87,76%	47,51%
Random Forest	99,95%	96,10%	75,51%	84,57%
Interpretação dos resultados

Regressão Logística:

Apresentou o maior recall inicial, identificando uma proporção elevada das fraudes reais. Entretanto, apresentou baixa precisão, indicando muitos falsos positivos.

XGBoost:

Apresentou desempenho intermediário, com equilíbrio entre a identificação de fraudes e a quantidade de alertas incorretos.

Random Forest:

Apresentou a maior precisão e o maior F1-score na comparação inicial, demonstrando melhor equilíbrio entre precisão e recall.

Os resultados mostram que não basta buscar a maior acurácia: é necessário considerar o objetivo da aplicação e os custos dos diferentes tipos de erro.

🎯 7. AJUSTE DO LIMIAR DE DECISÃO

Foi explorada a alteração do limiar de classificação do modelo XGBoost.

Inicialmente, o limiar padrão é 0,5.

Também foi testado o limiar de 0,3, com o objetivo de identificar mais transações potencialmente fraudulentas.

A redução do limiar pode aumentar o recall, mas também pode elevar a quantidade de falsos positivos.

A escolha do limiar deve considerar o equilíbrio entre a detecção de fraudes e os alertas incorretos.

🔧 8. OTIMIZAÇÃO COM GRIDSEARCHCV

Foi utilizado o GridSearchCV para buscar configurações mais adequadas para o Random Forest.

Parâmetros avaliados:

Parâmetro	Valores testados
n_estimators	50 e 100
max_depth	10
cv	2
scoring	recall

Melhores parâmetros encontrados:

Parâmetro	Resultado
n_estimators	50
max_depth	10

Recall médio na validação: 76,14%.

A otimização foi orientada pelo recall, considerando a importância de identificar a classe minoritária.

⚖️ 9. TÉCNICAS DE BALANCEAMENTO

Também foram exploradas técnicas para lidar com o desbalanceamento.

Oversampling

Aumenta a representação da classe minoritária por meio da geração de novas amostras, neste projeto utilizando repetição aleatória de exemplos fraudulentos.

Undersampling

Reduz a quantidade de exemplos da classe majoritária, buscando equilibrar a representação entre as classes.

A comparação entre essas técnicas permite analisar como diferentes estratégias de balanceamento influenciam o desempenho dos modelos.

🔍 10. EXPLICABILIDADE COM SHAP

Foi explorada a biblioteca SHAP para interpretar as decisões do modelo XGBoost.

O objetivo é compreender quais variáveis contribuíram mais para as classificações realizadas.

O gráfico SHAP permite observar:

Importância relativa das variáveis.
Influência dos atributos nas previsões.
Contribuição das variáveis para as decisões individuais e gerais.

Como as variáveis V1 a V28 foram transformadas por PCA, seus significados originais não estão diretamente disponíveis.

A análise SHAP ajuda a compreender o comportamento do modelo, mas não demonstra causalidade.

📏 11. MÉTRICAS DE AVALIAÇÃO

Foram utilizadas as seguintes métricas:

Métrica	Significado
Acurácia	Proporção total de classificações corretas
Precisão	Proporção de alertas de fraude que realmente eram fraudes
Recall	Proporção das fraudes reais identificadas
F1-score	Equilíbrio entre precisão e recall

Por que o recall é tão importante?

Em um problema de detecção de fraudes, deixar uma transação fraudulenta passar pode representar um prejuízo financeiro.

Por isso, identificar a maior quantidade possível de fraudes é um dos principais objetivos do projeto.

Entretanto, a precisão também é importante, pois muitos falsos positivos podem gerar custos operacionais e bloquear transações legítimas.

💻 12. TECNOLOGIAS UTILIZADAS
Tecnologia	Aplicação
Python	Linguagem de programação
Google Colab	Ambiente de desenvolvimento
Pandas	Manipulação de dados
NumPy	Operações numéricas
Matplotlib	Visualização de dados
Seaborn	Visualização estatística
Scikit-learn	Modelagem e avaliação
XGBoost	Algoritmo de classificação
Imbalanced-learn	Técnicas de balanceamento
SHAP	Explicabilidade dos modelos
📁 13. ESTRUTURA DO REPOSITÓRIO
text
deteccao-fraudes-cartao-credito/
│
├── README.md
├── deteccao_fraudes_cartao_credito.ipynb
└── comparacao_modelos.csv


O dataset original não está armazenado no repositório. Ele é carregado diretamente pela URL disponibilizada na fonte dos dados.

📚 14. APRENDIZADOS

Durante o desenvolvimento deste projeto, foram praticados conceitos importantes de Ciência de Dados e Machine Learning:

Análise exploratória de dados.
Tratamento de dados desbalanceados.
Preparação e padronização de variáveis.
Treinamento de modelos de classificação.
Comparação de algoritmos.
Avaliação por métricas específicas da classe minoritária.
Otimização de hiperparâmetros.
Ajuste de limiar de decisão.
Interpretabilidade de modelos com SHAP.
🏁 15. CONCLUSÃO

O desenvolvimento deste projeto demonstrou que a detecção de fraudes exige uma avaliação cuidadosa dos modelos, principalmente quando existe um forte desbalanceamento entre as classes.

A acurácia isolada pode transmitir uma impressão equivocada de desempenho.

Por isso, métricas como precisão, recall e F1-score são fundamentais para compreender a capacidade de identificação das transações fraudulentas.

O projeto proporcionou experiência prática com um problema real de classificação, desde a preparação dos dados até a avaliação e interpretação dos modelos.

Projeto desenvolvido como desafio prático de Machine Learning.
