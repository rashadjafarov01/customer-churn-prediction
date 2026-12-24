[← Portfolio](https://github.com/rashadjafarov01)  /  02  /  Logistic regression

# Customer churn

**Can behavior help rank customers by cancellation risk?**

AUC reached 0.824. The highest-risk decile had 2.93 times the average churn rate.

![Customer churn results](result.svg)



## If the team can contact only 100 customers

Of the 1,000 held-out accounts, 259 cancelled. Ranking by predicted risk puts 76 cancellations in the top 100.

| Selection | Accounts | Cancellations | Rate |
| --- | ---: | ---: | ---: |
| Highest predicted risk | 100 | 76 | 76.0% |
| Remaining accounts | 900 | 183 | 20.3% |
| Entire test set | 1,000 | 259 | 25.9% |

The shortlist captures 29.3% of cancellations. A team with limited capacity could test an outreach offer in this group, randomly withholding the offer from a comparison group to measure incremental retention. The model alone cannot estimate how many cancellations the offer would prevent.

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
