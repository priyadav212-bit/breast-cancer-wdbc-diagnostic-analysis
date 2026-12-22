# breast-cancer-wdbc-diagnostic-analysis
Data cleaning, statistical analysis, validated modelling and dashboards on the Wisconsin Diagnostic Breast Cancer dataset.
# Breast Cancer Diagnostic Dataset Analysis

An end-to-end analysis of the Wisconsin Diagnostic Breast Cancer (WDBC) dataset, written from a life sciences analyst's point of view. The project covers data cleaning, exploratory analysis, statistical testing, validated modelling and dashboards, and focuses on how the performance of a diagnostic test is judged.

> **Disclaimer:** This is a learning and portfolio project. It is not a clinical tool and must not be used for any patient decision.

## Business question
Can measurements of cell nuclei separate malignant from benign samples, and how reliably would a simple test built on them perform on cases it has never seen?

## Dataset
- **Source:** UCI Machine Learning Repository, Breast Cancer Wisconsin (Diagnostic). Created by Wolberg, Street and Mangasarian (1995). See the UCI page for licence and citation terms.
- **Size:** 569 samples (212 malignant, 357 benign), 30 numeric features.
- **Features:** 10 measurements of the cell nucleus (radius, texture, perimeter, area, smoothness, compactness, concavity, concave points, symmetry, fractal dimension), each reported as the **mean**, **standard error** and **worst** value.

## What I did
1. **Cleaning:** added column names, removed 295 blank rows, stored `patient_id` as text, and confirmed no missing values or duplicate IDs.
2. **Feature engineering:** added a readable diagnosis label, size bands based on `radius_mean`, and an illustrative single-feature test with true/false positive and negative outcomes.
3. **Exploratory analysis:** class balance, correlation heatmap (radius, perimeter and area are near-duplicates), and feature distributions by diagnosis.
4. **Statistical testing:** Mann-Whitney tests with effect sizes and false-discovery-rate correction across all 30 features.
5. **Validated modelling:** stratified 80/20 train/test split plus 5-fold cross-validation, comparing logistic regression, random forest and a single-feature baseline.
6. **Threshold selection:** the decision threshold was tuned on training data only, targeting about 95% sensitivity, because a missed malignancy costs more than an extra follow-up test.
7. **Interpretation:** permutation feature importance and sensitivity, specificity, PPV and NPV.
8. **Dashboards:** [Excel dashboard], [Power BI dashboard], and an interactive web dashboard.

## Key findings
- All 30 features differ significantly between groups. The strongest are the worst-value size and shape measures, such as `perimeter_worst`, `radius_worst`, `area_worst` and `concave_points_worst`.
- A logistic regression using 6 features reached a **test AUC of 0.998**, **97.6% sensitivity** (41 of 42 malignant cases) and **98.6% specificity** (71 of 72 benign cases) on 114 held-out samples.
- A single-feature test looked like 86.8% sensitivity on the data used to choose its threshold, but fell to **81.0% on held-out data**. This shows why a test must be judged on data it has not seen.

## Limitations
- The held-out set is small (42 malignant cases), so confidence intervals are wide.
- The 6 model features were chosen after exploring all the data, so that result is slightly optimistic.
- The dataset is old, comes from one source and has no patient demographics or clinical context.
- Results need validation on an independent, larger dataset before any real-world use.

## Repository contents
```
data/        breast_cancer_wdbc_clean.csv, breast_cancer_wdbc_data_dictionary.csv
analysis/    wdbc_analysis.py, model_results.csv, statistical_tests.csv,
             feature_importance.csv, charts (.png)
dashboards/  [Excel workbook], [Power BI file or screenshots], wdbc_dashboard.html
```

## How to run
```
pip install pandas numpy scipy scikit-learn matplotlib seaborn
python analysis/wdbc_analysis.py
```
Open `wdbc_analysis.py` first and edit the `DATA` and `OUT` paths in the CONFIG block at the top so they point to your own folders. The same block lets you reuse the workflow on another diagnostic dataset.

## Tools
Python (pandas, scipy, scikit-learn, matplotlib, seaborn), Excel (Power Query, tables, conditional formatting, charts), [Power BI].

## Author
Priyanka Yadav, life sciences and molecular diagnostics professional (MSc Medical Microbiology). [LinkedIn link]
