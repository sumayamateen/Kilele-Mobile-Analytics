# Kilele Mobile: C-Level Strategy, KPI & Data Audit Pack
**Correcting 5 multi-million-KES boardroom misconceptions using PostgreSQL, Excel Audits, and Power BI.**

![Kilele Mobile Board Pack Summary](power_bi/06_Board_Pack_Summary.png)

> **[Live Interactive Power BI Dashboard](#)** · **[Board Pack PDF Export](power_bi/Board_Pack_Dashboard_2026-06-30.pdf)**  
> *Stack:* PostgreSQL (`CTEs`, `ROW_NUMBER()`, `LAG()`, multi-table joins) · Power BI (`Star Schema`, `DAX`) · Excel (Audit models & statistical testing)

---

## Executive Summary
The Chief Commercial Officer of Kilele Mobile (a simulated Kenyan telecom operator, ~11M subscribers) needed to brief the Board on the true state of subscriber growth, product profitability, agent liquidity, network capacity, and campaign ROI.

Acting as the lead Data Analyst, I audited raw transactional data in **PostgreSQL**, built **zero-hardcode Excel audit models**, and delivered a **6-page Power BI Board Pack** that exposed **five hidden business crises** masked by headline averages.

| # | Business Area | Headline Illusion | Audited Reality (Board Correction) | Key Method / Tool |
|---|---|---|---|---|
| **1** | **Active Base** | 33,235 "active" subscribers | **30,709 true active** (7.6% inflated by free 1 KES promo credits) | PostgreSQL CTEs / Power BI |
| **2** | **Product (Usiku)** | Night bundle looked like a usage hit | **33% drop in adopter spend** (1,048 → 700 KES) due to daytime cannibalization | DAX (`CALCULATE`, `TREATAS`) / Excel |
| **3** | **KilelePay Ops** | Blamed agents for 3.5M KES failed withdrawals | **System cap issue** (30K float limit vs. 95K national) — agents exonerated | PostgreSQL multi-table joins |
| **4** | **Kisumu Network** | Healthy regional avg capacity (86.9%) | **100% of Kisumu's 24 live towers at 99.5% capacity**, driving 30% silent churn | Power BI / Regional segmentation |
| **5** | **Win-Back ROI** | Campaign hailed as "8.5% successful" | **0.01% true lift vs. holdout** (statistically indistinguishable from noise) | Excel (Standard Error / 2-prop test) |

---

## Data Modeling, Grain & Validation Discipline
Every number in the Board Pack traces back to raw source tables without hardcoded overrides:
* **Explicit Table Grain:** Modeled Power BI as a **Star Schema** anchored on a centralized `dim_date` table. Customer-level cohorts (`1 row per subscriber_id`), daily tower metrics (`1 row per site_id per date`), and transaction audits were isolated prior to joining to prevent fan-out duplication.
* **Cross-Tool Reconciliation:** All 5 Excel audit workbooks use dynamic formulas (`XLOOKUP`, `INDEX/MATCH`, `SUMIFS`, `COUNTIFS`) reconciled directly against PostgreSQL query outputs (`01–06` scripts).
* **Statistical Rigor:** The `Rudi Nyumbani` campaign evaluation used the **Standard Error of the difference between two proportions** against a holdout group to separate true incremental lift from baseline organic reactivation.

---

## Repository Guide
* **`sql/`** — Modular PostgreSQL scripts (`01`–`06`) covering active-base filtering, cannibalization tracking, liquidity audits, tower utilization, campaign holdout analysis, and board summary outputs.
* **`excel_audits/`** — Finance-ready `.xlsx` audit workbooks for all five episodes plus the reconciled Board Pack audit snapshot (`2026-06-30`).
* **`power_bi/`** — Page-by-page dashboard screenshots (`01`–`06`) and the complete PDF export (`Board_Pack_Dashboard_2026-06-30.pdf`).

---

*Disclaimer: This project uses simulated telecom data provided by the DataSimHQ analytics sandbox. All customer names and MSISDNs are fictional.*
