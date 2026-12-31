
# 💳 Detecção de Fraudes em Cartões de Crédito

**Projeto de Machine Learning | Python | Scikit-learn | XGBoost | SHAP**

---

## 📌 1. Sobre o Projeto

Este projeto tem como objetivo desenvolver modelos de Machine Learning capazes de identificar transações fraudulentas em cartões de crédito.

O principal desafio é o forte desbalanceamento dos dados: aproximadamente 99,83% das transações são normais e apenas 0,17% são fraudulentas.

Por esse motivo, a acurácia não deve ser utilizada isoladamente para avaliar os modelos.

O foco principal é identificar fraudes, considerando especialmente as métricas de precisão, recall e F1-score.

---

## 📊 2. Base de Dados

Foi utilizado o dataset público **Credit Card Fraud Detection**.

🔗 [Acessar dataset](https://storage.googleapis.com/download.tensorflow.org/data/creditcard.csv)

**Características da base:**

| Característica | Descrição |
|:---|---:|
| Total de transações | 284.807 |
| Total de colunas originais | 31 |
| Transações normais | 99,83% |
| Transações fraudulentas | 0,17% |
| Variável-alvo | Class |

**Descrição das variáveis:**

- `Time`: tempo decorrido desde a primeira transação.
- `Amount`: valor da transação.
- `Class`: classificação da transação.
- `V1` até `V28`: variáveis transformadas por PCA para preservar a privacidade.

**Classificação:**

- `0` = Transação normal.
- `1` = Transação fraudulenta.

---

## 🔎 3. Análise Exploratória

A análise exploratória foi realizada utilizando Pandas e ferramentas de visualização.

Foram analisados:

- Estrutura e dimensões da base.
- Primeiras linhas do dataset.
- Distribuição das classes.
- Quantidade de transações fraudulentas e normais.
- Proporção de fraudes em relação ao total.

A análise confirmou o forte desbalanceamento da base.

Esse cenário demonstra por que um modelo que classifica todas as transações como normais pode apresentar alta acurácia, mas não ser eficiente na identificação de fraudes.

---

## ⚙️ 4. Preparação dos Dados

Foram realizadas as seguintes etapas:

**1. Transformação do valor**

Aplicação de `np.log1p` na variável `Amount`, reduzindo a assimetria da distribuição dos valores.

**2. Padronização**

Utilização do `StandardScaler`, do Scikit-learn, para padronizar as variáveis numéricas.

**3. Separação dos dados**

Divisão entre treinamento e teste utilizando `train_test_split`, com `stratify=y` para preservar a proporção das classes.

**4. Prevenção de vazamento de dados**

O scaler foi ajustado utilizando os dados de treinamento e posteriormente aplicado aos dados de teste.

---

## 🤖 5. Modelos de Machine Learning

Foram utilizados três algoritmos principais:

### Regressão Logística

Utilizada como modelo baseline para estabelecer uma referência inicial de desempenho.

### Random Forest

Modelo baseado em conjunto de árvores de decisão, utilizando `class_weight='balanced'` para dar maior importância à classe minoritária.

### XGBoost

Algoritmo de boosting utilizado para comparar o desempenho com os demais modelos, considerando o desbalanceamento por meio de `scale_pos_weight`.

---

## 📈 6. Comparação Inicial dos Modelos

Resultados obtidos na primeira avaliação:

| Modelo | Acurácia | Precisão | Recall | F1-score |
|:---|---:|---:|---:|---:|
| Regressão Logística | 97,41% | 5,77% | 91,84% | 10,86% |
| XGBoost | 99,67% | 32,58% | 87,76% | 47,51% |
| Random Forest | 99,95% | 96,10% | 75,51% | 84,57% |

### Interpretação dos resultados

**Regressão Logística:** apresentou o maior recall inicial, identificando uma proporção elevada das fraudes reais. Entretanto, apresentou baixa precisão, indicando muitos falsos positivos.

**XGBoost:** apresentou desempenho intermediário, com equilíbrio entre a identificação de fraudes e a quantidade de alertas incorretos.

**Random Forest:** apresentou a maior precisão e o maior F1-score na comparação inicial.

Os resultados mostram que não basta buscar a maior acurácia. É necessário considerar o objetivo da aplicação e os custos dos diferentes tipos de erro.

---

## 🎯 7. Ajuste do Limiar de Decisão

Foi explorada a alteração do limiar de classificação do XGBoost.

O limiar padrão é 0,5. Também foi testado o limiar de 0,3, com o objetivo de identificar mais transações potencialmente fraudulentas.

A redução do limiar pode aumentar o recall, mas também pode elevar a quantidade de falsos positivos.

A escolha definitiva deve considerar o equilíbrio entre a detecção de fraudes e os alertas incorretos.

---

## 🔧 8. Otimização com GridSearchCV

Foi utilizado o GridSearchCV para buscar configurações mais adequadas para o Random Forest.

**Parâmetros avaliados:**

| Parâmetro | Valores testados |
|:---|:---|
| n_estimators | 50 e 100 |
| max_depth | 10 |
| Validação cruzada | 2 divisões |
| Critério de seleção | Recall |

**Melhores parâmetros encontrados:**

| Parâmetro | Resultado |
|:---|---:|
| n_estimators | 50 |
| max_depth | 10 |

**Recall médio na validação: 76,14%.**

A otimização foi orientada pelo recall, considerando a importância de identificar a classe minoritária.

---

## ⚖️ 9. Técnicas de Balanceamento

Também foram exploradas técnicas para lidar com o desbalanceamento.

### Oversampling

Aumenta a representação da classe minoritária por meio da repetição aleatória de exemplos fraudulentos.

### Undersampling

Reduz a quantidade de exemplos da classe majoritária, buscando equilibrar a representação entre as classes.

A comparação dessas técnicas permite analisar como diferentes estratégias influenciam o desempenho dos modelos.

---

## 🔍 10. Explicabilidade com SHAP

Foi explorada a biblioteca SHAP para interpretar as decisões do modelo XGBoost.

O objetivo é compreender quais variáveis contribuíram mais para as classificações realizadas.

A análise permite observar:

- Importância relativa das variáveis.
- Influência dos atributos nas previsões.
- Contribuição das variáveis para as decisões do modelo.

Como as variáveis V1 a V28 foram transformadas por PCA, seus significados originais não estão diretamente disponíveis.

A análise SHAP ajuda a compreender o comportamento do modelo, mas não demonstra causalidade.

### Visualização da importância das variáveis

O gráfico abaixo apresenta a contribuição das variáveis nas previsões realizadas pelo modelo.

![Gráfico SHAP](grafico_shap.png)

O SHAP foi utilizado para compreender como as variáveis influenciam as previsões do modelo. A análise permite identificar quais atributos apresentam maior contribuição para as classificações de fraude.

Como as variáveis V1 a V28 passaram por transformação PCA, não é possível atribuir diretamente a elas significados financeiros específicos. Portanto, a interpretação considera sua influência estatística nas previsões do modelo.


---

## 📏 11. Métricas de Avaliação

| Métrica | Significado |
|:---|:---|
| Acurácia | Proporção total de classificações corretas. |
| Precisão | Proporção de alertas de fraude que realmente eram fraudes. |
| Recall | Proporção das fraudes reais identificadas. |
| F1-score | Equilíbrio entre precisão e recall. |

O recall recebeu atenção especial porque, em um problema de detecção de fraudes, deixar uma transação fraudulenta passar pode representar um prejuízo financeiro.

Entretanto, a precisão também é importante, pois muitos falsos positivos podem gerar custos operacionais e bloquear transações legítimas.

---

## 💻 12. Tecnologias Utilizadas

| Tecnologia | Aplicação |
|:---|:---|
| Python | Linguagem de programação |
| Google Colab | Ambiente de desenvolvimento |
| Pandas | Manipulação de dados |
| NumPy | Operações numéricas |
| Matplotlib | Visualização de dados |
| Seaborn | Visualização estatística |
| Scikit-learn | Modelagem e avaliação |
| XGBoost | Algoritmo de classificação |
| Imbalanced-learn | Técnicas de balanceamento |
| SHAP | Explicabilidade dos modelos |

---

## 📁 13. Estrutura do Repositório

```text
deteccao-fraudes-cartao-credito/
│
├── README.md
├── deteccao_fraudes_cartao_credito.ipynb
└── comparacao_modelos.csv
```

O dataset original não está armazenado no repositório. Ele é carregado diretamente pela URL disponibilizada na fonte dos dados.

---

## 📚 14. Aprendizados

Durante o desenvolvimento deste projeto, foram praticados conceitos importantes de Ciência de Dados e Machine Learning:

- Análise exploratória de dados.
- Tratamento de dados desbalanceados.
- Preparação e padronização de variáveis.
- Treinamento de modelos de classificação.
- Comparação de algoritmos.
- Avaliação por métricas específicas da classe minoritária.
- Otimização de hiperparâmetros.
- Ajuste do limiar de decisão.
- Interpretabilidade de modelos com SHAP.

---

## 🏁 15. Conclusão

O desenvolvimento deste projeto demonstrou que a detecção de fraudes exige uma avaliação cuidadosa dos modelos, principalmente quando existe um forte desbalanceamento entre as classes.

A acurácia isolada pode transmitir uma impressão equivocada de desempenho.

Por isso, métricas como precisão, recall e F1-score são fundamentais para compreender a capacidade de identificação das transações fraudulentas.

O projeto proporcionou experiência prática com um problema real de classificação, desde a preparação dos dados até a avaliação e interpretação dos modelos.

---

**Projeto desenvolvido como desafio prático de Machine Learning.**
