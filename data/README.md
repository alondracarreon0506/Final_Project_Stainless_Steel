# Data

All inputs the notebooks need are stored here, so the project runs without downloading anything. The files are **snapshots**: the PPI and CPI end in August 2026, nickel and Houston imports in July 2026. Re-running the notebooks on these files reproduces the numbers in the main README.

## `raw/` (original downloads, not edited)

| File | What it is | Frequency / range | Source | Used in |
|---|---|---|---|---|
| `ppi_stainless_pipe_tube.csv` | Producer Price Index, Steel Pipe and Tube, Stainless Steel (Dec 2010 = 100). **The forecast target.** | Monthly, 2010-12 to 2026-08 | FRED, series [`WPU10170674`](https://fred.stlouisfed.org/series/WPU10170674) (U.S. Bureau of Labor Statistics) | 00, 01, 02, 03, 04 |
| `nickel_price.csv` | Global price of nickel, USD per metric ton. Main raw-material signal. | Monthly, 1992-01 to 2026-07 | FRED, series [`PNICKUSDM`](https://fred.stlouisfed.org/series/PNICKUSDM) (IMF) | 00, 02, 04 |
| `cpi.csv` | Consumer Price Index for All Urban Consumers (inflation). Converts old prices to today's dollars. One month (Oct 2025) is blank in the source. | Monthly, 2016-08 to 2026-08 | FRED, series [`CPIAUCSL`](https://fred.stlouisfed.org/series/CPIAUCSL) (BLS) | 00, 04 |
| `section_232_events.csv` | Hand-built list of 14 U.S. Section 232 steel tariff actions (announcement and effective dates, rate, who is affected, verification level, source URL). | Event list, 2018-03 to 2025-06 | Federal Register / White House proclamations / law-firm summaries (URL in each row) | 00, 04 |
| `htx_stainless_imports.xlsx` | Stainless steel imports for consumption, customs district 53 (Houston-Galveston), HTS 7218, 7219, 7220 at 6-digit level, customs value ($) and quantity (kg), all countries aggregated. Sheet `Query Results` holds the data, sheet `Query Parameters` the exact query. | Monthly, 2016-01 to 2026-07 | U.S. Census Bureau, USA Trade Online (downloaded 2026-09-26) | 00 (section 8), 03, 04 |
| `htx_stainless_exports.xlsx` | Same query for exports (FAS value and quantity). Not used by the models. | Monthly, 2016-01 to 2026-07 | U.S. Census Bureau, USA Trade Online (downloaded 2026-09-26) | 05 only |
| `ppi_alloy_steel_scrap.csv` | PPI, Stainless and Other Alloy Steel Scrap. Candidate variable. | Monthly, 1986-12 to 2026-08 | FRED, series [`WPU101212`](https://fred.stlouisfed.org/series/WPU101212) | 00 only |
| `wti_crude_oil.csv` | WTI crude oil price, USD per barrel. Candidate variable. | Monthly, 1986-01 to 2026-08 | FRED, series [`MCOILWTICO`](https://fred.stlouisfed.org/series/MCOILWTICO) (EIA) | 00 only |
| `texas_natgas_industrial.csv` | Texas industrial natural gas price, USD per thousand cubic feet. Candidate variable. The first 4 lines are metadata (`skiprows=4`). | Monthly, to 2026-06 | [EIA](https://www.eia.gov/dnav/ng/hist/n3035tx3m.htm) | 00 only |
| `texas_mfg_diffusion_index.csv` | Texas manufacturing activity diffusion index. Candidate variable. | Monthly, 2016-08 to 2026-08 | FRED, series [`BACTSAMFRBDAL`](https://fred.stlouisfed.org/series/BACTSAMFRBDAL) (Federal Reserve Bank of Dallas) | 00 only |
| `ferrochromium_price.csv` | Ferrochromium price, USD per lb. Annual values only, so unsuitable for a monthly model. | Yearly, 2010 to 2025 | USGS Minerals Yearbook / Mineral Commodity Summaries | 00 only |
| `employment_construction_buildings_houston.csv` | All employees, construction of buildings, Houston-Pasadena-The Woodlands (thousands). Context only. | Monthly | FRED, series [`SMU48264202023600001SA`](https://fred.stlouisfed.org/series/SMU48264202023600001SA) (BLS) | 05 only |
| `employment_manufacturing_houston.csv` | All employees, manufacturing, Houston (thousands). Context only. | Monthly | FRED, series [`HOUS448MFGN`](https://fred.stlouisfed.org/series/HOUS448MFGN) (BLS) | 05 only |
| `employment_manufacturing_us.csv` | All employees, manufacturing, U.S. (thousands). Context only. | Monthly | FRED, series [`MANEMP`](https://fred.stlouisfed.org/series/MANEMP) (BLS) | 05 only |
| `employment_mining_oil_gas_us.csv` | All employees, mining, quarrying, and oil and gas extraction, U.S. (thousands). Context only. | Monthly | FRED, series [`CES1021000001`](https://fred.stlouisfed.org/series/CES1021000001) (BLS) | 05 only |

The series marked "00 only" are visualized in the exploration notebook and were tested during development as forecast variables (scrap, WTI, natural gas, CPI and the Texas index did not improve the PPI forecast beyond nickel), so they are not used by the final models. The export and employment files marked "05 only" are context charts for the midterm (notebook 05) and were not tested as forecast variables.

## `processed/` (created by the notebooks)

| File | Created by | Content |
|---|---|---|
| `houston_monthly_import_price.csv` | `03_houston_import_prices.ipynb` | One row per month: `value` (customs value, $), `kilos`, `unit_price` ($/kg, pooled over all HTS codes in the query). Read by notebook 04. |

## How to refresh the data

- **FRED series** (PPI, nickel, CPI): download the CSV from `https://fred.stlouisfed.org/graph/fredgraph.csv?id=<SERIES_ID>` (for example `WPU10170674`) and replace the file, keeping the two-column format `observation_date,<SERIES_ID>`. The nickel series should reach the same month as the PPI to unlock the third forecast month.
- **Houston imports**: re-run the query on USA Trade Online with the parameters in the sheet `Query Parameters`, save as `htx_stainless_imports.xlsx` (sheet `Query Results`), then re-run notebook 03 before notebook 04.
- **Tariff events**: add a row to `section_232_events.csv`. A "main" event is one whose `who_is_affected` text **starts with "All"**; an event worded differently (for example "Every country") is not picked up by the model.
