# Stainless Steel Price Outlook for Houston, Texas

A decision-support tool for procurement engineers in steel manufacturing plants: it forecasts the stainless steel pipe/tube Producer Price Index (PPI) up to 3 months ahead, translates that forecast into the price range Houston paid per kg in comparable past months, and tells the buyer whether a supplier quote looks **Cheap, Normal or Expensive**.

| | |
|---|---|
| **Live dashboard** | https://stainless-steel-forecast-6kfrfe2ave4kaymxyaz3so.streamlit.app/ |
| **Dashboard code** | https://github.com/alondracarreon0506/Stainless-Steel-Forecast *(separate repository with the Streamlit app)* |
| **This repository** | Analysis: data, Jupyter notebooks, and the method behind the dashboard |

---

## 1. Business problem

Plants that buy stainless steel in the Houston area face prices that move with raw-material markets (above all **nickel**) and with trade policy (**Section 232 steel tariffs**). Procurement engineers must decide, month by month, **when to buy, how much to commit, and whether a supplier's quote is fair**, and they have to do it without a public, Houston-specific price forecast.

Three questions drive this project:

1. Where is the stainless steel price level heading over the next 1 to 3 months?
2. If the market is in a given condition (Low, Medium or High), what range of prices has Houston actually paid per kg?
3. Given a supplier quote today, is it cheap, normal or expensive compared with that history, and how much does a new tariff change the picture?

Better answers help allocate purchasing budget: lock in a contract when the market is likely to rise, wait when it is likely to ease, and negotiate with a benchmark in hand.

## 2. Proposed solution

The solution is a two-layer approach, delivered as a Streamlit dashboard.

**Layer 1: forecast the national stainless steel pipe/tube PPI (FRED `WPU10170674`).**
The PPI is a monthly, public, long (since 2010) indicator of stainless steel prices. A Prophet model is trained on the PPI's monthly % change with two external signals:
- the **nickel price change of 2 or 3 months earlier** (the PPI reacts to nickel with a lag of about two months), and
- a **tariff window** flag for the months after each major Section 232 announcement.

A hybrid rule uses the lag-2 model when its nickel input is already known and the lag-3 model otherwise, so each forecast month only uses information that really exists (no look-ahead). Horizon: up to 3 months.

**Layer 2: translate the PPI into Houston prices.**
Each month is labeled **Low** (PPI below 100), **Medium** (100 to 150) or **High** (150 or more). Using Houston customs data (import value divided by kilograms, in today's dollars), each regime gets a price range: cheapest quarter, median, most expensive quarter of historical months. The engineer types a quote and gets a Cheap / Normal / Expensive verdict, with tariff pressure switchable ON/OFF as a what-if.

> The dashboard is a **historical benchmark**, not a Houston price forecast. In development no model beat a plain historical average for the monthly Houston import price, so the tool deliberately describes ranges instead of promising a single future price.

## 3. Key results

All numbers are from the notebooks in this repository (data through August 2026; test set = the last 38 months, July 2023 to August 2026, trained only on the earlier 151 months).

**PPI forecast error, 1 month ahead (MAE in index points; lower is better)**

| Model | MAE | RMSE | R2 | Notebook |
|---|---|---|---|---|
| Historical mean | 33.56 | 34.29 | -22.78 | 01 |
| Exponential smoothing (6 months) | 3.72 | 4.28 | 0.63 | 01 |
| Prophet on PPI level (no external signal) | 11.30 | 14.94 | -3.52 | 02 |
| Persistence (last month's value) | 1.66 | 2.22 | 0.900 | 01 |
| Last value + 12-month average change | 1.62 | 2.18 | 0.904 | 01 |
| **Prophet + nickel (lag 2), % change model** | **1.55** | 2.09 | 0.911 | 02 |

Two months ahead, the same model reaches MAE 2.38 (RMSE 3.16, R2 0.799).

**What drives the forecast, and how often the regime is right** (notebook 04, section 6; same 80/20 split)

| Model variant | MAE 1 month ahead | MAE 2 months ahead |
|---|---|---|
| No regressors | 1.72 | 2.63 |
| Tariff window only | 1.73 | 2.77 |
| Nickel (lag 2) only | 1.55 | 2.38 |
| **Nickel (lag 2) + tariff window** (dashboard model) | **1.50** | **2.31** |

- **Feature importance.** Nickel is the input that matters: a 1% nickel change is followed, two months later, by about +0.13 points of monthly PPI change (a typical nickel swing is worth about 0.9 points). The tariff window adds about +0.9 points per month while it is active, but it is active in only 12 of 189 months and rests on 3 events; on its own it does not improve the forecast, and on top of nickel it adds only a small gain. It is treated as a what-if scenario.
- **Confusion matrix (regime Low / Medium / High).** Over the 38 test months (33 Medium, 5 High, no Low), the 1-month forecast named the right regime in 36 months (94.7%) and the 2-month forecast in 35 (92.1%). Every wrong month had an actual PPI within about 2 points of the 150 line, which is why the dashboard flags forecasts within 4 points of a cut point. The High class has only 5 test months, so read these percentages as rough.

The edge over the simple baselines is **small** (about 5% to 7% lower error one month ahead) and, against the strongest baseline, **not statistically significant**. In a paired test on the 38 test months (notebook 04, section 7) the model is closer than "last value + 12-month average change" in 22 months, with an average gain of 0.12 index points; the 95% range of that gain (-0.28 to +0.52) includes zero, and the paired bootstrap and Wilcoxon tests give one-sided p-values of 0.27 and 0.22. The model is clearly better than the historical mean and exponential smoothing, but against the best simple rule it is at least as accurate rather than provably more accurate. The PPI is slow-moving, so last month's value is already a strong forecast; the value of the model is mainly in direction and in flagging when the PPI is about to cross a regime boundary. Errors grow with the horizon, so forecasts near a cut point (100 or 150) should be read as "could be either side".

**Houston price per kg by PPI regime** (customs value, in August 2026 dollars; notebook 04)

| PPI regime | Months | Cheap below | Typical (median) | Expensive above |
|---|---|---|---|---|
| Low (< 100) | 36 | $3.71 | $3.96 | $4.13 |
| Medium (100 to 150) | 65 | $3.69 | $4.22 | $4.62 |
| High (150 or more), all years | 19 | $4.16 | $4.89 | $5.31 |
| High, 2016-2023 | 15 | $4.56 | $5.19 | $5.56 |
| High, 2024-2026 | 4 | $3.02 | $3.19 | $3.29 |

Recent High-PPI months show much lower Houston prices than earlier ones (nickel was much cheaper), which is why the dashboard shows both High rows. The 2024-2026 row rests on only 4 months: treat it as a hint. The Low regime has 36 months here (not 43) because the CPI file starts in August 2016, so the first seven months of 2016 cannot be converted to today's dollars.

**Example output (data as of August 2026, last PPI 154.37, a quote of $3.50/kg)**

| Month | Forecast PPI (tariff pressure OFF / ON) | Regime | Model used |
|---|---|---|---|
| Sep 2026 | 153.57 / 154.94 | High (close to the 150 boundary) | nickel lag 2 |
| Oct 2026 | 153.31 / 156.33 | High (close to the 150 boundary when OFF) | nickel lag 3 |
| Nov 2026 | not available yet | n/a | needs the August 2026 nickel price |

A $3.50 quote is "Cheap" against all High months since 2016 but "Expensive" against the High months since 2024, which illustrates why the context of the market matters.

## 4. Repository structure

```
.
├── README.md
├── requirements.txt
├── notebooks/
│   ├── 00_exploratory_data_visualizations.ipynb  # charts of every dataset, nickel lead, tariff timeline
│   ├── 01_naive_baselines.ipynb                  # simple benchmarks any model must beat
│   ├── 02_prophet_nickel_ppi.ipynb               # Prophet, nickel lag analysis, Prophet + nickel
│   ├── 03_houston_import_prices.ipynb            # Houston $/kg, PPI vs Houston, PPI regimes
│   ├── 04_hybrid_forecast_and_price_ranges.ipynb # 3-month hybrid forecast, price ranges, quote check, feature importance, regime confusion matrix, significance test
│   └── 05_trade_and_employment_visualizations.ipynb # Houston imports vs exports, CPI, and employment context charts (midterm graphs)
└── data/
    ├── README.md                                 # every file: source, frequency, range, how to refresh
    ├── raw/                                      # original downloads (15 files)
    └── processed/
        └── houston_monthly_import_price.csv      # created by notebook 03, read by notebook 04
```

The notebooks are committed **with their outputs** (tables and charts), so results can be read on GitHub without running anything.

| Notebook | Question it answers |
|---|---|
| `00_exploratory_data_visualizations` | What does each dataset look like, how do nickel, scrap, inflation and the tariff events relate to the PPI, and did the PPI rise faster during the tariff windows? |
| `01_naive_baselines` | How well do very simple rules forecast the PPI? |
| `02_prophet_nickel_ppi` | Does Prophet, with nickel as an early signal, beat those rules? |
| `03_houston_import_prices` | How do Houston import prices relate to the PPI, and how are the regimes defined? |
| `04_hybrid_forecast_and_price_ranges` | What is the 3-month outlook, the price range per regime, and is a quote fair? Which inputs drive the forecast, how often is the regime right, and is the gain over the best baseline statistically significant? |
| `05_trade_and_employment_visualizations` | How much stainless steel moves through Houston, do imports and exports move together, and how does regional and national employment compare? (context charts, not used by the models) |

## 5. Data

The repository contains every dataset the notebooks use, in `data/raw/`, so nothing has to be downloaded to reproduce the results. The full list, with source, frequency, date range and refresh instructions, is in [`data/README.md`](data/README.md).

| Dataset | Source |
|---|---|
| PPI stainless steel pipe and tube (target), nickel, CPI | FRED (BLS, IMF): `WPU10170674`, `PNICKUSDM`, `CPIAUCSL` |
| Houston stainless steel imports (value and kilograms, HTS 7218 / 7219 / 7220, customs district 53) | U.S. Census Bureau, USA Trade Online |
| Section 232 tariff events (14 actions, 2018 to 2025) | Hand-built from federal proclamations; source URL in every row |
| Other candidate series (scrap PPI, WTI, Texas natural gas, Texas manufacturing index, ferrochromium) | FRED, EIA, USGS; visualized in notebook 00 and tested during development, not used by the final models |
| Houston stainless steel exports; employment series (Houston and U.S. construction, manufacturing, mining) | U.S. Census Bureau, USA Trade Online; FRED (BLS). Used only for the context charts of notebook 05, not by the models |

Important about the Houston data: it covers flat-rolled and semi-finished stainless steel only (no pipe/tube codes), has no country detail, and uses customs value, which excludes tariffs, freight and insurance.

## 6. How to run

**Requirements:** Python 3.10 to 3.13 and roughly 700 MB of disk for the packages. Each notebook runs in well under a minute.

```bash
# 1. Get the code
git clone https://github.com/alondracarreon0506/Final_Project_Stainless_Steel.git
cd Final_Project_Stainless_Steel

# 2. Create an environment and install the packages
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt

# 3. Open the notebooks
jupyter lab
```

Open the `notebooks/` folder and run the notebooks **in order, 00 to 04** (notebook 05 holds context charts and can be run at any time), each with *Kernel > Restart & Run All*. Notebook 03 creates `data/processed/houston_monthly_import_price.csv`, which notebook 04 needs. (Notebooks 00, 01, 02 and 05 are independent of the others.) Notebook 00 ends with an optional year dropdown that needs a live Jupyter session; the two static charts above it show the same view.

Or run everything from the command line:

```bash
cd notebooks
jupyter nbconvert --to notebook --execute --inplace \
    00_exploratory_data_visualizations.ipynb 01_naive_baselines.ipynb \
    02_prophet_nickel_ppi.ipynb 03_houston_import_prices.ipynb \
    04_hybrid_forecast_and_price_ranges.ipynb 05_trade_and_employment_visualizations.ipynb
```

**Google Colab:** in a new notebook run

```python
!git clone https://github.com/alondracarreon0506/Final_Project_Stainless_Steel.git
%cd Final_Project_Stainless_Steel
!pip install -q -r requirements.txt
%cd notebooks
```

then open and run the notebooks from that folder (the paths inside the notebooks are relative to `notebooks/`).

**Reproducibility notes**
- The notebooks use relative paths only. No Google Drive or other private location is needed.
- Verified: all five notebooks run top to bottom without errors on Python 3.13 with pandas 3.0 and with pandas 2.3, and give the same numbers as above. Prophet is optimized numerically, so on another operating system the last decimal can differ.
- To update the forecast with newer data, replace the files in `data/raw/` following [`data/README.md`](data/README.md) and re-run notebooks 03 and 04. The deployed dashboard does this automatically for the PPI, nickel and CPI (live from FRED).

## 7. Method in brief

0. **Exploration** (notebook 00). Charts of every series, year-over-year growth, the cross-correlation between nickel and the PPI (strongest at a lead of 2 months, r = 0.72) and the tariff timeline. In the three tariff windows the PPI rose about 1.2% per month on average against 0.2% in other months. This is where the choice of nickel as the signal and of the tariff events as a scenario switch comes from.
1. **Target and split.** Monthly PPI, split 80/20 in time order (151 train months, 38 test months). No shuffling.
2. **Baselines first** (notebook 01), so that the model's value is measured, not assumed.
3. **Nickel lag analysis** (notebook 02). The correlation between the PPI monthly % change and the nickel % change *k* months earlier peaks at **k = 2** in every sub-period (2011-2015, 2016-2020, 2021-2026).
4. **Prophet on % change, flat trend, with a regressor.** Trained on the PPI's monthly % change (a level trends; a % change is stable). Predicted changes are chained back into index points from the last real PPI.
5. **Hybrid horizon** (notebook 04). A lag-2 regressor is only honest up to 2 months ahead. For month +3 the lag-3 model is used; if the needed nickel month does not exist yet, the dashboard says "not available yet" instead of guessing. `pct_change(fill_method=None)` is used so that a missing nickel month is not silently turned into a fake 0% change.
6. **Tariff window.** 1 in the announcement month and the 3 months after each *main* Section 232 event (3 events: Mar 2018, Feb 2025, Jun 2025). It is an optional what-if switch, described as a historical average from very few events.
7. **Regimes and prices in today's dollars.** Low < 100, Medium 100 to 150, High >= 150. Prices are converted with the CPI so an old price and a current quote are comparable; ranges use the 25th, 50th and 75th percentiles, which are less distorted by single odd months than min and max.

## 8. Limitations and next steps

- **Small forecasting edge.** One-month MAE is about 1.5 index points versus 1.62 to 1.66 for the best simple rules, and the difference is not statistically significant (notebook 04, section 7). Do not read the PPI forecast as precise.
- **Three main tariff events.** The tariff effect is a historical average from only three episodes; it is a scenario switch, not a prediction.
- **Houston price is a benchmark, not a forecast.** The PPI and the Houston import price move together in levels (correlation 0.69) but month-to-month changes are almost unrelated (0.09), and the 24-month rolling correlation is unstable and sometimes negative.
- **Import price is not a quote.** Customs value excludes duties and freight, covers flat-rolled and semi-finished products, and has no pipe/tube detail; the High 2024-2026 row has only 4 months.
- **Manual updates.** Houston imports and the tariff events file are updated by hand; the nickel series must reach the latest PPI month to unlock the third forecast month.


## 9. Data sources and acknowledgements

Federal Reserve Bank of St. Louis (FRED), U.S. Bureau of Labor Statistics, International Monetary Fund, U.S. Energy Information Administration, U.S. Census Bureau (USA Trade Online), Federal Reserve Bank of Dallas, U.S. Geological Survey, and the federal proclamations and legal summaries cited in `data/raw/section_232_events.csv`. Forecasting uses [Prophet](https://facebook.github.io/prophet/).

Author: Alondra Carreon and Calissa Leong. Course/organization: RCEL 506 - STATS & DATA FOR ENGINEERS 