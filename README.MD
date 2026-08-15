# 🛡️ Insurance Claims & Policy Analytics — Power BI

An end-to-end **Power BI Insurance Analytics project** developed to analyze policy performance, premiums, coverage, claims, customer demographics, policy activity, and claim status.

The objective was to transform insurance data into an interactive dashboard that helps stakeholders monitor performance, identify patterns, and determine areas requiring further investigation.

---

## 🎯 Business Objective

Build an interactive insurance analytics dashboard to answer key business questions:

- Which policy types generate the highest premium?
- Which policy types have higher claim amounts?
- What percentage of policies are active vs inactive?
- How are claims distributed across Pending, Rejected, and Settled statuses?
- Which age groups contribute the highest claim amounts?
- How do premium, coverage, and claim amounts vary by gender?
- How can stakeholders drill down into policy and claim-level information?

---

## 📊 Dashboard

![Insurance Dashboard](Dashboard/insurance-dashboard.png)

### Key KPIs

| KPI | Value |
|---|---:|
| 💰 Premium Amount | **₹5.98M** |
| 🛡️ Coverage Amount | **₹600.55M** |
| 💸 Claim Amount | **₹16.91M** |
| ✅ Active Policies | **75%** |
| ⚠️ Inactive Policies | **25%** |

---
## 🔗 Project Live Link:
(https://app.powerbi.com/links/4M_CroUv2W?ctid=ede1b920-fc20-44a6-82c8-a6cff405b1f4&pbi_source=linkShare)


## 🔍 Analysis Performed

### Policy Analysis

- Premium amount by policy type
- Active vs inactive policy analysis
- Policy-level filtering
- Policy type comparison

### Claims Analysis

- Claim amount by policy type
- Pending vs rejected vs settled claims
- Claim amount by age group
- Claim-level analysis

### Customer & Demographic Analysis

- Gender-based premium analysis
- Gender-based coverage analysis
- Gender-based claim analysis
- Age-group claim analysis

### Interactive Analysis

Users can dynamically filter the dashboard using:

- Policy Number
- Claim Number
- Customer ID
- Gender
- Policy Type
- Age Group
- Claim Status
- Active/Inactive Status

---

## 💡 Key Business Insights

### 1. Travel is the leading policy type by premium

**Travel policies generate the highest premium amount** among the policy types analyzed.

**Business implication:** Travel is a major contributor to premium generation and should be monitored alongside its claim exposure.

---

### 2. Significant claim rejection volume

Approximately **4.4K claims were rejected**.

**Business implication:** The rejection volume warrants further investigation into rejection reasons, claim-processing patterns, and potential process improvements.

---

### 3. 75% of policies are active

Approximately **75% of policies are active**, while **25% are inactive**.

**Business implication:** The inactive segment represents a potential retention opportunity and should be investigated to understand policy lapse or cancellation patterns.

---

### 4. Travel also shows higher claim exposure

Travel policies generate the highest premium and also show **higher claim amounts**.

**Business implication:** Travel is an important segment to investigate further by comparing claim exposure against premium generation.

> Further analysis such as claim-to-premium ratio would be required before concluding whether Travel is more profitable or riskier.

---

### 5. Claim amounts are concentrated among Adults and Elders

| Age Group | Claim Amount |
|---|---:|
| Adult | **₹8.8M** |
| Elder | **₹6.4M** |
| Young Adult | **₹1.7M** |

Adults account for the highest claim amount, followed by Elders.

**Business implication:** These segments could be investigated further using claim frequency, claim severity, policy type, and customer-level analysis.

---

### 6. Premium and coverage are almost evenly distributed by gender

| Gender | Premium | Coverage | Claim Amount |
|---|---:|---:|---:|
| Female | ₹2.99M | ₹301.63M | ₹8.41M |
| Male | ₹2.99M | ₹298.92M | ₹8.50M |

Premium and coverage are nearly identical across genders, while the male segment shows a slightly higher claim amount in the displayed analysis.

**Business implication:** Further analysis would be required to determine whether this difference is meaningful by comparing claim frequency and claim severity.

---

# 🚀 Business Recommendations

Based on the analysis, the following areas should be investigated:

- **Travel policies:** Compare premium generation against claim exposure to understand overall segment performance.
- **Rejected claims:** Analyze rejection reasons and identify recurring patterns that could improve the claims process.
- **Inactive policies:** Investigate policy lapse/cancellation drivers and identify potential customer-retention opportunities.
- **Adult and Elder segments:** Analyze claim frequency and severity to better understand the concentration of claim amounts.
- **Gender analysis:** Compare claim frequency and severity to determine whether the observed difference in claim amount is significant.
- **Policy-level analysis:** Use interactive filters to investigate specific customers, policies, and claims.

---

## 🛠️ Technical Implementation

### Power BI

- Power BI Desktop
- Power BI Service
- Interactive dashboard development
- Report publishing

### Power Query

- Data preparation
- Data transformation
- Data type handling
- Data cleaning

### DAX

Created measures and calculations for:

- Premium Amount
- Coverage Amount
- Claim Amount
- Policy counts
- Claim analysis
- KPI calculations
- Aggregated business metrics

### Data Modeling

- Structured the analytical data model
- Created relationships required for analysis
- Designed the model to support interactive filtering

### Visualization

Used:

- KPI Cards
- Bar Charts
- Donut Charts
- Tables
- Interactive Slicers
- Filters
- Visual interactions

## 📈 Business Value

The dashboard provides stakeholders with a centralized view of insurance performance and enables them to:

- Monitor premium and coverage performance
- Identify high-performing policy types
- Monitor active vs inactive policies
- Investigate rejected claims
- Analyze claim exposure across policy types
- Identify high-claim age groups
- Compare customer demographics
- Drill down into policy and claim-level information

## 🔗 Project Live Link:
(https://app.powerbi.com/links/4M_CroUv2W?ctid=ede1b920-fc20-44a6-82c8-a6cff405b1f4&pbi_source=linkShare)


---

## 🧠 Analytical Approach

The project followed a structured Data Analyst workflow:

```text
Business Requirements
        ↓
Data Preparation
        ↓
Data Modeling
        ↓
KPI Definition
        ↓
Exploratory Analysis
        ↓
Visualization
        ↓
Pattern Identification
        ↓
Business Insights
        ↓
Recommendations
