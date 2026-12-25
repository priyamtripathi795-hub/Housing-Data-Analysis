# 🏠 Danish Housing Market Dashboard

A comprehensive **Power BI** report analyzing the Danish housing market — covering market overview, regional sales performance, house types, pricing trends, and key influencers.

---

## 📊 Dashboard Pages

### 1. House Market Overview
![House Market Overview](images/00-house-market-overview.jpg)

**Key Visuals:**
- **Median Sales Price Change by Sales Type** — Auction shows the strongest negative change
- **Unit Sold (Latest year)** → **77**
- **12 Month Sales** → **13bn**
- **Offer Price vs Purchase Price** (Scatter plot) — Strong positive correlation
- **Year on Year Sales Growth by Sales Type** — All sales types show negative growth (Auction: -0.29, Family Sale: -0.75)

### 2. Sales Performance
![Sales Performance](images/01-sales-performance-overview.jpg)

**Key Visuals:**
- **Sales by Region** (Funnel chart)
  - Zealand → **95bn**
  - Jutland → **81bn**
  - Fyn & islands → **15bn**
  - Bornholm → **1bn**
- **Key Influencers** on Purchase Price (Age is a major factor)
- **Offer to SQM Ratio by Sales Type**
  - Regular Sale → 14.9K
  - Other Sale → 13.7K
  - Family Sale → 11.9K
  - Auction → 11.1K
- **Average Price per SQM by Region** (Donut chart)
- **YTD Sales Table** (Daily breakdown)

### 3. House Type Analysis
![House Type Analysis](images/03-house-type-analysis.jpg)

**Key Visuals:**
- Average Offer Price vs Purchase Price by House Type
- Average Inflation / Interest / Yield by House Type
- Average SQM & SQM Price by House Type (Combo chart)

---

## 🧮 Measures Used

![Measures Table](images/04-measures-table.jpg)

| Measure                    | Description                                      |
|---------------------------|--------------------------------------------------|
| `Avg Price Sqm`           | Average price per square meter                   |
| `Totalytd Sales`          | Year-to-date total sales                         |
| `Offer to SQM Ratio`      | Offer price ÷ square meters                      |
| `Sales by Region`         | Aggregated sales value by region                 |
| `Median Sales price`      | Median of purchase prices                        |
| `Last 12 Month Sales`     | Rolling 12-month sales                           |
| `Unit sold in late...`    | Units sold in recent periods                     |
| `year on year sales`      | Year-over-year sales growth                     

**Main Columns:**
| Category          | Fields                                                                 |
|-------------------|------------------------------------------------------------------------|
| **Identifiers**   | `house_id`, `address`, `city`, `region`, `zip_code`                   |
| **Property Info** | `house_type`, `sales_type`, `no_rooms`, `sqm`, `Age`, `year_build`   |
| **Pricing**       | `Offer price`, `purchase_price`, `sqm_price`                          |
| **Time**          | `date`, `quarter`                                                     |
| **Macro**         | `dk_ann_infl_rate`, `nom_interest_rate`, `yield_on_mortgage`          |
| **Other**         | `%_change_between...`                                                 |

---

## 🧹 Data Cleaning (Power Query)

All data cleaning was done in **Power BI using Power Query**.

- Changed data types (Date, Decimal, Whole Number, Text)
- Removed blank / null rows
- Trimmed and cleaned text columns (`region`, `city`, `house_type`, `sales_type`)
- Filtered unwanted or incorrect values
- Created required measures using **DAX**

---

## 🛠️ Technologies

- Microsoft **Power BI Desktop**
- **Power Query** (data cleaning & transformation)
- **DAX** (measures)

## 📌 Key Insights

- **Zealand** dominates total sales volume (~95bn)
- All sales types show **negative Year-on-Year growth**
- **Auction** has the strongest negative median price change
- Strong positive correlation between **Offer Price** and **Purchase Price**
- **Age** is a significant influencer on purchase price
- **Apartments & Farms** have the highest average prices

---

## ✍️ Author

Priyam Tripathi \ Aspiring Data Analyst

Created as a Power BI portfolio project analyzing the Danish housing market.
