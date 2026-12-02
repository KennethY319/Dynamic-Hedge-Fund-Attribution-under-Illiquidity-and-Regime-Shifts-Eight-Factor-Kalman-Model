# Dynamic Hedge Fund Risk Attribution Using Kalman Filter and BKT 8-Factor Model

[![Open In Colab](https://google.com)](https://google.com)
![Python](https://shields.io)
![Statsmodels](https://shields.io)
![License](https://shields.io)

An institutional **Returns-Based Style Analysis (RBSA)** and dynamic risk attribution engine built for Fund-of-Funds (FoF) managers and quantitative allocators. This repository combines **Geltner AR(1) return un-smoothing**, the **Buraschi–Kosowski–Trojani (BKT, 2013) 8-factor hedge fund model**, and a **Maximum Likelihood State-Space Kalman Filter & Rauch–Tung–Striebel (RTS) Smoother** to separate true manager alpha (\(\alpha_t\)) from time-varying factor exposures (\(\beta_{k,t}\)).

---

## 📌 Why This Model Exists

Standard static Ordinary Least Squares (OLS) regressions fail when evaluating hedge funds due to three structural realities:
1. **Style Drift & Regime Rotation:** Managers actively rotate equity, credit, size, and macro exposures across market cycles.
2. **Illiquidity & Appraisal Smoothing:** Funds holding private credit, distressed debt, or thinly traded securities exhibit positive serial correlation in reported monthly marks, artificially compressing volatility and masking true factor betas.
3. **Correlation Tail Risk:** Relative-value, dispersion, and volatility-selling strategies carry hidden **short-correlation** exposures that traditional linear equity/bond models miss until a systemic crisis hits.

---

## 🧠 Quantitative Methodology

### 1. Geltner AR(1) Return Un-Smoothing
To strip out valuation lag prior to factor estimation, observed returns (\(R_t^{\text{obs}}\)) are de-smoothed using first-order autocorrelation (ρ, capped at 0.85):

\[R_t^{\text{true}} = \frac{R_t^{\text{obs}} - \rho R_{t-1}^{\text{obs}}}{1 - \rho}\]

### 2. The Buraschi–Kosowski–Trojani (BKT) 8-Factor Framework
Extends the classic 7-factor Fung–Hsieh hedge fund model with an explicit **Correlation Risk Factor (`CORR`)**:
* **`MKT`:** Equity market excess return
* **`SMB`:** Small-cap minus large-cap size spread
* **`BOND`:** Monthly change in the 10-Year Treasury yield (\(\Delta \text{GS10}_t\))
* **`CREDIT`:** Monthly change in the Baa corporate credit spread over the 10-Year Treasury (\(\Delta(\text{BAA}_t - \text{GS10}_t)\))
* **`PTFSBD`:** Bond primitive trend-following lookback straddle
* **`PTFSFX`:** Currency (FX) primitive trend-following lookback straddle
* **`PTFSCOM`:** Commodity primitive trend-following lookback straddle
* **`CORR`:** Correlation risk factor (equity dispersion / negative monthly change in CBOE `COR3M`)

### 3. State-Space Kalman Filter & RTS Smoother
Formulated via `statsmodels.tsa.statespace.MLEModel`:

\[\begin{aligned} y_t &= \alpha_t + \sum_{k=1}^{8} \beta_{k,t} F_{k,t} + \varepsilon_t, & \varepsilon_t &\sim \mathcal{N}(0, \sigma_{\text{obs}}^2) \\ \boldsymbol{\theta}_t &= \boldsymbol{\theta}_{t-1} + \boldsymbol{\eta}_t, & \boldsymbol{\eta}_t &\sim \mathcal{N}(\mathbf{0}, \mathbf{Q}) \end{aligned}\]

* **Maximum Likelihood Estimation (MLE):** Calibrates idiosyncratic variance (\(\sigma_{\text{obs}}^2\)), alpha drift (\(\sigma_\alpha^2\)), and factor drift (\(\sigma_\beta^2\)) via `L-BFGS-B`.
* **Forward Filter + Backward RTS Smoother:** Produces full-sample smoothed beta trajectories alongside dynamic standard errors (\(SE_{k,t}\)) and time-varying t-statistics (\(t_{k,t} = \beta_{k,t} / SE_{k,t}\)).

---

## 🧪 Multi-Archetype Simulation Sandbox

To validate parameter recovery before touching live data, the notebook simulates **144 months (12 years)** of monthly returns across **four distinct hedge fund archetypes** using stylized moments (μ, σ) calibrated to historical U.S. factor distributions:

| Simulated Archetype | Key Latent Behaviors Modeled | Smoothing (ρ) | Idiosyncratic Vol |
| :--- | :--- | :---: | :---: |
| **`Multi_Strategy_Arb`** | Equity `MKT` beta creep (0.15 → 0.45), structural short-credit (`CREDIT` = -0.30), cyclical short-correlation (`CORR` \(\in [0.15, 0.65]\)) | 0.35 | 1.20%/mo |
| **`CTA_Trend_Follower`** | Near-zero `MKT`, dynamic rotation across `PTFSBD`, `PTFSFX`, and `PTFSCOM` straddles, long-correlation crisis tilt (`CORR` = -0.15) | 0.00 | 2.20%/mo |
| **`Distressed_Private_Credit`** | Heavy `CREDIT` (-0.65) and `SMB` (+0.35) exposure, abrupt `MKT` regime jump (0.20 → 0.55) at month 60 | 0.60 | 1.40%/mo |
| **`Equity_Long_Short`** | Structural net-long `MKT` (+0.55), size rotation (`SMB` +0.45 → -0.30), gradual alpha decay | 0.10 | 1.50%/mo |

---

## 🌐 Live Empirical Data Pipeline & Custom CSV Upload

The notebook includes an automated ingestion and diagnostic pipeline that pulls all 8 empirical factors directly from public institutional sources (no paid API keys required), plus an interactive uploader to evaluate any custom hedge fund track record:

1. **Automated Source Fetchers & Diagnostics:**
   * **`MKT`, `SMB`, `RF`:** [Kenneth R. French Data Library](https://dartmouth.edu) (`F-F_Research_Data_Factors_CSV.zip`)
   * **`BOND`, `CREDIT`:** [Federal Reserve Economic Data (FRED)](https://stlouisfed.org) (`GS10` & `BAA`)
   * **`PTFSBD`, `PTFSFX`, `PTFSCOM`:** [David A. Hsieh's Hedge Fund Data Library](https://duke.edu) (`TF-Fac.xls`)
   * **`CORR`:** [Cboe COR3M Index Dashboard](https://cboe.com) / Yahoo Finance (`^COR3M`)
2. **Public Liquid Proxy & Custom Fund CSV Upload:**
   * Includes a live benchmark run on the **IQ Hedge Multi-Strategy Tracker ETF (`QAI`)**.
   * Includes an interactive Google Colab uploader (`files.upload()`) that accepts any custom hedge fund CSV (`Date`, `Return`), auto-detects decimal vs. percentage formatting, aligns month-end timestamps, and generates full attribution reports and 3 × 3 confidence-band plots.

---

## 📂 Repository Structure

```text
├── notebooks/
│   └── BKT_8Factor_Kalman_Attribution.ipynb   # Complete 9-section Google Colab notebook
├── README.md                                  # Project documentation
├── requirements.txt                           # Python dependencies
└── .gitignore                                 # Git ignore rules
```

---

## 🚀 Quick Start

### Option 1: Run in Google Colab
1. Open `notebooks/BKT_8Factor_Kalman_Attribution.ipynb` in Google Colab.
2. Run cells sequentially (`Runtime` $\rightarrow$ `Run all`). Core scientific packages (`numpy`, `pandas`, `scipy`, `statsmodels`, `matplotlib`) come pre-installed, and the notebook installs `xlrd` and `yfinance` automatically for live data ingestion.

### Option 2: Run Locally
```bash
git clone https://github.com<your-username>/Dynamic-Hedge-Fund-Risk-Attribution-Using-Kalman-Filter-and-BKT-8-Factor-Model.git
cd Dynamic-Hedge-Fund-Risk-Attribution-Using-Kalman-Filter-and-BKT-8-Factor-Model
pip install -r requirements.txt
jupyter notebook notebooks/BKT_8Factor_Kalman_Attribution.ipynb
```

---

## 📖 References
* **Buraschi, A., Kosowski, R., & Trojani, F. (2013).** *When There Is No Place to Hide: Correlation Risk and the Cross-Section of Hedge Fund Returns.* Review of Financial Studies, 27(2), 581–616.
* **Fung, W., & Hsieh, D. A. (2004).** *Hedge Fund Benchmarks: A Risk-Based Approach.* Financial Analysts Journal, 60(5), 65–80.
* **Fung, W., & Hsieh, D. A. (2001).** *The Risk in Hedge Fund Strategies: Theory and Evidence from Trend Followers.* Review of Financial Studies, 14(2), 313–341.
* **Geltner, D. (1993).** *Estimating Market Values from Appraised Values without Assuming an Efficient Market.* Journal of Real Estate Research, 8(3), 325–345.

---

## 📄 License
This project is licensed under the MIT License.
