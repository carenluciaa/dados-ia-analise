# Dados e IA | Classificação de flores Iris

Análise exploratória e classificação supervisionada de três espécies de Iris. A pergunta é quais medidas ajudam a distinguir as espécies e como um modelo simples se sai perante uma regra de referência.

## Dados e método

O conjunto público **Iris**, de R. A. Fisher, é distribuído pelo [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/53/iris), DOI `10.24432/C56C76`, sob CC BY 4.0. O notebook usa a cópia local de `load_iris` do scikit-learn. Cada linha traz quatro medidas em centímetros e a espécie.

O notebook padroniza nomes, converte medidas, valida classe e valores positivos, verifica linhas idênticas e separa treino e teste com estratificação. Um modelo de regressão logística com padronização é comparado a uma referência que prevê a classe mais frequente. A padronização é ajustada apenas no treino. As métricas do conjunto de teste são calculadas na execução.

## Stack e execução

Python 3.12, Pandas, Matplotlib, scikit-learn e Jupyter.

```bash
python -m venv .venv
# Ative o ambiente virtual no seu terminal.
python -m pip install -r requirements.txt
jupyter lab analise_iris.ipynb
```

Execute todas as células da primeira à última. O conjunto vem com o scikit-learn e não exige chave de API.

## Evidência

![Gráfico real extraído da execução do notebook](docs/petalas.png)

## Aprendizados

O gráfico ajuda a enxergar onde as espécies se sobrepõem. A matriz de confusão mostra quais classes o modelo troca. O resultado descreve este conjunto e esta divisão de teste; não estima desempenho em condições de campo.

## English summary

A reproducible notebook that cleans and explores the public Iris dataset, then compares logistic regression with a majority-class baseline. It shows held-out metrics and a confusion matrix. Open the notebook and run all cells to reproduce the results.
