# 📊 TechFlow B2B Sales Analysis 


## 🎯 Project Overview

A comprehensive business intelligence analysis of a B2B technology distributor in Saudi Arabia, uncovering **250M SAR in revenue leakage** and developing data-driven strategies to recover 50% of lost revenue.

This project demonstrates end-to-end business analytics capabilities—from data modeling to strategic recommendations—simulating real-world stakeholder requirements for an annual business performance review.

---

## 💼 Business Context

**Company:** TechFlow (Simulated)  
**Industry:** B2B Technology Equipment Distribution  
**Market:** Saudi Arabia  
**Analysis Period:** 2022-2024 (3 years)  
**Dataset Size:** 40,000+ orders | 3,000+ customers

### Stakeholder Request
*"We've experienced significant growth over the past 3 years, but we need comprehensive insights to maximize our potential and identify improvement areas."*

---

## 🔍 Key Business Questions

**Strategic Performance:**
- How has TechFlow performed across different Saudi regions?
- Which product categories drive highest revenue?
- What's our customer portfolio composition and value?

**Operational Efficiency:**
- Where are we losing revenue?
- How effective are our discount strategies?
- What customer behavior patterns can guide growth strategy?

---

## 📈 Key Findings

### 🚨 Critical Issues Identified

| **Issue** | **Impact** | **Insight** |
|-----------|-----------|-------------|
| **Revenue Leakage** | 250M SAR lost (5.24% cancellation rate) | Western Region accounts for 764/2078 cancelled orders despite being top revenue generator |
| **Discount Inefficiency** | Margin erosion without ROI | Large/Enterprise customers (40-50% discount) generate only 10-25% more orders than Small/Medium (5% discount) |
| **Seasonal Cash Flow Risk** | Q2 revenue drops 30-40% | Predictable Ramadan/Eid slowdown not factored into operations planning |
| **Customer Concentration** | 59% small enterprises | Only 163 Enterprise customers create untapped growth opportunity |

### 💡 Strategic Insights

**Territorial Performance:**
- **Western Region:** 37.62% revenue dominance but highest operational inefficiency
- **Riyadh Underperformance:** Only 33.2% revenue despite being business capital

**Customer Portfolio:**
- 79.3% active retention rate (strong foundation)
- 10.83% at-risk customers (325 accounts requiring immediate intervention)
- High-value customers show strong correlation between lifetime value and order frequency

**Product Analysis:**
- Computers & Laptops: 50.44% revenue (concentration risk)
- Networking Equipment: 26.43% (diversification opportunity)

**Seasonality Pattern:**
- Consistent Q2 dip aligned with Ramadan business cycles (cultural/religious impact on B2B procurement)

---

## 🎯 Strategic Recommendations

### Immediate Actions (0-3 months)
- Root cause analysis of Western Region's 764 cancellations
- Retention program for 325 at-risk customers
- Implement Southern Region's low-cancellation best practices

### Medium-Term Strategy (3-12 months)
- **Customer Portfolio Rebalancing:** Target 163→300 enterprise customers
- **Discount Optimization:** Reduce Large/Enterprise discounts 10-15%, redirect to high-performing Small/Medium retention
- **Seasonal Demand Management:** Pre-Ramadan Q1 campaigns + post-Eid Q3 recovery promotions
- **Riyadh Market Expansion:** Investigate barriers in capital region

### Long-Term Growth (12+ months)
- Territory resource reallocation based on efficiency metrics
- Predictive churn analytics implementation
- Customer lifecycle value enhancement programs

### 📊 Projected Business Impact
- **Revenue Recovery:** 125M SAR (50% of lost revenue)
- **Enterprise Growth:** 25% increase in high-value customers
- **Churn Reduction:** 10.83% → 7% at-risk customers
- **Margin Improvement:** 10-15% through discount restructuring

---

## 🛠️ Technical Implementation

### Tools & Technologies
- **Primary Tool:** Power BI Desktop
- **Data Generation:** Python (synthetic dataset)
- **Data Modeling:** Star schema with fact and dimension tables

### Data Processing

**Dataset Composition:**
- **Orders Table:** 40,000+ records
- **Customers Table:** 3,000+ records
- **Products, Regions, Time dimensions:** Supporting tables

**Data Transformation Steps:**
1. ✅ Removed unnecessary columns for performance optimization
2. ✅ Handled null values across all tables
3. ✅ Standardized date formatting (YYYY-MM-DD)
4. ✅ Created calculated columns (Customer Lifetime Value, Order Frequency, Profit Margin)
5. ✅ Built relationships between fact and dimension tables

### Key DAX Measures
```dax
// Total Revenue
Total Revenue = SUM(Orders[Revenue])

// Cancellation Rate
Cancellation Rate = 
DIVIDE(
    CALCULATE(COUNT(Orders[OrderID]), Orders[Status] = "Cancelled"),
    COUNT(Orders[OrderID]),
    0
) * 100

// Customer Lifetime Value
Customer LTV = 
SUMX(
    VALUES(Customers[CustomerID]),
    CALCULATE(SUM(Orders[Revenue]))
)

// Profit Margin
Profit Margin % = 
DIVIDE(
    SUM(Orders[Profit]),
    SUM(Orders[Revenue]),
    0
) * 100

// At-Risk Customer Count
At Risk Customers = 
CALCULATE(
    DISTINCTCOUNT(Customers[CustomerID]),
    Customers[Status] = "At Risk"
)

TechFlow-B2B-Sales-Analysis/
│
├── data/
│   ├── customers.csv
│   ├── orders.csv
│   ├── products.csv
│   └── regions.csv
│
├── outputs/
│   ├── dashboard_screenshots/
│   │   ├── business_performance.png
│   │   ├── product_insights.png
│   │   └── customer_insights.png
│   └── TechFlow_Analysis.pbix
│
└──dashboardvideo.mp4
└── README.md

🚀 Skills Demonstrated
Technical:

Power BI (DAX, Data Modeling, Visualization)
Data cleaning and transformation
Statistical analysis and correlation
KPI development

Business:

Stakeholder communication
Strategic recommendation development
ROI calculation and business case building
Cross-functional problem-solving

Domain:

B2B sales analytics
Customer segmentation and lifetime value
Regional performance analysis
Saudi Arabia market understanding


📧 Contact
LinkedIn: www.linkedin.com/in/zahoor-ishfaq
GitHub: www.github.com/zahoor-ishfaq
Email: zahoor.ishfaaq@gmail.com

📄 License
This project uses synthetic data generated for portfolio demonstration purposes. All business scenarios are simulated.

⭐ If you found this project insightful, please consider starring the repository!
Currently seeking entry-level Data Analyst opportunities—let's connect!