# 🏦 LoanTap | Credit Underwriting: Predicting Charged-Off Personal Loans

A binary-classification case study that ranks loan applicants by **probability of default (PD)** and picks the approval cut-off that maximises **expected profit**, not accuracy. Logistic Regression, Random Forest, XGBoost and LightGBM are compared on 396,030 loans, then explained with SHAP and stress-tested out-of-time.

**Notebook:** [`LoanTap_Credit_Underwriting_Final.ipynb`](LoanTap_Credit_Underwriting_Final.ipynb) (executed, outputs included) · **PDF copy:** [`LoanTap_Credit_Underwriting_Final.pdf`](LoanTap_Credit_Underwriting_Final.pdf)

---

## 📌 Business problem

LoanTap lends to salaried individuals and MSMEs. Every approved loan that is later *charged off* is a direct credit loss, while every wrongly rejected good customer is lost interest income. The goal is an underwriting layer that scores each applicant and a cut-off the business can defend.

- **Data:** 396,030 loans issued Jun-2007 to Dec-2016, 27 columns, **19.6% charged off**
- **Task:** supervised binary classification (target = `Charged Off`)
- **Split:** stratified 72% train / 8% validation / 20% hold-out test (79,206 loans). The test set is used once; validation drives early stopping, model selection and the cut-off.

## 📊 Results (hold-out test set)

| Model | ROC-AUC | KS | PR-AUC |
|---|---|---|---|
| Logistic Regression (baseline) | 0.714 | 0.318 | 0.377 |
| Random Forest | 0.717 | 0.318 | 0.383 |
| **XGBoost** (Optuna-tuned, depth 3) | **0.727** | 0.334 | 0.401 |
| LightGBM | 0.728 | 0.337 | 0.401 |

- XGBoost 95% bootstrap CI for AUC: **0.724 to 0.731**; Gini ≈ 0.45. Base default rate is 19.6%, so PR-AUC 0.40 is about twice a random model.
- **Risk ranking:** the riskiest decile defaults at **48.7%**, the safest at **4.1%**; the riskiest 30% of applicants contain about 56% of all defaults. Predicted PD matches observed default rate in every decile (well calibrated).
- **Not just LendingClub's grade:** without grade, sub-grade, interest rate and instalment, XGBoost still reaches **AUC 0.704**, and it ranks borrowers *within* every grade (AUC 0.62 to 0.68).
- **Out-of-time test** (train ≤ 2014, test 2015-16): AUC ≈ 0.72; average predicted PD 23.3% vs actual 22.2%.

![ROC, precision-recall and calibration](images/01_roc_pr_calibration.png)

## 💰 Business impact

The approval cut-off is chosen on the validation set by expected profit, then evaluated once on the test book. Assumptions (illustrative, to be replaced with real figures): **loss given default = 60% of principal, net margin = 60% of contractual interest.** Figures are lifetime returns over the 3 to 5 year loan terms.

| Policy | Approved | Principal lent | Credit losses | Profit | Profit per $1 lent |
|---|---|---|---|---|---|
| Approve everyone | 100% | $1,116M | $141M | $7.1M | 0.6 cents |
| Rule: sub-grade ≤ C3 | 62.5% | $650M | $51M | $15.0M | 2.3 cents |
| **XGBoost, PD < 0.28** | **77.0%** | **$810M** | **$68M** | **$27.9M** | **3.5 cents** |

At PD < 0.28 the default rate of the approved book falls from 19.6% to **13.6%**; the model avoids 46% of defaults while rejecting 17% of good loans (the grade rule rejects 32%). The profit curve is flat between roughly PD 0.25 and 0.32, so the exact cut-off is not fragile. The model also beat approving everyone in every LGD/margin scenario tested (see section 7.2 of the notebook).

![Expected profit versus cut-off](images/03_profit_vs_cutoff.png)

## 🔍 Key findings

- **Term, grade and leverage drive risk.** 60-month loans default at 31.9% vs 15.8% for 36-month; grade A defaults at 6.3% vs 47.8% for grade G; renters default at 22.7% vs 17.0% for mortgage holders.
- **Informative missingness.** No `emp_title`: 25.9% default vs 19.2%; missing `mort_acc`: 14.7% vs 20.1%. Missing-value flags are kept as features.
- **SHAP ranking:** sub-grade, interest rate, term, revolving utilisation, DTI, loan-to-income, income. SHAP reason codes explain each individual score.
- **Data trap found and excluded:** the ZIP code parsed from `address` lifts AUC to **0.91** because 6 of 10 ZIPs have exactly 0% or 100% default. This is a synthetic artefact (and a fair-lending proxy risk), so it is **not** used.

![SHAP summary](images/02_shap_beeswarm.png)
![Decile lift and cumulative gains](images/04_decile_lift_gains.png)

## 🛠 Methodology

1. **Data audit and feature engineering:** domain caps on outliers (income, DTI, utilisation) instead of deleting or blanking them; affordability and leverage ratios (`loan_to_income`, `payment_to_income`, `revol_bal_to_income`, `open_acc_ratio`); true ordinal encoding for `emp_length` and `sub_grade`; no statistics learned before the split.
2. **EDA on default *rates*,** Information Value, effect sizes (p-values are uninformative at n ≈ 400k), Spearman correlation and VIF.
3. **Modelling:** scikit-learn Pipeline for the logistic baseline; Random Forest (random search); XGBoost (14-trial Optuna search, early stopping); LightGBM. Trained on the natural class balance to keep probabilities calibrated.
4. **Evaluation:** ROC-AUC, Gini, KS, PR-AUC, Brier, log-loss, calibration curves, bootstrap CIs, decile lift, operating-point table.
5. **Robustness:** within-grade AUC, ablation without grade/rate, out-of-time validation, ZIP-code leakage experiment.

## ⚠️ Limitations

- Only *approved* loans are observed (no reject inference), and the data is historical US LendingClub-style data, not LoanTap's own applicants.
- Grade and rate are outputs of another scoring engine; the "no grade/rate" model (AUC 0.704) is the fairer proxy for an independent underwriting layer.
- LGD and margin are assumptions; 2016 vintages are immature (censoring).
- A production version needs a fairness review, monotonic constraints, drift monitoring (PSI) and regulatory sign-off.

## 📁 Repository structure

```
loan_tap/
├── LoanTap_Credit_Underwriting_Final.ipynb   # full analysis, executed
├── LoanTap_Credit_Underwriting_Final.pdf     # printable copy of the notebook
├── results.json                              # key metrics written by the notebook
├── images/                                   # figures used in this README
├── requirements.txt
└── README.md
```

The dataset is **not included** (96 MB). Download the LoanTap case-study dataset (396,030 rows, 27 columns) and save it next to the notebook as `loan_tap_dataset.csv`.

## ▶️ How to run

```bash
python -m venv .venv
.venv\Scripts\activate        # macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
jupyter lab                   # open the notebook, Run All
```

The first run trains every model (roughly 10 minutes on one CPU core). Heavy steps are cached in a local `cache/` folder, so later runs finish in a couple of minutes. Delete `cache/` to retrain from scratch. Seeds are fixed (`SEED = 42`), but results can differ in the third decimal across library versions.

## 🧰 Tech stack

Python · pandas · NumPy · scikit-learn · XGBoost · LightGBM · Optuna · SHAP · statsmodels · Matplotlib · Seaborn

## 👩‍💻 Author

**Sneha Goyal** · [LinkedIn](https://linkedin.com/in/snehagoyaljain/) · [GitHub](https://github.com/sneha-4515) · [Portfolio](https://datascienceportfol.io/analyticalsneha)
