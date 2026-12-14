# When Does Direct Forecasting Outperform Recursive Forecasting for PJM Load?

## 1. Get the files

Download [Analysis_Complete.ipynb](https://github.com/swwj0001/PJM/raw/refs/heads/main/Analysis_Complete.ipynb) and [PJM.xlsx](https://www.eia.gov/electricity/gridmonitor/knownissues/xls/PJM.xlsx) into the same folder. 

Can download the necessary data from 'https://www.eia.gov/electricity/gridmonitor/dashboard/electric_overview/US48/US48'.

The notebook reads the `Published Hourly Data` and `Known Data Issues` sheets. 

## 2. Run the notebook

Use Python 3.12. Open a terminal in the folder containing both files.

First run `python -m venv .venv`, then `.venv\Scripts\activate.bat`.

Install the dependencies and run all cells in order.

```bash
python -m pip install ipython nbformat pandas==2.2.3 numpy==2.3.5 openpyxl==3.1.5 scikit-learn==1.8.0 matplotlib==3.10.8
python -m IPython --matplotlib=agg -i Analysis_Complete.ipynb
```

## 3. Reproduce the paper tables

Tables 1 and 2 summarize the features and dates in `Create Features`, `Forecast Function`, `Training Windows` and `Test Origins`. After the notebook finishes, paste this block at the IPython prompt to print the numerical results.

```python
# Table 3 - TestGapSummary.csv, direct minus recursive MAE (MW)
stats = summary.set_index("Comparison")[["Gap", "Low", "High"]]
print(stats.round().where(stats.abs() >= 1, stats.round(1)))

# Table A1 - direct forecast at h = 24, lags 1, 2, 3, 24 and 168 (MW, UTC)
target = pd.Timestamp("2024-07-02 05:00")
print(y.loc[target - pd.to_timedelta([24, 25, 26, 24, 168], unit="h")])

# Table A2 - TestMAE.csv, test MAE (MW)
print(test.loc[[1, 6, 12, 15, 23, 24]].round().astype(int).T.to_string())

# Table A3 - TestMAEDelayChange.csv, one-hour delay (%)
delay = change.loc[[1, 6, 12, 23, 24]]
recursive = delay.filter(like="Recursive").agg(["min", "max"], axis=1)
direct = delay.filter(like="Direct").agg(["min", "max"], axis=1)
ranges = pd.concat({"Recursive": recursive, "Direct": direct}, axis=1)
print(delay.filter(like="Naive").round(1), ranges.round(1), sep="\n")

# Table A4 - TestH12Calendar.csv, 3-month window at h = 12
cols = ["Group", "Cases", "Recursive MAE", "Direct MAE", "Recursive bias"]
print(calendar.loc[calendar["History"] == 3, cols].round().to_string(index=False))

# Check the 3-month recursive MAE at h = 12 in Table A2
rows = pd.read_csv("TestPredictions.csv").query("History == 3 and Horizon == 12")
errors = (rows["Recursive"] - rows["Actual"]).abs()
print(errors.count(), round(errors.mean()))  # 358 forecasts, 6554 MW
```
