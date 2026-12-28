# indonesia-nickel-downstreaming
Export transformation and forecasting of Indonesia's nickel exports using SARIMAX, Random Forest and XGBoost. Final project, Introduction to Data Science for Economics, Universitas Andalas.
# Indonesia's Nickel Downstreaming
Export Transformation and Forecasting with Machine Learning

**Wilma Nisa Ayuni (2410512048)**  
Introduction to Data Science for Economics  
Faculty of Economics and Business, Universitas Andalas  
Lecturer: Dr. Nadhifa Sofia, S.Kom.

## Data
- UN Comtrade: monthly exports, Dec 2012 – Oct 2026 (https://comtradeplus.un.org)
- World Bank Pink Sheet: nickel price (https://www.worldbank.org/en/research/commodity-markets)

## Models
SARIMAX, Random Forest and XGBoost, compared with a naive benchmark.

## Results
- Best on the last 12 months: XGBoost (MAPE 8.8%, naive 9.5%)
- 12-month forecast (Nov 2026 – Oct 2027): USD 43.1 billion
- Before the ban, no model beat the naive benchmark, so the ban's effect is inconclusive.

## How to run
Open the notebook in Colab, choose Runtime > Run all, then upload the two data files.
