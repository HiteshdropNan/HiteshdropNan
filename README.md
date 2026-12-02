# Hitesh Nanwani

**Quantitative Researcher • Systematic Strategies • Financial Engineering**

[![Portfolio](https://img.shields.io/badge/Portfolio-HiteshdropNan%2FResume-0f2942?style=flat-square&logo=github)](https://github.com/HiteshdropNan/Resume)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-hitesh--nanwani-0A66C2?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/hitesh-nanwani)
[![WorldQuant Brain](https://img.shields.io/badge/WorldQuant_Brain-400+_Alphas-1e293b?style=flat-square)](https://platform.worldquantbrain.com/)
[![MScFE](https://img.shields.io/badge/WQU-MSc_Financial_Engineering-1d4e89?style=flat-square)](https://www.wqu.edu/)
[![CQF](https://img.shields.io/badge/CQF-Fitch_Learning-0f766e?style=flat-square)](https://www.cqf.com/)

---

### About Me

Quantitative Researcher building systematic alpha signals, derivatives pricing tools, credit risk models, and low-latency C++20/Python systems.

- **Systematic Alpha Research (WorldQuant Brain):** Researched and validated **400+ out-of-sample equity strategies** across price-volume, momentum, fundamental, analyst revision, and options sentiment data, targeting **Sharpe > 1.8**, pairwise correlation `< 0.7`, and `< 30%` annual turnover over 1–5 day holding periods.
- **High-Performance Quant Systems (C++20 + Python):** Built a decoupled Modern C++20 core bridged cleanly to Python via `nanobind`, covering low-latency order matching & pre-trade risk controls (**3.7M–7.15M orders/sec**, **200 ns median latency**), parallel Monte Carlo & Sobol optimal delta hedging (**18.3x–39.5x speedups**, **9.5%–10.0%** lower hedging variance), and basket credit risk (**6.1x speedup**).
- **Education & Credentials:** **MSc in Financial Engineering** at WorldQuant University *(coursework complete, conferral Jan 2027)*, **Certificate in Quantitative Finance (CQF)**, **EPAT** (QuantInsti), and **NISM Series-VIII** (Equity Derivatives).

---

### Flagship Portfolio — [HiteshdropNan/Resume](https://github.com/HiteshdropNan/Resume)

The portfolio pairs **3 C++20-accelerated systems** with **8 Python research and machine learning modules**.

#### Tier 1 — 3 C++20-Accelerated Systems

| System | Scope & Quantitative Models | Verified Speed & Accuracy | Repository |
| :--- | :--- | :--- | :---: |
| **Execution, Risk Gate & Parallel Option Pricing** | Low-latency price-time order book, live exposure pre-trade risk gate, multithreaded Heston Monte Carlo & vectorized Black-Scholes + IV solver | **3.7M–7.15M orders/sec** (`200 ns` median), **18.3x** MC, **8.9x** batch BSM, **1,692x** hedging speedup | [`11_cpp_quant_engine`](https://github.com/HiteshdropNan/Resume/tree/main/11_cpp_quant_engine) |
| **Stochastic Volatility & Optimal Delta Hedging** | Heston (1993) pricing & trees, 128-dim Sobol quasi-Monte Carlo volatility-arbitrage hedging, and Hull–White minimum-variance delta | **6.6x** Vol-Arb speedup; **9.5%–10.0%** OOS variance reduction across 200k+ option points (**39.5x** speedup) | [`02_stochastic_volatility_derivatives`](https://github.com/HiteshdropNan/Resume/tree/main/02_stochastic_volatility_derivatives) |
| **Structured Credit & Basket CDS Copulas** | ISDA piecewise hazard-rate curve bootstrapping, Gaussian & Student-$t$ copula Basket CDS pricing, and spread risk sensitivities | `<= 4.5e-7` bootstrapping error; **6.1x** Student-$t$ Basket CDS + sensitivity speedup | [`08_credit_risk_cds_bootstrapping`](https://github.com/HiteshdropNan/Resume/tree/main/08_credit_risk_cds_bootstrapping) |

#### Tier 2 — 8 Python Research & ML Modules

| # | Module | Domain | Core Methods | Link |
| :-: | :--- | :--- | :--- | :---: |
| **01** | **Algorithmic Trading & GA** | Statistical Arbitrage | Pairs cointegration, z-score execution, DEAP genetic optimization, Alpaca API | [`01_algorithmic_trading_cqf`](https://github.com/HiteshdropNan/Resume/tree/main/01_algorithmic_trading_cqf) |
| **03** | **Deep Learning Asset Allocation** | Quant ML | Multi-asset PyTorch LSTM forecasting and dynamic portfolio weighting | [`03_deep_learning_asset_allocation`](https://github.com/HiteshdropNan/Resume/tree/main/03_deep_learning_asset_allocation) |
| **04** | **ML Factor Modeling** | Statistical Learning | Walk-forward LASSO factor selection, PCA eigenportfolios, k-Means clustering | [`04_machine_learning_factor_models`](https://github.com/HiteshdropNan/Resume/tree/main/04_machine_learning_factor_models) |
| **05** | **Kelly Sizing & RMT** | Portfolio Construction | Marchenko–Pastur covariance denoising, Hierarchical Risk Parity (HRP), Fractional Kelly | [`05_portfolio_optimization_and_kelly`](https://github.com/HiteshdropNan/Resume/tree/main/05_portfolio_optimization_and_kelly) |
| **06** | **Regime Risk & Econometrics** | Market Risk | DCC-GARCH dynamic correlation, Bayesian DAGs, Markov regime-switching VaR/CVaR | [`06_risk_management_regimes`](https://github.com/HiteshdropNan/Resume/tree/main/06_risk_management_regimes) |
| **07** | **Deep FBSDE PDE Solver** | Neural Derivatives | High-dimensional Forward–Backward SDE pricing for 20-asset basket options (PyTorch) | [`07_deep_pde_fbsde_derivative_pricing`](https://github.com/HiteshdropNan/Resume/tree/main/07_deep_pde_fbsde_derivative_pricing) |
| **09** | **VECM & Johansen Cointegration** | Econometrics & StatArb | Johansen maximum likelihood rank tests and multivariate error-correction backtests | [`09_vecm_cointegration_trading`](https://github.com/HiteshdropNan/Resume/tree/main/09_vecm_cointegration_trading) |
| **10** | **Black–Litterman Allocation** | Bayesian Portfolios | Implied equilibrium returns and Idzorek confidence-weighted active portfolio tilts | [`10_black_litterman_portfolio`](https://github.com/HiteshdropNan/Resume/tree/main/10_black_litterman_portfolio) |

---

### Core Technical Stack

- **Languages & Systems:** Python (`NumPy`, `pandas`, `SciPy`, `statsmodels`, `PyTorch`, `scikit-learn`, `cvxpy`, `DEAP`), Modern C++20 (`nanobind`, multithreading, SIMD vectorization, `CMake`), SQL / SQLite, Git
- **Execution & Brokers:** Interactive Brokers API, Alpaca API (`alpaca-py`), Backtrader
- **Testing & Reproducibility:** `CTest`, `pytest`, `uv`, Jupyter notebooks

---

**Contact:** Hitesh Nanwani • `nanwani07@gmail.com` • [LinkedIn](https://www.linkedin.com/in/hitesh-nanwani) • [Quant Portfolio (`Resume`)](https://github.com/HiteshdropNan/Resume)
