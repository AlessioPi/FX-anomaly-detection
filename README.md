# Can the Swiss franc detect financial crises?

The franc is a safe-haven currency: when markets are under stress, investors buy it and every CHF exchange rate falls at the same time. This project tests whether the daily exchange rates published by the Swiss customs administration (BAZG) can flag **global financial crises and shocks specific to the franc**, without giving the models any label.

We built four unsupervised anomaly detectors and compared them under one evaluation protocol, fixed before modelling: same data, same list of crises, same number of alarms.

*University project (Data Mining, Universidad Politécnica de Madrid, December 2026).*

**Authors:** [Zsombor Ádám](https://github.com/zombi170), [David Kisteleki](https://github.com/kistelekidave), [Alessio Pizzini](https://github.com/AlessioPi), [Davide Redaelli](https://github.com/WesleySnaiper)

## Results

**Yes for large shocks, no for mild ones.** Settings were chosen on 2002–2014 and tested on 2015–2026, a period with 14 global crises (VIX peaks) and 5 separate franc shocks.

| Model | Weighted F1, tuning | Weighted F1, test | Crises found | Franc shocks found |
|---|---|---|---|---|
| **Robust Mahalanobis distance** | 0.50 | **0.53** | 7 / 14 | 2 / 5 |
| Isolation Forest | 0.57 | 0.52 | 7 / 14 | 3 / 5 |
| Bayesian changepoint detection (BOCPD) | 0.60 | 0.47 | 6 / 14 | 3 / 5 |
| 3σ baseline | 0.33 | 0.44 | 6 / 14 | 2 / 5 |
| Ensemble (BOCPD + Isolation Forest) | 0.64 | 0.39 | 5 / 14 | 4 / 5 |
| Ensemble (all four models) | 0.49 | 0.39 | 5 / 14 | 3 / 5 |
| PCA absorption ratio | 0.62 | 0.32 | 4 / 14 | 1 / 5 |
| Random alarms | 0.12 | 0.14 | | |

The weighted F1 combines precision with a recall in which severe crises count more.

![Crises of the test period found by each model](docs/images/crisis_coverage.png)

- All four models find March 2020, April 2025 and the end of the EUR/CHF floor in January 2015.
- The models that were tuned the most lost the most on new data. With 13 tuning crises, a large search fits those crises and not the next ones.
- Combining the models did not improve the detection of global crises. It moved the alarms towards franc shocks.

### Read with care

- With 14 test crises, one hit more or less moves the F1 by about 0.07. The top three models are not clearly different from each other.
- Most alarms come 0 to 10 trading days after the crisis date. The models confirm a crisis, they do not anticipate it.
- The VIX measures stress in US equities. Some of its peaks have no counterpart in exchange rates.

## Where to start

| Document | Content |
|---|---|
| [Report](docs/report.pdf) | The full project in 7 pages |
| [Presentation](docs/presentation.pdf) | The project in slides |

## Repository

```
docs/         report and presentation
notebooks/    preprocessing, evaluation protocol, models, comparison
data/         cleaned panel of 8 currencies and list of crises
results/      daily scores, metrics and parameters of each model
```

| Notebook | What it does |
|---|---|
| `01_preprocessing` | From 548,248 raw rows to a clean panel of 8 currencies: dates, gaps, pegs, typos |
| `02_evaluation_protocol` | List of crises, alarm budget, metrics, random and 3σ baselines |
| `03_bocpd` | Bayesian online changepoint detection |
| `04_isolation_forest` | One-sided Isolation Forest on two market-level features |
| `05_pca_absorption` | Share of variance explained by the common factor, and its size |
| `06_robust_mahalanobis` | Distance of each day from the previous 120 days, with a robust covariance |
| `07_model_comparison` | Comparison, crises found by each model, ensembles |

## Reproduce

```bash
git clone https://github.com/AlessioPi/FX-anomaly-detection.git
cd FX-anomaly-detection
pip install -r requirements.txt
jupyter notebook notebooks/
```

Notebooks 02 to 07 run with the files in this repository. Notebook 01 also needs the raw archive, which is not included ([how to get it](data/README.md)).

Notebooks 03 to 07 overwrite the files in `results/`. The parameters in `results/*/params.json` are the ones used in the report, and with them every model gives the published scores.

Two results depend on the software versions, so keep the ones in `requirements.txt`:

- **Robust Mahalanobis:** with scikit-learn 1.8 the robust covariance estimate changes and the test F1 goes from 0.53 to 0.44 (6 crises instead of 7), the same as the 3σ baseline.
- **PCA absorption ratio:** the Optuna search in notebook 05 can select other parameters on another machine, because many configurations tie on 13 crises. In our repeated runs the test F1 was between 0.25 and 0.39.

## Data and licence

The code is under the [MIT licence](LICENSE). The exchange rates come from the [Central Bank Exchange Rates](https://github.com/AllRates-Today/central-bank-exchange-rates) dataset by [AllRatesToday](https://allratestoday.com) and stay under CC BY-NC 4.0: see [data/README.md](data/README.md).
