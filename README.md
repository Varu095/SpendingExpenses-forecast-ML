# Expense Tracker + Forecast

A beginner ML project that explores daily spending and forecasts the next day's total, using simulated data.

## Project structure
```
data/simulated_expenses.csv
notebook.ipynb
README.md
```

## Dataset
126 simulated expense entries from 1 June to 29 August 2026, across five categories: food, travel, shopping, bills and other.

## What the notebook covers
1. Data loading and checks
2. Spending by category
3. Daily trend and day-of-week patterns
4. Features: previous day's spend, 3-day rolling average, day of week
5. Linear regression with a chronological train/test split
6. Predicted vs actual spend

## Results
- Shopping and bills are the largest categories, at about Rs 19,600 each.
- Mean absolute error on the test period: **Rs 524.56**.
- This error is large compared with average daily spend (about Rs 655), so the forecasts are not reliable.

## Run it
```bash
pip install pandas numpy matplotlib scikit-learn notebook
jupyter notebook notebook.ipynb
```

## Next steps
- Compare against a simple average baseline
- Add a month-end or rent-day feature
- Test on real spending data over a longer period
