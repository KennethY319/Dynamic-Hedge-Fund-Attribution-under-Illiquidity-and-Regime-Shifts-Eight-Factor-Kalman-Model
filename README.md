# Dynamic Hedge Fund Style and Risk Attribution under Illiquidity and Regime Shifts: An Eight-Factor Kalman Model

A research notebook for returns-based style analysis, time-varying factor attribution, illiquidity smoothing, and portfolio risk analysis. The primary deliverable is [`hedgefund_risk_decomp.ipynb`](./hedgefund_risk_decomp.ipynb).

## What the notebook does

- Uses a causal Geltner-style AR(1) inversion: each month's smoothing estimate uses at most the preceding 60 months (minimum 24) and is capped at 0.85.
- Fits a time-varying alpha and factor-beta state-space model with `statsmodels`, maximum-likelihood variance estimation, and exact diffuse initialization. Each exposure has its own drift variance, estimated only in its training window and then held fixed; this avoids making stable exposures noisy just because another factor drifts. Simulated archetypes use a 95-month pre-2014 warm-up, while empirical QAI/custom-fund examples retain 72-month training windows. Only one-sided filtered states are reported after training, with states and standard errors converted back to original factor units.
- Calibrates simulated factor draws jointly to measured historical monthly means and covariance using data available before the simulation starts, then tests recovery across four simulated hedge-fund styles.
- Runs ten paired stress scenarios comparing causal Filtered-Kalman estimates with expanding-window OLS using recovery error and normalized factor bias; Filtered-Kalman state-interval coverage and beta-shift detection are also reported. Representative MKT and CREDIT paths are plotted for every scenario using the same seed.
- Builds a synthetic 70/10/10/10 portfolio, attributes out-of-sample returns using prior-month filtered exposures, and uses Carino linking for compounded factor attribution.
- Runs rolling block-bootstrap forecasts and backtests using trailing data at each forecast origin. Realized future returns are used only to score completed forecasts.
- Includes a QAI ETF example and a separate custom-fund CSV attribution workflow.

## Factor specification and data sources

The notebook uses a **custom eight-factor specification**: seven Fung-Hsieh-style market and trend-following factors plus a public implied-correlation proxy. It is not an exact replication of the Buraschi-Kosowski-Trojani (BKT) factor series. In particular, BKT's correlation-swap factor is not used; the notebook's `CORR` is derived from CBOE COR3M index changes.

| Factor | Source and construction |
| --- | --- |
| `MKT`, `SMB`, `RF` | Monthly Kenneth French Data Library factors; returns are converted from percent to decimal units. `RF` is used to calculate excess returns. |
| `BOND` | Monthly change in the FRED 10-year Treasury yield (`DGS10`), converted to decimal yield units. |
| `CREDIT` | Monthly change in the Baa-minus-10-year-Treasury spread (`DBAA - DGS10`), converted to decimal yield units. |
| `PTFSBD`, `PTFSFX`, `PTFSCOM` | Bond, currency, and commodity primitive trend-following straddle factors from David Hsieh's data library. |
| `CORR` | Negative monthly change in CBOE `COR3M`, scaled by 1/100. This is an implied-correlation index-change proxy, not a traded strategy return. |

Simulation calibration uses the common monthly sample **February 2006 through December 2013 (95 observations)**. Those observed factor rows drive a synthetic fund-return warm-up used to fit the simulated models; the warm-up returns are generated from stylized beta paths and idiosyncratic noise and are **not actual fund returns**. The 144-month evaluation period begins in January 2014, and no evaluation-period observations enter calibration. Empirical QAI/custom-fund examples instead fit on their first 72 aligned months. Downloaded historical factors can change as providers update their data.

## Synthetic fund archetypes

The notebook models four stylized strategy profiles, not actual funds or holdings. The loadings below are **reference values before factor-specific rebasing**: each is multiplied by a reference factor standard deviation divided by its pre-2014 sample standard deviation before returns are generated. Paths describe the 144-month evaluation period; the warm-up extrapolates them backward. The intercepts are imposed simulation inputs, not evidence of manager skill.

- **`Multi_Strategy_Arb` — multi-strategy / relative-value arbitrage.** Monthly intercept: 0.25%. `MKT` rises from 0.15 to 0.45, while `CORR` oscillates around 0.40 with amplitude 0.25. Fixed loadings are `SMB` 0.10, `BOND` -0.15, `CREDIT` -0.30, and `PTFSBD`/`PTFSFX`/`PTFSCOM` 0.02/0.01/0.02. This is the archetype used in the ten stress scenarios.
- **`CTA_Trend_Follower` — managed futures / systematic CTA.** Monthly intercept: 0.20%. `PTFSBD` oscillates around 0.25 with amplitude 0.15, `PTFSFX` moves oppositely around 0.30 with amplitude 0.15, and `PTFSCOM` rises from 0.15 to 0.40. `MKT` oscillates around zero with amplitude 0.05; `BOND` is -0.20, `CORR` is -0.15, and `SMB` and `CREDIT` are zero.
- **`Distressed_Private_Credit` — illiquid credit / event-driven.** Monthly intercept: 0.30%. After 60 evaluation months, `MKT` jumps from 0.20 to 0.55. The fixed `SMB`, `BOND`, `CREDIT`, and `CORR` loadings are 0.35, -0.25, -0.65, and 0.25, respectively; all three `PTFS` loadings are zero.
- **`Equity_Long_Short` — fundamental equity long/short with style rotation.** The monthly intercept falls from 0.35% to 0.10%, while `SMB` rotates from 0.45 to -0.30. Fixed loadings are `MKT` 0.55, `BOND` -0.10, `CREDIT` -0.15, and `CORR` 0.10; all three `PTFS` loadings are zero.

The simulator adds Gaussian idiosyncratic noise and applies an AR(1) smoothing filter to each strategy's returns:

| Archetype | Monthly idiosyncratic volatility | Smoothing coefficient | Portfolio weight |
| --- | ---: | ---: | ---: |
| `Multi_Strategy_Arb` | 1.20% | 0.35 | 10% |
| `CTA_Trend_Follower` | 2.20% | 0.00 | 10% |
| `Distressed_Private_Credit` | 1.40% | 0.60 | 10% |
| `Equity_Long_Short` | 1.50% | 0.10 | 70% |

These are illustrative parameter choices, not estimates of representative industry-wide exposures, liquidity, or portfolio weights. `CORR` is an index-change proxy, not an actual correlation-swap position.

### Important interpretation limits

- The four strategy archetypes and portfolio results are synthetic, not realized hedge-fund performance.
- The factor means and covariance are sample estimates for the stated pre-simulation sources and period; they are not universal expected returns or values reported by Fung-Hsieh or BKT.
- The simulated beta paths are designed test cases, not estimates of actual funds.
- The February 2006–December 2013 synthetic warm-up is simulated fund performance, not historical hedge-fund data. Only January 2014 onward is scored as the out-of-sample simulation period.
- QAI is a liquid public ETF proxy, not a hedge fund. The example calculates monthly returns from Yahoo Finance adjusted close prices, subject to the provider's distribution-adjustment methodology and revisions, and should not be read as a hedge-fund track record.
- Section 12 is a returns-based factor attribution example, not holdings-, security-, or transaction-level P&L attribution.
- Section 12 is optional and disabled by default. It reads a user-selected local CSV only when a path is configured; no fund file is uploaded or accessed automatically.
- The portfolio illustration assumes fixed monthly target weights and excludes fees, transaction costs, and cash drag.
- Simulated exposure estimates are out of sample from January 2014 after the 95-month warm-up; empirical QAI/custom-fund estimates are out of sample after 72 aligned training months. Portfolio and monthly factor attribution use the previous month's filtered exposures. Summary covariance/correlation and compounded attribution tables are retrospective descriptions of the designated evaluation period, not point-in-time forecasts.
- Stress-test bias is a synthetic recovery diagnostic: signed estimate-minus-truth errors are averaged over time per factor, normalized by each factor's pre-evaluation beta RMS, then absolute values are averaged across factors and compared across estimators using paired seeds. The reported stress results aggregate 30 replications; individual path charts are illustrative and use the first seed.
- The RTS smoother is intentionally not used in reported analyses because it revises historical estimates using future observations. Historical backtest outcomes are necessarily read after forecasts are made, but they are not inputs to those forecasts.
- Public histories are downloaded in their latest available vintage, not from point-in-time archives. Revisions and publication delays are therefore not modeled; a live implementation must use only data available at its actual decision time. A filtered beta for month t is available only after that month's returns and factors are observed.

### Attribute your own fund returns (Section 12)

The workflow is skipped safely when the notebook runs without a personal CSV. When you are ready, set `CUSTOM_FUND_CSV_PATH` in the Section 12 code cell to your local CSV path, then run that cell. The CSV must contain `Date` and `Return` columns. It treats each row as a monthly fund return, normalizes dates to month-end, aligns the observations with the available empirical factors and French `RF` series, and requires at least 73 overlapping months (72 for training and at least one out-of-sample month). Aggregate daily returns to monthly total returns before using it. Decimal returns are recommended (for example, `0.0125` for +1.25%); the cell has a percentage-detection heuristic, so check the displayed data and units rather than relying on automatic conversion.

The cell subtracts `RF`, applies past-only Geltner-style return unsmoothing, fits factor scales and state variances on the first 72 aligned months, then reports one-sided filtered exposures for later months. These results are model-based associations between reported returns and factors; they do not establish causal sources of return or replace portfolio/position-level attribution. Unsmoothing is not appropriate for every fund or return series, so interpret its estimates with that assumption in mind.

The CSV path is read locally and is not uploaded by the notebook. Keep proprietary returns in a location permitted by your organization's data policy, and do not commit them to the repository.

## Notebook workflow

The notebook is organized to keep the simulated and empirical examples distinct:

1. Define return un-smoothing and the state-space model.
2. Load and align public empirical factors; inspect their sample moments.
3. Simulate four fund archetypes and compare estimated exposures with their known synthetic betas.
4. Inspect the selected archetype and compare estimator error and bias across all ten stress scenarios.
5. Analyze portfolio covariance, return/drawdown contributions, and Carino-linked factor attribution (Section 7).
6. Document data sources and diagnostics (Section 10), run the optional QAI example (Section 11), or use the custom CSV workflow (Section 12).

Exposure plots show one-sided filtered beta paths and 95% state-estimate confidence bands only for out-of-sample periods. Simulated archetype and stress plots start in January 2014 after the 95-month synthetic warm-up; empirical QAI/custom-fund plots start after their 72-month training windows. The simulation plots also show their known synthetic beta paths. No RTS-smoothed estimates are used in reported analyses.

## Run locally

Use **64-bit Python 3.11 or newer**. From the repository root in PowerShell:

```powershell
py -3.11 -m venv .venv311
.\.venv311\Scripts\python.exe -m pip install -r requirements.txt
.\.venv311\Scripts\python.exe -m jupyter notebook hedgefund_risk_decomp.ipynb
```

In VS Code, open `hedgefund_risk_decomp.ipynb`, select `.venv311` as the kernel, then run cells in order. Public factor downloads require internet access; the QAI example additionally requires Yahoo Finance access. The QAI and custom-fund sections are optional; Section 12 skips cleanly unless you set a local CSV path.

## Dependencies

`requirements.txt` lists the local Python packages, including the notebook kernel, public-data download/parsing dependencies, and `yfinance` for the optional QAI example. The custom-fund workflow uses a local CSV path and requires no Colab-specific package.

## Research manuscript

The research draft is in [`research_paper.tex`](./research_paper.tex), with references in [`research_paper.bib`](./research_paper.bib) and figures in [`paper_figures`](./paper_figures). Build the PDF with a LaTeX distribution using the `pdflatex → bibtex → pdflatex → pdflatex` recipe; keep the source, bibliography, and figure directory together.

The figures and tables are snapshots of saved notebook outputs, not live links to the notebook; update them if the notebook results change. The manuscript's strategy-volatility contributions are calculated separately from the rounded covariance matrix in the notebook's saved output. The QAI illustration uses adjusted close prices; its saved results were refreshed separately from the synthetic results. The manuscript is a research draft, and the synthetic results do not validate performance on actual hedge funds.

## References and data

- Fung, W. and Hsieh, D. A. (2001). [The Risk in Hedge Fund Strategies: Theory and Evidence from Trend Followers](https://doi.org/10.1093/rfs/14.2.313).
- Fung, W. and Hsieh, D. A. (2004). [Hedge Fund Benchmarks: A Risk-Based Approach](https://doi.org/10.2469/faj.v60.n5.2657).
- Buraschi, A., Kosowski, R., and Trojani, F. (2014). [When There Is No Place to Hide: Correlation Risk and the Cross-Section of Hedge Fund Returns](https://doi.org/10.1093/rfs/hht070).
- Geltner, D. (1993). [Estimating Market Values from Appraised Values without Assuming an Efficient Market](https://doi.org/10.1080/10835547.1993.12090713).
- [Kenneth French Data Library](https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html)
- [David Hsieh's Hedge Fund Risk Factor Data](https://people.duke.edu/~dah7/HFRFData.htm)
- [FRED DGS10](https://fred.stlouisfed.org/series/DGS10) and [FRED DBAA](https://fred.stlouisfed.org/series/DBAA)
- [CBOE COR3M historical data](https://cdn-api.cboe.com/api/global/us_indices/daily_prices/COR3M_History.csv)

## License

This project is licensed under the MIT License.
