# Multi-Factor-Hedge-Fund-Performance-Attribution-under-Illiquidity-and-Regime-Shifts
State-Space-Kalman-Filter-and-RTS-Smoother-for-Buraschi-Kosowski-Trojani-8-Factor-Model

[![Open In Colab](https://google.com)](https://google.com)
![Python](https://shields.io)
![Statsmodels](https://shields.io)
![License](https://shields.io)

An institutional **Returns-Based Style Analysis (RBSA)** and risk attribution engine built for Fund-of-Funds (FoF) managers and quantitative allocators. This repository combines **Geltner AR(1) return un-smoothing**, the **Buraschi–Kosowski–Trojani (BKT, 2013) 8-factor hedge fund model**, and a **Maximum Likelihood State-Space Kalman Filter & Rauch–Tung–Striebel (RTS) Smoother** to track time-varying manager alpha (\(\alpha_t\)) and dynamic factor exposures (\(\beta_{k,t}\)).

---

## 📌 Why This Model Exists

Standard static Ordinary Least Squares (OLS) regressions fail when evaluating hedge funds due to three structural realities:
1. **Style Drift:** Managers actively rotate equity, credit, and macro exposures across market regimes.
2. **Illiquidity & Appraisal Smoothing:** Funds holding private credit, distressed debt, or thinly traded securities exhibit positive serial correlation in reported monthly marks, artificially compressing volatility and masking true factor betas.
3. **Correlation Tail Risk:** Relative-value, dispersion, and volatility-selling strategies carry hidden **short-correlation** exposures that traditional linear equity/bond models miss until a systemic crisis hits.

---

## 🧠 Methodology Overview

### 1. Geltner AR(1) Return Un-Smoothing
To strip out valuation lag prior to factor estimation, observed returns (\(R_t^{\text{obs}}\)) are de-smoothed using first-order autocorrelation (ρ):

\[R_t^{\text{true}} = \frac{R_t^{\text{obs}} - \rho R_{t-1}^{\text{obs}}}{1 - \rho}\]

### 2. The Buraschi–Kosowski–Trojani (BKT) 8-Factor Framework
Extends the classic 7-factor Fung–Hsieh hedge fund model with an explicit **Correlation Risk Factor (`CORR`)**:
* **`MKT`:** Equity market excess return
* **`SMB`:** Small-cap minus large-cap size spread
* **`BOND`:** Monthly change in the 10-Year Treasury yield
* **`CREDIT`:** Monthly change in the Baa corporate credit spread over the 10-Year Treasury
* **`PTFSBD`:** Bond primitive trend-following lookback straddle
* **`PTFSFX`:** Currency (FX) primitive trend-following lookback straddle
* **`PTFSCOM`:** Commodity primitive trend-following lookback straddle
* **`CORR`:** Correlation risk factor (equity dispersion / correlation swap payoff)

### 3. State-Space Kalman Filter & RTS Smoother
Formulated via `statsmodels.tsa.statespace.MLEModel`:

\[\begin{aligned} y_t &= \alpha_t + \sum_{k=1}^{8} \beta_{k,t} F_{k,t} + \varepsilon_t, & \varepsilon_t &\sim \mathcal{N}(0, \sigma_{\text{obs}}^2) \\ \boldsymbol{\theta}_t &= \boldsymbol{\theta}_{t-1} + \boldsymbol{\eta}_t, & \boldsymbol{\eta}_t &\sim \mathcal{N}(\mathbf{0}, \mathbf{Q}) \end{aligned}\]

* **Maximum Likelihood Estimation (MLE):** Calibrates idiosyncratic variance (\(\sigma_{\text{obs}}^2\)), alpha drift (\(\sigma_\alpha^2\)), and factor drift (\(\sigma_\beta^2\)) via `L-BFGS-B`.
* **Forward Filter + Backward RTS Smoother:** Produces full-sample smoothed beta trajectories alongside dynamic standard errors (\(SE_{k,t}\)) and time-varying t-statistics (\(t_{k,t} = \beta_{k,t} / SE_{k,t}\)).

---

## 🧪 Synthetic Simulation Calibration

To allow immediate execution without external API keys, the notebook simulates **144 months (12 years)** of hedge fund returns using stylized monthly moments (μ, σ) calibrated to historical U.S. factor distributions documented in the academic literature:
* **`MKT` & `SMB`:** Calibrated to long-run equity market and size moments from the *Kenneth R. French Data Library*.
* **`BOND` & `CREDIT`:** Calibrated to historical monthly yield and credit spread changes from *FRED* and Fung & Hsieh (2004).
* **`PTFSBD`, `PTFSFX`, `PTFSCOM`:** Calibrated to the primitive trend-following lookback straddle moments in Fung & Hsieh (2001, 2004) and *David Hsieh’s Hedge Fund Data Library*.
* **`CORR`:** Calibrated to the correlation risk factor summary statistics in Buraschi, Kosowski, & Trojani (2013).

*(Note: Factors in the baseline simulation are drawn independently; for live empirical analysis, replace the synthetic generator with the empirical data sources below.)*

---

## 📂 Repository Structure

```text
├── notebooks/
│   └── BKT_8Factor_Kalman_Attribution.ipynb   # Full Google Colab notebook with theory, code & plots
├── README.md                                  # Project documentation
└── requirements.txt                           # Python dependencies
```

---

## 🚀 Quick Start

### Option 1: Run in Google Colab
1. Open `notebooks/BKT_8Factor_Kalman_Attribution.ipynb` in Google Colab.
2. Run all cells sequentially (`Runtime` $\rightarrow$ `Run all`). All required packages (`numpy`, `pandas`, `scipy`, `statsmodels`, `matplotlib`) come pre-installed in Colab.

### Option 2: Run Locally
```bash
git clone https://github.com<your-username>/Dynamic-Hedge-Fund-Risk-Attribution-Using-Kalman-Filter-and-BKT-8-Factor-Model.git
cd Dynamic-Hedge-Fund-Risk-Attribution-Using-Kalman-Filter-and-BKT-8-Factor-Model
pip install -r requirements.txt
jupyter notebook notebooks/BKT_8Factor_Kalman_Attribution.ipynb
```

---

## 📊 Key Outputs Generated

1. **MLE Parameter & Residual Diagnostics (`res.summary()`):** Tests statistical significance of factor drift ($\sigma_\beta^2$), post-unsmoothing Ljung-Box autocorrelation (`Prob(Q)`), and Jarque-Bera tail normality (`Prob(JB)`).
2. **Time-Varying Factor Betas & $t$-Statistics:** Tracks monthly factor exposures and highlights when $|t_{k,t}| > 1.96$ ($95\%$ confidence).
3. **Full-Sample Attribution Summary Table:** Reports `Start_Beta`, `End_Beta`, `Std_Drift`, and `Pct_Months_Sig(|t|>1.96)` across all 9 states (`Alpha` + 8 BKT factors).
4. **3×3 Trajectory Grid Plot:** Visualizes all 8 dynamic factor betas and alpha with $95\%$ confidence bands.

---

## 📚 Empirical Data Sources (For Live Fund Analysis)

To adapt the simulation pipeline to live hedge fund returns:
* **Equity Factors (`MKT`, `SMB`):** [Kenneth R. French Data Library](https://dartmouth.edu)
* **Rates & Credit (`BOND`, `CREDIT`):** [Federal Reserve Economic Data (FRED)](https://stlouisfed.org) (`GS10` and `BAA`)
* **Trend-Following Straddles (`PTFSBD`, `PTFSFX`, `PTFSCOM`):** [David A. Hsieh's Hedge Fund Data Library](https://duke.edu)
* **Correlation Risk (`CORR`):** S&P 500 equity dispersion returns or CBOE Implied Correlation Index (`COR3M`)

---

## 📖 References
* **Buraschi, A., Kosowski, R., & Trojani, F. (2013).** *When There Is No Place to Hide: Correlation Risk and the Cross-Section of Hedge Fund Returns.* Review of Financial Studies, 27(2), 581–616.
* **Fung, W., & Hsieh, D. A. (2004).** *Hedge Fund Benchmarks: A Risk-Based Approach.* Financial Analysts Journal, 60(5), 65–80.
* **Fung, W., & Hsieh, D. A. (2001).** *The Risk in Hedge Fund Strategies: Theory and Evidence from Trend Followers.* Review of Financial Studies, 14(2), 313–341.
* **Geltner, D. (1993).** *Estimating Market Values from Appraised Values without Assuming an Efficient Market.* Journal of Real Estate Research, 8(3), 325–345.

---

## 📄 License
This project is licensed under the MIT License.
