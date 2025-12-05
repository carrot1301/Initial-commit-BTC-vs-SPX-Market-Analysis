# 📈 Financial Market Analysis: Bitcoin vs. S&P 500 (2018-2024)

## 📖 Overview
This project provides a quantitative analysis comparing the performance, risk, and correlation between the cryptocurrency market (represented by **Bitcoin**) and the traditional equity market (represented by **S&P 500**).

The study covers the period from **2018 to 2024**, utilizing historical price data to evaluate investment characteristics, volatility clusters, and potential diversification benefits.

## 🎯 Objectives
* Analyze historical returns and volatility of BTC and SPX.
* Conduct statistical tests for stationarity (Augmented Dickey-Fuller test).
* Examine the correlation between digital assets and traditional stocks over time.
* Provide data-driven insights for portfolio risk management.

## 📂 Repository Structure

| File Name | Description |
| :--- | :--- |
| `analysis_notebook.ipynb` | Jupyter Notebook containing the Python code for data cleaning, visualization, and statistical modeling. |
| `Financial_Analysis_Report.docx` | Full report detailing methodology, observations, and business conclusions. |
| `BTC_SPX_2018_2024_with_returns.csv` | Processed dataset including daily prices and calculated logarithmic returns. |
| `README.md` | Project documentation. |

*(Note: Please rename your uploaded files to match these names for better clarity)*

## 🛠 Technologies & Libraries
* **Language:** Python 3.x
* **Data Manipulation:** Pandas, NumPy
* **Visualization:** Matplotlib, Seaborn
* **Statistical Analysis:** Scipy, Statsmodels (ADF Test)

## 📊 Key Analysis Performed
1.  **Data Preprocessing:** Cleaning missing values and calculating Log Returns.
2.  **Descriptive Statistics:** Comparing Mean, Standard Deviation, Skewness, and Kurtosis.
3.  **Time Series Analysis:**
    * Visualizing price trends and return fluctuations.
    * Checking stationarity to ensure valid statistical inference.
4.  **Correlation Analysis:** Rolling correlation to observe how the relationship between BTC and SPX evolves during different market cycles.

## 🚀 How to Run
1.  Clone this repository:
    ```bash
    git clone [https://github.com/YOUR-USERNAME/BTC-SP500-Analysis.git](https://github.com/YOUR-USERNAME/BTC-SP500-Analysis.git)
    ```
2.  Install required libraries:
    ```bash
    pip install pandas numpy matplotlib seaborn statsmodels
    ```
3.  Open the notebook:
    ```bash
    jupyter notebook analysis_notebook.ipynb
    ```

## ⚠️ Disclaimer
This project is for **educational and research purposes only**. It does not constitute financial advice, investment recommendations, or an endorsement of any specific asset.

---
**Author:** Doan Nguyen Tri
**Contact:** doantri12343@gmail.com
**LinkedIn:** https://www.linkedin.com/in/nguyen-tri-doan-629408251/
