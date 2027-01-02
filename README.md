# Customer Shopping Behavior Analysis

End-to-end retail analytics project analyzing **3,900 customer transactions** to uncover revenue drivers, customer segments, discount leakage, and subscription behavior—built with **Python**, **PostgreSQL**, and **Power BI**.

![Python](https://img.shields.io/badge/Python-3.13-3776AB?style=flat-square&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-EDA_%26_Cleaning-150458?style=flat-square&logo=pandas&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-10_Business_Queries-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-ETL_Load-D71F00?style=flat-square)
![Power BI](https://img.shields.io/badge/Power_BI-Interactive_Dashboard-F2C811?style=flat-square&logo=powerbi&logoColor=black)
![Interactive Web App](https://img.shields.io/badge/Live_Demo-GitHub_Pages-0F172A?style=flat-square&logo=githubpages&logoColor=white)

**[Live Interactive Dashboard](https://tanush-space.github.io/customer-shopping-behavior/)** · **[15-Page Case Study (PDF)](./Customer_Shopping_Behavior_Case_Study.pdf)** · **[SQL Queries](./customer_behavior_sql_queries.sql)** · **[Power BI (`.pbix`)](./customer_behavior_dashboard.pbix)**

---

## Business Problem

> *"How can the company leverage consumer shopping data to identify trends, improve customer engagement, and optimize marketing and product strategies?"*  
> — [`Business Problem  Document.pdf`](./Business%20Problem%20%20Document.pdf)

---

## Key Metrics at a Glance

| Metric | Value | Context |
| :--- | ---: | :--- |
| **Transactions Analyzed** | `3,900` | 100% unique customers · 0 duplicates · 50 US states |
| **Total Gross Revenue** | `$233,081` | Across 4 categories & 25 product SKUs |
| **Average Order Value (AOV)** | `$59.76` | Range `$20–$100` (median `$60.00`) |
| **Average Review Rating** | `3.75 / 5.0` | 37 missing values imputed by category median |
| **Active Subscribers** | `1,053` (`27.0%`) | 2,847 non-subscribers (`73.0%`) |
| **Discounted Orders** | `1,677` (`43.0%`) | `839` (`50%`) still spent ≥ `$59.76` average |

---

## Interactive Dashboards

### 1. Live Web App — [Customer Shopping Behavior — Interactive Analytics](https://tanush-space.github.io/customer-shopping-behavior/) *(Source: [`index.html`](./index.html))*
Self-contained interactive dashboard embedding all **3,900 transactions**, live on GitHub Pages so recruiters can explore directly in a browser without installing Power BI Desktop:
- **Cross-filtering & Story Presets:** Instant 1-click views (`All Data`, `Power BI Slice (73)`, `High-Spend Discounters (839)`, `Female Opportunity Gap (1,248)`, `Repeat Unsubscribed (2,518)`), clickable bars & Season × Category heatmap.
- **SQL & Insights Explorer:** All 10 verbatim PostgreSQL queries with **Copy SQL** and live filtered vs. full-dataset result toggles.
- **Statistical Testing & Margin Simulator:** 7 exact Welch's *t*-test / Chi-square hypothesis tests, interactive Discount & Subscription Margin Simulator (with explicit COGS/discount-depth assumptions), and K-Means++ behavioral clustering (`K = 4`, Silhouette `0.253`).
- **Transaction Explorer:** Searchable, sortable table with **Export Filtered CSV** and embedded Power BI comparison view.

### 2. Power BI Desktop — [`customer_behavior_dashboard.pbix`](./customer_behavior_dashboard.pbix)

![Customer Behavior Dashboard — Power BI](./assets/dashboard.png)

*Interactive cross-filtered view shown above (`Subscription Status = Yes`, `Gender = Male`, `Category = Clothing`, `Shipping Type = 2-Day Shipping`): **73 customers**, **$55.32 avg spend**, **$4,038 revenue**, **3.72 avg rating**. Note: Selecting `Subscription Status = Yes` automatically collapses the Gender slicer to `Male` because 0 female shoppers hold subscriptions in the dataset.*

---

## Executive Insights

- **Male volume dominates revenue, but Female AOV is higher:** Male shoppers drive **67.7%** of revenue (`$157,890`, 2,652 orders, `$59.54` AOV) vs. Female at **32.3%** (`$75,191`, 1,248 orders, **`$60.25` AOV**).
- **Untapped subscription & promo gap:** **100% of subscribers (1,053/1,053)** and **100% of discount users (1,677/1,677)** are Male—zero female customers received discounts or subscribed.
- **Margin-leakage signal:** **839 customers** (50.0% of all discount users) used a discount yet still spent above the store average (avg **`$79.79`**, `$66,942` combined). Blanket discounting compresses margins on high-intent buyers.
- **Mature loyalty base, thin top-of-funnel:** **79.9%** (`3,116`) are Loyal (`>10` past orders), **18.0%** (`701`) Returning (`2–10`, highest AOV at **`$60.93`**), and only **2.1%** (`83`) New (`1` order). Repeat buyers (`>5` orders) subscribe at **27.6%** vs. **22.4%** for newer buyers.
- **Category & seasonal concentration:** **Clothing (`$104,264`) + Accessories (`$74,200`) = 76.6%** of revenue. **Fall** peaks in revenue (`$60,018`) and AOV (`$61.56`); **Footwear** leads rating (`3.79`) and AOV (`$60.26`).
- **Statistical validation (α = 0.05):** Of 7 hypothesis tests, only **2 are statistically significant** — repeat-buyer subscription lift (`27.6%` vs. `22.4%`, `p = 0.0240`) and Gender × Subscription dependence (`p < 0.0001`, Cramér's `V = 0.417`). Basket-size gaps like Express vs. Standard (`+$2.02`, `p = 0.1311`) and Subscribers vs. Non-Subscribers (`−$0.38`, `p = 0.6603`) are **not significant** and should be A/B tested before major spend.
- **Behavioral segmentation (K-Means++, `K = 4`):** Surfaces 4 operational personas — *Steady Everyday Buyers* (`1,214`, `$73.3K`), *High-Spend Engaged* (`1,043`, `$62.78` AOV, `4.38★`), *At-Risk / Lower-Rated* (`1,071`, `3.06★`, `$55.90` AOV), and *Annual Occasional* (`572`, `365d` cadence).

---

## Project Workflow

```text
customer_shopping_behavior.csv (3,900 × 18)
        │
        ▼
  Python / Pandas (main.ipynb)
  • EDA: info(), describe(include='all'), null & duplicate checks
  • Imputed 37 missing Review Ratings using category-specific medians
  • Standardized columns to snake_case; dropped redundant promo_code_used (100% identical to discount_applied)
  • Engineered age_group (quartile binning via pd.qcut) & purchase_frequency_days
  • Loaded cleaned table (19 cols) into PostgreSQL via SQLAlchemy + psycopg2
        │
        ▼
  PostgreSQL (customer_behavior_sql_queries.sql)
  • Answered 10 structured business questions using CTEs, aggregations & window functions
        │
        ▼
  Power BI (customer_behavior_dashboard.pbix)
  • Built interactive KPI cards, 4 slicers, and 5 cross-filtered visuals
        │
        ▼
  Executive Case Study & Interactive Web App
  • Customer_Shopping_Behavior_Case_Study.pdf — 15-page report & 90-day roadmap
  • index.html — offline cross-filtered dashboard, hypothesis tests, K-Means & margin simulator
```

---

## SQL Business Questions Summary (Q1–Q10)

| # | Business Question | Key Result |
| :---: | :--- | :--- |
| **Q1** | Revenue by Gender | Male `$157,890` (67.7%) vs. Female `$75,191` (32.3%) |
| **Q2** | High-Spending Discount Users | `839` customers spent ≥ `$60` using a discount (avg `$79.79`) |
| **Q3** | Top 5 Products by Avg Rating | Gloves `3.86`, Sandals `3.84`, Boots `3.82`, Hat `3.80`, Skirt `3.78` |
| **Q4** | Standard vs. Express Shipping AOV | Express `$60.48` vs. Standard `$58.46` (`+$2.02` / `+3.5%`) |
| **Q5** | Subscribers vs. Non-Subscribers | Yes: `1,053` (`$59.49` avg, `$62.6K`) · No: `2,847` (`$59.87` avg, `$170.4K`) |
| **Q6** | Top 5 Discount-Dependent Products | Hat `50.0%`, Sneakers `49.7%`, Coat `49.1%`, Sweater `48.2%`, Pants `47.4%` |
| **Q7** | Customer Segmentation (`CTE` + `CASE`) | Loyal `3,116` (`79.9%`) · Returning `701` (`18.0%`) · New `83` (`2.1%`) |
| **Q8** | Top 3 Products / Category (`ROW_NUMBER`) | Jewelry / Blouse / Pants tied at `171` · Sandals `160` · Jacket `163` (11 rows*) |
| **Q9** | Repeat Buyers (`>5` orders) & Sub. Rate | `958` subscribed (`27.6%`) vs. `2,518` unsubscribed repeat buyers |
| **Q10** | Revenue by Age Group | Young Adult `$62,143` · Middle-aged `$59,197` · Adult `$55,978` · Senior `$55,763` |

*\*Outerwear contains only 2 distinct SKUs (`Jacket`, `Coat`), so `item_rank <= 3` returns 11 rows.*

---

## Business Recommendations

1. **Grow & diversify subscriptions:** Target the `2,518` unsubscribed repeat buyers and launch female-inclusive membership perks (free 2-Day shipping, early drops) rather than relying solely on discounts.
2. **Tighten discount guardrails:** Replace open promo codes with minimum-spend thresholds (`$75+`) to protect margins on the `839` high spenders and discount-heavy SKUs (`Hat`, `Sneakers`, `Coat`).
3. **Formalize 3-tier loyalty:** Reward `New` (`83`) toward order #2, incentivize `Returning` (`701`, highest AOV `$60.93`) toward Loyal status, and shift `Loyal` (`3,116`) to non-margin-eroding VIP perks.
4. **Optimize merchandising & QA:** Spotlight top-rated (`Gloves`, `Sandals`, `Boots`) and best-selling anchors while auditing quality/sizing for lower-rated high-volume basics (`Shirt` `3.62`, `Jeans` `3.65`, `Blouse` `3.68`).
5. **Focus marketing & fulfillment:** Prioritize Young Adults (`$62.1K`) and Middle-aged (`$59.2K`), test Express/2-Day shipping upgrades (`$60.48–$60.73` AOV), and lean into Fall peak demand (`$60.0K`, `$61.56` AOV).

---

## Repository Structure

```text
customer_shopping_behavior/
├── assets/
│   └── dashboard.png                         # Power BI dashboard screenshot
├── Business Problem  Document.pdf            # Project brief & deliverables
├── Customer_Shopping_Behavior_Case_Study.pdf # Full 15-page analytical case study
├── customer_behavior_dashboard.pbix          # Interactive Power BI report
├── customer_behavior_sql_queries.sql         # All 10 PostgreSQL business queries
├── customer_shopping_behavior.csv            # Raw dataset (3,900 rows × 18 cols)
├── index.html                                # Standalone interactive web dashboard
├── main.ipynb                                # Python EDA, cleaning & Postgres ETL
├── README.md                                 # Project documentation
└── .gitignore
```

---

## How to Run Locally

```bash
# 1. Clone repository
git clone https://github.com/tanush-space/customer-shopping-behavior.git
cd customer-shopping-behavior

# 2. Set up Python environment
python -m venv .venv
.venv\Scripts\activate      # Windows (macOS/Linux: source .venv/bin/activate)
pip install pandas numpy sqlalchemy psycopg2-binary jupyter

# 3. Create PostgreSQL database
# Create a database named `customer_behavior` in pgAdmin / psql

# 4. Run ETL notebook
# Update DB credentials (recommended: load from environment variables) in main.ipynb and run all cells

# 5. Run SQL analysis & explore dashboards
# Execute customer_behavior_sql_queries.sql in pgAdmin
# Open customer_behavior_dashboard.pbix in Power BI Desktop
# Or double-click index.html in any browser (no server or install required)
```

---

## Data & Technical Notes

- **Known notebook/SQL refinements documented in the case study (Appendix, Page 15):** Three casing/spelling keys in `frequency_mapping` (`Fornightly`, `Bi-weekly`, `Every 3 months`) leave `purchase_frequency_days` unmapped for 1,673 rows (unused in Q1–Q10); Q6 benefits from `100.0 *` float division in PostgreSQL; DB credentials should be stored via environment variables rather than inline strings.
- **Dataset limitation:** Cross-sectional snapshot with no timestamps, COGS, or discount depth—and Female = `0%` discount/subscription alongside near-uniform category/frequency splits suggest possible synthetic-data characteristics.

---

**Live Dashboard:** [tanush-space.github.io/customer-shopping-behavior](https://tanush-space.github.io/customer-shopping-behavior/) · **Full Report:** [`Customer_Shopping_Behavior_Case_Study.pdf`](./Customer_Shopping_Behavior_Case_Study.pdf) · **Author:** [`tanush-space`](https://github.com/tanush-space)
