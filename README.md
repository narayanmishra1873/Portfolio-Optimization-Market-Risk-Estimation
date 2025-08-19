# Portfolio Optimization & Risk Analysis

## Executive Summary
This project implements a comprehensive quantitative portfolio optimization framework for Indian equity markets using Modern Portfolio Theory, GARCH volatility modeling, and Monte Carlo simulation. The analysis identifies optimal asset allocation strategies and calculates risk metrics including Value-at-Risk (VaR) and Expected Shortfall using advanced copula modeling.

## Project Overview
- **Objective**: Optimize portfolio allocation for 10 NSE-listed stocks to maximize risk-adjusted returns
- **Time Period**: January 2018 - August 2025 (7+ years of data)
- **Methodology**: Monte Carlo simulation with 10,000 portfolio combinations
- **Risk Framework**: Copula-based VaR and Expected Shortfall calculations

---

## Dataset & Methodology

### 1. Data Collection & Processing
**Stocks Analyzed (NSE):**
- AXISBANK.NS, CDSL.NS, HDFCBANK.NS, PRESTIGE.NS, ITC.NS
- EMAMILTD.NS, ECLERX.NS, JUBLFOOD.NS, TATASTEEL.NS, ZYDUSLIFE.NS

**Data Processing:**
- Downloaded daily closing prices using yfinance API
- Calculated log returns: `ln(P_t/P_{t-1})`
- Handled missing values and data validation
- Generated 1,883+ daily observations per stock

### 2. Risk & Return Analysis

#### Correlation Analysis
- Computed 10x10 correlation matrix
- Visualized asset relationships using heatmaps
- Identified diversification opportunities across sectors

#### Volatility Modeling (GARCH)
**Implemented 7 GARCH specifications per stock:**
- GARCH(1,1), GARCH(1,2), GARCH(2,1)
- GARCH(2,2), GARCH(3,1), GARCH(3,2), GARCH(3,3)

**Model Selection:**
- Used AIC criteria for optimal parameter selection
- Generated annualized volatility forecasts (√250 scaling)

**Results by Stock:**
```
AXISBANK.NS: GARCH(1,1)    CDSL.NS: GARCH(1,2)
ECLERX.NS: GARCH(1,1)      EMAMILTD.NS: GARCH(1,2)
HDFCBANK.NS: GARCH(1,1)    ITC.NS: GARCH(3,1)
JUBLFOOD.NS: GARCH(1,1)    PRESTIGE.NS: GARCH(2,1)
TATASTEEL.NS: GARCH(1,1)   ZYDUSLIFE.NS: GARCH(1,1)
```

#### Expected Returns (EWMA)
- Applied 14-day Exponentially Weighted Moving Average
- Annualized individual stock returns ranging from -3.97% to 4.74%

---

## Portfolio Optimization Results

### 3. Monte Carlo Simulation
**Simulation Parameters:**
- 10,000 random portfolio combinations
- Constraint: Σw_i = 1 (weights sum to 100%)
- Risk-free rate: 5% for Sharpe ratio calculation

### 4. Optimal Portfolio Identification

#### Minimum Variance Portfolio
- **Volatility**: 8.35% (annualized)
- **Expected Return**: 19.75%
- **Top Allocations**: ITC.NS (19.7%), HDFCBANK.NS (17.3%), TATASTEEL.NS (13.1%)

#### Maximum Sharpe Ratio Portfolio (Optimal)
- **Expected Return**: 33.01%
- **Volatility**: 11.42%
- **Sharpe Ratio**: 2.47
- **Top Allocations**: 
  - CDSL.NS (16.4%), ECLERX.NS (14.8%), TATASTEEL.NS (14.0%)
  - ZYDUSLIFE.NS (13.4%), PRESTIGE.NS (11.5%)

---

## Risk Management Framework

### 5. Copula-Based Risk Modeling
**Implementation:**
- Fitted Gaussian Multivariate Copula to return distributions
- Generated synthetic market scenarios matching historical dependencies
- Created Monte Carlo scenarios for stress testing

### 6. Value-at-Risk (VaR) Analysis
**Daily VaR Results for Optimal Portfolio:**
- **90% Confidence**: 1.48% maximum daily loss
- **95% Confidence**: 1.91% maximum daily loss  
- **99% Confidence**: 2.98% maximum daily loss

### 7. Expected Shortfall (Conditional VaR)
**Results:**
- **90% Confidence**: 2.16% average loss when VaR is exceeded
- **95% Confidence**: 2.64% average loss when VaR is exceeded
- **99% Confidence**: 4.00% average loss when VaR is exceeded

---

## Key Technical Implementation

### Technologies Used
- **Python Libraries**: pandas, numpy, yfinance, arch (GARCH), copulas
- **Visualization**: matplotlib, seaborn
- **Statistical Models**: GARCH, Gaussian Copulas, Monte Carlo simulation

### Code Structure
1. **Data Import & Preprocessing** (Cells 1-7)
2. **Risk Analysis** (Cells 8-10): Correlation and covariance matrices
3. **Return Forecasting** (Cells 11-18): EWMA and GARCH modeling
4. **Portfolio Optimization** (Cells 19-33): Monte Carlo simulation and efficient frontier
5. **Risk Assessment** (Cells 34-58): Copula modeling and VaR calculations

---

## Business Impact & Insights

### Portfolio Performance
- **Risk-Adjusted Performance**: Achieved Sharpe ratio of 2.47 vs market benchmarks
- **Diversification Benefit**: Reduced portfolio volatility to 11.42% through optimal weighting
- **Sector Allocation**: Balanced exposure across banking, pharma, steel, and consumer sectors

### Risk Management
- **Downside Protection**: 99% confidence that daily losses won't exceed 2.98%
- **Stress Testing**: Copula-based scenarios account for tail dependencies
- **Regulatory Compliance**: VaR metrics align with Basel III risk management standards

### Operational Value
- **Automated Data Pipeline**: Real-time data extraction and processing
- **Scalable Framework**: Easily adaptable to different asset universes
- **Decision Support**: Quantitative foundation for investment committee decisions

---

## Files in Repository
- `OptimalPortfolio.ipynb`: Complete analysis notebook with all calculations
- `README.md`: This comprehensive documentation
- All visualizations and results are embedded within the notebook

## How to Run
1. Install required packages: `pip install pandas numpy yfinance arch copulas matplotlib seaborn`
2. Open `OptimalPortfolio.ipynb` in Jupyter Notebook
3. Run all cells sequentially to reproduce results
4. Modify ticker list in Cell 3 to analyze different stock universes

---

*This analysis demonstrates advanced quantitative finance techniques including modern portfolio theory, time series modeling, and risk management frameworks suitable for institutional investment management.*
