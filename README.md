# SupplyChain Insights

Delivery performance analysis on the DataCo Smart Supply Chain dataset, built with Python, SQL and an interactive Streamlit dashboard.

The project asks a simple business question: where and why do deliveries run late, and how much sales value is tied up in those late orders?

![Dashboard overview](reports/screenshots/dashboard1.png)

---

## Business Questions

- What percentage of order-item records are delivered late?
- Which shipping modes, regions and product categories have the highest late delivery rates?
- How does delivery performance change over time?
- How much sales value is associated with late deliveries?
- What should management investigate first?

## Dataset

**DataCo Smart Supply Chain for Big Data Analysis** ([Kaggle](https://www.kaggle.com/datasets/shashwatwork/dataco-smart-supply-chain-for-big-data-analysis))

| Attribute | Value |
|---|---:|
| Total records | 180,519 |
| Original columns | 53 |
| Unique orders | 65,752 |
| Unique customers | 20,652 |
| Period | January 2015 – January 2018 |

Each row is an order item, not an order, so one order can appear in several rows.

## Tech Stack

Python, Pandas, NumPy, Jupyter, SQLite, SQL, Plotly, Streamlit.

---

## What I Did

**1. Data understanding.** Explored structure, data types, missing values, duplicates, delivery status and shipping modes. Confirmed the data is at order-item level.

**2. Data cleaning.** Dropped unsuitable columns, converted dates, checked duplicates, and created a shipping delay feature from actual and scheduled shipping days. Investigated discrepancies between the supplied shipping-day values and durations derived from timestamps.

**3. Exploratory analysis.** Delivery status, shipping mode, region, product category, market, monthly trends, sales and profitability, and financial exposure from late records.

**4. SQL analysis.** Loaded the cleaned data into SQLite and wrote 15 analytical queries covering KPIs, late rates excluding canceled records, shipping mode, region and category performance, monthly trends, and financial exposure.

**5. Dashboard.** A Streamlit and Plotly app with filters for date range, market, shipping mode, region and category. It shows KPIs, delivery status, shipping mode and regional comparisons, category and sales breakdowns, monthly late delivery trends, and a filtered CSV export.

**6. Business report.** Findings, recommendations and limitations are written up in [`reports/business_insights.md`](reports/business_insights.md).

---

## Key Findings

| Metric | Result |
|---|---:|
| Total order-item records | 180,519 |
| Late delivery records | 98,977 |
| Non-canceled records | 172,765 |
| **Late delivery rate** | **57.29%** |
| Canceled records | 7,754 |
| Cancellation rate | 4.30% |
| Total sales | $36,784,735.01 |

The late delivery rate uses non-canceled records as the denominator.

**By shipping mode**

| Shipping Mode | Late Delivery Rate |
|---|---:|
| First Class | 100.00% |
| Second Class | 79.83% |
| Same Day | 47.93% |
| Standard Class | 39.77% |

**By region**

- Central Africa has the highest late delivery rate at 60.15%.
- Central America has the highest late delivery count, at 15,518 records.
- Canada's late delivery rate is 51.60%.

**By product category** (highest late rates)

- Golf Bags & Carts: 68.85%
- Lacrosse: 62.61%
- Pet Supplies: 61.44%
- Cameras: 61.21%

Small sample sizes affect some category rankings, so read them alongside record counts.

**Financial exposure**

| Metric | Amount |
|---|---:|
| Sales associated with late records | $20,126,395.27 |
| Order-item value associated with late records | $18,082,555.30 |

These are sales tied to late deliveries, not confirmed financial losses.

## Recommendations

1. **Review First Class and Second Class commitments.** Compare scheduled and actual shipping durations.
2. **Look at regions by both rate and volume.** Central Africa for rate, Central America for volume.
3. **Prioritize categories** using late rate together with record count and sales value.
4. **Track delivery performance regularly:** late rate, shipping delay and cancellation rate.
5. **Measure the real financial impact** by combining delivery records with refunds, compensation, logistics costs and customer retention data.

---

## Dashboard

![Shipping mode analysis](reports/screenshots/dashboard2.png)

![Regional delivery analysis](reports/screenshots/dashboard3.png)

---

## Project Structure

```text
supply-chain-analytics/
├── data/                  # not in the repo (see setup below)
│   ├── raw/
│   └── processed/
├── notebooks/
│   ├── 01_data_understanding.ipynb
│   ├── 02_data_cleaning.ipynb
│   ├── 03_exploratory_analysis.ipynb
│   └── 04_sql_analysis.ipynb
├── sql/
│   ├── schema.sql
│   └── analysis_queries.sql
├── dashboard/
│   └── app.py
├── reports/
│   ├── business_insights.md
│   ├── phase4_sql_findings.md
│   ├── eda/                      # aggregated EDA outputs (CSV)
│   ├── phase4_sql_results/       # results of the 15 SQL queries (CSV)
│   └── screenshots/
├── requirements.txt
└── README.md
```

## Running It Locally

The raw data and generated files are too large for GitHub, so they are not in the repo. You rebuild them from the notebooks.

```bash
git clone https://github.com/deIorean/supply-chain-analytics.git
cd supply-chain-analytics

python -m venv .venv
.venv\Scripts\activate          # Windows
source .venv/bin/activate       # Mac/Linux

pip install -r requirements.txt
```

1. Download the dataset from [Kaggle](https://www.kaggle.com/datasets/shashwatwork/dataco-smart-supply-chain-for-big-data-analysis) and place the CSV in `data/raw/` as `DataCoSupplyChainDataset.csv`.
2. Run the notebooks in order, 01 to 04. They produce the cleaned dataset in `data/processed/` and the SQLite database the dashboard reads (`data/processed/supply_chain.db`, table `supply_chain`).
3. Start the dashboard:

```bash
streamlit run dashboard/app.py
```

It opens at `http://localhost:8501`.

---

## Limitations

- Historical data only, January 2015 to January 2018.
- Rows are order items, not unique orders.
- Some fields have missing values.
- The dataset doesn't say why a delivery was late, so causes can't be identified from it.
- The patterns found are associations, not proof of causation.
- Sales tied to late records are not actual losses.
- Small sample sizes weaken some region and category comparisons.

## Future Work

- Deploy the dashboard.
- Add carrier and warehouse-level data.
- Add refund and customer satisfaction data.
- Build a delivery delay prediction model.

---

## Author

**Keshav** · [github.com/deIorean](https://github.com/deIorean)
