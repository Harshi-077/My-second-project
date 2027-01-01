# FUTURE_DS_02 — Customer Retention & Churn Analysis

Future Interns | Data Science & Analytics Internship

## Objective
Analyze churn patterns, contract cohorts, observed customer tenure, associated service and billing characteristics, and practical retention strategies.

## Results
- Customers: 7,043; churned: 1,869; retained: 5,174.
- Churned share: 26.54%; retained share: 73.46%.
- Month-to-month contract churn share: 42.71%.
- Early-tenure and certain service/payment groups have higher observed churn.

![Contract and tenure analysis](images/02_contract_tenure.png)

## Run in Google Colab
Open `notebooks/01_customer_retention_churn_analysis.ipynb` and select Runtime → Run all.
The notebook downloads the IBM CSV automatically if it cannot find a local copy. If the download fails, manually upload the exact CSV included in data/. The notebook exports data/telco_cleaned.csv and images/. The analysis has been executed against the included CSV; review the outputs before submission.

## Run locally
Install requirements with `python -m pip install -r requirements.txt` in an appropriate virtual environment, then run the notebook with a Jupyter kernel.

## Deliverables
- [Retention dashboard](dashboard/index.html) — open directly in a browser for the contract filter. GitHub file view displays source; download or host via GitHub Pages to interact.
- [Analysis report](reports/analysis_report.md) — evidence, findings, recommended interventions.
- notebooks/ — complete loading, cleaning, exploratory analysis, charts.
- data/ — raw and processed datasets; excluded from Git by default to respect dataset terms.
- images/ — charts.

## Data source
IBM public sample: https://github.com/IBM-Labs/telco-customer-churn-on-icp4d/blob/master/data/Telco-Customer-Churn.csv
Corresponding recommended Kaggle dataset: https://www.kaggle.com/datasets/blastchar/telco-customer-churn
Source SHA-256 (included file): 16320c9c1ec72448db59aa0a26a0b95401046bef5d02fd3aeb906448e3055e91

## Interpretation
The dataset is a single customer snapshot, not a longitudinal event log. Contract and tenure cohorts support comparison; they do not provide a time-based retention curve. The analysis does not establish churn causes or predict future lifetime. The 11 blank total charges are treated as zero accrued charges for zero-tenure customers.
