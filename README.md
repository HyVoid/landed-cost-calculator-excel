[ 🌐 عربي ](README.ar.md) | [ 🇩🇪 Deutsch ](README.de.md) | [ 🇫🇷 Français ](README.fr.md) | [ 🇳🇱 Nederlands ](README.nl.md) | [ 🇪🇸 Español ](README.sp.md) | [ 🇬🇧 English ](README.md)

# Landed Cost Calculation Benchmark & Supply Chain Reconciliation Excel Toolkit
<img width="1518" height="860" alt="image" src="https://github.com/user-attachments/assets/e6c4d633-0392-45bf-b6c4-7038c97a7351" />


![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)
![Platform](https://img.shields.io/badge/Platform-Browser%20%2B%20Excel-217346.svg)
![Tool Type](https://img.shields.io/badge/Type-Decision%20Support-2251FF.svg)

**<p>Landed Cost Calculator & Reconciliation Template: A professional practitioner benchmark tool for validating supply chain landed cost calculations, reconciling freight forwarding Web Service API outputs, and tracing SKU-level profitability and cost allocation differences back to their actual accounting logic.</p>**

> **Try the free web-based landed cost calculator. If you need the offline Excel version for your permanent records, audit trails, and repeated monthly use, you can buy it with a 30-day, no-questions-asked money-back guarantee.**
> 
> [🌐 Try the Free Landed Cost Browser Calculator](https://hyvoid.github.io/landed-cost-calculator-excel/)
> 
> [📥 Download the Offline Landed Cost Excel Template](https://www.theseusworkshop.com/l/adxwd?utm_source=github&utm_medium=GitHub%20README&utm_campaign=readme%20new%20launch&utm_content=landed-cost-calculator)


## Common Supply Chain Pain Points & Landed Cost Solutions

Instead of simply tracking numbers, this toolkit maps your most frustrating import logistics problems to structured analytical solutions:

* **Pain Point: Unclear 3PL API discrepancies.** 
  **Solution: Shipment-level landed cost agreement** — instantly verify whether your forwarder's Web Service reaches the same total Cost of Goods Sold (COGS) as an independent practitioner benchmark.
* **Pain Point: Hidden margin erosion from import fees.** 
  **Solution: Cost-category variance diagnosis** — pinpoint exactly where freight, customs duty, port handling, marine insurance, or other operational cost pools diverge.
* **Pain Point: Distorted product profitability.** 
  **Solution: SKU-level landed cost tracing** — identify which specific products carry materially different inventory valuation costs under differing calculation methods.
* **Pain Point: Flawed logistics cost distribution.** 
  **Solution: Allocation-basis impact analysis** — uncover whether discrepancies originate from allocating by gross weight, cubic volume (CBM), commercial value, FOB customs value, or quantity units.
* **Pain Point: Inaccurate pricing decisions.** 
  **Solution: Unit economics impact review** — visualize how supply chain allocation differences directly change unit landed cost and your overall landed-cost multiplier.
* **Pain Point: Audit and compliance fatigue.** 
  **Solution: Exception severity flagging** — automatically classify whether an invoice variance is within accounting tolerance, requires manual review, or represents a critical ERP calculation issue.

## Spreadsheet Preview

Want to take a closer look before downloading? You can preview the spreadsheet in Google Sheets to explore its layout, structure, and calculation logic.

**[View Spreadsheet Preview on Google Sheets](https://docs.google.com/spreadsheets/d/10I6s8eSvPifwoe_U4Q7oQKjPaYWsyqYS/edit?usp=sharing&ouid=108770714531989318327&rtpof=true&sd=true)**

> **Note on Compatibility:** The Google Sheets preview may display occasional `#NAME?` errors or formula warnings due to differences between Google Sheets and Microsoft Excel formula compatibility. These are preview-only compatibility issues and do not affect the functionality of the original Excel workbook. For the intended formula behavior and full functionality, please download and open the `.xlsx` file in Microsoft Excel.

## Step-by-Step Landed Cost Reconciliation Tutorial (Quick Start Guide)

Follow this workflow to audit your freight bills and validate unit costs efficiently:

1. **Step 1: Configure Import & Shipping Parameters.**
   Define the Case ID, Shipment ID, base reporting currency, inventory accounting policy (e.g., ASC 330), Foreign Exchange (FX) rates, and acceptable absolute/percentage variance thresholds on the dedicated `00_SETUP_PARAMS` sheet. 

2. **Step 2: Upload Commercial Invoices & Supply Chain Data.**
   Paste your structured shipment and cost data into the designated input sheets. You can consolidate Commercial Invoices, Packing Lists, Purchase Orders (POs), Customs Entry forms (e.g., CBP Form 7501), and 3PL freight invoices directly from your ERP exports.

3. **Step 3: Run SKU-Level Profitability Analysis.**
   Click to get results instantly. The practitioner benchmark calculates SKU-level landed cost based on your actual shipment inputs and expense pools. The toolkit automatically compares your Web Service API results against this benchmark at the shipment, category, and SKU levels.

4. **Step 4: Audit Variances & Maintain Periodic Refreshes.**
   Load new test cases without breaking the underlying calculation architecture. Update your source data, refresh the dashboard comparison, and only spend time reviewing the specific invoice variances that trigger a tolerance alert.

5. **Step 5: Standardize Your Workflow.**
   👉 **Ready to audit shipments at scale?** Don't start from scratch every time. [📥 Download the reusable Landed Cost Excel Template](https://www.theseusworkshop.com/l/adxwd?utm_source=github&utm_medium=GitHub%20README&utm_campaign=readme%20new%20launch&utm_content=landed-cost-calculator) to securely save your historical reconciliation data, automate your monthly freight audits, and standardize your company's cost allocation methodology.

## Why I Built This Cost Allocation Tool

A landed cost calculation can produce a number that looks reasonable in your ERP while still using the fundamentally wrong allocation logic.

That becomes especially dangerous for inventory valuation when a consolidated shipment contains many SKUs and shared logistics costs. Ocean freight, port demurrage, customs brokerage, insurance, and duties all require different accounting treatments. A generic SaaS Web Service might return a clean SKU-level result, but a clean UI does not prove the underlying allocation method is legally or financially appropriate.

The failure is usually not arithmetic. It is **method opacity**.

If a supply chain dashboard reports that SKU A has a landed cost of $14.82, the important question is not simply whether $14.82 can be reproduced. The important question is **why that number was produced**.

This toolkit creates an independent practitioner benchmark so the two costing calculations can be compared against the exact same imported shipment.

For example, suppose a mixed container shipment has 1,000 units across multiple SKUs. The automated Web Service allocates freight according to *commercial value*, while the practitioner benchmark allocates the exact same freight pool by *gross weight*. The shipment total matches perfectly, yet individual SKU COGS and profit margins will fluctuate wildly.

Before using this reconciliation framework:

> “The ERP numbers are different from the freight bill.”

After using this reconciliation framework:

> “The total shipment cost matches, but the SKU-level freight allocation differs because the 3PL API uses Commercial Value while our internal policy dictates Gross Weight allocation.”

That distinction transforms the financial review from **manually hunting for a mismatched number** to **identifying the specific business mechanism that caused the margin erosion**.

## Why Use a Dedicated Landed Cost Tool Over Basic Spreadsheets?

| Supply Chain Reconciliation Challenge | Traditional Manual Spreadsheet Approach | Automated Landed Cost Template Solution |
| :--- | :--- | :--- |
| **3PL Shared Cost Allocation Tracking** | You rely on a black-box Web Service to produce SKU costs; the exact allocation basis (Weight vs. Value) is impossible to audit independently. | An independent practitioner benchmark clearly defines the allocation basis, making your COGS calculations fully explicit and comparable. |
| **Masked SKU-Level Profitability Errors** | A matching grand total on the freight bill hides material unit-level margin destruction. | Invoice reconciliation is decoupled into Shipment, Category, and SKU levels to ensure total accuracy. |
| **Unexplained Inventory Valuation Variances** | Finance reviewers see a gap without knowing if it stems from freight allocation, import tax rules, FX rates, or CIF/FOB incoterms. | Variances are instantly classified into structured root-cause diagnostic categories for the accounting team. |
| **Foreign-Currency (FX) Invoice Discrepancies** | Manual daily conversion assumptions introduce cumulative reconciliation gaps across international purchase orders. | FX rates are maintained in a central repository and applied consistently across the entire supply chain benchmark. |
| **Inconsistent Freight Audit Tolerances** | AP clerks manually guess whether an invoice discrepancy is "material" enough to investigate. | Configurable absolute ($) and percentage (%) tolerance thresholds enforce a standardized corporate review policy. |
| **Capitalized Inventory vs. Period Expenses** | Accountants accidentally mix capitalized inventory costs with immediate operational expenses. | Cost entries mandate an explicit accounting treatment tag (e.g., capitalize vs. expense) compliant with standard policies. |

## Who Needs This Landed Cost Software & Excel Template?

This toolkit is engineered specifically to capture edge cases that generic calculators miss. It is purpose-built for:

* **E-commerce Operations Managers & Importers:** Need a *Shopify/Amazon FBA landed cost template* to protect product margins from hidden forwarding fees.
* **Supply Chain & Logistics Controllers:** Need a *freight audit software solution* to challenge inaccurate 3PL invoices and Web Service API outputs.
* **Cost Accountants & Finance Analysts:** Need an *import duty calculator and reconciliation Excel* to ensure inventory valuation complies with GAAP/ASC 330.
* **Procurement & Product Teams:** Need a *unit economics modeling tool* to forecast true sourcing costs before issuing international Purchase Orders.

It is particularly useful when the underlying sea/air freight shipment contains multiple SKUs and shared logistics costs, and your goal is to prove whether an existing enterprise calculation is merely "different" or "financially incorrect."

*(Note: While powerful for analytics and auditing, this is a decision-support module and is **not** intended to entirely replace your production ERP, NetSuite accounting ledger, or enterprise Trade Compliance system).*

## About the Creator

I build lightweight trackers, freight audit tools, and decision-support architecture for operations that have too many moving parts to hold in your head. 

The central question is simple: **What precise supply chain data needs to be in one dashboard to make the next procurement decision confidently?**

The Landed Cost Calculation Benchmark & Reconciliation Toolkit is a concrete implementation of that philosophy. Instead of building just another generic freight calculator, it packages the professional reasoning needed to independently benchmark, reconcile, and audit complex landed-cost results.

## Technical Details & Architecture

<details>
<summary>For Technical Reviewers, ERP Integrators, and Excel Practitioners</summary>

### System Data Flow & Workbook Architecture

The workbook strictly enforces a one-directional data flow to maintain audit integrity:

```text
Commercial Invoices
3PL Freight Bills
Customs Form 7501
Purchase Orders (POs)
        │
        ▼
┌──────────────────────────┐
│ 00_SETUP_PARAMS          │
│ Global parameters        │
│ FX / tolerance / policy  │
└────────────┬─────────────┘
             │
       ┌─────┴─────┐
       ▼           ▼
┌─────────────┐ ┌─────────────────┐
│ 01_SKU_     │ │ 02_COST_POOL_   │
│ MASTER_INPUT│ │ INPUT           │
│ Shipment/SKU│ │ External costs  │
└──────┬──────┘ └────────┬────────┘
       │                 │
       └────────┬────────┘
                ▼
     ┌──────────────────────┐
     │ 03_PRACTITIONER_CALC │
     │ Independent benchmark│
     └──────────┬───────────┘
                │
        ┌───────┴────────┐
        ▼                ▼
┌────────────────┐ ┌───────────────────┐
│ 04_WEBSERVICE_ │ │ 05_VARIANCE_      │
│ RECON          │ │ DIAGNOSIS         │
│ Multi-level    │ │ Root-cause review │
│ reconciliation │ │                   │
└───────┬────────┘ └─────────┬─────────┘
        │                    │
        └──────────┬─────────┘
                   ▼
        ┌─────────────────────┐
        │ 06_EXECUTIVE_SUMMARY│
        │ Review / audit view │
        └─────────────────────┘

```

| Database Sheet | Layer Type | Analytical Role |
| --- | --- | --- |
| `00_SETUP_PARAMS` | Parameter / Assumption | Central control for Case ID, Shipment ID, base currency, FX rates, GAAP accounting policy, allocation-basis dictionary, and audit tolerances. |
| `01_SKU_MASTER_INPUT` | Data Input | Structured shipment and SKU data ingestion from POs, Commercial Invoices, Packing Lists, and Customs documents. |
| `02_COST_POOL_INPUT` | Data Input | External expense pools including ocean/air freight, duty, port handling, marine insurance, customs brokerage, and miscellaneous disbursements. |
| `03_PRACTITIONER_CALC` | Benchmark Calculation | Independent practitioner landed-cost execution utilizing the strict allocation basis mapped to each specific cost item. |
| `04_WEBSERVICE_RECON` | Reconciliation | Direct variance comparison of the practitioner benchmark against Web Service API output at shipment, category, and SKU levels. |
| `05_VARIANCE_DIAGNOSIS` | Root-Cause Attribution | Structured auditing of material discrepancies and classification of their likely systemic root causes (e.g., FX slip vs. Weight misallocation). |
| `06_EXECUTIVE_SUMMARY` | Presentation / Reporting | Consolidated dashboard displaying case-level match rates, net financial variance, major margin deviations, and diagnostic distribution. |

The architecture deliberately separates **inputs, calculation, reconciliation, diagnosis, and presentation**. Parameters are maintained centrally in a dedicated state sheet rather than being dangerously hardcoded into downstream cell formulas.

The registered schema covers case parameters, SKU attributes, cost-pool metadata, and Web Service payloads. Key calculated benchmark outputs include: total commercial value, gross weight (KG/LBS), volumetric weight (CBM), customs value, allocated freight, allocated duty, capitalized overhead, total landed cost, unit landed cost, and the crucial landed-cost multiplier.

### Three Common Costing Traps That Catch Even Experienced Supply Chain Practitioners

#### Trap 1 — A Matching Shipment Total Hides Flawed SKU Cost Allocation

**1. A decision was made:**
A 3PL Web Service is approved because its total landed cost for the entire container matches the independently calculated shipment invoice total.

**2. The hidden faulty assumption:**
The reconciliation was performed exclusively at the shipment aggregate level. Shared freight was allocated via a different methodology between the two systems, but the absolute freight pool total remained static.

**3. The impact on operations:**
The total container appears fully reconciled, masking internal chaos:

| Metric | Practitioner Benchmark | 3PL Web Service |
| --- | --- | --- |
| Total freight pool | $10,000 | $10,000 |
| Total landed cost | $60,000 | $60,000 |
| **SKU A landed cost** | **$18.00/unit** | **$16.40/unit** |
| **SKU B landed cost** | **$42.00/unit** | **$45.20/unit** |

The macro result says **MATCH**. The micro SKU unit economics (and subsequent pricing strategy) are completely distorted.

**4. The corrected reconciliation approach:**
Reconcile sequentially to preserve margin integrity:
`Shipment total` → `Cost category pool` → `SKU allocation logic` → `Unit landed cost`

**5. Corrected diagnostic outcome:**

> **"Shipment total reconciles, but SKU-level freight allocation requires immediate operational review."**
> The issue is isolated purely to the allocation logic rather than falsely rejecting the entire Web Service integration.

#### Trap 2 — A Small Dollar Difference Represents a Massive Percentage Variance

**1. The flawed review process:**
An AP clerk dismisses an invoice variance because the absolute difference is "only a few dollars."

**2. The context failure:**
A $3 variance carries vastly different margin implications depending on the base unit cost:

| Benchmark Unit Cost | Absolute Variance | Percentage Variance Impact |
| --- | --- | --- |
| $1,000 | $3 | 0.30% (Negligible) |
| $100 | $3 | 3.00% (Noticeable) |
| **$20** | **$3** | **15.00% (Critical Margin Threat)** |

**3. The automated solution:**
This tool enforces dual-threshold logic requiring both `TOLERANCE_ABS` and `TOLERANCE_PCT` to pass simultaneously before granting a `MATCH` status.

#### Trap 3 — The Discrepancy Stems from the "Basis", Not Bad Arithmetic

**1. The misdiagnosis:**
When a Web Service result mismatches the internal benchmark, reviewers instantly assume a math error or data-entry typo.

**2. The structural reality:**
Calculations are mathematically perfect, but the systems are using fundamentally incompatible allocation bases:

| Cost Allocation Basis | Dependent SKU Measure |
| --- | --- |
| **Gross Weight** | Total physical gross weight |
| **Volume (Dim Weight)** | Total cubic meters (CBM) |
| **Commercial Value** | Total purchase invoice value |
| **Customs Value** | Total declared dutiable value |
| **Quantity Units** | Total item count |

Allocating a $5,000 ocean freight bill by **Gross Weight** yields drastically different SKU COGS than allocating that exact same bill by **Commercial Value**.

**3. The diagnostic conclusion:**
Instead of a vague *"The API calculation is wrong,"* this template generates an actionable audit log:

> **"Variance attributed to allocation-basis mismatch: 3PL utilized Gross Weight vs Internal Policy utilizing Commercial Value."**

</details>

---

## The Business Logic & Methodology

Landed cost calculation is not just about adding purchase prices, freight, duties, and handling charges together. The real challenge is allocating shared import costs across multiple SKUs accurately enough to support product pricing, gross margin analysis, and inventory valuation.

The **Landed Cost Calculation Benchmark & Reconciliation Toolkit** uses an independent benchmark, cost allocation analysis, and multi-level variance reconciliation to help importers, finance teams, and software reviewers determine whether landed cost results are both numerically consistent and methodologically sound.

The methodology connects four practical business questions:

- **Independent Landed Cost Benchmarking:** Establishes a separate practitioner-based calculation as a reference point for evaluating an existing landed cost calculator or Web Service. This helps identify discrepancies that would otherwise remain hidden behind a seemingly reasonable final number.

- **Multi-Basis Cost Allocation:** Evaluates how shared freight, insurance, handling, and other import costs are distributed using relevant allocation bases, such as gross weight, shipment volume, commercial value, customs value, or quantity. This helps explain why different allocation methods can produce different SKU-level landed costs, even when the shipment's total costs remain unchanged.

- **Multi-Level Variance Analysis:** Compares calculated results at shipment, cost-category, and individual SKU levels. This separates aggregate reconciliation from product-level accuracy, helping reviewers identify whether a discrepancy originates in a particular cost pool, allocation method, or SKU calculation.

- **Root-Cause Attribution and Tolerance-Based Review:** Classifies differences into actionable investigation areas, including allocation-basis mismatches, cost inclusion differences, duty assumptions, foreign-exchange conversion, and rounding. Absolute and percentage variance thresholds help prioritize exceptions instead of treating every numerical difference as equally significant.

The business outcome is a more explainable landed cost calculation process. Rather than simply reporting that two results do not match, the toolkit helps determine **where the difference occurs, which assumption may have caused it, and whether it could affect SKU pricing, product profitability, or inventory cost reporting**.

This is particularly valuable for mixed-SKU import shipments, where an apparently correct shipment total can conceal material differences in the cost assigned to individual products.

The toolkit supports analytical review and reconciliation. Final accounting treatment, customs valuation, and duty compliance should still be confirmed against the applicable regulations, source documents, and professional accounting policies.

---

## Explore More Financial & Operations Toolkits

* **[project-time-tracking-excel-template](https://github.com/HyVoid/project-time-tracking-excel-template)** — Which projects are drifting on time cost or margin? — Analyze project labor cost allocation and profitability across active project portfolios.
* **[Caf-audit-tool-for-efficient-reviews](https://github.com/HyVoid/Caf-audit-tool-for-efficient-reviews)** — Which operational dimension is costing the most revenue and does the financial leakage demand immediate intervention? — Convert structured cafe observations into a weighted diagnostic score financial leakage estimate and prioritized corrective action list.
* **[Restaurant-Menu-Configuration-Modifier-Pricing-Toolkit](https://github.com/HyVoid/Restaurant-Menu-Configuration-Modifier-Pricing-Toolkit)** — Is the menu consistently priced across all modifier combinations and sizes or are there hidden pricing errors waiting to surface? — Centralize restaurant menu configuration modifier pricing rules and POS-ready menu data into one governed source of truth.
* **[wedding-planner](https://github.com/HyVoid/wedding-planner)** — Which wedding planning tasks costs and timelines need coordination? — Coordinate vendor management task tracking and budget control across wedding planning workflows.
* **[manufacturing-capacity-planning-template](https://github.com/HyVoid/manufacturing-capacity-planning-template)** — Is labor capacity being utilized efficiently or does the operation need different staffing or scheduling? — Transform production plans and labor data into capacity utilization labor cost allocation and staffing decisions.
* **[cin7-excel-reporting-template](https://github.com/HyVoid/cin7-excel-reporting-template)** — What does Cin7 operating data say about business performance? — Translate Cin7 inventory and operations data into actionable business performance insights.
* **[employee-performance-dashboard-excel](https://github.com/HyVoid/employee-performance-dashboard-excel)** — Which employees and projects are at risk of delivery failure and where should management intervene before deadlines pass? — Connect annual work planning execution tracking weighted performance evaluation and management reporting into one continuous operational workflow.
* **[rental-property-management-excel-template](https://github.com/HyVoid/rental-property-management-excel-template)** — Which units are losing revenue through undetected vacancy and which turnovers need immediate action? — Transform booking records into live occupancy status vacancy intelligence and operational alerts across an entire rental portfolio.
* **[workforce-planning-payroll-excel-dashboard](https://github.com/HyVoid/workforce-planning-payroll-excel-dashboard)** — Is the organization burning through annual workforce capacity faster than planned and which departments need intervention before overtime costs spiral? — Consolidate payroll spending annual contracted hours overtime ratios and workforce utilization into one cross-department capacity planning framework.
* **[warehouse-billing-excel-template](https://github.com/HyVoid/warehouse-billing-excel-template)** — Are warehouse billing charges accurate and traceable to underlying operational records? — Calculate warehouse storage, handling, and transport charges into auditable customer billing statements.
* **[commercial-hvac-plumbing-bid-estimator](https://github.com/HyVoid/commercial-hvac-plumbing-bid-estimator)** — What is a defensible, auditable bid price for this commercial MEP project? — Estimate and track commercial MEP project costs from takeoff to final bid submission.
* **[hoa-budget-accounting-spreadsheet](https://github.com/HyVoid/hoa-budget-accounting-spreadsheet)** — Are our HOA funds being allocated correctly and are we on track with our budget? — Categorize transactions and generate budget variance reports for HOA financial management.
* **[homeowner-management-excel-template](https://github.com/HyVoid/homeowner-management-excel-template)** — What is my true total cost of homeownership, including all hidden expenses? — Calculate the total cost of homeownership by integrating mortgage, utilities, maintenance, and capital improvements.
* **[crew-scheduling-excel-template](https://github.com/HyVoid/crew-scheduling-excel-template)** — Will my current crew be able to handle the workload when project dates shift and overlap? — Forecast crew demand and staffing gaps across a 12-month horizon to support capacity planning decisions.
* **[Schedule-Driven-Construction-Cash-Curve-Workbook](https://github.com/HyVoid/Schedule-Driven-Construction-Cash-Curve-Workbook)** — How will my construction project's cash flow and planned progress unfold over time based on the schedule? — Convert construction schedules and bid-item registers into automated S-curves, time-phased cost forecasts, and planned progress trackers.
* **[shop-floor-mrp-kanban-excel-system](https://github.com/HyVoid/shop-floor-mrp-kanban-excel-system)** — Will our shift-level welding schedule run without line-stop material shortages? — Calculate BOM-driven material requirements and Kanban replenishment signals from shift-level production schedules.

Explore the wider collection of supply chain templates through the project's GitHub profile or official distribution page.

## Questions, Feedback & Product Updates

This repository is part of the Theseus Workshop collection of lightweight, reusable business decision-support tools. Feedback is welcome on practical usage questions, workflow gaps, reproducible calculation problems, and improvement ideas.

- **Questions and usage help:** [Open a discussion](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/questions)
- **Ideas and workflow suggestions:** [Share an idea](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/ideas)
- **Product updates:** [Follow product updates](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/product-updates)
- **Technical bugs:** Use the **Report a bug** issue form in this repository. Include the tool / workbook version, affected workflow area, expected vs. actual result, and reproducible steps.

## Privacy & Data Handling Notice

Please use synthetic or adequately de-identified examples when reporting issues. Do not publish raw workbooks, source exports, credentials, personal information, or confidential commercial records in public GitHub issues or discussions.

Do not publish commercial invoices, packing lists, purchase orders, customs entries, freight bills, API credentials / payloads, supplier rates, or real SKU profitability. Use synthetic shipment IDs and values.

For browser-based tools, do not infer data storage, transmission, or retention behavior from the user interface alone. Check the current implementation and applicable data-handling notes before testing with real business data. When uncertain, use synthetic data only.

## License & Usage

This software architecture and template project is released under the **Apache License 2.0**.

Use, modify, and redistribute this landed cost toolkit within your enterprise or personal projects in accordance with the standard terms of the Apache License 2.0.

