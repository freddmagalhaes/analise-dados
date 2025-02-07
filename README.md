# Análise de Dados de Câncer de Mama

Este projeto tem como objetivo criar um modelo preditivo para análise de dados de câncer de mama, utilizando algoritmos de Machine Learning. O conjunto de dados utilizado é o Breast Cancer Wisconsin (Diagnostic) dataset, disponível na biblioteca scikit-learn.

## Descrição do Projeto

O projeto consiste nas seguintes etapas:

1. **Coleta e Preparação dos Dados:** Os dados são carregados a partir da biblioteca scikit-learn e pré-processados, incluindo a padronização das features.
2. **Análise Exploratória dos Dados:** São geradas estatísticas descritivas, matriz de correlação e gráficos de dispersão para entender as relações entre as variáveis.
3. **Modelagem:** São utilizados três algoritmos de Machine Learning para criar modelos preditivos:
    - Regressão Logística
    - Random Forest
    - SVM (Support Vector Machine)
4. **Avaliação do Modelo:** Os modelos são avaliados utilizando métricas como a matriz de confusão, precisão, recall, F1-score e curva ROC.
5. **Visualização dos Resultados:** São gerados gráficos para visualizar a distribuição das classes preditas, a importância das features e a curva ROC.

## Resultados

Os resultados da análise indicam que os modelos de Machine Learning apresentaram bom desempenho na predição do câncer de mama. O modelo Random Forest obteve a maior acurácia, seguido pela Regressão Logística e SVM.

## Arquivos do Projeto

- `notebook.ipynb`: Notebook Jupyter contendo o código completo da análise.
- `README.md`: Este arquivo, com a descrição do projeto.

## Instruções de Uso

1. Clone este repositório para sua máquina local.
2. Abra o notebook `notebook.ipynb` no Google Colab ou Jupyter Notebook.
3. Execute as células do notebook para realizar a análise.

## Próximos Passos

- Explorar outros algoritmos de Machine Learning para melhorar a performance do modelo.
- Realizar otimização de hiperparâmetros para ajustar os modelos.
- Criar uma interface gráfica para interagir com o modelo.
