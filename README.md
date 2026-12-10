# Calibrated Ensemble Classification of Financial Anxiety Among Bangladeshi Undergraduates

Code for the paper **"Statistical Analysis and Calibrated Ensemble Classification of Financial Anxiety Among Bangladeshi Undergraduates"**, accepted at **IEEE ICMLANT 2026**.

The project combines statistical analysis of a student survey with a calibrated stacking ensemble that predicts high financial anxiety. The focus is on trustworthy probabilities: every base model is calibrated, so the predicted risk can be read as a real likelihood, not only a label.

## Figures

Figures from the accepted IEEE ICMLANT 2026 paper.

![Stacking architecture](figures/fig3_stacking_architecture.jpg)
**Fig. 3** Calibrated multi-seed stacking architecture with training-only SMOTE

| | |
|---|---|
| ![ROC](figures/fig4a_roc.jpg) **Fig. 4a** Held-out ROC curves | ![PR](figures/fig4b_precision_recall.jpg) **Fig. 4b** Precision–recall curves |
| ![Confusion matrix](figures/fig5a_confusion_matrix.jpg) **Fig. 5a** Ensemble confusion matrix | ![Calibration](figures/fig5b_calibration.jpg) **Fig. 5b** Probability calibration |

## Method

1. Survey responses converted from Likert text to numbers
2. Financial-anxiety score = mean of the seven FA items; shuffled 80 / 20 split (seed 42), stratified on score intervals
3. Target: high anxiety = score at or above the 75th percentile, with the cutoff computed on the **training** split only to avoid leakage; FA items removed from the predictors
4. Feature construction: composite scores (financial well-being, life satisfaction, negative emotion, job insecurity, budgeting, social support, academic satisfaction), standardized score indices, ordinal encodings and interaction terms
5. Base models: LightGBM, XGBoost, Random Forest, RBF-SVM. Each is a `preprocessing → SMOTE → classifier` pipeline wrapped in 3-fold calibration (isotonic, or sigmoid for the SVM)
6. 5-fold out-of-fold predictions repeated over seeds 11 / 22 / 33, then a logistic-regression stacking meta-model and a decision-threshold search on the training out-of-fold predictions
7. Held-out evaluation: accuracy, macro F1, ROC-AUC, average precision, Brier score, Wilson confidence intervals, confusion matrix, ROC / PR and reliability (calibration) curves

## Repository structure

```
financial-anxiety-calibrated-stacking/
├── notebooks/
│   └── Financial_Anxiety_Calibrated_Stacking.ipynb   full pipeline, runs top to bottom
├── figures/                       figures from the paper
├── requirements.txt
└── README.md
```

## Running it

Runs on a standard Google Colab CPU runtime. Set `DATA_PATH` to the survey export (.csv or .xlsx); if the raw columns use full question text, map them to the item codes (`FA_1…FA_7`, `FW_1…FW_9`, `LS_1…LS_5`, `FC_1…FC_5`) with `COLUMN_RENAME`.

Locally: `pip install -r requirements.txt`, then open the notebook in Jupyter.

## Data

The survey responses are participant data and are **not included** in this repository.

## My contribution

I coauthored this paper and worked on its **methodology**. The work was done with my research group and coauthors; see the paper for the full author list.

## Contact

SK Fahema Mahajabin · skfahemamahajabin@gmail.com · [Google Scholar](https://scholar.google.com/citations?user=EEUrbWwAAAAJ&hl=en) · [LinkedIn](https://www.linkedin.com/in/sk-fahema-mahajabin/)
