# Predicting Credit Card Default

CT4101 Machine Learning portfolio project. Diarmuid O'Shea, 23465914.
Repository: https://github.com/Diarmoa/ct4101-credit-default

## Question

Can a credit card client's default on next month's payment be predicted from their credit limit, demographics and six months of billing and payment history? Binary classification.

## Dataset

Default of Credit Card Clients, UCI Machine Learning Repository (dataset 350). 30,000 clients of a Taiwanese bank, April to September 2005. Licence: CC BY 4.0.

Yeh, I. (2009). Default of Credit Card Clients [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C55S3H

The CSV used is the Kaggle copy: https://www.kaggle.com/datasets/uciml/default-of-credit-card-clients-dataset
Save it as data/UCI_Credit_Card.csv.

## Folders

- data/ : the dataset
- notebooks/01_data_audit_and_baseline.ipynb : the full project, Milestones 2 to 4 (audit, cleaning, split, preprocessing, model comparison, tuning, final test result, error analysis, feature importance, fairness check)
- reports/23465914_report.pdf : final report
- requirements.txt : packages and versions
- ASSISTANCE.md : assistance declaration

## Setup (Windows PowerShell, Python 3.14)

python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt

## Run

jupyter lab

Open notebooks/01_data_audit_and_baseline.ipynb and use Run > Restart Kernel and Run All Cells.

The full notebook takes around 6.5 minutes to run.

## Results

Final model: random forest with class weights. On the test set: F1 0.531, recall 0.558, precision 0.507, ROC AUC 0.773. It caught 740 of the 1,326 defaulters.