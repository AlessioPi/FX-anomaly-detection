# Data

| File | Content |
|---|---|
| `processed/clean_fx_daily_prices_chf.csv` | Daily price of 8 currencies in Swiss francs, 3 January 2000 to 12 October 2026 |
| `processed/clean_fx_daily_returns_chf.csv` | Daily log returns of the same currencies |
| `processed/clean_fx_daily_imputation_mask.csv` | 1 where the price was filled or corrected, 0 where it was observed |
| `ground_truth/crises.csv` | 32 VIX peaks and 10 documented CHF events, with category and weight |

EUR and JPY start in January 2000, the other six currencies in January 2002.

## Source and licence

The rates were published by the Swiss customs administration (BAZG) and collected by AllRatesToday in the dataset
[Central Bank Exchange Rates](https://github.com/AllRates-Today/central-bank-exchange-rates) (snapshot ending 13 October 2026).
We corrected the dates, filled the short gaps, fixed one price typo and computed the returns, as described in
`notebooks/01_preprocessing.ipynb`.

The source dataset is licensed under [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). The files in `processed/`
keep that licence: they can be used for non-commercial purposes, with credit to
[AllRatesToday](https://allratestoday.com). The MIT licence of this repository covers the code only.

The VIX peaks come from the CBOE VIX daily close (Yahoo Finance, `^VIX`). The size of the CHF events comes from ECB reference
rates.

## Raw archive

Only notebook 01 needs it, together with the optional rebuild of the ground truth in notebook 02. Download the dataset above and put
its CSV files and `sources.json` in `data/archive/`.
