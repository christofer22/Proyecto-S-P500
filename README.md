<p align="center">
  <img src="image/sp500-dashboard.png" width="800"/>
</p>

# 📈 S&P 500 Market Analysis

## 📊 Tools & Skills

Python • Selenium • Pandas • Seaborn • Plotly • SciPy • Panel • Data Analysis • Data Visualization

---

## 📌 Project Overview

This project analyzes the performance of the companies in the S&P 500 index to identify which ones showed the strongest price changes across different time horizons.

The data is a snapshot of 497 S&P 500 components, scraped on 6 January 2023, with the percentage change of each company over six periods: daily, weekly, monthly, annual, 1 year and 3 years.

---

## 🎯 Business Question

**Which S&P 500 companies showed the strongest performance across different time horizons, and is that enough to decide where to invest?**

---

## ⚙️ Method

1. **Web scraping:** company data collected with Selenium and saved to Excel (`data/sp500-data.xlsx`, script in `notebook/script.py`).
2. **Data cleaning:** checked data types, duplicate rows and missing values; missing values in the 1-year and 3-year columns were replaced with the median to limit the effect of outliers.
3. **Exploratory analysis:** distributions and outliers for each period, correlation between periods, and a Shapiro-Wilk normality test for the 1-year and 3-year changes.
4. **Dashboard:** interactive Python dashboard built with Panel and hvPlot, with a selector for daily, weekly, monthly and annual views.

The full analysis is in `notebook/Proyecto SP5.ipynb`.

---

## 📈 Key Findings

* **Strongest performers by period:**
  * Daily: Costco, Old Dominion, IDEXX Labs
  * Weekly: Warner Bros, Western Digital, Carnival Corp
  * Monthly: Boeing, Mohawk Industries, Universal Health
  * 1 year: Occidental, Hess, Marathon Petroleum
  * 3 years: Moderna, Enphase, Tesla
* No pair of periods was strongly correlated, so short-term and long-term performance did not move together.
* None of the numeric variables follows a normal distribution (Shapiro-Wilk test), and outliers were kept because they represent real company performance.

---

## ⚠️ Limitations

The dataset is a single snapshot of percentage changes, not a daily price history, so volatility and risk can't be measured. Investing based only on these results would be premature.

---

## 📁 Repository Structure

```text
Proyecto-S-P500/
│
├── data/
│   └── sp500-data.xlsx
├── image/
│   └── sp500-dashboard.png
├── notebook/
│   ├── Proyecto SP5.ipynb
│   └── script.py
└── README.md
```
