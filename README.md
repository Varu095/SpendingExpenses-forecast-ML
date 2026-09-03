# Expense Tracker + Forecast

A small end-to-end ML project: simulate a realistic daily expense dataset,
explore spending patterns, and build a simple model to forecast future spend.

## Why this project
Most beginner ML repos jump straight to `model.fit()` on a clean Kaggle
dataset. This project walks through the full pipeline instead — generating
data, cleaning/aggregating it, visualizing patterns, engineering features,
and evaluating a forecasting model — the same steps you'd use on any
real-world tabular data.

## Project structure
```
expense-forecast/
├── data/
│   └── simulated_expenses.csv   # generated dataset (3 months of expenses)
├── generate_simulated_data.py   # script that creates the dataset
├── notebook.ipynb                # full analysis + forecasting pipeline
└── README.md
```

## Dataset
`generate_simulated_data.py` creates ~3 months of realistic daily expenses
across 5 categories (food, travel, shopping, bills, other), with:
- More entries/spending on weekends
- Category-specific amount ranges (e.g. bills > shopping > food)
- Monthly recurring "rent" entries

Regenerate it anytime with:
```
python generate_simulated_data.py
```

## What the notebook covers
1. Load and inspect the data
2. Spending breakdown by category
3. Daily spending trend over time
4. Spending patterns by day of week
5. Feature engineering (previous day's spend, 3-day rolling average, day of week)
6. A simple linear regression model to forecast next-day spending
7. Predicted vs. actual spend visualization
8. Findings and possible improvements

## Key takeaways
- Bills and shopping dominate total spend, with weekend spikes in
  discretionary categories like food and shopping.
- A simple linear regression using recent spend history and day-of-week
  gets reasonably close to actual values, but struggles on days with large
  one-off purchases (e.g. rent, electronics) — a good example of where a
  simple model's limitations show up.

## Possible next steps
- Add more features (e.g. "is it month-end", "is it a holiday")
- Try a non-linear model (e.g. random forest) and compare performance
- Swap in real personal spending data over a longer time period

## Status
✅ Complete — pipeline runs end-to-end on simulated data.