# Bank Marketing – Classifier Performance Comparison

## Project objective

Predict whether a client subscribes to a term deposit (`y`) using information available **before a new telemarketing call**. The revised notebook compares a majority-class baseline, a simple logistic-regression baseline, default model settings, and tuned classifiers.

## Important methodological correction: exclude `duration`

The original notebook included `duration` (call duration) as a predictor. This is data leakage for the stated business use case: duration is only known after the call ends, so it cannot be used to decide whom the bank should call. It has been excluded from all model features. The notebook does not recommend extending calls to increase subscriptions; the observed relationship is not causal evidence.


## Descriptive findings from this dataset

These figures are descriptive rates in the supplied data, not causal effects:

- **Campaign contact attempts:** the maximum recorded value is 50. The number of clients with exactly 17 contacts is only 7, so the rate for that single count is highly unstable. The notebook displays exact counts and rates for 1–17 contacts and groups 18+ for context. The data does not justify a blanket claim that 3–4 calls is optimal or that additional calls cause lower conversion.
- **Housing loan:** subscription rate is approximately 15.34% for clients without a housing loan and 8.60% for clients with one.
- **Balance:** subscription rate rises across the four balance quartiles in this sample (approximately 8.30%, 9.40%, 13.17% and 15.23%). This is an observed association.
- **Month:** the observed rates vary by month. October (46.25%), December (45.00%), March (42.86%) and September (32.69%) are among the highest in this sample. Some months have relatively small sample sizes; avoid treating this as a proven seasonal effect.

## Model evaluation

- Train/test split: 80% / 20%, stratified, random state 42.
- Cross-validation: 3-fold stratified CV on the training set.
- Primary model-selection metric: recall for the positive (`yes`) class.
- Additional metrics: precision, F1, ROC-AUC and accuracy.
- Training times are environment-dependent and are measured when the notebook is run.

The model recommendation is generated from the measured held-out recall of the tuned models. Review precision, F1, confusion matrix and the number of clients flagged before making an operational decision: a high-recall model may create a larger call list. The notebook deliberately does not claim a model is best before its results are run.

## Run the notebook

Keep the project structure intact:

```text
compare_classifier_models/
├── data/
│   └── bank.csv
├── compare_classifier_models.ipynb
└── README.md
