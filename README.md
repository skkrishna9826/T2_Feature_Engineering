# T2: Perform statistical analysis and feature engineering to identify meaningful predictors

- **Intern:** Krishnan S
- **Domain:** Data Science with Python (26T-M2-DSP)
- **Project:** 26T-M2-DSP-P02, Lead Conversion Prediction
- **Main output:** Feature engineering report (features.csv)

## Goal
Find which columns are linked to a client saying yes, and create new features that capture useful patterns.

## What was done
- Ran chi-square tests for text columns and Mann-Whitney tests for number columns against the yes/no target.
- Created three features: contacted_before, many_calls and age_group.
- Compared the share saying yes for each new feature.
- Saved the result as features.csv.

## Dataset
Public [UCI Bank Marketing](https://archive.ics.uci.edu/dataset/222/bank+marketing) data (bank-additional-full.csv) from a Portuguese bank's phone campaigns. It is not company data.

## Results
Earlier contact was strongly linked to saying yes: 63.8% against 9.3%. Almost every column was significant (p below 0.05); the exceptions were loan (p = 0.577) and housing (p = 0.057).

| New feature | Meaning | Share saying yes |
|---|---|---|
| contacted_before | pdays is not 999 | Yes 63.8%, no 9.3% |
| many_calls | More than 3 calls in this campaign | Yes 7.3%, no 12.2% |
| age_group | Young (30 or under), adult (31 to 60), senior (over 60) | 15.2%, 9.4%, 45.5% |

Selected p-values: job 3.27e-199, marital 1.78e-26, education 3.75e-38, default 5.22e-89, contact 1.72e-189, day_of_week 3.09e-05, age 0.0156, campaign 3.63e-38, cons.conf.idx 7.1e-17. Month, poutcome, pdays, previous, emp.var.rate, euribor3m and nr.employed gave p so small that Python shows it as 0.

These are associations and do not prove cause.

## Files
- `T2_Feature_Engineering.ipynb`
- `T2_Report.pdf`
- `requirements.txt`

Data files that are not stored here: clean_data.csv (input) and features.csv (output), both from the Colab file panel.

## How to run
1. Open the notebook in Google Colab (or Jupyter).
2. Run all cells from top to bottom. The Setup cell rebuilds the files from earlier tasks if they are missing, and downloads the dataset if needed.
3. Install the packages in `requirements.txt` first if you run it on your own computer: `pip install -r requirements.txt`.

## Notes
- Everything is for learning and the internship; the model should support decisions, not make them alone.
- The data is from 2008 to 2010, so a real use would need retraining on current company data.
