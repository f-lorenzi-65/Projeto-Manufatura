# Otimização de Desempenho em Sistemas de Manufatura

Projeto desenvolvido para a disciplina de **Ciência de Dados II** (ICT-UNIFESP), com foco na análise operacional de sistemas de manufatura híbrida por meio de técnicas de Machine Learning supervisionado e não supervisionado.

---

## Objetivo

O projeto busca compreender os fatores que influenciam o desempenho produtivo em ambientes industriais e identificar padrões operacionais capazes de auxiliar na otimização de recursos, no planejamento da capacidade produtiva e na melhoria da eficiência operacional.

---

## Problema de Pesquisa

O sistema produtivo analisado apresenta elevada variabilidade operacional e baixa associação linear entre algumas variáveis relevantes. Essa característica dificulta a construção de modelos preditivos tradicionais e exige abordagens alternativas para a identificação de padrões ocultos nos dados.

---

## Base de Dados

**Origem:** Manufacturing Production Data (Kaggle)

**Quantidade de registros:** 1.000 observações

**Variáveis analisadas:**

* Processing Time
* Energy Consumption
* Machine Availability
* Material Used
* Demais atributos operacionais do processo produtivo

---

## Metodologia

### 1. Preparação dos Dados

* Verificação de valores ausentes
* Verificação de registros duplicados
* Seleção das variáveis relevantes
* Criação da variável binária **Eficiência Operacional**

### 2. Transformações

* Padronização dos dados utilizando **StandardScaler**
* Preparação das variáveis para algoritmos de Machine Learning

### 3. Diagnóstico Estatístico

* Matriz de correlação (Heatmap)
* Avaliação da existência de relações lineares entre as variáveis

### 4. Segmentação Operacional

* Aplicação do algoritmo **K-Means**
* Determinação do número ideal de clusters pelo **Método do Cotovelo (Elbow Method)**
* Definição de **k = 3**

---

## Principais Resultados

A análise identificou três perfis operacionais distintos:

### Cluster 0 — Eficiente

* Alta disponibilidade das máquinas
* Menor consumo energético
* Operação estável e consistente

### Cluster 1 — Subutilizado

* Boa disponibilidade operacional
* Menor intensidade de utilização
* Oportunidade para redistribuição de carga produtiva

### Cluster 2 — Intensivo

* Maior consumo energético
* Menor disponibilidade das máquinas
* Possível gargalo operacional
* Recomendação de manutenção preventiva e auditoria energética

---

## Tecnologias Utilizadas

### Linguagem

* Python

### Bibliotecas

* Pandas
* NumPy
* Scikit-Learn
* Matplotlib
* Seaborn

---

## Estrutura do Projeto

```text
.
├── data/
│   └── hybrid_manufacturing_categorical.csv
├── notebooks/
│   └── Analise_Manufatura.ipynb
├── src/
├── README.md
└── requirements.txt
```

---

## Como Executar

### 1. Clonar o repositório

```bash
git clone URL_DO_REPOSITORIO
```

### 2. Instalar as dependências

```bash
pip install -r requirements.txt
```

### 3. Executar o notebook

```bash
jupyter notebook
```

Abra o arquivo:

```text
notebooks/Analise_Manufatura.ipynb
```

---

## Conclusão

Os resultados demonstram que técnicas de segmentação não supervisionada podem revelar padrões operacionais que não são capturados por modelos lineares tradicionais. A identificação dos clusters fornece subsídios para ações de otimização produtiva, manutenção preventiva e gestão energética em ambientes industriais.

---

**Autor:** Flavia Cacapava Lorenzi
**Instituição:** Instituto de Ciência e Tecnologia – UNIFESP
**Disciplina:** Ciência de Dados II – 2026
