# Diabetes Progression Prediction

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/McNamara10/diabetes-progression-prediction/blob/main/Previsione_della_Progressione_del_Diabete_in_Pazienti_a_Rischio.ipynb)

ML regression pipeline to predict diabetes progression using scikit-learn — EDA, feature selection (Lasso), linear regression, cross-validation and model export.

## Obiettivo

Sviluppare un modello di regressione che, utilizzando dati clinici, preveda la progressione del diabete a un anno dalla baseline. Il modello è pensato per essere integrato in sistemi di gestione sanitaria (es. MedPredict) a supporto delle decisioni cliniche.

## Dataset

[`sklearn.datasets.load_diabetes`](https://scikit-learn.org/stable/datasets/toy_dataset.html#diabetes-dataset) — 442 pazienti, 10 feature cliniche (età, sesso, BMI, pressione sanguigna, misure sieriche), target continuo.

## Pipeline

1. **Caricamento e esplorazione** — conversione in DataFrame, analisi dei tipi e valori mancanti
2. **EDA** — scatter plot feature vs target, heatmap di correlazione
3. **Feature selection** — analisi della correlazione + Regressione Lasso (alpha=7)
4. **Preprocessing** — StandardScaler sulle feature selezionate
5. **Training** — LinearRegression con split 70/30
6. **Valutazione** — RMSE e R² su training e test set, confronto con baseline
7. **Cross-validation** — 5-fold sul training set per validare la robustezza
8. **Export** — modello e scaler salvati con pickle

## Risultati

| Modello | Test R² | Test RMSE | CV R² (std) |
|---|---|---|---|
| Modello selezionato (3 feature) | 0.365 | 56.92 | 0.449 ± 0.047 |
| Tutte le 10 feature | 0.393 | 55.65 | 0.463 ± 0.056 |
| Baseline (media) | -0.000 | 71.43 | — |

Il modello con 3 feature (BMI, S5, BP) è più **stabile** in cross-validation rispetto al modello completo, con prestazioni comparabili usando il 30% delle feature.

## Tecnologie

- Python 3
- scikit-learn
- pandas, numpy
- matplotlib, seaborn
- pickle

## Come eseguire

Il notebook è sviluppato su Google Colab. Per eseguirlo in locale:

```bash
pip install scikit-learn pandas numpy matplotlib seaborn
jupyter notebook Previsione_della_Progressione_del_Diabete_in_Pazienti_a_Rischio.ipynb
```

## Note

Progetto realizzato come esame durante il percorso formativo in Data Science/ML.
