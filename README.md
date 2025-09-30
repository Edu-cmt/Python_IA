# 📊 Previsão de Score de Crédito com Inteligência Artificial

## 📌 Case: Score de Crédito dos Clientes
Você foi contratado por um banco para definir o **score de crédito dos clientes**.  
A tarefa consiste em:
- Analisar os dados de todos os clientes do banco.  
- Criar um modelo de **Inteligência Artificial** capaz de prever automaticamente o score de crédito de um cliente com base em suas informações.  

🔎 O score de crédito pode assumir três categorias:
- **Ruim**
- **Ok**
- **Bom**

---

## 🎯 Objetivo do Projeto
Construir um modelo preditivo que consiga classificar o score de crédito dos clientes de forma **automática e precisa**, auxiliando o banco no processo de análise de risco.

---

## 🛠️ Etapas do Projeto

### 1. Entendimento do Problema
- O objetivo é prever o **score_credito** dos clientes.  
- Variáveis consideradas: profissão, mix de crédito, comportamento de pagamento, entre outras.  

### 2. Preparação dos Dados
- Importação da base `clientes.csv`.  
- Tratamento das colunas categóricas com **LabelEncoder**.  
- Separação das variáveis em **X (features)** e **y (target)**.  

### 3. Criação e Treinamento dos Modelos
Modelos utilizados:
- **Random Forest (Árvore de Decisão)**  
- **K-Nearest Neighbors (KNN)**  

### 4. Avaliação dos Modelos
- Métrica: **Acurácia**.  
- O modelo de **Random Forest** apresentou melhor desempenho.  

### 5. Novas Previsões
- O modelo foi aplicado em `novos_clientes.csv`.  
- Gerou automaticamente o score de crédito previsto para os novos clientes.  

---

## 📚 Tecnologias Utilizadas
- Python 3.x  
- Pandas  
- Scikit-learn  
- Jupyter Notebook / Google Colab  

---

## 🚀 Como Executar

1. Clone o repositório:
   ```bash
   git clone https://github.com/seu-usuario/projeto-score-credito.git

---
### 📈 Resultados Obtidos

Modelo final: Random Forest Classifier.

Melhor acurácia entre os modelos testados.

Score de crédito previsto automaticamente para novos clientes.

---

### 📖 Aprendizados

Preparação de dados para Machine Learning.

Transformação de variáveis categóricas com LabelEncoder.

Treinamento e avaliação de modelos supervisionados.

Aplicação prática de IA em Ciência de Dados.

---

## 🙌 Créditos
Este projeto foi desenvolvido com base no **case proposto pela [Hashtag Treinamentos](https://www.hashtagtreinamentos.com/)**, dentro do curso **Jornada Python**.

