# Fetal Health Classification: EDA and Cross-Validated Baseline

## Executive summary

This project explores cardiotocography (CTG) measurements and builds a baseline model to classify fetal health as **Normal (1)**, **Suspect (2)**, or **Pathological (3)**.

The dataset is imbalanced: after removing 13 duplicate rows, 2,113 records remain; 1,646 are Normal (77.9%), 292 Suspect (13.8%), and 175 Pathological (8.3%). An always-Normal classifier therefore achieves **77.9% accuracy while detecting none of the Suspect or Pathological cases**.

A Random Forest evaluated with stratified 5-fold cross-validation achieved **94.0% out-of-fold accuracy**, but the more important results are its per-class recalls:

| Class | Recall | Plain-language meaning |
|---|---:|---|
| Normal | **98.0%** | Of all actual Normal records, 98.0% were identified as Normal. |
| Suspect | **76.0%** | Of all actual Suspect records, 76.0% were identified as Suspect; 24.0% were missed. |
| Pathological | **86.9%** | Of all actual Pathological records, 86.9% were identified as Pathological; 13.1% were missed. |

The Suspect result is the main limitation: the model misses a meaningful share of Suspect cases. In a screening-oriented problem, these false negatives deserve more attention than the headline accuracy. This model is an educational baseline, not a clinically validated tool.

## Rationale

Fetal-health classification is a screening-style task where errors have different consequences. Predicting a Suspect or Pathological case as Normal is a false negative and may conceal a case that warrants additional clinical review. Overall accuracy can look high simply because Normal cases dominate the dataset.

For that reason, this project emphasizes:

- Per-class recall, particularly Suspect and Pathological recall
- Confusion-matrix inspection of non-Normal cases predicted as Normal
- Balanced accuracy and macro F1 in addition to overall accuracy
- Comparison with a naive always-Normal baseline
- Stratified cross-validation, so each observation receives an out-of-fold prediction

## Research question

**How well can CTG-derived measurements distinguish Normal fetal-health records from Suspect and Pathological records, and which measurements show the clearest differences across these classes?**

A related modelling question is: **How many Suspect and Pathological records does a baseline classifier miss, even when its overall accuracy is high?**

## Data source and citation

- **Dataset:** Fetal Health Classification
- **Publisher/source:** Andrew MVD, Kaggle
- **Dataset page:** https://www.kaggle.com/datasets/andrewmvd/fetal-health-classification
- **File:** `fetal_health.csv`
- **Target:** `fetal_health` (`1` = Normal, `2` = Suspect, `3` = Pathological)

The dataset contains CTG-derived measurements including baseline fetal heart rate, accelerations, fetal movement, uterine contractions, short- and long-term variability, and histogram measurements.

## Data preparation and method

1. Load the CSV from either the project folder or its `fetal/` subfolder.
2. Inspect data types, missing values, and duplicate records; remove exact duplicate rows.
3. Explore class balance, selected feature distributions by class, and feature correlations.
4. Engineer a safer acceleration/contraction feature.
5. Evaluate a Random Forest with stratified 5-fold cross-validation and compare it with an always-Normal baseline.
6. Report per-class precision, recall, F1, confusion matrix, ROC curves, and feature importance.

### Safer ratio feature

The unstable expression `uterine_contractions / (accelerations + 1e-5)` can produce extremely large values when accelerations are zero. In this dataset, accelerations are zero in **886 records (41.9%)** after duplicate removal.

The notebook replaces this with:
- `accelerations_zero_flag`: a separate indicator for zero accelerations.
- `contraction_acceleration_log_ratio`: a contraction-to-acceleration ratio calculated only when accelerations are positive, capped at 10, then transformed with `log1p`. For zero-acceleration records, the transformed ratio is set to zero and the flag preserves the zero condition.

This avoids dividing by an artificial near-zero constant and limits extreme values.

## Results and interpretation

### Class distribution

![Fetal-health class distribution](figures/class_distribution.png)

**Interpretation:** Normal records account for 77.9% of the cleaned data, while Suspect and Pathological records together account for 22.1%. An always-Normal classifier would score 77.9% accuracy but have 0% recall for both non-Normal classes. This makes class-specific evaluation essential.

### Feature distributions by fetal-health class

![Selected CTG features by class](figures/features_by_class.png)

**Interpretation:** The boxplots compare medians and spread across Normal, Suspect, and Pathological records for baseline fetal heart rate, accelerations, fetal movement, variability, and histogram variance. Differences in distributions suggest which features may help separate classes, while overlap shows why a combination of measurements is needed. These plots are descriptive and do not establish diagnostic thresholds.

### Correlation heatmap

![Correlation heatmap](figures/correlation_heatmap.png)

**Interpretation:** The labelled heatmap shows pairs and groups of correlated CTG measurements. Correlation with the numerically encoded target is descriptive only: the labels 1, 2, and 3 are category codes, and correlation does not establish causation.

### Cross-validated performance

The table below reports the stratified 5-fold out-of-fold classification results. Each record is predicted by a model that did not train on that record.

| Model | Accuracy | Balanced accuracy | Macro F1 |
|---|---:|---:|---:|
| Always predict Normal | **77.9%** | — | — |
| Random Forest, 5-fold CV | **94.0%** | **87.0%** | **88.9%** |

**Interpretation:** The Random Forest improves overall accuracy over the naive baseline, but accuracy alone does not communicate the cost of missed non-Normal cases. Balanced accuracy and macro F1 give more weight to the minority classes.

### Per-class classification metrics

| Class | Precision | Recall | F1-score | Support |
|---|---:|---:|---:|---:|
| Normal | 96.0% | **98.0%** | 97.0% | 1,646 |
| Suspect | 84.0% | **76.0%** | 80.0% | 292 |
| Pathological | 93.0% | **86.9%** | 90.0% | 175 |

**Interpretation:** Suspect recall is 76.0%, meaning 24.0% of actual Suspect records were not identified as Suspect. Pathological recall is 86.9%, meaning 13.1% of actual Pathological records were missed. These misses are the most important errors to investigate in subsequent model development.

### Confusion matrix

![Cross-validated confusion matrix](figures/confusion_matrix.png)

**Interpretation:** Rows are actual classes and columns are predicted classes. The model misclassified 70 of 292 actual Suspect records and 23 of 175 actual Pathological records. In particular, 63 Suspect and 11 Pathological records were predicted as Normal. These are false negatives in the context of identifying non-Normal fetal-health classes.

### One-vs-rest ROC curves

![One-vs-rest ROC curves](figures/roc_curves.png)

**Interpretation:** The ROC curves show how the true-positive and false-positive rates trade off across thresholds for each class. ROC-AUC provides a view of discrimination, but it does not replace recall at the selected operating threshold or the confusion matrix.

### Feature importance

![Random Forest feature importance](figures/feature_importance.png)

**Interpretation:** The feature-importance chart describes which variables contributed most to the Random Forest's split decisions. Importance is not causal evidence and can be distributed across correlated features.

## Findings

1. The cleaned dataset is imbalanced: 77.9% Normal, 13.8% Suspect, and 8.3% Pathological.
2. The always-Normal baseline reaches 77.9% accuracy while missing every Suspect and Pathological record.
3. The Random Forest reaches 94.0% out-of-fold accuracy with 5-fold stratified cross-validation.
4. **Suspect recall is 76.0%**, so almost one in four actual Suspect records is missed. This is the most important limitation of the current baseline.
5. Pathological recall is 86.9%; 23 actual Pathological records were misclassified in the out-of-fold predictions, including 11 predicted as Normal.
6. The safer ratio formulation avoids extreme values caused by zero accelerations, which occur in 41.9% of the cleaned records.
7. The baseline is a starting point. Model development should prioritize non-Normal recall and inspect the associated false positives and false negatives, rather than optimizing accuracy alone.

## How to run

Keep the following structure (the notebook also checks for the CSV in either location):

```text
project/
├── fetal_health_eda.ipynb
├── README.md
├── fetal_health.csv
└── figures/                 # created when the notebook runs
```

1. Install the required packages if needed:

   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn jupyter
   ```

2. Open `fetal_health_eda.ipynb` in Jupyter Notebook or JupyterLab.
3. Run all cells from top to bottom.
4. The notebook creates the `figures/` folder and saves the charts used in this README.

## Important note

This project is for educational analysis only. It is not a medical device and must not be used to diagnose, triage, or guide clinical care.
