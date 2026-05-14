# Snack Section Demand Analysis & Purchase Forecasting

**Python · Pandas · Matplotlib · Jupyter · CSV Data Processing · Real Operational Data**

---

## Overview

This project consolidates and analyzes 5 weeks of physical weekly supply records from snack section operations. The analysis transforms raw transactional data into actionable insights for inventory optimization, demand forecasting, and profitability analysis.

**Project Period:** March 09 – April 06 2026  
**Data Points:** 145+ transactions across 20+ SKUs  
**Duration:** 5 weeks of consolidated weekly records

---

## Project Background

The dataset originates from weekly supply deliveries to a retail snack section. Each week's inventory records were manually documented and captured as CSV files. This project consolidates those 5 weekly records into a unified dataset and applies quantitative analysis techniques to extract business intelligence.

**Key Challenge:** Transform unstructured weekly snapshots into a structured, queryable dataset for operational decision-making.

---

## Analysis Components

### 1. **Data Integration & Cleaning**
- Consolidated 5 separate CSV files (weekly supply records) into a single dataframe
- Standardized date formats and product naming conventions
- Validated data integrity across 145+ transactions

### 2. **Price Tracker**
Monitors cost variations across all products over time:
- Calculates week-to-week price changes by product
- Identifies supplier pricing patterns
- Enables cost-aware procurement decisions

**Output:** `price_tracker.csv`

### 3. **Pareto Analysis (80/20 Rule)**
Determines which SKUs account for disproportionate sales volume:
- Ranks products by revenue contribution (Subtotal)
- Calculates cumulative percentage distribution
- Identifies the "vital few" products driving 80% of revenue

**Output:** `pareto_analysis.csv`

### 4. **Temporal Trend Analysis**
Analyzes expenditure patterns across the 5-week cycle:
- Aggregates weekly spending totals
- Visualizes cash flow trends (line chart)
- Displays purchase volume distribution (bar chart)

**Outputs:** 
- `temporary_trends.csv`
- `images/Weekly_Cash_Flow_Trends.png`
- `images/Weekly_Purchase_Volume.png`

### 5. **Inventory Optimization**
Calculates optimal restock cycles and order quantities:
- Computes average days between purchases for each product
- Identifies min/max order quantities based on historical patterns
- Enables just-in-time inventory scheduling

**Output:** `inventory_optimization.csv`

### 6. **Purchase Prediction Model**
Generates automated shopping list for next 7–10 days:
- Applies historical restock cycles to current date
- Projects when each product will need reordering
- Recommends min/max order quantities

**Output:** `df_final_list.csv`

### 7. **Profitability Analysis**
Models estimated revenue and margins across three product categories:

| Product Category | Unit Price | Margin Profile |
|------------------|-----------|-----------------|
| Non-spicy/Cheese | $7–$18 | Standard |
| Spicy | $8–$20 | Competitive |
| Flaming Series | $9–$90 | Premium |

- **Cost Input:** Historical purchase prices per unit
- **Revenue Model:** Standardized portion sizes (100g, 250g, 500g, 1kg)
- **Output:** Product profitability rankings and margin percentages

### 8. **Inflation Projection**
Estimates impact of 5% inflation on weekly budgets:
- Current maximum weekly spend: Calculated from historical data
- Projected spend (5% inflation): Shows required budget increase
- Enables cash flow forecasting for upcoming months

---

## Directory Structure

```
snack-analysis/
├── snack_anaylisis.ipynb              # Main analysis notebook (with final summary)
├── README.md                          # This file
│
├── data/                              # Input data (5 weeks of records)
│   ├── purchases_2026_03_09.csv
│   ├── purchases_2026_03_16.csv
│   ├── purchases_2026_03_23.csv
│   ├── purchases_2026_03_30.csv
│   └── purchases_2026_04_06.csv
│
├── data_frames_2026_04_09/            # Analysis outputs
│   ├── df_final_list.csv
│   ├── inventory_optimization.csv
│   ├── price_tracker.csv
│   ├── pareto_analysis.csv
│   ├── temporary_trends.csv
│   └── images/
│       ├── Weekly_Cash_Flow_Trends.png
│       └── Weekly_Purchase_Volume.png
│
└── snapshots/                         # Transaction ledger snapshot
    └── snapshot_2026_04_09.csv
```

---

## Key Insights

### **Revenue Concentration (Pareto)**
- 80% of revenue concentrated in top products
- Enables strategic inventory focus on high-impact SKUs

### **Demand Patterns**
- Consistent weekly purchasing cycles
- Identifiable peak and baseline spending periods
- Predictable restocking intervals (7–14 days average)

### **Price Volatility**
- Week-to-week price variations tracked by product
- Supplier pricing patterns documented for negotiation
- 5% inflation projection models budget impact

### **Optimal Inventory Levels**
- Min/max order quantities calculated per product
- Restock cycles identified to minimize stockouts
- Automated purchasing schedule eliminates manual forecasting

### **Profitability by Category**
- Spicy products show competitive margins
- Premium products (Flaming series) offer highest unit margins
- Cost-per-unit variations by supplier tracked for efficiency

---

## Usage Instructions

### Prerequisites
```bash
pip install pandas matplotlib jupyter
```

### Running the Analysis
1. Open `snack_anaylisis.ipynb` in Jupyter Notebook
2. Execute all cells to regenerate analysis outputs
3. Outputs will be saved to `data_frames_2026_04_09/`

### Interpreting Results

- **df_final_list.csv:** Use as your weekly shopping list (sorted by date)
- **pareto_analysis.csv:** Review to identify focus products for inventory management
- **price_tracker.csv:** Monitor for cost increases; use for supplier negotiations
- **inventory_optimization.csv:** Reference for optimal restock intervals
- **temporary_trends.csv:** Analyze with visualizations to understand cash flow patterns

---

## Technical Stack

| Component | Tool |
|-----------|------|
| Data Processing | Python 3.x, Pandas |
| Visualization | Matplotlib |
| Environment | Jupyter Notebook |
| Data Format | CSV (UTF-8-BOM encoded) |
| Analysis Methods | Pareto (80/20), Time Series, Predictive Modeling |

---

## Key Deliverables

**Consolidated Dataset:** 5 weeks unified into single structured dataframe  
**Pareto Analysis:** Revenue concentration by SKU identified  
**Price Tracking:** Historical pricing variations documented  
**Trend Visualization:** Weekly cash flow and purchase volume charts  
**Inventory Optimization:** Restock cycles and order quantities calculated  
**Purchase Forecasting:** 7–10 day automated shopping list generated  
**Profitability Model:** Revenue and margin projections by product  
**Executive Report:** Strategic recommendations and limitations documented  

---

## Strategic Value

This analysis provides:

1. **Operational Efficiency:** Automated purchase scheduling reduces manual forecasting time
2. **Cost Optimization:** Price tracking and supplier analysis enable better negotiation
3. **Inventory Control:** Pareto analysis and restock cycles minimize carrying costs
4. **Cash Flow Planning:** Weekly trend analysis and inflation projections enable budgeting
5. **Data-Driven Decision Making:** Quantified insights replace intuition-based ordering

---

## Recommendations for Implementation

### Immediate (1–2 weeks)
- Implement the suggested shopping list (7–10 day forecast)
- Use price tracker data in supplier negotiations
- Monitor top 10 products to prevent stockouts

### Short-term (1–2 months)
- Integrate profitability model into vendor scorecard
- Extend price tracking to include actual margin calculations
- Validate inflation projections against market conditions

### Long-term (3+ months)
- Expand historical data to 24+ weeks for seasonal analysis
- Implement automated data ingestion pipeline
- Develop real-time dashboard for inventory monitoring
- Integrate actual sales data for true profit optimization

---

## Limitations & Future Enhancements

**Current Limitations:**
- 5-week analysis window (insufficient for seasonal pattern detection)
- Profitability estimates based on standardized portions
- No integration of actual sales volumes or prices

**Proposed Enhancements:**
1. Extend data collection to 24+ weeks for seasonality
2. Integrate point-of-sale (POS) data for actual margins
3. Add qualitative factors: supplier reliability, product shelf-life, customer feedback
4. Implement real-time updating pipeline for continuous forecasting

---

## Project Impact

By digitizing and analyzing 5 weeks of physical supply records, this project demonstrates:

- **Data consolidation capability** across multiple sources
- **Quantitative analysis skills** (Pareto, time series, predictive modeling)
- **Operational problem-solving** applied to real inventory challenges
- **Business intelligence translation** from raw data to actionable recommendations

The analysis transforms reactive inventory management into proactive, data-driven decision-making.
