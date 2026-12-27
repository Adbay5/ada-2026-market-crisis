# Can Market Stress Signal the Next Crisis? An NIPD Approach to the S&P 500

Adam Bayati, University of Lausanne, Advanced Data Analytics, 2026

**Question:** can three simple indicators of market stress (volatility, the slope of the yield curve and the change in the credit spread) signal a crisis of the US stock market within the next 12 months?

- Report: [paper.pdf](paper.pdf)
- Video: [slides_video_ADA.mp4](slides_video_ADA.mp4)

## Data

The data are not included, because the file contains Moody's bond yields (columns `AAA` and `BAA`), which are copyrighted and cannot be redistributed without Moody's consent.

1. **Welch and Goyal data:** download the [updated data, up to 2025](https://docs.google.com/spreadsheets/d/1qwpl2R_DNujpU5YUkk8lacP1tTeMb9iJ/edit) from [Amit Goyal's website](https://sites.google.com/view/agoyal145) (File > Download > Microsoft Excel). Rename the file `Amit_Data.xlsx` and put it next to the notebooks.
2. **FRED data:** `01_data.ipynb` downloads the series `BAA`, `AAA`, `GS20`, `TB3MS`, `GS10`, `SP500` and `WTISPLC` from [FRED](https://fred.stlouisfed.org). No key is needed, only an internet connection.

## How to run

The code was tested with Python 3.11.

```
pip install -r requirements.txt
```

Then open the notebooks and run each one from top to bottom, in this order:

| Notebook | Role | Time |
|---|---|---|
| `01_data.ipynb` | Loads the Welch and Goyal file and downloads the FRED data | seconds |
| `02_preparation.ipynb` | Builds the crisis measure, the targets and the indicators | seconds |
| `03_crisis_models.ipynb` | Estimates and tests the logit, bagging and the neural networks | about 4 min |
| `04_robustness.ipynb` | Oil correlation and other definitions of a crisis | seconds |
| `05_max_loss.ipynb` | Predicts the maximum loss over the next 12 months | about 4 min |
| `06_figures.ipynb` | Final tables and figures | seconds |

The total is about 10 minutes on a laptop. The parameters are in `config.py`. Each notebook saves its results in `intermediate/` for the next ones, and the figure of the report is saved in `figures/`.

## Main results

- Out of sample (1961-2024), the logit ranks risky months better than chance: its AUC is 0.696 with a fixed split and 0.635 with an expanding window.
- Bagging and neural networks do not clearly beat the logit.
- The exact probability is harder to estimate: the out-of-sample R² is close to zero.
- At the end of November 2026, the crisis probability is 22.8%, against 13.9% on average.
