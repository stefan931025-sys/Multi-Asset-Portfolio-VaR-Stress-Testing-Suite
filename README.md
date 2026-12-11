# Multi-Asset Portfolio VaR & Stress-Testing Suite

[![Multi-Asset Portfolio VaR Suite CI](https://img.shields.io/badge/CI-passing-brightgreen.svg)](https://github.com/stefan931025-sys/Multi-Asset-Portfolio-VaR-Stress-Testing-Suite/actions)
[![Python 3.10](https://img.shields.io/badge/Python-3.10-blue.svg)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)

A portfolio risk modeling and tail-risk stress-testing suite in Python for computing Value-at-Risk (VaR) and scenario exposures across multi-asset portfolios (Equities, FX, and Fixed Income).

---

## Key Features

* **Dual VaR Calculation Methodologies:** Implements both Parametric (Variance-Covariance) and Monte Carlo simulation engines (10,000+ simulated paths).
* **Cross-Asset Correlation Modeling:** Accounts for cross-asset correlations across equity, currency, and fixed-income positions.
* **Confidence Level & Horizon Scaling:** Computes 95% and 99% VaR metrics across 1-day and multi-day holding horizons.
* **Tail-Risk Stress Testing:** Simulates historical and hypothetical macro stress scenarios to evaluate portfolio drawdown sensitivity.

---

## Mathematical Specifications

### 1. Parametric Portfolio VaR

$$\text{VaR}_\alpha = z_\alpha \cdot \sigma_p \cdot \sqrt{t}$$

Where $\sigma_p = \sqrt{w^T \Sigma w}$ is the portfolio volatility derived from asset weights vector $w$ and covariance matrix $\Sigma$.

### 2. Monte Carlo Simulation Engine

Simulates asset price paths via Geometric Brownian Motion (GBM) with Cholesky decomposition of the correlation matrix:

$$S_t = S_{t-1} \exp\left(\left(\mu - \frac{\sigma^2}{2}\right)\Delta t + \sigma\sqrt{\Delta t}\,Z\right)$$

---

## Repository Structure

```text
Multi-Asset-Portfolio-VaR-Stress-Testing-Suite/
├── .github/
│   └── workflows/
│       └── ci.yml              # GitHub Actions automated test workflow
├── src/
│   └── risk_engine.py          # Parametric & Monte Carlo VaR engine
├── tests/
│   └── test_risk_engine.py     # Automated pytest suite
├── .gitignore
├── LICENSE                     # MIT License
├── main.py                     # Main execution script
├── README.md                   # System documentation
├── repo_auditor.py             # Static AST analysis governance tool
└── requirements.txt            # Python dependencies
