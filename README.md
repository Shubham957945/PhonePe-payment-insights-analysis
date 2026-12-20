# 📱 PhonePe Payment Insights — End-to-End Data Analysis Project

**Python · MySQL · Power BI**

An end-to-end analysis of **300,000 PhonePe transactions (Jan–Dec 2024)** covering transaction volume, value, user behaviour, service performance and payment failures. The project cleans the data in Python, answers business questions with SQL, and presents the results in an interactive Power BI dashboard.

![PhonePe Dashboard](images/dashboard.png)

---

## 📌 Table of Contents
1. [Project Objective](#-project-objective)
2. [Dataset](#-dataset)
3. [Tools & Tech Stack](#-tools--tech-stack)
4. [Project Workflow](#-project-workflow)
5. [Key Metrics (KPIs)](#-key-metrics-kpis)
6. [Key Insights](#-key-insights)
7. [SQL Analysis](#-sql-analysis)
8. [Power BI Dashboard](#-power-bi-dashboard)
9. [Data Quality Observations](#-data-quality-observations)
10. [Recommendations](#-recommendations)
11. [Repository Structure](#-repository-structure)
12. [How to Run](#-how-to-run)
13. [Author](#-author)

---

## 🎯 Project Objective

To understand how users transact on PhonePe and answer questions such as:

- How many transactions happen, and what is their total value?
- Which services drive the most volume and the most revenue-like value?
- How reliable are payments, and why do transactions fail?
- How do transactions vary by month, quarter, weekday and weekend?
- Who are the most valuable users, and which age groups are most active?

---

## 🗂 Dataset

| Property | Details |
|---|---|
| File | `Phonepe_Dataset.csv` |
| Rows | 300,000 |
| Period | 01-Jan-2024 to 30-Dec-2024 |
| Missing values | 0 |
| Duplicate rows / Transaction IDs | 0 |

| Column | Description |
|---|---|
| `Transaction_ID` | Unique ID of each transaction |
| `Amount` | Transaction amount in ₹ (min ₹20, max ₹99,999.01) |
| `User_ID` | Unique user identifier (100,761 unique users) |
| `Service` | Main category: Money Transfer, Loans, Insurance, Recharge & Bills |
| `Service Type` | Sub-category (16 types, e.g. To UPI ID, Gold Loan, FASTag Recharge) |
| `Payment_Status` | Successful / Failed / Server error / Insufficient amount / Wrong PIN |
| `Reason` | Reason for success or failure |
| `Date` | Transaction date (`dd-mm-yyyy`) |

> The Power BI model additionally contains user demographics (age segment / user name), which are used for the *Age Segment* and *Top 5 Users* visuals.

---

## 🛠 Tools & Tech Stack

| Purpose | Tool |
|---|---|
| Data cleaning, EDA, visualisation | Python — Pandas, NumPy, Matplotlib, Seaborn |
| Database & querying | MySQL (loaded with SQLAlchemy + PyMySQL) |
| Dashboard | Microsoft Power BI |

---

## 🔄 Project Workflow

1. **Data loading** – Read the CSV into Pandas.
2. **Data cleaning & validation** – Checked nulls, duplicates, duplicate Transaction IDs, negative and zero amounts; converted `Date` to datetime.
3. **Feature engineering** – Created `Year`, `Month`, `Month_Name`, `Day`, `Day_Name`, `Quarter`.
4. **Exploratory Data Analysis** – Monthly trend, service-wise value, payment status split, failure reasons, amount distribution and outliers, activity heatmap, top services and users.
5. **SQL analysis** – Pushed the data to MySQL (`Phone_pe` database) and answered 23 business questions.
6. **Dashboard** – Built an interactive Power BI report with Month and Payment Status slicers.

---

## 📊 Key Metrics (KPIs)

| KPI | Value |
|---|---|
| Total Transactions | **300,000** |
| Total Transaction Value | **₹3.47 bn** (₹3,474,321,934) |
| Average Transaction Value | **₹11,581** (median ₹3,091) |
| Unique Users | **100,761** |
| Avg. Transactions per User | ~3 |
| Successful Transactions | 287,993 |
| **Success Rate** | **96.00%** |
| Failed Transactions | 12,007 (4.00%) |
| Value of Failed Transactions | ₹141.3 M |

---

## 💡 Key Insights

### 1. Loans dominate value, Money Transfer dominates volume
| Service | Transactions | Total Value | Share of Value | Avg. Ticket |
|---|---|---|---|---|
| Loans | 50,000 | ₹2.53 bn | **72.9%** | ₹50,650 |
| Insurance | 50,000 | ₹512.9 M | 14.8% | ₹10,258 |
| Money Transfer | 150,000 | ₹378.2 M | 10.9% | ₹2,521 |
| Recharge & Bills | 50,000 | ₹50.7 M | 1.5% | ₹1,014 |

Money Transfer accounts for **50% of all transactions** but only ~11% of value, while Loans are just 16.7% of transactions yet nearly **three-quarters of total value**.

### 2. Payment reliability is strong, but failures are costly
- Overall success rate is **96%**, and it is consistent across services (95.8%–96.2%).
- **Server errors** are the single biggest failure cause (4,053 cases, ₹47.7 M) — a technical issue, not user error.
- **Wrong PIN** (3,315) and **Insufficient balance** (3,304) are the next most common and are user-driven.
- **Wrong Info** and **Bank Denied** are rare (1,335 combined) but affect **₹67.4 M**, because they occur on high-value loan transactions.

### 3. Transaction activity is stable through the year
- Monthly volume stays within ~24,000–25,700 transactions.
- **July** has the highest transaction value (₹304.5 M); **February** has the lowest (₹278.9 M).
- **May** has the highest transaction count (25,659).
- Quarterly value is almost flat (Q1 ₹865.0 M, Q2 ₹865.7 M, Q3 ₹877.6 M, Q4 ₹865.7 M), with Q3 slightly ahead.

### 4. No weekend uplift
Weekend transactions are **28.4%** (≈85K) of the total vs. 71.6% on weekdays — almost exactly 2/7 of the week. Payments are spread evenly across days, so there is no clear "weekend shopping" effect.

### 5. Transaction size distribution
- **Low (< ₹1,000):** 54,711 transactions
- **Medium (₹1,000–₹5,000):** 158,814 transactions
- **High (> ₹5,000):** 86,475 transactions

The mean (₹11.6K) is well above the median (₹3.1K) — a right-skewed distribution driven by high-value loan transactions.

### 6. User behaviour
- Most users transact only 2–4 times in the year (maximum 15).
- **7,271 users** made more than 5 transactions — the natural target group for loyalty / retention programmes.
- Top users each account for roughly ₹0.34 M in total transaction value.

### 7. Age segments (from dashboard)
Gen X (~37.4%) and Millennials (~37.3%) together make up about three-quarters of the user base, followed by Gen Z (~20.7%); Boomers form the small remainder.

---

## 🧮 SQL Analysis

All queries are in [`Phonepe_sql.sql`](Phonepe_sql.sql). Topics covered:

| # | Business question |
|---|---|
| 1–4 | Total transactions, total amount, average amount, unique users |
| 5, 8, 14 | Payment status counts and value by status |
| 6, 7, 23 | Min / max amount, top 10 transactions, second-highest amount |
| 9–11 | Transactions & value per service, top service types |
| 12, 13 | Transactions above ₹5,000; users with more than 5 transactions |
| 15 | Most common failure reason |
| 16–19 | Monthly counts & amounts, peak month, daily counts |
| 20, 21 | Weekend transactions, quarterly amounts |
| 22 | Transaction categorisation with `CASE WHEN` (Low / Medium / High) |

SQL concepts used: aggregation, `GROUP BY` / `HAVING`, `ORDER BY` / `LIMIT` / `OFFSET`, `CASE WHEN`, date functions (`MONTH`, `QUARTER`, `DAYOFWEEK`, `DATE`).

---

## 📈 Power BI Dashboard

File: [`Phone_Pe_Dashboard.pbix`](Phone_Pe_Dashboard.pbix)

**Slicers:** Month, Payment Status

**Visuals**
- KPI cards — Total Transactions, Total Value, Unique Users, Successful Rate
- Area chart — Total transaction value by month
- Donut chart — Age segment contribution
- Column chart — Service-wise transaction value
- Bar chart — Top 5 users by transaction value
- Donut chart — Weekday vs weekend usage
- Insights panel — headline takeaway

---

## ⚠️ Data Quality Observations

- **Status/Reason mismatch for Loans:** For general services, failures have `Payment_Status = 'Failed'` with a reason (Wrong PIN, Insufficient amount, Server error). For **Loans**, the failure reason is stored in `Payment_Status` itself (`Server error`, `Insufficient amount`, `Wrong PIN`) and the `Reason` column holds different values (`Server error`, `Bank Denied`, `Wrong Info`). 
- Because of this, filtering only on `Payment_Status = 'Failed'` (as in SQL Q15) **excludes loan failures**. The Python analysis correctly uses `Payment_Status != 'Successful'`.
- The dataset is synthetic/sample-like (perfectly even service volumes and uniform activity across months), so insights should be treated as a demonstration of analysis technique rather than real PhonePe business performance.

---

## ✅ Recommendations

1. **Reduce server-side failures** — the top failure cause is technical; improving infrastructure/retry logic can recover ~₹47.7 M in affected value.
2. **Protect the loan journey** — loans generate ~73% of value; "Bank Denied" and "Wrong Info" failures there are few but expensive. Better form validation and pre-checks can help.
3. **Reduce user-error failures** — in-app balance warnings and PIN-reset prompts can address Wrong PIN and Insufficient balance failures (~6,600 cases).
4. **Grow Recharge & Bills** — only 1.5% of value; bundle offers or cashback could raise usage.
5. **Run weekend campaigns** — weekend activity is flat, so targeted offers could lift it.
6. **Retain power users** — the 7,271 users with 5+ transactions are a good group for rewards and cross-selling (loans/insurance).
7. **Target Gen X and Millennials** — they form ~75% of users; Gen Z is a growth opportunity.

---

## 📁 Repository Structure

```
├── README.md
├── Phonepe_Dataset.csv          # Raw dataset (300K rows)
├── PhonePe_Analysis.ipynb       # Python cleaning, EDA & MySQL loading
├── Phonepe_sql.sql              # 23 SQL business queries
├── Phone_Pe_Dashboard.pbix      # Power BI dashboard
└── images/
    └── dashboard.png            # Dashboard screenshot
```

---

## ▶️ How to Run

1. Clone the repository
   ```bash
   git clone https://github.com/<your-username>/<repo-name>.git
   ```
2. Install dependencies
   ```bash
   pip install pandas numpy matplotlib seaborn sqlalchemy pymysql
   ```
3. Open `PhonePe_Analysis.ipynb` and update the CSV path.
4. *(Optional)* Create a MySQL database named `Phone_pe`, set your own credentials in the notebook, and run the loading cells; then run `Phonepe_sql.sql`.
5. Open `Phone_Pe_Dashboard.pbix` in Power BI Desktop.

---

## 👤 Author

**Shubham**
🔗 LinkedIn: <add-your-link> · 💻 GitHub: <add-your-link>

⭐ If you found this project useful, please star the repository!
