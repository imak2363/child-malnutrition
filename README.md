# Child malnutrition: analysis code

Code for the article "Weight, height, and WHO Z-scores as predictors of MUAC-defined acute malnutrition in children aged 6 to 60 months in Noakhali and Lakshmipur, Bangladesh: a cross-sectional study correcting for outcome-related data leakage" (Maternal & Child Nutrition, under review).

## Contents

- `Malnutrition_Full_Analysis_Revised_R2.ipynb`: the full analysis, already executed. It reproduces every computed table and figure in the article (Tables 1 to 7, Figures 1 to 5) and the Supporting Information (Tables S1, S4 to S10, S13 and S14; Figures S1, S5 and S6), together with the sensitivity analyses reported in the text.
- `audit_flow.py`: the data-integrity audit (Section 3.1, Table S11 and Table S12). It compares the analysis dataset with an earlier version that is not distributed, so it runs only where those files are available.
- `export_models.py`: fits the seven Set C models on the training set and saves them, with their classification thresholds, for the prototype application. The saved models are the ones evaluated in the article.
- `requirements.txt`: the exact package versions used.

Tables S2 and S3 are reporting checklists, and Table S15 is the data dictionary; none of them is computed.

## Where each analysis is in the notebook

| Notebook section | Output |
|---|---|
| 2 | Recalculation of the WHO Z-scores; birth-year corrections |
| 3 to 5 | Tables 1 to 5; events per predictor |
| 6 | Table 6, Table S1, Figure 1 (repeated cross-validation, thresholds chosen by inner cross-validation) |
| 7 | Figures 2 and 3, Table 7 (held-out evaluation, McNemar tests) |
| 8 | Figure 4, permutation importance, Figure 5, Figure S1 |
| 9 to 11 | Tables S4 to S7; optimism-corrected AUC |
| 12a, 12b | Table 6 with intervals for every metric; exact confidence intervals on the held-out set |
| 12c | Table S8 (correlations, variance inflation factors, coefficient sign stability) |
| 12d | Incremental value of each predictor set |
| 12e | Table S9 (sensitivity to penalty strength) |
| 12f | Calibration and Figure S5 |
| 12g | Table S10 (McNemar discordant pairs by outcome class) |
| 12h | Sensitivity analyses and recording checks |
| 13a | MUAC recording precision and rounding sensitivity analyses |
| 13b | Height adjustment for children aged 18 to 24 and 20 to 24 months |
| 13c | Common age reference date: shortened ages and recalculated Z-scores |
| 13d | Corrected birth years: age consistency and the effect of excluding them |
| 13e | Exclusion of the 14 records whose age differed between dataset versions |
| 13f | Table S13 (records flagged on recomputation) and alternative cleaning rules |
| 13g | Table S14 and Figure S6 (Z-score distributions by district and age) |
| 13h | Nested cross-validation of model selection |
| 13i | Variability of the cross-validated AUC across 100 random partitions |
| 13j | Balanced class weighting versus an unweighted fit |
| 13k | Table S6, panel B (model without district, by district) |

## Data

The participant-level dataset is not publicly available. It may be requested from the corresponding author, subject to approval by the Noakhali Science and Technology University Ethics Committee. The notebook displays summary results only and contains no individual records.

## Running the notebook

1. Use Python 3.12.3.
2. Install the packages: `pip install -r requirements.txt`
3. Install pygrowup: `pip install --no-build-isolation pygrowup==0.8.2`. It needs `six` and `setuptools`, which the previous step installs; without them its installation fails on current Python versions.
4. Place the dataset at `data/Malnutrition_Analysis_Dataset_FINAL.csv`.
5. Run all cells. A full run takes about 90 minutes on a standard laptop; section 13h (nested cross-validation) alone takes several minutes. The random seed is fixed at 42.

## Exporting the models for the prototype application

`python export_models.py`

It reads the dataset from `data/` and writes seven `.pkl` files and `thresholds.json` to `models/`. The script prints each model's threshold and its predicted probability for two check cases, so that a deployment can be confirmed to load the same models. Classify with the stored thresholds, not 0.5; the probabilities from models fitted with balanced class weights overestimate absolute risk. Load the saved models with scikit-learn 1.8.0, the version they were fitted with; other versions can give slightly different predictions.

The research prototype application that uses these models is in two separate repositories: https://github.com/Sanjida1-cell/Predicting_malnutrition (web interface) and https://github.com/Sanjida1-cell/Malnutrition-Prediction-python-service (prediction service). It is described in the Supporting Information (Figures S2 to S4). It is a research prototype, not validated for clinical use.

## Running the audit script

`python audit_flow.py EARLIER.csv EARLIER_WITH_IDS.sav ANALYSIS_VERSION.xlsx`

It needs two further packages, `pyreadstat` and `openpyxl`, in addition to those above. It prints Table S11 and writes the anonymized record-by-record comparison of Table S12 to `table_s12.csv`.
