# 📊 Portfolio Risk Assessment & 1-Day 95% VaR Calculation

A statistical risk analysis project that evaluates the financial risk of an equally weighted portfolio consisting of **Apple (AAPL), Microsoft (MSFT), Alphabet (GOOGL), and Amazon (AMZN)** using historical market data and multiple statistical risk measurement techniques.

The project analyzes daily log returns, fits probability distributions, calculates Value at Risk (VaR), measures Expected Shortfall, evaluates portfolio diversification, analyzes drawdowns, performs statistical tests, and backtests the VaR model.

---

## 📌 Project Overview

Financial markets are inherently uncertain, and measuring potential losses is an essential part of portfolio risk management.

This project aims to answer the following question:

> **What is the potential loss that an equally weighted portfolio could experience over a single trading day with 95% confidence?**

To answer this, the project uses three different approaches:

* **Parametric VaR using the Normal Distribution**
* **Parametric VaR using the Student's t-Distribution**
* **Historical VaR using the 5th Percentile of Portfolio Returns**

The analysis is performed using historical stock price data from **January 1, 2020, to the present**.

---

## 📈 Portfolio Composition

The portfolio consists of four major technology companies:

| Stock     | Ticker | Weight |
| --------- | ------ | -----: |
| Apple     | AAPL   |    25% |
| Microsoft | MSFT   |    25% |
| Alphabet  | GOOGL  |    25% |
| Amazon    | AMZN   |    25% |

### Portfolio Weight Vector

```python
weights = [0.25, 0.25, 0.25, 0.25]
```

---

## 🛠️ Technologies and Libraries Used

* **Python**
* **Pandas** – Data manipulation and analysis
* **NumPy** – Numerical computations
* **Matplotlib** – Data visualization
* **Seaborn** – Statistical visualization
* **SciPy** – Statistical distributions and hypothesis testing
* **yfinance** – Historical stock market data
* **pandas-datareader** – Stooq data source fallback

---

## 📂 Project Workflow

### 1. Historical Data Collection

Historical closing prices are collected for:

* AAPL
* MSFT
* GOOGL
* AMZN

The project primarily uses `yfinance`. A fallback to **Stooq** is included if data retrieval from Yahoo Finance fails.

The data is then cleaned using:

* Missing-value removal
* Forward filling
* Backward filling

---

### 2. Daily Log Returns

Daily logarithmic returns are calculated using:

```python
logR = np.log(prices / prices.shift(1)).dropna()
```

Log returns are used because they are:

* Additive over time
* Commonly used in financial modeling
* Suitable for statistical distribution analysis

---

### 3. Statistical Summary of Returns

The project calculates the following statistical properties:

* Mean
* Variance
* Skewness
* Kurtosis

These metrics help understand the behavior and distribution of stock returns.

---

### 4. Probability Distribution Fitting

The portfolio returns are analyzed using two probability distributions:

#### Normal Distribution

The mean and standard deviation of the pooled returns are estimated, along with 95% confidence intervals.

#### Student's t-Distribution

A Student's t-distribution is fitted to the returns to account for the possibility of heavier tails and extreme market movements.

Bootstrap sampling with **1,000 iterations** is used to estimate confidence intervals for the fitted parameters.

---

# ⚠️ Value at Risk (VaR)

Value at Risk estimates the maximum expected loss over a specified time horizon at a given confidence level.

This project calculates:

> **1-Day 95% Value at Risk**

This means the estimated loss threshold that should only be exceeded on approximately **5% of trading days**.

---

## 1. Parametric VaR — Normal Distribution

The portfolio mean and volatility are calculated as:

```python
portR = logR.dot(weights)

mu_p = portR.mean()
sigma_p = portR.std(ddof=1)
```

The 5th percentile of the Normal distribution is then used to calculate VaR.

---

## 2. Parametric VaR — Student's t-Distribution

The Student's t-distribution is used to account for heavy-tailed return behavior.

This approach can potentially provide a more realistic risk estimate when extreme market movements occur more frequently than predicted by the Normal distribution.

---

## 3. Historical VaR

Historical VaR is calculated using the 5th percentile of observed historical portfolio returns:

```python
hist_var = -np.percentile(portR, 5)
```

This approach does not assume any particular probability distribution.

---

## 📊 Portfolio Risk Analysis

### Correlation Analysis

A correlation heatmap is generated to study the relationship between the returns of different assets.

Correlation analysis helps determine:

* How strongly assets move together
* Whether assets provide diversification benefits
* The overall dependence structure of the portfolio

---

### Diversification Benefit

The project compares:

```text
Weighted Average Individual Volatility
```

with:

```text
Actual Portfolio Volatility
```

The difference represents the benefit obtained through diversification.

A lower portfolio volatility compared to the weighted average individual volatility indicates that diversification has reduced overall risk.

---

# 📉 Maximum Drawdown

Maximum Drawdown measures the largest decline from a historical peak to a subsequent trough.

The project calculates:

* Maximum drawdown percentage
* Drawdown start date
* Drawdown end date

A cumulative portfolio performance chart is also generated to visualize portfolio growth and drawdown periods.

---

# 🚨 Expected Shortfall / Conditional VaR

Expected Shortfall, also known as **Conditional Value at Risk (CVaR)**, measures the average loss during the worst 5% of portfolio outcomes.

The project calculates:

### Historical Expected Shortfall

The average portfolio loss among returns below the 5th percentile.

### Parametric Normal Expected Shortfall

Expected loss calculated using the Normal distribution.

Expected Shortfall provides additional information beyond VaR because it measures the severity of losses once the VaR threshold has already been exceeded.

---

# 🔍 VaR Backtesting

The calculated VaR model is backtested using historical portfolio returns.

The project counts the number of times actual portfolio returns fall below the estimated VaR threshold.

These events are called:

> **VaR Exceptions**

For a 95% VaR model, approximately 5% of observations are expected to exceed the VaR threshold under suitable model assumptions.

---

# 📅 Rolling 60-Day Historical VaR

A rolling 60-day historical VaR is calculated to analyze how portfolio risk changes over time.

This helps visualize:

* Periods of increasing market risk
* Periods of decreasing market risk
* Changing market volatility
* The stability of the risk estimate

---

# 🧪 Statistical Tests

## One-Sample t-Test

The project tests whether the mean daily portfolio return is significantly different from zero.

### Hypotheses

**Null Hypothesis (H₀):**

```text
Mean portfolio return = 0
```

**Alternative Hypothesis (H₁):**

```text
Mean portfolio return ≠ 0
```

A significance level of **5%** is used.

---

## Jarque-Bera Normality Test

The Jarque-Bera test evaluates whether portfolio returns are consistent with a Normal distribution.

The test is based on:

* Skewness
* Kurtosis

### Interpretation

If the p-value is less than 0.05:

```text
Reject the Normality assumption.
```

Otherwise:

```text
There is insufficient evidence to reject Normality.
```

---

# 📁 Project Structure

```text
📦 Portfolio-Risk-Analysis
│
├── 📓 risk_analysis_stock_market_project_statistics.ipynb
└── 📄 README.md
```

---

# 🚀 How to Run the Project

### 1. Clone the Repository

```bash
git clone <your-repository-url>
cd Portfolio-Risk-Analysis
```

### 2. Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn scipy yfinance pandas-datareader
```

### 3. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open:

```text
risk_analysis_stock_market_project_statistics.ipynb
```

Run the notebook cells sequentially.

---

# 📌 Key Concepts Covered

* Financial Time Series Analysis
* Daily Log Returns
* Portfolio Construction
* Portfolio Volatility
* Correlation Analysis
* Normal Distribution
* Student's t-Distribution
* Confidence Intervals
* Bootstrap Sampling
* Value at Risk (VaR)
* Historical VaR
* Parametric VaR
* Expected Shortfall (CVaR)
* Maximum Drawdown
* VaR Backtesting
* Rolling Risk Analysis
* Hypothesis Testing
* Jarque-Bera Normality Testing
* Portfolio Diversification

---

# 🎯 Project Objective

The main objective of this project is to combine **statistics, probability distributions, and financial data analysis** to build a practical portfolio risk assessment framework.

By comparing multiple VaR methodologies and performing additional statistical analysis, the project provides a comprehensive understanding of how historical market data can be used to estimate and evaluate investment risk.

---

## 👨‍💻 Author

**Shivendu Kumar**

B.Tech Computer Science Engineering — Artificial Intelligence & Machine Learning

---

⭐ If you find this project useful, consider giving the repository a star!
