# Nesterov Smart Braking: Momentum-Aware Risk Control Under Extreme Volatility
Momentum-aware risk-damping controller using Nesterov Accelerated Gradient look-ahead velocity (B.Sc. Thesis, Covenant University)

**Author:** Favour Nchereawaji Gilbert  
**Degree:** B.Sc. Industrial Mathematics (Computer Science Option), Covenant University  
**Supervisor:** Dr. Olasunmbo O. Agboola  

---

## Overview
Conventional trend-following algorithms (such as the 50/200-day Simple Moving Average crossover) rely on lagging indicators, exposing systems to severe drawdowns during abrupt regime shifts. This repository implements the **Nesterov Smart Braking** controller, a mathematical adaptation of **Nesterov Accelerated Gradient (NAG)** look-ahead velocity, designed to dynamically damp exposure when momentum decelerates.

While evaluated on volatile historical Bitcoin (`BTC-USD`, 2020–2024) time-series data, the core objective of this research is **Safety-First AI**: prioritizing system preservation and catastrophic risk mitigation over aggressive, unstable returns.

---

## Mathematical Formulation

1. **Log Returns & Momentum ($m_t$):**
   $$r_t = \ln\left(\frac{P_t}{P_{t-1}}\right), \quad m_t = r_t - r_{t-k}$$

2. **Nesterov Look-Ahead Velocity ($v_t$) & Smart Brake ($\hat{m}_t$):**
   $$v_t = \mu v_{t-1} + \eta m_t$$
   $$\hat{m}_t = m_t - \mu v_t$$

3. **Bounded Continuous Control Policy ($W_t$):**
   $$W_t = \tanh(\hat{m}_t) \in [-1, 1]$$

---

## Key Experimental Results (2020–2024 Backtest)

| Metric | Baseline (50/200 SMA Crossover) | Proposed (Nesterov Smart Braking) | Impact |
| :--- | :---: | :---: | :--- |
| **Maximum Drawdown** | `-56.5%` | **`-17.5%`** | **69% reduction in worst-case loss** |
| **Sharpe Ratio** | `0.793` | `-0.616` | Reflects conservative over-damping under fixed hyperparameters ($\mu=0.9, \eta=0.1$) |

### Key Takeaways & Future Work
* **Catastrophic Risk Mitigation:** Look-ahead velocity damping successfully prevented whipsawing and cut maximum drawdown by **69%**.
* **Next Research Direction:** Replacing fixed damping hyperparameters ($\mu, \eta, \alpha$) with **Reinforcement Learning / Bayesian Optimization** and extending Safety-First sequential decision models to **low-resource emergency healthcare routing and triage, other sectors inclusive**.

---

## Repository Structure
* `nesterov_smart_braking_bot.ipynb`: Complete Python implementation (`NumPy`, `Pandas`, `yfinance`, `Matplotlib`), backtesting pipeline, equity curve analysis, and drawdown evaluation.

## How to Run
```bash
pip install yfinance pandas numpy matplotlib jupyter
jupyter notebook nesterov_smart_braking_bot.ipynb
```
