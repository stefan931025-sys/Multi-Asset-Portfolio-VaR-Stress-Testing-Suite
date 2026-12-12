# Multi-Asset Portfolio VaR & Stress-Testing Suite

[![Risk Suite CI](https://img.shields.io/badge/CI-passing-brightgreen.svg)](https://github.com/stefan931025-sys/Multi-Asset-Portfolio-VaR-Stress-Testing-Suite/actions)
[![Python 3.10](https://img.shields.io/badge/Python-3.10-blue.svg)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)

A portfolio risk and tail-risk stress-testing framework in Python for evaluating Value-at-Risk (VaR) and scenario sensitivities across multi-asset portfolios (Equities, FX, and Fixed Income).

---

## Core Risk & Stress-Testing Modules

* **Dual VaR Engines:** Computes both Parametric (Variance-Covariance) and Monte Carlo simulation VaR (10,000+ simulated paths).
* **Cross-Asset Correlation Modeling:** Accounts for cross-asset correlations across equity, currency, and fixed-income exposures.
* **Confidence & Horizon Scaling:** Evaluates 95% and 99% VaR across 1-day and multi-day holding periods.
* **Tail-Risk & Scenario Stress Testing:** Simulates historical and macro stress scenarios to assess drawdown sensitivity under adverse regimes.

---

## Mathematical Specifications

### 1. Parametric Portfolio VaR

$$\text{VaR}_{\alpha} = z_{\alpha} \, \sigma_p \, \sqrt{t}$$

Where $\sigma_p = \sqrt{w^{\top} \Sigma w}$ denotes portfolio volatility from weight vector $w$ and covariance matrix $\Sigma$.

### 2. Monte Carlo Simulation Engine

Simulates multi-asset price paths via Geometric Brownian Motion (GBM) with Cholesky decomposition of the correlation structure:

$$S_t = S_{t-1} \exp\left(\left(\mu - \frac{\sigma^2}{2}\right)\Delta t + \sigma\sqrt{\Delta t}\,Z_t\right)$$

---

## Repository Structure

```text
Multi-Asset-Portfolio-VaR-Stress-Testing-Suite/
├── .github/
│   └── workflows/
│       └── ci.yml                    # GitHub Actions automated test workflow
├── core/
│   ├── risk_engine.py                # Portfolio risk & stress-testing engine
│   └── var_engine.py                 # Parametric & Monte Carlo VaR module
├── src/
│   └── stress_testing.py             # Stress-testing routines
├── tests/
│   └── test_risk_engine.py           # Automated pytest suite
├── .gitignore
├── LICENSE
├── main.py                           # Main research pipeline script
├── README.md                         # Framework documentation
├── repo_auditor.py                   # Static AST analysis governance tool
└── requirements.txt                  # Python dependencies
