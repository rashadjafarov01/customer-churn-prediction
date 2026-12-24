[← Portfolio](https://github.com/rashadjafarov01)  /  02  /  Logistic regression

# Customer churn

**Can behavior help rank customers by cancellation risk?**

AUC reached 0.824. The highest-risk decile had 2.93 times the average churn rate.

![Customer churn results](result.svg)



## Method and limits

Synthetic subscription cohort. A stratified 25% holdout tests ranking against chance. AUC measures discrimination, not the business impact of an intervention.

## Reproduce

Use Python 3.12 in a fresh virtual environment. From the cloned repository run

```sh
python -m pip install -r requirements.txt
python analysis.py
```

This regenerates the chart and finding.txt. The summary describes the default sample. This portfolio exercise was developed with AI assistance.

[Analysis](analysis.py) · [Chart code](common.py)
