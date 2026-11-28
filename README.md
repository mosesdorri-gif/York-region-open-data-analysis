# Crime Occurrences in York Region: A Vaughan Deep Dive

An exploratory data analysis and forecasting project on police-reported occurrence data for York Region, Ontario, with a focus on **Vaughan**. The notebook profiles what gets reported and where, measures trends and seasonality, forecasts the most common occurrence type with a backtested model, and tests whether time of day really matters.

## Questions

1. What kinds of occurrences are reported in Vaughan, and how concentrated are they?
2. Where do they happen (business, residence, outdoors)?
3. How have monthly counts changed over time, and is there a seasonal pattern?
4. What will *Theft Under $5000* look like over the next two years, and how much should that forecast be trusted?
5. Does time of day matter, and is the pattern real or a recording artifact?

## Dataset

- **Source:** York Region police-reported occurrence data (CSV export). The file is not included in this repository; download it separately and update `DATA_PATH` in the first cell.
- **Columns used:** `Municipality`, `Occurrence Type`, `Location Code`, `Occurrence Date`, `Time`
- **Scope:** all of York Region for context and the time-of-day comparison; Vaughan for the main analysis

## What the notebook does

| Section | Analysis |
|---|---|
| Load and clean | Missingness audit, explicit date/time parsing with failure reporting, automatic removal of an incomplete final month |
| Vaughan in context | Occurrence counts by municipality |
| Occurrence types | Counts, shares, cumulative share, skew (mean vs. median) |
| Location | Share by location type; where each of the top eight types occurs |
| Trends | Monthly series with 12-month rolling average, full-year totals, year-over-year change, small multiples for the top six types |
| Theft Under $5000 | Linear trend and Kendall's tau, seasonal index from a centred moving-average decomposition (when at least 24 months are available) |
| Forecast | Up to five candidate models, a rolling-origin backtest that adapts to the length of the series, and a 12 to 24 month forecast with an 80% interval |
| Time of day | Hourly profile (Vaughan vs. rest of York Region), chi-square and binomial tests, default-timestamp diagnostics, hour-by-weekday heatmap, night share by type, weekday counts |
| Findings summary | A cell that prints the headline results from the live data |

## Forecasting approach

Rather than fitting one model and reporting the output, the notebook compares simple baselines and keeps the one that backtests best:

| Model | Idea |
|---|---|
| `flat` | Each future month equals the average of the last 12 months |
| `trend` | A straight line through the history, fit by least squares |
| `seasonal_naive` | Each future month equals the same month last year |
| `trend_harmonic` | Straight-line trend plus one smooth seasonal wave (2 extra parameters, suited to short series) |
| `trend_season` | Straight-line trend plus a separate effect for each calendar month (needs 4+ years) |

**The backtest adapts to the length of the series.** It uses a rolling origin: train on the history up to a point, forecast the next few months, score against what happened, then move the starting point forward and repeat. The scoring horizon grows with the amount of data (3, 6, or 12 months), and the more complex models are only included when there is enough history to fit them. This makes the comparison workable on a short monthly series. If there are too few months for even three backtests, the notebook falls back to a flat baseline and flags it.

Models are scored by MAE and MAPE. The best model produces the forecast, and the spread of its backtest errors defines an approximate 80% interval.

## Key findings from the original analysis

These figures come from my first pass on the full dataset:

- Vaughan has 25 distinct occurrence types. *Theft Under $5000* is the most common (5,401 records) and *Homicide* the least (5).
- The mean count per type (about 854) is far above the median (365), so a few types dominate the distribution.
- Business locations account for the most occurrences, then residences, then outdoor locations.
- Hourly counts peaked around midnight and bottomed out around 6 a.m. This result needs care: the updated notebook checks whether a share of records carry a default `00:00` timestamp, which can create an artificial midnight spike.

The trend, seasonality, forecast, and time-of-day test results in the updated notebook are computed when you run it on your data, so they are not hard-coded here.

## What changed from the first version

- Replaced the global `fillna('no')` with targeted handling, so dates and times stay parseable and missingness is visible.
- Fixed the time-of-day section, which claimed to use all of York Region but only read the Vaughan subset.
- Replaced the manual removal of the `2026-07` partial month with automatic detection of an incomplete final month.
- Switched the Vaughan subset to an explicit `.copy()` to avoid pandas `SettingWithCopy` problems.
- Replaced the pie chart (location shares) and the scatter plot (monthly series) with bar and line charts, which are easier to read.
- Added trend tests, seasonality, a backtested forecast, municipality context, weekday and hour-by-weekday views, and data-quality diagnostics.

## Limitations

- Counts reflect **reported** occurrences and how they were recorded, not the true level of crime.
- Raw counts are not rates. Fair comparison between municipalities needs population data.
- The forecast extrapolates past patterns; it cannot anticipate policy changes, recording changes, or one-off events, and its interval is approximate. If the series includes the pandemic years, they may distort both the trend and the seasonal pattern.
- Trend tests treat months as independent, so their p-values are optimistic.
- Recorded times can include defaults or rounding.

## How to run

1. Open `Project_1.ipynb` in Google Colab or Jupyter.
2. Set `DATA_PATH` in the Setup cell to the location of the occurrence CSV.
3. Run all cells in order.

**Requirements:** Python 3, pandas, numpy, matplotlib, seaborn, scipy. No other packages are needed, and Colab includes all of them.

## Repository structure

```
.
├── README.md
├── Project_1.ipynb   # full analysis notebook
└── data/             # not included; add the occurrence CSV here
```

## Possible extensions

- Normalise by population to compare municipalities as rates.
- Add a seasonal ARIMA or ETS model and check whether it beats the baselines in the backtest.
- Map occurrences geographically if coordinates or divisions are available.
- Test whether the time-of-day pattern differs by season.
- Check for a structural break around 2020 and refit on the later period if one exists.
