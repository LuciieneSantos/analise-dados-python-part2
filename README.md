# ❤️ Clusterização de Dados de Pacientes Cardíacos

## Sobre o projeto

Este projeto realiza uma análise de **clusterização (aprendizado não supervisionado)** utilizando uma base de dados de pacientes cardíacos (`DadosCoracao.xlsx`).

O objetivo é comparar diferentes técnicas de agrupamento e avaliar o quanto os clusters obtidos estão associados ao diagnóstico de doença cardíaca (`DoencaCard`).

O desenvolvimento foi realizado em **Python**, utilizando **Google Colab**, como parte de um estudo prático de Ciência de Dados e Machine Learning.

---

## Objetivos

* Preparar os dados para análise.
* Aplicar três métodos distintos de clusterização.
* Comparar os agrupamentos encontrados.
* Avaliar a associação dos clusters com a presença de doença cardíaca.
* Visualizar os resultados por meio de gráficos e métricas.

---

## Métodos de Clusterização

Foram comparados três algoritmos:

* **K-Means** utilizando apenas variáveis numéricas;
* **K-Means** utilizando variáveis numéricas e qualitativas (One-Hot Encoding);
* **Agrupamento Hierárquico** utilizando distância de Gower e Average Linkage.

---

## Tecnologias e Bibliotecas

* Python
* Google Colab
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Gower
* SciPy
* Itertools

---

## Estrutura da Análise

O notebook está organizado nas seguintes etapas:

1. Instalação e importação das bibliotecas;
2. Carregamento da base de dados;
3. Preparação e tratamento dos dados;
4. Aplicação dos métodos de clusterização;
5. Comparação da quantidade de observações por cluster;
6. Visualização gráfica dos agrupamentos;
7. Comparação dos clusters com a variável resposta (`DoencaCard`);
8. Avaliação por métricas (ARI e NMI);
9. Comparação entre os métodos de clusterização;
10. Interpretação automática dos resultados.

---

## Principais Recursos

* Upload automático do arquivo Excel no Google Colab;
* Padronização de variáveis numéricas com StandardScaler;
* Codificação das variáveis categóricas com One-Hot Encoding;
* Cálculo da matriz de distância de Gower;
* Aplicação de três técnicas de clusterização;
* Scatter plots comparativos dos agrupamentos;
* Tabelas de contingência;
* Gráficos de barras empilhadas;
* Métricas de avaliação (Adjusted Rand Index e Normalized Mutual Information).

---

## Como executar

1. Abra o notebook no Google Colab.
2. Execute todas as células em sequência.
3. Quando solicitado, faça o upload do arquivo `DadosCoracao.xlsx`.
4. O notebook realizará automaticamente todas as análises e exibirá os resultados.

---

## Estrutura do repositório

```text
📁 clusterizacao-doenca-cardiaca
│
├── Clusterizacao_DadosCoracao.ipynb
├── README.md
└── DadosCoracao.xlsx (caso possa ser disponibilizado)
```

> Caso a base de dados possua restrições de compartilhamento, mantenha apenas o notebook e informe no README que o arquivo não acompanha o repositório.

---

## Autor

Este repositório reúne minha implementação prática desenvolvida durante um curso de Ciência de Dados e Machine Learning.

A organização do projeto, implementação em Python, documentação e disponibilização no GitHub foram realizadas por **Luciene Santos**, com fins de estudo, prática e composição de portfólio.

**GitHub:** https://github.com/LuciieneSantos

