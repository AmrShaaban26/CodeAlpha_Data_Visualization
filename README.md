# 🏎️ Automotive Sales Performance & Market Intelligence (2018–2020)

![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557c)
![Seaborn](https://img.shields.io/badge/Seaborn-Statistical%20Graphics-4c72b0)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)

> **CodeAlpha Data Visualization Internship Project** — Transforming raw multi-year automotive order logs into an executive visual narrative covering revenue seasonality, product mix, global market share, fulfillment health, and pricing elasticity.

---

## 📊 Executive Snapshot

| Metric | Key Finding | Business Implication |
| :--- | :--- | :--- |
| **Peak Seasonality** | **November** spikes to **$1.03M** (2018) & **$1.06M** (2019) | Ramp up inventory & ad spend in late Q3 |
| **Top Product Line** | **Classic Cars ($3.84M)** & **Vintage Cars ($1.81M)** | Core revenue drivers; anchor cross-sell bundles |
| **#1 Market** | **USA ($3.36M)** — nearly **3x** runner-up **Spain ($1.22M)** | Prioritize North American & Western EU logistics |
| **Fulfillment Rate** | **93.0%** Shipped (**277 / 298** orders) | **$373.5K** in *Cancelled* & *On Hold* needs audit |
| **Pricing Power** | *Large* deals command above-MSRP premiums | Tighten discount guardrails on *Small/Medium* tiers |

---

## 📈 Visual Analysis & Key Insights

### 1. Monthly Revenue Trend & Q4 Seasonality
Revenue demonstrates a highly predictable annual cycle, climbing sharply in October and peaking every November before resetting in Q1.

![Monthly Automotive Sales Revenue](outputs/01_monthly_revenue_trend.png)

* **Insight:** November alone accounts for over **$2.08M** across 2018 and 2019 combined.
* **Action:** Align supplier procurement and promotional campaigns 6–8 weeks ahead of Q4 to prevent stockouts.

---

### 2. Revenue Breakdown by Product Line & Deal Size
*Classic Cars* and *Vintage Cars* dominate total revenue and generate the overwhelming majority of high-ticket **Large** deals, while *Trains* and *Ships* rely exclusively on *Small* and *Medium* orders.

![Total Revenue by Product Line and Deal Size](outputs/02_productline_dealsize_revenue.png)

* **Insight:** **Classic Cars ($3.84M)** generates more than double the revenue of the second-largest category (**Vintage Cars, $1.81M**).
* **Action:** Bundle slower-moving categories (*Trains* at **$0.23M**, *Ships* at **$0.70M**) with *Classic Car* orders to expand average order value.

---

### 3. Geographic Market Concentration
Sales are heavily concentrated in North America and Western Europe, with the top three markets driving over **$5.68M** in combined revenue.

![Top 10 Countries by Total Sales Revenue](outputs/03_top_10_countries_sales.png)

* **Insight:** The **USA ($3,356K)** leads global sales, followed by **Spain ($1,216K)** and **France ($1,111K)**.
* **Action:** Establish regional distribution hubs in the US and Western Europe to shorten delivery windows and reduce order disputes.

---

### 4. Order Fulfillment & Revenue at Risk
While operational fulfillment is strong overall, examining non-shipped orders reveals significant unrealized revenue.

![Order Status Breakdown](outputs/04_order_status_breakdown.png)

* **Insight:** **93.0%** of orders ship successfully, but **$194,487** was lost to *Cancelled* orders and **$178,979** remains paused *On Hold*.
* **Action:** Audit credit-hold bottlenecks and cancellation triggers to recover up to **$373K** in stalled pipeline value.

---

### 5. Pricing Strategy: Unit Price vs. MSRP
Comparing actual unit selling prices (`PRICEEACH`) against Manufacturer's Suggested Retail Price (`MSRP`) exposes clear margin differences across deal tiers.

![Unit Selling Price vs MSRP](outputs/05_price_vs_msrp_analysis.png)

* **Insight:** *Small* and *Medium* deals frequently cluster on or below the 1:1 MSRP parity line, whereas *Large* deals regularly clear above MSRP.
* **Action:** Introduce automated floor-pricing rules on *Small* and *Medium* orders to protect unit margins without sacrificing order volume.

---

## 🗂️ Repository Structure

```text
CodeAlpha_Data_Visualization/
├── Data/
│   └── Auto_Sales_data_38C72V.csv          # Raw automotive sales dataset (2018–2020)
├── notebooks/
│   └── auto_sales_visualization.ipynb      # Data cleaning, EDA & visualization notebook
├── outputs/
│   ├── 01_monthly_revenue_trend.png
│   ├── 02_productline_dealsize_revenue.png
│   ├── 03_top_10_countries_sales.png
│   ├── 04_order_status_breakdown.png
│   └── 05_price_vs_msrp_analysis.png
├── .gitignore
├── requirements.txt
└── README.md
```

---

## 🚀 How to Run Locally

1. **Clone the repository**
   ```bash
   git clone https://github.com/<your-username>/CodeAlpha_Data_Visualization.git
   cd CodeAlpha_Data_Visualization
   ```

2. **Create and activate a virtual environment**
   ```bash
   python -m venv venv
   # Windows (PowerShell)
   .\venv\Scripts\Activate.ps1
   # macOS / Linux
   source venv/bin/activate
   ```

3. **Install dependencies & launch Jupyter**
   ```bash
   pip install -r requirements.txt
   jupyter notebook notebooks/auto_sales_visualization.ipynb
   ```

---

## 🛠️ Tech Stack
* **Language:** Python
* **Data Manipulation:** Pandas, NumPy
* **Visualization:** Matplotlib, Seaborn
