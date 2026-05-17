# 🌍 World Layoffs Analysis 2026 (Repo 38)

An end-to-end data analytics project exploring global layoff trends, funding impact, and workforce patterns using SQL, Power BI, and advanced data modeling.
![Dashboard 1](https://github.com/iyanusol/World-Layoffs/blob/main/images/dashboard1.png)

---

## 📊 Project Overview

This project analyzes global layoffs across industries, companies, and countries to uncover:

- Key drivers of workforce reductions  
- Relationship between funding and layoffs  
- Industry and stage-based patterns  
- Temporal (monthly/yearly) layoff trends  

![Raw Data](https://github.com/iyanusol/World-Layoffs/blob/main/images/raw%20data.png)
---

## ⚙️ Data Pipeline & Process

### 1. Data Collection
- Raw dataset imported into MySQL
- Source includes company-level layoffs, funding, stage, and location data

---

### 2. Data Cleaning (MySQL)
![Dashboard 2](https://github.com/iyanusol/World-Layoffs/blob/main/images/dashboard2.png)

Performed structured cleaning using SQL:

- Removed duplicates using `ROW_NUMBER()` window function
- Handled null values and inconsistent entries
- Standardized date formats
- Filtered out invalid entries (e.g., "Unknown" dates)

```sql
ROW_NUMBER() OVER (
  PARTITION BY company, industry, total_laid_off, percentage_laid_off, date
)

```
![Removing Duplicates](https://github.com/iyanusol/World-Layoffs/blob/main/images/removing%20duplicates.png)

### 3. Data Transformation
- Created staging tables
- Converted text dates → proper date format
- Structured dataset for BI consumption
  
### 4. Data Modeling (Power BI)
- Built star schema model
- Fact table: world_layoffs_final
- Dimension table: Date Table
- Created relationships:
Date → Fact table (time intelligence)

![Building Models](https://github.com/iyanusol/World-Layoffs/blob/main/images/building%20models.png)

### 5. DAX Measures

Developed key metrics:

- Total Layoffs
- Median Layoffs
- Layoffs per $1M Raised
- % of Total Layoffs
- Avg Layoffs per Company
- High Layoff Flag

![Creating DAX](https://github.com/iyanusol/World-Layoffs/blob/main/images/creating%20dax.png)
  
### 6. Dashboard Development

Built interactive dashboards with:

- KPI cards (global metrics)
- Time-series trends (monthly/yearly layoffs)
- Company-level comparisons
- Industry breakdowns
- Funding vs Layoff analysis

![Dashboard 3](https://github.com/iyanusol/World-Layoffs/blob/main/images/dashboard3.png)

  
## Decomposition tree (deep-dive analysis)
📈 *Key Insights*
🔥 *1. Layoffs Peak Around Economic Pressure Periods*
Significant spike observed in 2022
Decline begins in 2023 indicating stabilization

💰 *2. Strong Inverse Relationship: Funding vs Layoffs*
Companies with lower funding experience higher layoffs
Financial strain is a primary driver of workforce reduction

🏢 *3. Layoffs Are Highly Concentrated*
A small number of companies account for a large portion of layoffs
Example: Top company significantly outweighs others

🌎 *4. Geographic Dominance*
United States leads in total layoffs
Other countries show significantly lower distribution

🏭 *5. Industry Impact is Uneven*
Travel and Transportation sectors heavily impacted
Support and Security industries less affected

📊 *6. Growth Stage Matters*
Post-IPO and late-stage companies show higher layoffs
Early-stage companies show lower workforce cuts

![Dashboard 4](https://github.com/iyanusol/World-Layoffs/blob/main/images/dashboard4.png)

## 🔮 Predictions & Future Outlook

📉 *1. Layoffs Will Stabilize but Not Disappear*
Expect normalization rather than full recovery
Companies shifting toward lean operations

🤖 *2. Automation Will Drive Workforce Reduction*
AI and automation will reduce reliance on large teams
Efficiency-driven restructuring will continue

💸 *3. Funding Environment Will Remain Critical*
Companies with weaker funding pipelines will continue layoffs
Venture capital tightening → more workforce cuts

🌍 *4. Geographic Diversification*
Layoffs will spread more globally beyond the US
Emerging markets may see increased impact

📊 *5. Data-Driven Workforce Planning Will Rise*
Companies will rely more on analytics for hiring decisions
Predictive modeling will replace reactive layoffs

![Dashboard 5](https://github.com/iyanusol/World-Layoffs/blob/main/images/dashboard5.png)

### 🛠️ Tools & Technologies
SQL (MySQL) – Data cleaning & transformation
Power BI – Data modeling & visualization
DAX – KPI calculations & measures
Excel – Initial exploration


## 🚀 Key Takeaway

Layoffs are not random events — they are strongly tied to funding, growth stage, and macroeconomic pressure. Organizations that leverage data effectively can predict and mitigate workforce disruptions.

