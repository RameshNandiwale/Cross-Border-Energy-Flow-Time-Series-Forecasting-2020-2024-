# Cross-Border-Energy-Flow-Time-Series-Forecasting-2020-2024-
This project explores cross-border electricity exports from Germany using time series techniques. It includes EDA, Seasonal Trend decomposition, ARIMA forecasting, and seasonal pattern comparison providing actionable insights into national energy flow trends from 2020 to 2024.
##  Objectives

- Analyze hourly physical electricity flows from Germany to bordering countries (e.g., France, Austria, Switzerland)
- Detect seasonal and daily patterns in energy export behavior
- Decompose time series into trend, seasonality, and residuals using STL
- Build ARIMA models to forecast electricity flows
- Compare seasonal energy behavior (e.g., summer vs winter)

---

## 📁 Project Structure

cross-border-electricity-flow-DE-2020-2024/
├── README.md
├── data/
│ └── Physical_flows_202001010000_202405010000.csv
├── notebooks/
│ └── 01_Cross_Border_Flow_Analysis_DE_2020_2024.ipynb
---

##  Methods & Tasks

###  1. Exploratory Data Analysis (EDA)
- Daily average flow per border country
- Hourly patterns and boxplots
- Heatmaps of monthly/hourly flows
- Year-over-year comparisons

###  2. STL Decomposition
- Decomposed flows using STL (Seasonal-Trend using LOESS)
- Extracted trend, seasonality, and residuals
- Applied to DE→FR, DE→CH, DE→AT routes

###  3. Seasonal Comparison
- Compared average exports in **summer vs winter**
- Clear difference in demand/export patterns observed

###  4. Forecasting with ARIMA
- Used Auto ARIMA to model flow series
- Forecasted 1000+ hours into the future
- Evaluated prediction vs actual data

---

##  What is Seasonal Trend Decomposition?

It breaks a time series into:
- **Trend**: Long-term direction
- **Seasonal**: Repeating patterns (daily/monthly/yearly)
- **Residual**: Irregular noise

It’s great for energy data because it handles:
- Any seasonal period
- Noise
- Missing data

---

## ⚙️ Tools Used

- **Python 3.9**
- Pandas & NumPy
- Seaborn & Matplotlib
- Statsmodels (STL decomposition)
- pmdarima (Auto ARIMA)
- Jupyter Notebook

---

##  Example Plots

- Line plots of daily average flows
- Hourly export distribution boxplots
- Heatmaps of hourly flow across months
- STL Decomposition graphs
- ARIMA forecast vs actual flow

---

##  Skills Demonstrated

- Time Series Analysis 📊
- Forecast Modeling (ARIMA)
- Energy System Diagnostics ⚡
- Seasonal Trend Analysis
- Data Visualization for time series
- Real-world power grid insights

---

## 👨‍💻 Authors

- **Ramesh Y. Nandiwale** 
- **Yasir Ali** 
- **Sadiq Shaikh** 

🧾 Part of the **Energy Data Engineering 2** module  
🎓 **Offenburg University of Applied Sciences** | 2024
