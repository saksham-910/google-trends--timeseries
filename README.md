# Google Trends & Data Visualisation 

## What this notebook does
Compares Google Trends search-interest scores against real-world time series to see if search volume tracks reality:
- "Tesla" search interest vs. TSLA stock closing price
- "Bitcoin" news search vs. BTC-USD daily closing price
- "Unemployment Benefits" search vs. the actual US unemployment rate (UNRATE, incl. COVID-era 2020 spike)

## Data files
| File | Columns | Frequency |
|---|---|---|
| `TESLA Search Trend vs Price.csv` | MONTH, TSLA_WEB_SEARCH, TSLA_USD_CLOSE | Monthly |
| `Bitcoin Search Trend.csv` | MONTH, BTC_NEWS_SEARCH | Monthly |
| `Daily Bitcoin Price.csv` | DATE, CLOSE, VOLUME | Daily |
| `UE Benefits Search vs UE Rate 2004-19.csv` | MONTH, UE_BENEFITS_WEB_SEARCH, UNRATE | Monthly |

## Notebook flow
1. **Data Exploration** — `.shape`, `.columns`, `.describe()`, f-string min/max checks per dataset
2. **Data Cleaning**
   - `.isna().values.any()` / `.isna().values.sum()` to find missing values (only `Daily Bitcoin Price.csv` had 2 NaNs)
   - `pd.to_datetime()` to convert MONTH/DATE columns from strings to datetime objects on all 4 dataframes
3. **Resampling** — `df_btc_price.resample('M', on='DATE').last()` (or similar) to collapse daily BTC price down to monthly, so it's comparable to the monthly search-interest data
4. **Visualization** — three dual-axis charts using `ax.twinx()`, each with its own styling (colors, `dpi`, `linewidth`, tick rotation/fontsize) to lay search interest and price/rate on the same timeline

## Key techniques covered
- `.resample()` to change periodicity (daily → monthly) so two series become comparable
- `matplotlib.dates` Locators/Formatters for cleaner date axes
- `ax1 = plt.gca()`, `ax2 = ax1.twinx()` — two y-axes sharing one x-axis, so search score (0–100) and price ($) can share a chart without one flattening the other
- Chart styling: `figsize`, `dpi`, `linestyle`, `linewidth`, `marker`, named colors vs. HEX, `.grid()` for spotting seasonality
- `.isna().values.sum()` for a fast missing-value count across a whole dataframe
