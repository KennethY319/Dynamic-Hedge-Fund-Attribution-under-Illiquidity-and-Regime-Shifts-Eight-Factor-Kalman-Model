# Multi-Factor-Hedge-Fund-Performance-Attribution-under-Illiquidity-and-Regime-Shifts
State-Space-Kalman-Filter-and-RTS-Smoother-for-Buraschi-Kosowski-Trojani-8-Factor-Model

An institutional **Returns-Based Style Analysis (RBSA)** and dynamic risk attribution framework built for Fund-of-Funds (FoF) managers and quantitative allocators. This repository combines **Geltner AR(1) return un-smoothing**, the **Buraschi–Kosowski–Trojani (BKT, 2013) 8-factor hedge fund model**, and a **Maximum Likelihood State-Space Kalman Filter & Rauch–Tung–Striebel (RTS) Smoother** to test how accurately state-space models separate true manager alpha from time-varying factor exposures.

> **Current Project Scope:** At this stage, the repository focuses on validating the Kalman filter's capability to recover time-varying hedge fund risk exposures, regime shifts, and illiquidity smoothing across four simulated strategy archetypes. Live empirical factor ingestion and proprietary hedge fund return attribution are queued as the next phase once real-world fund performance data is integrated.

---

## 📌 Why This Model Exists

Standard static Ordinary Least Squares (OLS) regressions fail when evaluating hedge funds due to three structural realities:
1. **Style Drift & Regime Rotation:** Managers actively rotate equity, credit, size, and macro exposures across market cycles.
2. **Illiquidity & Appraisal Smoothing:** Funds holding private credit, distressed debt, or thinly traded securities exhibit positive serial correlation in reported monthly marks, artificially compressing volatility and masking true factor betas.
3. **Correlation Tail Risk:** Relative-value, dispersion, and volatility-selling strategies carry hidden **short-correlation** exposures that traditional linear equity/bond models miss until a systemic crisis hits.

---

## 🧠 Quantitative Methodology

### 1. Geltner AR(1) Return Un-Smoothing
To strip out valuation lag prior to factor estimation, observed returns are de-smoothed using first-order autocorrelation (`rho`, capped at `0.85`):

```math
R_t^{\text{true}} = \frac{R_t^{\text{obs}} - \rho R_{t-1}^{\text{obs}}}{1 - \rho}
```

### 2. The Buraschi–Kosowski–Trojani (BKT) 8-Factor Framework
Extends the classic 7-factor Fung–Hsieh hedge fund model with an explicit **Correlation Risk Factor (`CORR`)**:
* **`MKT`:** Equity market excess return
* **`SMB`:** Small-cap minus large-cap size spread
* **`BOND`:** Monthly change in the 10-Year Treasury yield (`Δ GS10`)
* **`CREDIT`:** Monthly change in the Baa corporate credit spread over the 10-Year Treasury (`Δ (BAA - GS10)`)
* **`PTFSBD`:** Bond primitive trend-following lookback straddle
* **`PTFSFX`:** Currency (FX) primitive trend-following lookback straddle
* **`PTFSCOM`:** Commodity primitive trend-following lookback straddle
* **`CORR`:** Correlation risk factor (equity dispersion / short-correlation risk premium)

### 3. State-Space Kalman Filter & RTS Smoother
Formulated via `statsmodels.tsa.statespace.MLEModel` as a Time-Varying Parameter (TVP) system:

```math
y_t = \alpha_t + \sum_{k=1}^{8} \beta_{k,t} F_{k,t} + \varepsilon_t, \quad \varepsilon_t \sim \mathcal{N}(0, \sigma_{\text{obs}}^2)
```

```math
\theta_t = \theta_{t-1} + \eta_t, \quad \eta_t \sim \mathcal{N}(0, Q)
```

* **Maximum Likelihood Estimation (MLE):** Calibrates idiosyncratic return variance, alpha drift speed, and factor drift speed via `L-BFGS-B`.
* **Forward Filter + Backward RTS Smoother:** Produces full-sample smoothed beta trajectories alongside dynamic standard errors (`SE`) and time-varying t-statistics (`t = Beta / SE`).

---

## 🧪 Multi-Archetype Simulation Sandbox

To stress-test parameter recovery across distinct investment styles, the notebook simulates **144 months (12 years)** of monthly excess returns across **four canonical hedge fund archetypes** using stylized moments calibrated to historical U.S. factor distributions:

| Simulated Archetype | Key Latent Behaviors Modeled | Smoothing (`rho`) | Idiosyncratic Vol |
| :--- | :--- | :---: | :---: |
| **`Multi_Strategy_Arb`** | Equity `MKT` beta creep (`0.15` → `0.45`), structural short-credit (`CREDIT = -0.30`), cyclical short-correlation (`CORR` between `0.15` and `0.65`) | `0.35` | `1.20%/mo` |
| **`CTA_Trend_Follower`** | Near-zero `MKT`, dynamic rotation across `PTFSBD`, `PTFSFX`, and `PTFSCOM` straddles, long-correlation crisis tilt (`CORR = -0.15`) | `0.00` | `2.20%/mo` |
| **`Distressed_Private_Credit`** | Heavy `CREDIT` (`-0.65`) and `SMB` (`+0.35`) exposure, abrupt `MKT` regime jump (`0.20` → `0.55`) at month 60 | `0.60` | `1.40%/mo` |
| **`Equity_Long_Short`** | Structural net-long `MKT` (`+0.55`), size rotation (`SMB` `+0.45` → `-0.30`), gradual alpha decay | `0.10` | `1.50%/mo` |

---

## 📂 Repository Structure

```text
├── notebooks/
│   └── BKT_8Factor_Kalman_Attribution.ipynb   # Google Colab notebook with theory, simulation & plots
├── README.md                                  # Project documentation
├── requirements.txt                           # Python dependencies
└── .gitignore                                 # Git ignore rules
```

---

## 🚀 Quick Start

### Option 1: Run in Google Colab
1. Open `notebooks/BKT_8Factor_Kalman_Attribution.ipynb` in Google Colab.
2. Run all cells sequentially (`Runtime` → `Run all`). All required libraries (`numpy`, `pandas`, `scipy`, `statsmodels`, `matplotlib`) come pre-installed in Colab.

### Option 2: Run Locally
```bash
git clone https://github.com<your-username>/Dynamic-Hedge-Fund-Risk-Attribution-Using-Kalman-Filter-and-BKT-8-Factor-Model.git
cd Dynamic-Hedge-Fund-Risk-Attribution-Using-Kalman-Filter-and-BKT-8-Factor-Model
pip install -r requirements.txt
jupyter notebook notebooks/BKT_8Factor_Kalman_Attribution.ipynb
```

---

## 🗺️ Roadmap & Future Extensions
* [x] Geltner AR(1) un-smoothing module for illiquid return series
* [x] State-space Kalman filter & RTS smoother via `statsmodels` MLE
* [x] Multi-archetype simulation benchmark (4 hedge fund styles + 95% confidence band visualizations)
* [ ] Automated ingestion pipeline for live empirical BKT 8-factor data (Kenneth French, FRED, David Hsieh, CBOE `COR3M`)
* [ ] Empirical backtesting on real-world hedge fund track records

---

## 📖 References
* **Buraschi, A., Kosowski, R., & Trojani, F. (2013).** *When There Is No Place to Hide: Correlation Risk and the Cross-Section of Hedge Fund Returns.* Review of Financial Studies, 27(2), 581–616.
* **Fung, W., & Hsieh, D. A. (2004).** *Hedge Fund Benchmarks: A Risk-Based Approach.* Financial Analysts Journal, 60(5), 65–80.
* **Fung, W., & Hsieh, D. A. (2001).** *The Risk in Hedge Fund Strategies: Theory and Evidence from Trend Followers.* Review of Financial Studies, 14(2), 313–341.
* **Geltner, D. (1993).** *Estimating Market Values from Appraised Values without Assuming an Efficient Market.* Journal of Real Estate Research, 8(3), 325–345.

---

## 📄 License
This project is licensed under the MIT License.
