# Kingsbourn-MSS-Recruitment 
## 📌 Project Overview
An interactive recruitment dashboard designed to provide end-to-end visibility into Kingsbourn MSS's hiring pipeline. It tracks monthly employee totals, branch and regional demand, recruiter efficiency, top-performing recruitment sources, and interview feedback to support data-driven staffing decisions.
## Dashboard Preview
<img width="1076" height="606" alt="MSS_Dashboard" src="https://github.com/user-attachments/assets/138424b7-6394-4320-847b-745ca12330ae" />

## Key Insights & Analytics
- **Overall Funnel Conversion:** Out of **1,561 total applicants**, only **16 candidates were hired** (a **1.02% hiring rate**), while **56 candidates** remain active in the pipeline across interview, training, and requirement-completion stages.
- **Primary Funnel Bottleneck:** Early-stage attrition is the steepest drop-off point—**Failed Initial Screening** represents the largest status category (100% relative funnel width), followed by **Failed 2nd Interview (336)** and **Failed Final Interview (176)**, alongside **23 declined job offers** and **28 withdrawals**.
- **Seasonal Hiring Surge:** Applicant volume remained low in Q1–Q2 (bottoming out at **7** in February), ramped up steadily from July (**69**) through October (**246**), and peaked dramatically in **November with 665 applicants** (42.6% of total annual volume) before dropping to **38** in December.
- **Sourcing Channel Dominance:** **Facebook** is the primary talent acquisition driver, generating **1.08K applicants (69.12%)**, followed by **Indeed (0.31K / 19.86%)**, **Others (0.08K / 5.38%)**, and **JobStreet (0.07K / 4.29%)**.
- **Regional Demand vs. Conversion:** **Mindanao (449)** and **Visayas (398)** generated the highest applicant volumes, yet **Central Luzon** and **South Luzon** achieved the highest hiring conversions with **5 hires** (from 253 applicants) and **4 hires** (from 209 applicants), respectively.
- **Sourcing & Recruiter Workload Distribution:** Sourcing output is heavily led by **KNAVARRO** (~570+ applicants), while interview processing is concentrated among **RROSARIO (574)**, **MDELA CRUZ (517)**, and **RBELANDRES (301)**.

## Tools & Technologies
- **Microsoft Excel:** Initial data cleaning, standardization, and validation of raw recruitment records
- **Power Query:** ETL transformations, column parsing, and data type formatting
- **DAX:** Custom calculated measures for total applicants, active pipeline counts, total hires, and hiring conversion rates
- **Power BI Desktop:** Interactive dashboard design, KPI cards, funnel and treemap visuals, and dynamic slicers (Status, Area, Month Applied)

## Repository Contents
- `kngbrn_MSSdashboard.pbix` — Main Power BI dashboard file
- `Raw_MSS_db.xlsx` — Raw data along with cleaned recruitment dataset
- `MSS_Dashboard.png` — High-resolution dashboard preview
