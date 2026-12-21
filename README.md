# Vaad Bayit: Building Committee Demo

## Problem statement
Is our building committee collecting enough, on time, to cover the building's expenses?

Hypotheses: (1) a few apartments cause most late payments; (2) a one-off roof repair, not routine costs, causes the deficit.

## Data source
Synthetic data for 8 apartments, Jan–Dec 2026, generated in the notebook with a fixed seed. Monthly fee = ₪150 + ₪2 × sqm + ₪40 with a mirpeset.
- `data/expenses.xlsx`: expenses, edited by the committee (not created by the code). Columns: date, category, description, vendor, amount
- `data/raw/`: deliberately messy CSV files
- `data/clean/`: cleaned CSV files
- `vaad.db`: SQLite database (built from the clean data)

## How to run
    pip install -r requirements.txt
    jupyter notebook vaad_bayit.ipynb

Then choose **Run All** and open `dashboard.html`. After editing the Excel file, save it and run again. Delete `vaad.db` to rebuild the database.

## What it does
1. Generates messy data
2. Cleans duplicates, missing values, text in number columns and 10× outliers
3. Stores it in SQLite, reports who owes and spending by category, and records new payments
4. Analyses it with groupby, pivot_table, five charts, Fisher's exact test and Spearman correlation

## Main findings
- ₪31,514 collected, ₪41,710 spent: ₪10,196 deficit (₪982 of payments still to verify)
- Without the roof repair: ₪3,804 surplus
- Apartments 3 and 7 account for 88% of late payments (built into the synthetic data)
- No meaningful link between apartment size and late payment

**Recommendation:** verify blank payments, collect ₪2,112 of debts, levy the remaining gap (about ₪890–1,010 per apartment), then save ₪29 per apartment per month.

## Tools
Python, pandas, NumPy, Matplotlib, Seaborn, SciPy, SQLite, Jupyter
