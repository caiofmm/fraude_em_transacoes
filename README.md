# 🔍 Detecção de Fraudes em Transações com Machine Learning

Modelo de classificação desenvolvido em Python para identificar transações financeiras fraudulentas utilizando XGBoost em um dataset altamente desbalanceado.

---

## 📌 Sobre o projeto

Fraudes financeiras representam um dos principais desafios para instituições bancárias e empresas de meios de pagamento. Este projeto desenvolve um pipeline completo de Machine Learning — da exploração dos dados até a avaliação do modelo — com foco em performance em bases desbalanceadas.

O dataset utilizado é o [Credit Card Fraud Detection](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud) (Kaggle/ULB), com 284.807 transações, sendo apenas 0,17% fraudes.

---

## 🛠️ Tecnologias

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-FF6600?style=flat)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=flat&logo=scikit-learn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white)
![Google Colab](https://img.shields.io/badge/Google%20Colab-F9AB00?style=flat&logo=googlecolab&logoColor=white)

---

## 🔄 Pipeline do projeto

1. Importação e exploração do dataset
2. Análise do desbalanceamento de classes
3. Tratamento e preparação dos dados
4. Divisão treino/teste
5. Treinamento com XGBoost
6. Avaliação com Accuracy, Precision, Recall e F1-Score
7. Curva ROC e Precision-Recall
8. Análise de importância das variáveis

---

## 📊 Resultados

O modelo demonstrou boa capacidade de identificar transações fraudulentas mesmo em um cenário de classes altamente desbalanceadas, validando a eficiência do XGBoost para este tipo de problema.

---

## ▶️ Como executar

Abra o notebook diretamente no Google Colab:

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/caiofmm/fraude_em_transacoes/blob/main/Detecção_de_fraudes_em_transações.ipynb)

---

## 👤 Autor

**Caio Moreira**  
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/caiofmm)
