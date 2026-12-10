# Discovering Patterns Associated with Early Hospital Readmission in Diabetes Patients

## Project Overview

This study investigates factors associated with early hospital readmission among patients with diabetes through statistical analysis, supervised machine learning, and unsupervised clustering. Early readmission is defined as readmission within 30 days of discharge.

## Research Objectives

- Examine the association between previous hospital visits and early readmission.
- Identify influential hospitalization, clinical, and treatment characteristics.
- Discover patient profiles and compare their observed readmission rates.

## Dataset

The study uses the [Diabetes 130-US Hospitals for Years 1999–2008 dataset](https://archive.ics.uci.edu/dataset/296/diabetes+130-us+hospitals+for+years+1999-2008) from the UCI Machine Learning Repository ([DOI: 10.24432/C5230J](https://doi.org/10.24432/C5230J)).

| Characteristic | Value |
|---|---:|
| Original encounters | 101,766 |
| Original attributes | 50 |
| Patients after preprocessing | 69,990 |
| Early readmissions | 6,285 (9.0%) |
| Non-early readmissions | 63,705 (91.0%) |

The notebook retrieves the dataset automatically using `ucimlrepo` (dataset ID 296) and saves a local copy as `diabetic_data.csv`. Internet access is required for retrieval. No manual dataset download is necessary.

## Methodology

- **Preprocessing:** Missing-value handling, exclusion of death and hospice encounters, retention of one eligible encounter per patient, feature engineering, one-hot encoding, and standardization where appropriate.
- **Statistical analysis:** Pearson's chi-square test and multivariable logistic regression with adjusted odds ratios and 95% confidence intervals.
- **Supervised learning:** Logistic Regression, Decision Tree, Random Forest, and Gradient Boosting (histogram-based implementation). An 80/20 stratified split, balanced class weights, and three-fold training-set grid search are used. Supplementary five-fold cross-validation on the full dataset assesses stability, rather than independently evaluating the tuned models.
- **Unsupervised learning:** K-Prototypes, K-Means, and Ward-linkage Agglomerative Hierarchical Clustering on a common random sample of 8,000 patients. Readmission status is excluded from clustering inputs.
- **Evaluation:** ROC-AUC, average precision (AP), precision, recall, F1-score, permutation importance, silhouette score, adjusted Rand index, and cluster-level readmission rates.

## Key Findings

Early readmission rates increased from 7.9% for patients with no prior visits to 11.1% for those with one or two visits and 14.4% for those with three or more visits.

| Selected classification result | Value |
|---|---:|
| Random Forest (tuned), test ROC-AUC | 0.657 |
| Random Forest (tuned), test F1-score | 0.231 |
| Gradient Boosting, test average precision | 0.180 |

Previous inpatient visits and discharge disposition were among the influential predictors identified by permutation importance. All three clustering methods identified frequent hospital visitors as the profile with the highest observed early readmission rate.

| Clustering method | Silhouette | Frequent-visitor readmission rate |
|---|---:|---:|
| K-Prototypes | 0.119 | 15.0% |
| K-Means | 0.119 | 14.9% |
| Hierarchical Clustering | 0.072 | 13.6% |

These findings highlight previous healthcare utilization as a consistent indicator of early readmission risk. Predictive performance remains modest, and the low silhouette scores indicate overlapping patient profiles.

## Repository Contents

```text
.
├── diabetes_readmission_project_paper_figures.ipynb
├── README.md
└── requirements.txt
```

Running the notebook also creates `diabetic_data.csv` and a `paper_figures/` directory for exported plots.

## Installation and Usage

### 1. Download the repository

On GitHub, select **Code > Download ZIP**, extract the archive, and open a terminal in the extracted directory. Alternatively, clone the repository using the URL shown under the GitHub **Code** menu.

### 2. Create a virtual environment (recommended)

Python 3.10 or 3.11 is recommended.

```bash
python -m venv .venv
```

Activate the environment on Windows (PowerShell):

```powershell
.venv\Scripts\Activate.ps1
```

On macOS or Linux:

```bash
source .venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install -r requirements.txt
```

### 4. Run the notebook

```bash
jupyter notebook
```

Open `diabetes_readmission_project_.ipynb`, select the appropriate Python kernel, and run the cells sequentially from top to bottom. 

## Outputs

The notebook produces statistical summaries, adjusted odds ratios, classification and cross-validation results, ROC and precision–recall curves, permutation importance plots, patient profiles, and clustering evaluation results. The final section exports paper figures as PNG files at 300 DPI.

