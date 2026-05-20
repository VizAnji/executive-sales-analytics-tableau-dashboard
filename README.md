# 📊 Executive Sales Performance Dashboard
### Tableau · Data Analytics · Business Intelligence

> *Transforming 10,000+ rows of fragmented sales data into a single executive-ready intelligence hub — driving faster decisions and measurable revenue impact.*

---

## Project Overview

This project delivers an **interactive Tableau dashboard** built for C-suite and senior leadership — consolidating multi-source sales data into a real-time strategic view across revenue, profitability, customer growth, and geographic performance.

The business challenge was clear: executives were navigating fragmented spreadsheets across departments with no single source of truth, leading to delayed decisions in a fast-moving tech market. This dashboard changed that.

---

## Business Questions Answered

| # | Executive Question |
|---|---|
| 1 | How are we tracking against **sales and profitability targets** YoY? |
| 2 | What is our **customer growth trajectory** and how are order volumes evolving? |
| 3 | Across **segments and product categories** — where are we excelling vs. underperforming? |
| 4 | How is performance **distributed geographically** across European markets? |

---

## Dashboard Preview

<img width="1195" height="766" alt="Screenshot 2026-05-21 at 12 26 03 AM" src="https://github.com/user-attachments/assets/20e0d930-082a-4555-9d9c-bf2839730667" />

---

## Key Results at a Glance

| Metric | 2023 | Prior Year | Growth |
|--------|------|------------|--------|
| Sales | $1,042K | $765K | **▲ 36.16%** |
| Profit | $129K | $98K | **▲ 30.93%** |
| Orders | 1,538 | 1,214 | **▲ 26.69%** |
| Customers | 706 | 666 | **▲ 6.01%** |

---

## Chart Spotlights & Key Insights

*Four high-impact charts. Each answers a direct executive question.*

---

### 1. KPI Summary — The Growth Gap

<img width="1178" height="165" alt="Screenshot 2026-05-21 at 12 20 25 AM" src="https://github.com/user-attachments/assets/731f6b73-b0bf-40ce-ab07-37c14846a318" />


The headline numbers for 2023 are genuinely strong. Sales reached $1,042K, up 36.16% from $765K the prior year. Profit grew to $129K (+30.93%), and orders rose from 1,214 to 1,538 (+26.69%).
But the number I found most interesting was customers up just 6.01%, from 666 to 706.
That gap between 36% revenue growth and 6% customer growth tells a specific story: existing customers are spending significantly more, not a wave of new ones arriving. With only 40 new customers driving that much incremental revenue, the average new customer was worth roughly $6,900.
The implication is clear, retention and upsell programmes would likely deliver a much higher return right now than broad acquisition campaigns.

---

### 2. Monthly Trend — August Peaks, But Three Months Lose Money

<img width="370" height="250" alt="Screenshot 2026-05-21 at 12 41 21 AM" src="https://github.com/user-attachments/assets/703cfca1-b73f-410b-a2ad-9868029716cd" />
<img width="370" height="250" alt="Screenshot 2026-05-21 at 12 41 41 AM" src="https://github.com/user-attachments/assets/1ec4e6de-6a80-4ec4-830c-88d533117836" />


The monthly breakdown reveals two patterns worth paying attention to.
The first is a strong seasonal rhythm, August peaks at ~$135K in sales, and the second half of the year consistently outperforms the first. Useful for planning resource allocation and marketing timing.

The second pattern is more urgent: February, July, and November all show negative profit despite recording positive sales. That's not a demand problem, revenue exists in those months. Something in the cost structure or discounting behaviour is wiping out the margin entirely.
This is exactly the kind of finding that disappears inside annual summaries. The monthly view surfaces it, and addressing it could recover meaningful profit without changing anything on the sales side.

---

### 3. Segment & Category — Consumer Carries the Business, Software Is the Hidden Engine

<img width="370" height="250" alt="Screenshot 2026-05-21 at 12 43 12 AM" src="https://github.com/user-attachments/assets/bdbc329b-c78d-4226-a78d-7e3dce1a71b7" />

The segment split shows the Consumer segment generating $512K — 49% of total revenue, with Corporate at $338K and Home Office at $192K.
Consumer dominance signals strength, but also concentration. A softer quarter from that one segment would be felt across the whole business. Growing the Corporate pipeline would provide a more balanced foundation. 

<img width="370" height="250" alt="Screenshot 2026-05-21 at 12 42 58 AM" src="https://github.com/user-attachments/assets/5296f3cd-0252-415b-b67c-6713ed175fdd" />

On the category side, Services ($413K) and Software ($363K) together account for 74% of revenue. Both carry better margin profiles than Hardware ($266K) — and Software in particular has recurring revenue potential that the other two categories don't. It's the category with the clearest long-term upside.

---

### 4. 🌍 Geographic Performance — The Nordics Outpace the UK When Counted Together

<img width="470" height="350" alt="Screenshot 2026-05-21 at 12 58 41 AM" src="https://github.com/user-attachments/assets/32e692c3-34c5-4e5d-9f34-cd84abff43e2" />


The geographic breakdown centres on the European market. The United Kingdom leads at $245K as a single country but the Nordic cluster tells a bigger story.
Sweden, Norway, Finland, and Denmark together generate approximately $669K, nearly triple the UK individually. The dashboard specifically highlights Sweden and Finland as priority markets, and the data supports that instinct.
Treating each Nordic country as a separate small market misses the scale of the opportunity. A consolidated regional approach — shared strategy, localised execution — is where the real growth headroom sits.

---

## Strategic Recommendations Summary

| # | Finding | Recommended Action | Potential Impact |
|---|---------|-------------------|-----------------|
| 1 | Customers flat, spend rising | Invest in retention, upsell & loyalty programmes | Revenue growth without acquisition cost |
| 2 | Feb/Jul/Nov profit goes negative | Audit discounting & cost structure in those months | Recover margin without touching sales |
| 3 | Consumer = 49% of revenue | Diversify segment strategy; grow Corporate pipeline | Reduce concentration risk |
| 4 | Software underinvested vs Services | Prioritise Software growth & recurring revenue | Higher long-term margin |
| 5 | Nordics fragmented | Unify into single regional GTM strategy | 15–20% regional revenue uplift |

---

## Technical Approach

### Data Preparation
- Consolidated **10,000+ rows** of multi-departmental data into a unified, cleaned dataset
- Applied **data cleansing and enrichment** using AI/LLM assistance
- Used **SQL-style joins** to merge disparate data sources into a single reliable table

### Tableau Features Used
- **Parameters** — year selector for dynamic current vs. prior year comparison
- **Calculated Fields** — YoY growth %, profit margin, segment share
- **Dual-Axis & Bullet Charts** — current year bars vs prior year reference line
- **Small Multiples** — segment and category trend lines side by side
- **Choropleth Map** — country-level sales with highlight actions
- **Advanced Tooltips** — context-rich hover for executive drill-down
- **Dashboard Actions** — cross-filter interactivity (KPI tabs filter all charts)

### Visualisation Best Practices
- Red/blue colour encoding to instantly flag below-average months
- Executive-friendly layout: KPIs top, trends middle, breakdown below
- Consistent prior-year reference lines across all monthly bar charts
- Geographic highlighting to call out strategic priority markets

---
