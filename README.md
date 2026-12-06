# 🛍️ Myntra Business Analytics Dashboard | Power BI

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black) ![Power Query](https://img.shields.io/badge/Power%20Query-217346?style=for-the-badge) ![DAX](https://img.shields.io/badge/DAX-ED3979?style=for-the-badge) ![CSV](https://img.shields.io/badge/Dataset-CSV-FF9655?style=for-the-badge)

## 📌 Project Overview

An interactive, two-page Power BI dashboard designed to explore Myntra-themed e-commerce sales, product performance, inventory, customer ratings and order fulfillment. The project transforms six CSV datasets into a structured analytical model with reusable DAX measures, interactive filters and a custom dark luxury interface inspired by Myntra's visual identity.

> Independent portfolio project for educational purposes; not an official Myntra report.

## 🎯 Business Objectives

- Monitor revenue, order volume, merchandise value and average order value.
- Identify leading brands, categories and cities by revenue.
- Explore monthly sales trends, seasonal performance and payment preferences.
- Analyze product stock, ratings, returns and delivery performance.
- Enable interactive exploration through slicers and page navigation.

## 📊 Dashboard at a Glance

| Metric | Observed dashboard value |
|---|---:|
| Order records | 180,000 |
| Total revenue | ₹1.19 billion (approx.) |
| Total GMV | ₹1.44 billion (approx.) |
| Total quantity | 450K (approx.) |
| Average order value | ₹6.61K (approx.) |
| Catalog products (distinct SKUs) | 2,500 |
| Brands | 10 |
| Total stock | 1,745,414 |
| Average rating | 4.1 |

*Values reflect the dashboard during development with filters cleared. Rounded values are approximate; detailed reconciliation against the original source files was not completed.*

## 🖥️ Dashboard Preview

### Page 1 — Sales & Business Overview

<!-- Upload your screenshot to Screenshots/ or replace the path below with its GitHub image URL. -->
![Sales & Business Overview](Screenshots/Sales_Business_Overview.png)

**KPIs:** Total Revenue, Total Orders, Total Quantity, Total GMV and Average Order Value.

**Visuals:**
- Monthly Revenue Trend
- Top 10 Categories by Revenue
- Top 5 Cities by Revenue
- Seasonal Revenue Analysis
- Payment Mode Distribution

### Page 2 — Product & Performance Analytics

<!-- Upload your screenshot to Screenshots/ or replace the path below with its GitHub image URL. -->
![Product & Performance Analytics](Screenshots/Product_Performance_Analytics.png)

**KPIs:** Total Products, Total Brands, Total Stock, Average Rating, Return Rate and Delivery Success Rate.

**Visuals:**
- Top 5 Brands by Revenue
- Top 5 Categories by Stock
- Order Status Distribution
- Average Delivery Days Trend
- Product Performance Details with conditional formatting

## 🎬 Project Demo Video

<!-- Replace the URL below with your YouTube, Google Drive or other public video link. -->
[▶️ Watch the Dashboard Walkthrough](YOUR_VIDEO_LINK_HERE)

## 🗂️ Dataset Overview

| Source | Purpose |
|---|---|
| Orders Master | Order transactions, revenue, quantity, payment and fulfillment |
| Product Catalog | SKU, brand, category, pricing and size-wise stock |
| Web Catalog | Product ratings and review counts |
| Festive Orders | Festive season order membership |
| Summer Orders | Summer season order membership |
| Winter Orders | Winter season order membership |

## ⚙️ Data Preparation — Power Query

- Standardized date formats and assigned appropriate data types.
- Cleaned and trimmed text fields.
- Calculated delivery duration for delivered orders.
- Calculated total stock across available product sizes.
- Merged web catalog ratings and review counts into the product catalog using SKU.
- Consolidated seasonal order membership and merged it into the orders table using Order ID.
- Created seasonal membership flags for flexible analysis.
- Disabled loading of intermediate staging queries to keep the analytical model focused.

## 🔗 Data Modeling

The model uses a transaction table and supporting dimensions with one-to-many, single-direction relationships.

```mermaid
flowchart LR
    P[Product_Catalog] -->|SKU 1 to many| O[Orders_Master]
    D[Date_Table] -->|Order Date 1 to many| O
    S[Season_Table] -.->|Disconnected selector via DAX| M[Myntra_Measures]
```

A dedicated date table supports chronological reporting. A separate measures table organizes reusable DAX calculations.

## 🧮 Key DAX Measures

```dax
Total Revenue = SUM(Orders_Master[Net_Revenue])

Total Orders = DISTINCTCOUNT(Orders_Master[Order_ID])

Total Quantity = SUM(Orders_Master[Quantity])

Total GMV = SUM(Orders_Master[Gross_Merchandise_Value])

Average Order Value = DIVIDE([Total Revenue], [Total Orders], 0)

Total Products = DISTINCTCOUNT(Product_Catalog[SKU])

Total Stock = SUM(Product_Catalog[Total_Stock])

Delivered Orders =
CALCULATE([Total Orders], Orders_Master[Order_Status] = "Delivered")

Delivery Success Rate = DIVIDE([Delivered Orders], [Total Orders], 0)

Return Rate = DIVIDE([Returned Orders], [Total Orders], 0)

Average Delivery Days = AVERAGE(Orders_Master[Delivery_Days])

Festive Revenue =
CALCULATE([Total Revenue], Orders_Master[Is_Festive] = 1)
```

Additional measures support brand counts, ratings, reviews, cancellation metrics and seasonal revenue.

## 💡 Key Business Insights

Based on the observed unfiltered dashboard during development:

- **Brand performance:** Nike led the revenue ranking at approximately ₹133.16M, followed by Puma and HRX.
- **Inventory:** Kids Wear led the stock ranking at approximately 232K units, followed by School Shoes at 211K.
- **Category performance:** Kids Wear was also a leading revenue category.
- **Payment preferences:** The five payment modes each accounted for approximately one-fifth of orders.
- **Fulfillment:** Monthly average delivery duration generally hovered around 5–6 days in the displayed trend.

These are descriptive observations from the project dataset, not verified claims about Myntra's actual business.

## 🎨 Dashboard Design & Interactivity

- Custom dark luxury theme with Myntra-inspired pink and orange accents.
- 11 KPI cards with custom icons and 10 analytical visuals across two pages.
- Date, Category, Brand and City slicers on both pages.
- Bidirectional page navigation buttons, tooltips, Top N filters and conditional formatting.

| Theme element | Hex code |
|---|---|
| Canvas background | `#171620` |
| Visual background | `#252331` |
| Primary accent | `#ED3979` |
| Secondary accent | `#FF9655` |
| Text | `#FFFFFF` |
| Secondary text | `#B4B1BF` |

## 🛠️ Tools & Technologies

| Tool | Usage |
|---|---|
| Microsoft Power BI Desktop | Dashboard development and visualization |
| Power Query | ETL, cleaning and dataset integration |
| DAX | Measures and analytical calculations |
| CSV | Source datasets |
| GitHub | Project documentation and portfolio hosting |

## 📁 Repository Structure

```text
Myntra-Business-Analytics-Dashboard/
├── Dataset/                       # Six source CSV files
├── Dashboard/
│   └── Myntra_Business_Analytics.pbix
├── Screenshots/
│   ├── Sales_Business_Overview.png
│   └── Product_Performance_Analytics.png
└── README.md
```

## 🚀 How to Use

1. Clone or download this repository.
2. Open `Dashboard/Myntra_Business_Analytics.pbix` in Power BI Desktop.
3. If refreshing the report, update CSV source paths in Power Query to match your local Dataset folder.
4. Use the slicers to explore the dashboard.
5. Use **Ctrl + Click** on navigation buttons in Power BI Desktop. Published reports in reading mode support single-click navigation.

## 📝 Analytical Notes

- Seasonal memberships may overlap; seasonal revenue values should not be added together to calculate overall revenue.
- Date and City slicers filter transaction measures but do not directly filter catalog-only stock, product counts or ratings under the current relationship design.
- Detailed source reconciliation was deferred; reported values should be independently validated before operational use.
- Only publish datasets that you have permission to redistribute.

## 👨‍💻 Author

**Swayam Vekariya** — Data Analytics Portfolio Project

[GitHub Profile](https://github.com/vvekariyaswayam23)

---

⭐ If you find this project useful, consider starring the repository.
