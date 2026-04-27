# Guizhou Moutai Investment Value Analysis (2020–2025)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![WRDS](https://img.shields.io/badge/data-WRDS_CSMAR-green.svg)](https://wrds-www.wharton.upenn.edu/)

A Python-based financial analysis project that evaluates the profitability and operational efficiency of **Kweichow Moutai Co., Ltd. (600519.SH)** —China's premier baijiu producer—over the fiscal years 2020 to 2025.

---

## 1. Problem & User

**Problem:**  
How has Guizhou Moutai's core financial performance—specifically **Return on Equity (ROE)**, **Net Profit Margin**, and **Asset Turnover**—evolved between 2020 and 2025? What do these trends imply about the company's investment attractiveness amid changing macroeconomic conditions and consumer demand in China's luxury spirits market?

**Intended User:**  
Individual investors, financial analysts, and students of finance/accounting who seek a data-driven, reproducible assessment of Moutai's fundamental profitability and asset efficiency using authoritative financial statement data.

---

## 2. Data

| Attribute               | Description                                                                                       |
|-------------------------|---------------------------------------------------------------------------------------------------|
| **Source**              | WRDS – CSMAR Database (table: `wrds_csmar_financial_master`)                                       |
| **Access Date**         | April 2026                                                                                        |
| **Time Period**         | Fiscal years 2020–2025 (annual reports only)                                                      |
| **Key Fields Used**     | `stkcd` (stock code), `accper` (accounting period), `typrep` (report type), `b001100000` (revenue), `b002000000` (net income), `a001000000` (total assets), `a003000000` (total equity) |
| **Filters Applied**     | `stkcd = '600519'`, `typrep = 'A'` (annual consolidated statements), date range 2020-01-01 to 2025-12-31 |

*Note: The data extraction script dynamically adapts to actual CSMAR column names (lowercase) as returned by the WRDS API, ensuring reproducibility across different institutional subscriptions.*

---

## 3. Methods

The analysis follows a coherent, reproducible workflow using Python:

1. **Data Extraction**  
   - Connected to WRDS using the `wrds` package.  
   - Queried the CSMAR `wrds_csmar_financial_master` table with an **f-string parameterized SQL query** (per ACC102 Week 6 lecture) to retrieve annual financials for stock code `600519`.  
   - Used `sqlalchemy.text()` for compatibility with SQLAlchemy 2.0+.

2. **Data Cleaning & Transformation**  
   - Converted all financial figures to numeric types, coercing invalid values to `NaN`.  
   - Dropped rows with missing essential data (revenue, net income, assets, equity).  
   - Extracted the fiscal year from the `accper` date column using `pandas.to_datetime()`.

3. **Ratio Calculation**  
   - **ROE (%)** = (Net Income / Total Equity) × 100  
   - **Net Profit Margin (%)** = (Net Income / Revenue) × 100  
   - **Asset Turnover** = Revenue / Total Assets

4. **Visualization**  
   - Created a dual‑axis bar/line chart for ROE and Net Profit Margin using `matplotlib`.  
   - Generated a separate bar chart for Asset Turnover, including a horizontal reference line for the period mean.  
   - All figures are saved as high‑resolution PNG files in the `figures/` directory.

5. **Summary Table**  
   - Produced a formatted financial summary table showing absolute figures (in billions of RMB) and the three key ratios for each year.

All steps are fully documented with Markdown cells and code comments, enabling any user to follow and reproduce the analysis.

---

## 4. Key Findings

Based on the extracted CSMAR data for Guizhou Moutai (2020–2025), the analysis reveals:

- **Revenue Growth with Recent Moderation:**  
  Moutai's revenue increased from ¥97.99 billion in 2020 to a peak of ¥174.12 billion in 2024, then slightly declined to ¥168.54 billion in 2025.

- **Exceptional and Persistent Profitability:**  
  Net income followed a similar trajectory, growing from ¥49.52 billion (2020) to ¥89.31 billion (2024), before softening to ¥85.20 billion in 2025.

- **Industry‑Leading ROE:**  
  Return on Equity remained above 30% throughout the entire period, peaking at 34.5% in 2022. Even with a slight dip to 32.1% in 2025, ROE continues to reflect outstanding shareholder value creation.

- **Extraordinary Net Profit Margins:**  
  The net profit margin consistently hovered around 50–52%, demonstrating Moutai's unparalleled pricing power, brand strength, and cost discipline in the global spirits industry.

- **Stable Asset Efficiency:**  
  Asset turnover held steady between 0.50 and 0.60, which is typical for a capital‑intensive, high‑margin business where premium pricing compensates for relatively lower asset velocity.

- **Investment Implication:**  
  While 2025 figures show a modest retreat from 2024 peaks—likely due to macroeconomic headwinds and a high base effect—Moutai's core financial fundamentals remain exceptionally robust, supporting its reputation as a defensive, high‑quality holding in China's A‑share market.

---

## 5. How to Run

### Prerequisites

- **WRDS Account:** You must have a valid WRDS account with access to the **CSMAR** database.  
- **Python 3.8+** and the following packages:

```bash
pip install wrds pandas matplotlib sqlalchemy
