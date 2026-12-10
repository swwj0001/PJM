## Results

All results in the final paper come from `Analysis_Complete.ipynb`.

## Environment
- Python 3.12, Jupyter Notebook
- pandas, numpy, openpyxl, scikit-learn, matplotlib

## Install dependencies:
pip install pandas numpy openpyxl scikit-learn matplotlib

## Data
Source: EIA Hourly Electric Grid Monitor (https://www.eia.gov/electricity/gridmonitor/).
Download the Excel file for the PJM balancing authority and save it as `PJM.xlsx`.

## Setup
- Forecasts are issued daily at 05:00 UTC for horizons 1 to 24 hours.
- Training windows: 3, 6, 12, and 18 months.
- Ridge alpha is selected on July to December 2024 from {0.001, 0.01, 0.1, 1, 10, 100, 1000, 10000}.
- Models are then retrained on data up to December 31, 2024 and tested on 2025 (358 forecast origins).
- The weekly block bootstrap uses 2,000 resamples with a fixed random seed (0).

## Output
| File | Content | Used in paper |
|---|---|---|
| `ValidationAlpha1.csv` | Validation MAE with alpha = 1 | Section 5.2 |
| `AlphaGrid.csv` | Validation MAE for every alpha | Section 5.2 |
| `ValidationTuned.csv` | Validation MAE after tuning | Section 5.2 |
| `SelectedAlpha.csv` | Selected alpha by window and horizon | Section 5.2 |
| `TestPredictions.csv` | All 2025 test forecasts | Results |
| `TestMAE.csv` | Test MAE by horizon and window | Table A2, Figure 1 |
| `TestMAE.png` | Test MAE plot | Figure 1 |
| `TestGap.csv` | Direct minus recursive MAE with 95% CI by horizon | Figure 2 |
| `TestGap.png` | Paired difference plot | Figure 2 |
| `TestGapSummary.csv` | Average difference by training window | Table 3 |
| `TestMAEDelay.csv` | Test MAE under a one-hour publication delay | Appendix A.4 |
| `TestMAEDelayChange.csv` | Percentage change under the delay | Table A3 |
| `TestGapDelay.csv` | Paired differences under the delay | Appendix A.4 |
| `DelayTraceRecursive.csv`, `DelayTraceDirect.csv` | Input trace for one delayed forecast | Appendix A.4 |
| `TestH12Calendar.csv` | h = 12 errors by season, day type, and clock hour | Table A4 |
| `TestPaths.png` | Three 24-hour forecast paths | Figure A1 |
| `ValidationOutlierSensitivity.csv` | Outlier check in the validation period | Appendix A.6 |
| `TestOutlierSensitivity.csv` | Outlier check in the 2025 test | Section 6.5 |