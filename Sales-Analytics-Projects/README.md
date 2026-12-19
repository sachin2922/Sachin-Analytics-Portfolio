# Sales Analytics Projects — Salesforce CRM Command Suite

<p align="center">
  <img src="https://img.shields.io/badge/Domain-Sales%20Analytics%20%26%20CRM%20Governance-0F766E?style=for-the-badge" alt="Domain" />
  <img src="https://img.shields.io/badge/Status-Production%20Ready-00AB44?style=for-the-badge" alt="Status" />
  <img src="https://img.shields.io/badge/Stack-Salesforce%20|%20SQL%20|%20OLS%20Stats%20|%20Chart.js-4338CA?style=for-the-badge" alt="Stack" />
</p>

This section showcases an enterprise **Sales Analytics & CRM Governance** command suite spanning seven operational Salesforce CRM reports, an interactive **Correlation & Regression Lab**, and a 21-formula metric dictionary — powered by a deterministic client-side engine with zero build dependencies.

---

### 🚀 [Launch Live Interactive Sales Analytics Dashboard (click to open)](https://sachin2922.github.io/Sachin-Analytics-Portfolio/Sales-Analytics-Projects/Sales_Analytics_Dashboard.html)

*Direct cloud-hosted interactive version featuring cascading SVP → Region → Team slicers, ICP & close-quarter filtering, live OLS regression math, heatmaps, and working CSV exports.*

---

## Project Case Study: Sales Analytics Dashboard (10-Tab CRM Command Suite)

### 🎯 1. Business Problem
* **Silent Pipeline Hygiene Debt:** Missing mandatory fields across *Opportunity*, *Account*, and *Pre-Sales Data (PSD)* degrade forecast integrity, lead routing, and executive reporting accuracy.
* **Researched Deals Going Unpicked:** High-fit opportunities completed by research/pre-sales teams sit idle (`≥14 days` without AE activity or stage progression), burning expensive pre-sales capacity.
* **Preventable High-Score Losses:** Qualified deals scoring `≥75` on Account Score or Opportunity Score still fall into *Closed-Lost* or *Closed-Unqualified* without structured post-mortem or win-back tracking.
* **Regional Capacity Imbalance & Blind Spots:** Leadership lacks a unified view connecting FY2026 ICP tier coverage, SVP/team hierarchy accountability, multi-product sub-region whitespace, and pre-sales ticket runway days.

---

### 🧠 2. Analytical Framework & Key Formulas
1. **Unpicked Golden Zone Rule:** Isolates researched opportunities where `psd_status = 'Done' AND days_since_activity ≥ 14`, prioritized into quadrants with the Golden Zone threshold at `acct_score ≥ 75 AND opp_score ≥ 75`.
2. **Pre-Sales Ticket Runway Days:** Measures operational capacity equilibrium per region:
   $$\text{Runway Days} = \left(\frac{\text{Open Tickets}}{\text{Tickets per Rep per Week} \times \text{Active Pre-Sales Reps}}\right) \times 5$$
   * `< 5d`: Starved Queue · `5–12d`: Healthy Buffer · `> 12d`: Backlog Risk.
3. **Live OLS Linear Regression & Pearson Correlation:** Fits dynamic univariate regression models ($Y = \beta_1 X + \beta_0$) with `95%` confidence bands, $r$, $R^2$, $t$-statistic, $p$-value, residual standard error (RSE), residual diagnostics, and standardized feature correlations across filtered cohorts.
4. **Quota Coverage Ratio:** `FY2026 Open Pipeline ACV ÷ Remaining Quota Target` (`≥ 3.0×` Healthy · `2.5–2.9×` Monitor · `< 2.5×` Critical).

---

### 📑 3. 10-Tab Architecture & Operational Coverage

| # | Tab Name | Purpose & Interactive Capabilities |
| :-: | :--- | :--- |
| 1 | **Executive Summary** | Global CRM landing hub with 6 KPI sparkline cards, pipeline leakage funnel, and quick-glance cross-report navigation grid. |
| 2 | **CRM Data Hygiene** | Missing-field heatmap across *Opportunity*, *Account*, and *PSD*; object filter pills; team completeness chart; exportable dirty-record queue. |
| 3 | **Unpicked Researched Opps** | Interactive Account Score vs. Opp Score bubble quadrant chart (Golden Zone spotlight), aging histogram, quadrant pills, and CSV action list. |
| 4 | **High-Score Lost & Unqual.** | Post-mortem breakdown of high-score *Closed-Lost* & *Closed-Unqualified* deals by loss reason and exit stage, with win-back eligibility CSV export. |
| 5 | **FY2026 ICP & Stage** | Open FY2026 pipeline segmented by ICP Tier (T1–T4) across funnel stages and close quarters, plus past-due / slipped date count matrix. |
| 6 | **Rep & SVP Tracker** | Cascading `SVP → Region → Team` accountability tracker with stacked rep stage mix, SVP quota coverage bar chart, and rep scorecard table. |
| 7 | **Product & Sub-Region** | Generic B2B SaaS suite (*Core Platform*, *Analytics Suite*, *API Connect*, *Security Shield*, *Automation Hub*, *Mobile SDK*) usage trend, sub-region heatmap, and whitespace plays. |
| 8 | **Ticket Coverage & Runway** | Regional open ticket volume vs. tickets/rep/week, ticket aging bands (`0–3d` to `15+d`), runway gauges, and capacity status table. |
| 9 | **Correlation & Regression** | Live OLS scatter plot with `95% CI` band, dynamic X/Y variable switchers, `6×6` Pearson `r` matrix, standardized driver ranking, and residual diagnostics. |
| 10 | **Glossary & Formulas** | Searchable 21-card metric dictionary with formulas, Governance Threshold Matrix, and 6-object Salesforce data lineage table. |

---

### 🏛️ 4. Underlying Relational Salesforce Schema (1.6M+ Records)

Aligned directly with the portfolio's **PostgreSQL Salesforce CRM Pipeline Health Scoring** suite:
* `sf_presales_data` (**180,000 rows**) — Pre-sales tickets, SLA status, and runway capacity
* `sf_account` (**156,034 rows**) — Enterprise accounts, ICP tiers, firmographic scores, and product footprint
* `sf_opportunity` (**345,005 rows**) — Multi-opportunity FY2026 pipeline, stages, close dates, and loss reasons
* `sf_user` (**3,782 rows**) — Role hierarchy (*AE → Sales Manager → Regional VP → SVP*)
* `sf_opportunity_field_history` (**608,997 rows**) — Stage dwell time, idle days, and slipped close-date audits
* `sf_contact` (**312,450 rows**) — Contact role completeness and buying committee coverage

👉 **[Explore the PostgreSQL Salesforce CRM SQL Suite](../SQL-Projects/Salesforce-Pipeline-Health-Scoring)**

---

### 📁 Files in This Directory

* 🌐 **`Sales_Analytics_Dashboard.html`**: Standalone zero-build interactive 10-tab dashboard (HTML/CSS/JS + Chart.js 4.4.4).
* 📄 **`README.md`**: Documentation, analytical formulas, and Salesforce schema lineage.

---

[⬅️ Return to Main Portfolio Hub](../README.md)
