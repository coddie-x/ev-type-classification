# Predicting Electric Vehicle Type in Washington State: Logistic Regression vs. Naive Bayes

**Coddie Curry** · Course project, Florida Atlantic University

![Excel](https://img.shields.io/badge/Excel-Analytic%20Solver-217346) ![Python](https://img.shields.io/badge/Python-scikit--learn-blue) ![Data](https://img.shields.io/badge/Data-data.gov-lightgrey)

---

## Overview

This project predicts whether a registered electric vehicle in Washington State is a **Battery Electric Vehicle (BEV)** or a **Plug-in Hybrid Electric Vehicle (PHEV)**, based on its location, vehicle characteristics and electric utility.

After cleaning the data and reducing its dimensions with **Principal Component Analysis (PCA)**, two classification algorithms were compared:

- **Logistic Regression**, for its interpretability and probability-based predictions.
- **Naive Bayes**, for its speed and its handling of categorical data.

Six models were built for each algorithm, varying the number of principal components (5, 10 and 15) and the training/validation split. Models were evaluated on accuracy, precision, recall and F1 score, and the best model from each algorithm was used to score new data.

The original analysis was done in **Excel with Analytic Solver Data Mining**. A **Python reproduction** using pandas and scikit-learn is included alongside it.

## Repository Contents

| Path | Description |
|---|---|
| [`excel/ev_logistic_regression.xlsx`](excel/ev_logistic_regression.xlsx) | Original Excel workbook: preprocessing, PCA, six Logistic Regression models and new-data scoring |
| [`excel/ev_naive_bayes.xlsx`](excel/ev_naive_bayes.xlsx) | Original Excel workbook: preprocessing, PCA, six Naive Bayes models and new-data scoring |
| [`ev_classification.ipynb`](ev_classification.ipynb) | Python reproduction of the full analysis |
| [`data/ev_population_sample.csv`](data/ev_population_sample.csv) | The 8,600-record sample used in the analysis |
| [`data/new_data.csv`](data/new_data.csv) | The 51 records used for scoring |
| [`images/`](images/) | Excel screenshots and Python charts |

The workbooks need Excel with the Analytic Solver add-in to re-run the models, but all of their sheets and results can be viewed in plain Excel.

### Running the Python notebook

```bash
pip install -r requirements.txt
jupyter notebook ev_classification.ipynb
```

---

## 1. Data

**Source:** [Electric Vehicle Population Data](https://catalog.data.gov/dataset/electric-vehicle-population-data), Washington State Department of Licensing, via data.gov.

The analysis used an 8,600-record sample of registered vehicles:

| Vehicle type | Records | Share |
|---|---|---|
| Battery Electric Vehicle (BEV) | 6,827 | 79.4% |
| Plug-in Hybrid Electric Vehicle (PHEV) | 1,773 | 20.6% |

Because BEVs make up 79.4% of the data, a model that always predicts "BEV" would already be 79.4% accurate. Any useful model has to beat that baseline.

## 2. Data Cleaning and Preprocessing

### Removing non-predictor columns

The following columns were removed: **VIN (1-10), State, Postal Code, Legislative District, DOL Vehicle ID, Vehicle Location and 2020 Census Tract.** VIN and DOL Vehicle ID are identifiers with no predictive meaning. State, Postal Code, Legislative District, Vehicle Location and Census Tract duplicate the location information already captured by County and City.

### Grouping high-cardinality categories

County, City, Make and Model each have far more than 30 distinct values, which exceeds what Analytic Solver can encode. Each was grouped into its four most common values plus an **Other** category; Electric Utility was grouped the same way into two named utilities plus Other:

| Variable | Groups |
|---|---|
| County | King, Snohomish, Pierce, Kitsap, Other |
| City | Seattle, Bellevue, Redmond, Tacoma, Other |
| Make | Tesla, Chevrolet, Nissan, BMW, Other |
| Model | Model 3, Leaf, Model S, Volt, Other |
| Electric Utility | Puget Sound Energy, PacifiCorp, Other |

The grouped columns replaced the originals in all later steps.

### Missing data and encoding

Missing values were replaced with each column's most frequent value (mode). All categorical variables, including Model Year, were then converted to dummy (0/1) variables for modeling.

![Excel imputation output](images/excel_imputation.png)

*Missing-data handling in Analytic Solver.*

## 3. Dimension Reduction with PCA

PCA converts the encoded variables into a smaller set of uncorrelated **principal components**, each a weighted combination of all the original variables. Models were built using the top 5 principal components, and later the top 10 and 15.

The variables with the largest weights (loadings) on the top five components in the Excel output were:

1. CAFV Eligibility: "Eligibility unknown as battery range has not been researched"
2. Model: Other
3. Electric Utility: Other
4. Make: Nissan
5. County: King

![Excel PCA output](images/excel_pca_output.png)

*PCA output in Analytic Solver.*

With 5 components, accuracy stayed flat at about 80–82% across the first three partitions, barely above the 79.4% baseline. Moving to 10 and 15 components retained more of the original information and improved accuracy substantially.

## 4. Modeling

**Logistic Regression** suits this problem because the target is binary (BEV or PHEV) and the model produces interpretable coefficients and probabilities. **Naive Bayes** was chosen as a fast probabilistic classifier that handles categorical data well.

### Excel results: Logistic Regression

| Model | PCs | Partition (train/val) | Train Acc. | Train Error | Val. Acc. | Val. Error |
|---|---|---|---|---|---|---|
| 1 | 5 | 60/40 | 82.1% | 17.9% | 80.4% | 19.6% |
| 2 | 5 | 50/50 | 81.9% | 18.1% | 81.0% | 18.9% |
| 3 | 5 | 70/30 | 81.7% | 18.3% | 80.3% | 19.3% |
| 4 | 10 | 80/20 | 92.9% | 7.0% | 92.2% | 7.8% |
| **5** | **15** | **90/10** | **96.2%** | **3.8%** | **95.8%** | **4.2%** |
| 6 | 10 | 60/40 | 92.3% | 7.1% | 92.7% | 7.3% |

![Excel Logistic Regression model table](images/excel_model_table_logreg.png)

### Excel results: Naive Bayes

| Model | PCs | Partition (train/val) | Train Acc. | Train Error | Val. Acc. | Val. Error |
|---|---|---|---|---|---|---|
| 1 | 5 | 60/40 | 81.9% | 18.1% | 80.5% | 19.5% |
| 2 | 5 | 50/50 | 81.7% | 18.3% | 81.1% | 18.9% |
| 3 | 5 | 70/30 | 81.7% | 18.2% | 80.9% | 19.1% |
| **4** | **10** | **80/20** | **88.2%** | **11.8%** | **87.7%** | **12.3%** |
| 5 | 10 | 90/10 | 88.3% | 11.6% | 87.5% | 12.4% |
| 6 | 15 | 60/40 | 86.7% | 13.2% | 86.2% | 13.8% |

![Excel Naive Bayes model table](images/excel_model_table_naive_bayes.png)

### Model selection

The best model for each algorithm was chosen by **validation accuracy**, because it measures performance on data the model was not trained on. Training and validation accuracy were also compared to check for overfitting; in every model they are within about 2 percentage points of each other.

- **Logistic Regression, Model 5** (15 components, 90/10 split): 95.8% validation accuracy.
- **Naive Bayes, Model 4** (10 components, 80/20 split): 87.7% validation accuracy.

Logistic Regression clearly outperformed Naive Bayes once more components were included.

## 5. Scoring New Data

Both best models were used to score a separate set of 51 vehicle records.

![Logistic Regression scoring](images/excel_scoring_logreg.png)

*Logistic Regression scoring in Excel.*

![Naive Bayes scoring](images/excel_scoring_naive_bayes.png)

*Naive Bayes scoring in Excel.*

---

## 6. Python Reproduction

The [notebook](ev_classification.ipynb) repeats the full pipeline in Python with pandas and scikit-learn, using the same data sample, groupings and model configurations. Two methods differ from Excel:

- The scaler and PCA are fitted on the **training data only** and then applied to the validation data, so that no validation information leaks into the model.
- **Gaussian Naive Bayes** is used, because PCA scores are continuous numbers, whereas Analytic Solver's Naive Bayes uses categorical inputs.

![Python model comparison](images/python_model_comparison.png)

| | Best Logistic Regression | Best Naive Bayes |
|---|---|---|
| Configuration | Model 5: 15 PCs, 90/10 | Model 3: 5 PCs, 70/30 |
| Validation accuracy | 96.9% | 94.6% |
| Validation F1 (PHEV) | 0.92 | 0.87 |
| Accuracy on the 51 new records | 92.2% (47/51) | 86.3% (44/51) |

![Python confusion matrices](images/python_confusion_matrices.png)

Python confirms the Excel conclusion that **Logistic Regression with 15 components performs best**, at about 96–97% validation accuracy. However, the other results differ: in Python, even the 5-component models reach 92–95%, while in Excel they stayed near 80%. Analytic Solver's internal PCA and partitioning steps aren't fully documented, so the exact cause of the gap couldn't be identified.

## 7. What Drives the Predictions?

The Python notebook also checks which variables carry the predictive power. Two predictors are closely tied to the vehicle type itself:

| CAFV Eligibility | BEV | PHEV |
|---|---|---|
| Eligible | 1,691 | 1,005 |
| Eligibility unknown (battery range not researched) | 5,136 | 0 |
| Not eligible due to low battery range | 0 | 768 |

Every "eligibility unknown" vehicle is a BEV, and every "not eligible due to low range" vehicle is a PHEV. Electric Range behaves similarly, since PHEVs have short electric ranges.

| Predictors used (Logistic Regression, 80/20 split) | Validation accuracy |
|---|---|
| CAFV Eligibility + Electric Range only | 99.5% |
| Location and electric utility only | 79.9% |
| All predictors except CAFV, Range and Model | 83.1% |
| Baseline (always predict BEV) | 79.4% |

So the high accuracy comes mainly from vehicle characteristics that effectively describe the vehicle type, not from location or infrastructure. Where someone lives and which utility serves them barely improves on the baseline.

## 8. Conclusion

Logistic Regression outperformed Naive Bayes in both Excel and Python, with the best model (15 principal components) reaching about 96% validation accuracy. Increasing the number of principal components from 5 to 10 or 15 was the most important factor in Excel's results.

The predictions depend mostly on CAFV eligibility, electric range and vehicle model, which are closely linked to whether a vehicle is a BEV or PHEV. Location and electric utility have little predictive value on their own. A natural next step would be to predict vehicle type without those vehicle-specific variables, to test whether geography and infrastructure genuinely influence which type of EV people buy.

### Limitations

- The analysis uses an 8,600-record sample rather than the full statewide dataset.
- Grouping County, City, Make and Model into four values plus Other discards detail.
- 20 of the 51 new-data records also appear in the training sample, so the scoring step is not a fully independent test.
- The Python and Excel results differ for the lower-component models.

---

## Reference

Washington State Department of Licensing. *Electric Vehicle Population Data*. data.gov. https://catalog.data.gov/dataset/electric-vehicle-population-data
