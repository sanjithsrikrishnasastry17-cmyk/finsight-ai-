# FinSight AI — AI-Powered Personal Finance Management System

AI for Finance, CIA-2 project (Option 1).

**Live app:** https://finsight-ai-7jqm.onrender.com (hosted on Render)

**Source code:** https://github.com/sanjithsrikrishnasastry17-cmyk/finsight-ai-

FinSight AI reads a bank statement, categorises every transaction with machine learning, flags unusual or duplicate charges, forecasts next month's spending and recommends ranked ways to save. It also answers plain-English questions about your money.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The complete application: interface, AI models and sample-data generator, in one file |
| `sample_transactions.csv` | The 6-month demo statement (299 transactions), usable with the CSV import |
| `README.md` | This file |

## How to run

No installation or server is needed.

1. Download `index.html`.
2. Double-click it to open it in Chrome, Edge or Firefox.
3. The app loads with sample data. To use your own data, go to **Transactions → Use your own bank statement** and choose a CSV with columns `date,description,amount` (date as `YYYY-MM-DD`, spending as negative numbers).

## How to deploy

Any static host works, because the app is a single HTML file:

- **GitHub Pages:** push `index.html` to a repository, then Settings → Pages → deploy from the main branch.
- **Netlify / Vercel:** drag the folder onto the dashboard.
- **Render:** create a Static Site pointing at the repository, publish directory `.`.

## AI components (all in `index.html`)

| Component | Technique | Code section |
| --- | --- | --- |
| Transaction categorisation | Multinomial Naive Bayes on words + character trigrams, temperature-scaled confidence, active learning from user corrections | `train()`, `predict()`, `classify()` |
| Anomaly detection | Robust z-score (median and MAD) per merchant or category; duplicate-charge rule | `analyze()` |
| Forecasting | Linear regression trend averaged with a 3-month moving average, anomalies excluded | `linreg()`, `analyze()` |
| Pattern mining and advice | Recurring-payment detection; rule engine (50/30/20, savings rate, trends, subscriptions, emergency fund) ranked by rupee impact; health score | `recommend()`, `score()` |
| Natural-language queries | Intent, category and month extraction with keyword and synonym matching | `ask()` |

## Tech stack

HTML5, CSS, vanilla JavaScript, SVG charts. No external libraries; Google Fonts only. All processing runs in the browser, so no financial data leaves the device.

## Use of AI tools

Claude (Anthropic) was used to design the architecture, choose algorithms, write and debug the code, generate the sample data, run automated browser tests (Playwright) and draft the report.
