# 📱 Kilele Mobile: C-Level Strategy, KPI & Data Audit Pack
> **"The Second Place Problem: Five Corrections for the Board."**  
> Correcting 5 multi-million-KES boardroom misconceptions using PostgreSQL, auditable Excel models, and Power BI.

![Kilele Mobile Dashboard Summary](Power%20BI%20Dashboard/06_Board_Pack_Summary.png)

**[View Full Board Pack PDF](Power%20BI%20Dashboard/Board_Pack_Dashboard_2026-06-30.pdf)** · **[SQL Scripts](SQL%20Codes/)** · **[Excel Audit Workbooks](Excel%20Audits/)**  
*(Note: Replace the PDF link above with a public Power BI "Publish to web" URL once generated—avoid `groups/me/` links, which require your login.)*

---

## Project Overview
**Kilele Mobile** is a simulated Kenyan telecom operator (~11M subscribers). The Chief Commercial Officer (CCO) needed to present the true state of the business to the Board of Directors across five high-stakes areas: subscriber growth, product profitability, agent liquidity, network capacity, and marketing ROI.

**My Role:** Data Analyst  
- Extracted and audited raw transactional data across 10+ tables using **PostgreSQL**.  
- Built zero-hardcode, finance-auditable **Excel** models and statistical tests.  
- Designed a **6-page interactive Power BI Board Pack** with Bottom Line Up Front (BLUF) storytelling.

---

## The Five Business Problems Solved

| # | Problem Area | The "Ghost" in the Data | The Audited Correction | Key Tool |
| :--- | :--- | :--- | :--- | :--- |
| **1** | **Data Quality** | **Ghost Subscribers:** 7.6% of "active" users were inflated by free 1 KES promo credits. | Corrected the active base from 33,235 down to the true **30,709**. | `SQL` / `Power BI` |
| **2** | **Product Analytics** | **Usiku Cannibalization:** New night bundles ate daytime revenue. | Proved adopter revenue dropped **33%** (1,048 → 700 KES) despite higher data usage. | `DAX` / `Excel` |
| **3** | **Operations** | **Coast Float Crisis:** 3.5M KES in failed KilelePay withdrawals. | Traced failures to a system cap (30K float vs. 95K nationally), exonerating agents. | `SQL` |
| **4** | **Network Planning** | **Kisumu Crisis:** Regional average (86.9%) hid a localized meltdown. | Proved 100% of Kisumu's 24 towers ran at **99.5%** capacity, driving 30% silent churn. | `Power BI` |
| **5** | **Marketing ROI** | **Campaign Illusion:** "8.5%" reactivation was pure statistical noise. | Used Standard Error math to prove the campaign had a **0.01%** true lift vs. holdout. | `Excel` |

---

## Data Modeling, Grain & Validation Discipline
- **Explicit Table Grain:** Modeled Power BI as a **Star Schema** anchored on a centralized `dim_date` table. Customer cohorts, daily tower metrics, and recharge/withdrawal records were isolated at their true business grain before joining to prevent fan-out duplication.
- **Zero-Hardcode Reconciliation:** Every Excel audit workbook traces back to raw data via dynamic formulas (`XLOOKUP`, `INDEX/MATCH`, `SUMIFS`, `COUNTIFS`) reconciled against PostgreSQL outputs (`01`–`06`).
- **Statistical Rigor:** Campaign ROI (`Rudi Nyumbani`) was validated using the **Standard Error of the difference between two proportions** against a holdout group.

---

## Technical Toolkit & Techniques

### 1. SQL (PostgreSQL) & Data Extraction
- **CTEs:** Modularized complex business logic (such as 90-day active usage windows).
- **Window Functions:** Used `ROW_NUMBER()` and `LAG()` to track customer behavior and spend shifts over time.
- **Multi-Table Joins:** Joined 10+ tables (`subscribers`, `recharges`, `site_daily`, `campaign_targets`) using conditional `CASE WHEN` logic.

### 2. Power BI (Executive Dashboarding)
- **DAX Measures:** Built dynamic KPIs using `CALCULATE`, `FILTER`, `TREATAS`, and `VAR`.
- **UI/UX Design:** 6-page report featuring custom navigation, dynamic titles, and executive BLUF captions.

### 3. Excel (Finance & Audit)
- **Audit-Ready Models:** Formula-driven reconciliation across all five business episodes.
- **Hypothesis Testing:** Two-proportion Standard Error testing to separate true lift from organic noise.

---

## Repository Structure
- **`Excel Audits/`** — Finance-ready `.xlsx` audit workbooks for all 5 episodes + final Board Pack audit snapshot.
- **`Power BI Dashboard/`** — Dashboard page screenshots (`01`–`06`) and the full PDF export (`Board_Pack_Dashboard_2026-06-30.pdf`).
- **`SQL Codes/`** — Raw PostgreSQL scripts (`01`–`06`) for each finding.

---
**Disclaimer:** This project uses simulated data provided by the DataSimHQ analytics sandbox. All customer names and MSISDNs are fictional.
