# Multi-Factor Hedge Fund Performance Attribution

A research notebook for returns-based style analysis, time-varying factor attribution, illiquidity smoothing, and portfolio risk analysis. The primary deliverable is [`hedgefund_risk_decomp.ipynb`](./hedgefund_risk_decomp.ipynb).

## What the notebook does

- Uses a Geltner-style AR(1) inversion to estimate unsmoothed monthly returns before fitting the factor model. The estimated autocorrelation is capped at 0.85.
- Fits a time-varying alpha and factor-beta state-space model with `statsmodels`, maximum-likelihood variance estimation, exact diffuse initialization, and RTS-smoothed estimates, standard errors, and t-statistics.
- Calibrates simulated factor draws jointly to measured historical monthly means and covariance, then tests recovery across four simulated hedge-fund styles.
- Builds a synthetic 70/10/10/10 portfolio, reports return and drawdown contributions, and uses Carino linking for compounded factor attribution.
- Runs rolling block-bootstrap forecasts and backtests on the synthetic portfolio.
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

Simulation calibration uses the common monthly sample **February 2006 through December 2025 (239 observations)**. The loader can also build a longer aligned panel for the empirical examples. The downloaded data can change as providers update their histories; the stated calibration window is intentionally fixed.

### Important interpretation limits

- The four strategy archetypes and portfolio results are synthetic, not realized hedge-fund performance.
- The factor means and covariance are sample estimates for the stated sources and period; they are not universal expected returns or values reported by Fung-Hsieh or BKT.
- The simulated beta paths are designed test cases, not estimates of actual funds.
- QAI is a liquid public ETF proxy, not a hedge fund. The example uses Yahoo Finance data and should not be read as a hedge-fund track record.
- The custom CSV upload cell uses `google.colab.files` and is intended to run in Google Colab.
- The portfolio illustration assumes fixed monthly target weights and excludes fees, transaction costs, and cash drag.

## Notebook workflow

The notebook is organized to keep the simulated and empirical examples distinct:

1. Define return un-smoothing and the state-space model.
2. Load and align public empirical factors; inspect their sample moments.
3. Simulate four fund archetypes and compare estimated exposures with their known synthetic betas.
4. Inspect the selected archetype and stress-test alternative conditions.
5. Analyze portfolio covariance, return/drawdown contributions, and Carino-linked factor attribution (Section 6.5).
6. Document data sources and diagnostics (Section 8), run the optional QAI example (Section 9), or use the custom CSV workflow (Section 10).

Exposure plots show the RTS-smoothed beta paths, 95% confidence bands, and a zero-centered vertical scale. The simulation plots also show their known synthetic beta paths.

## Run locally

Use **64-bit Python 3.11 or newer**. From the repository root in PowerShell:

```powershell
py -3.11 -m venv .venv311
.\.venv311\Scripts\python.exe -m pip install -r requirements.txt
.\.venv311\Scripts\python.exe -m jupyter notebook hedgefund_risk_decomp.ipynb
```

In VS Code, open `hedgefund_risk_decomp.ipynb`, select `.venv311` as the kernel, then run cells in order. Public factor downloads require internet access; the QAI example additionally requires Yahoo Finance access. The QAI cell is optional if you only want the simulations and portfolio analyses.

## Dependencies

`requirements.txt` lists the local Python packages, including the notebook kernel, public-data download/parsing dependencies, and `yfinance` for the optional QAI example. The custom CSV upload cell's `google.colab` package is supplied by Colab and is not a local dependency.

## References and data

- Fung, W. and Hsieh, D. A. (2001). [The Risk in Hedge Fund Strategies: Theory and Evidence from Trend Followers](https://doi.org/10.1093/rfs/14.2.313).
- Fung, W. and Hsieh, D. A. (2004). [Hedge Fund Benchmarks: A Risk-Based Approach](https://doi.org/10.2469/faj.v60.n5.2657).
- Buraschi, A., Kosowski, R., and Trojani, F. (2013). [When There Is No Place to Hide: Correlation Risk and the Cross-Section of Hedge Fund Returns](https://doi.org/10.1093/rfs/hhs095).
- Geltner, D. (1993). [Estimating Market Values from Appraised Values without Assuming an Efficient Market](https://doi.org/10.1080/10835547.1993.12090699).
- [Kenneth French Data Library](https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html)
- [David Hsieh's Hedge Fund Risk Factor Data](https://people.duke.edu/~dah7/HFRFData.htm)
- [FRED DGS10](https://fred.stlouisfed.org/series/DGS10) and [FRED DBAA](https://fred.stlouisfed.org/series/DBAA)
- [CBOE COR3M historical data](https://cdn-api.cboe.com/api/global/us_indices/daily_prices/COR3M_History.csv)

## License

This project is licensed under the MIT License.
