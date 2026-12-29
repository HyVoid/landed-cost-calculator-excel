# Landed Cost Calculator, Supply Chain Reconciliation & Import Margin Bridge Excel Toolkit

**An import landed cost calculator, shipment variance reconciliation model, and independent supply chain costing benchmark in Microsoft Excel.** Built for importers, FMCG wholesalers, supply chain controllers, and cost accountants to reconcile Purchase Order (PO) estimates, 3PL/ERP Web Service outputs, ocean/air freight bills, customs duties, FX movements, and retailer remittance deductions—exposing true SKU-level unit economics and auditable net product margin.

Rather than replacing your ERP, general ledger, or customs broker, this toolkit acts as an auditable decision-support layer answering one critical commercial question:

**Once shared freight, customs duty, port handling, FX swings, allocation rules, and post-sale retailer deductions are fully reconciled, what is each SKU's true landed cost and net effective margin—and which specific variances or deductions require immediate action?**

> **Try the workflow:** [Open the Interactive Browser Demo](https://hyvoid.github.io/landed-cost-calculator-excel/). Explore a representative landed-cost calculation and variance reconciliation workflow in your browser. This experience demonstrates the problem-solving process; it does not include the full multi-sheet analysis, custom rule dictionaries, or offline audit capabilities of the Excel workbooks.
>
> **Use the Excel workbooks:** [Choose Your Edition on Theseus Workshop (Free Edition or Paid Benchmark Edition)](https://www.theseusworkshop.com/l/adxwd?utm_source=github&utm_medium=GitHub%20README&utm_campaign=readme%20new%20launch&utm_content=landed-cost-calculator). Select the **Free Edition** for PO-to-actual shipment variance & retailer deduction recovery, or upgrade to the **Paid Benchmark Edition** (which includes the untouched 7-sheet core workbook plus the standalone English benchmark dataset `Landed_Cost_Benchmark_Dataset_EN.xlsx` with 6 structured test scenarios) for independent multi-basis cost allocation and 3PL/ERP Web Service API reconciliation. Both options are selected on the same product page, and the paid edition is backed by a 30-day money-back guarantee.

## Browser Demo vs. Free Edition vs. Paid Benchmark Edition at a Glance

Both Excel editions solve the same core business problem—making import landed costs explainable and protecting SKU-level margins—through two purpose-built workbook architectures available as selectable options on one product page. The **Free Edition** (`5-sheet .xlsx`) focuses on PO-to-actual shipment variance decomposition, retailer chargeback/deduction recovery, and the SKU Margin Bridge. The **Paid Benchmark Edition** (`7-sheet .xlsx` + standalone `Landed_Cost_Benchmark_Dataset_EN.xlsx`) is built for independent practitioner benchmarking, multi-basis shared-cost allocation auditing, accounting treatment governance, and multi-level reconciliation against 3PL or ERP Web Service API outputs.

| Capability / Component | Browser Demo (GitHub Pages) | Free Edition: Import Margin Bridge & Deduction Recovery (`.xlsx`) | Paid Benchmark Edition: Supply Chain Benchmark & Reconciliation Toolkit (`.xlsx`) | 
| ----- | ----- | ----- | ----- | 
| **Best For** | Exploring a representative landed-cost workflow before downloading a workbook | FMCG importers, NAMs, and finance teams reconciling PO estimates, FX/logistics overruns, and retailer remittance deductions | Supply chain controllers, cost accountants, and ERP/3PL reviewers auditing shared cost allocation logic and Web Service outputs | 
| **Access & Commercial Terms** | Free interactive browser trial (no signup or installation) | **Free** Excel workbook option on the product page | **Paid** one-time purchase on the same product page (30-day money-back guarantee) | 
| **Offline Use & Privacy** | Browser-based interactive walkthrough (demo-only; use synthetic data when testing) | Runs 100% locally in Microsoft 365 / Excel 2021+ with full offline file ownership | Runs 100% locally in Microsoft 365 / Excel 2021+ with full offline file ownership | 
| **Save & Reuse Across Periods** | Session-oriented exploration only | Full local saving, repeatable monthly close files, and archived audit trails | Full local saving, repeatable case/shipment testing, and permanent audit trails | 
| **Workbook Architecture** | Simplified web demonstration logic | **5-sheet dynamic-array workbook** (`01_Rules_Mapping` to `05_Management_Summary`; no VBA) | **Untouched 7-sheet structured benchmark workbook** (`00_SETUP_PARAMS` to `06_EXECUTIVE_SUMMARY`; no VBA) | 
| **PO-to-Actual Landed Cost & FX/Logistics Variance** | Representative workflow preview | **Included** — Recalculates standard baseline (`03_Cost_Engine`) and decomposes FX, freight, duty, and port/drayage variances with zero-residual check | **Included** — Independent practitioner benchmark (`03_PRACTITIONER_CALC`) with centralized FX governance and cost-category variance diagnosis | 
| **Retailer Remittance Deduction Recovery & Margin Bridge** | — | **Included** — Normalizes Woolworths, Coles, ALDI, Kmart, Big W (or custom) deduction codes, builds dispute queues, and bridges Book $\rightarrow$ Realized $\rightarrow$ Net Effective Margin | — | 
| **Multi-Basis Shared Cost Allocation Engine** | Basic view of allocation impact | Unit-quantity allocation across verified received units | **Included** — Explicit multi-basis allocation across **Gross Weight, Volume (CBM), Commercial Value, Customs Value, and Quantity Units** | 
| **3PL / ERP Web Service API Multi-Level Reconciliation** | Limited comparison preview | — | **Included** — Reconciles practitioner benchmark vs. Web Service payloads at **Shipment, Cost-Category, and SKU levels** (`04_WEBSERVICE_RECON`) | 
| **Dual-Threshold Tolerance & Root-Cause Diagnostics** | — | Configurable variance `%` and deduction `$` thresholds + `CLAIM-UNKNOWN` flags | **Included** — Dual `TOLERANCE_ABS` (`$`) and `TOLERANCE_PCT` (`%`) exception severity flagging + structured root-cause attribution (`05_VARIANCE_DIAGNOSIS`) | 
| **Accounting Treatment Governance (Capitalize vs. Expense)** | — | Standard landed-cost component rules (tailored to Australian DAFF/ABF & retail distribution, adaptable) | **Included** — Explicit GAAP/ASC 330 or IAS 2 capitalize-vs-expense tagging per cost pool (`00_SETUP_PARAMS` & `02_COST_POOL_INPUT`) | 
| **Standalone Benchmark Dataset** | Sample illustrative scenario | Representative sample records inside the template | **Included (`Landed_Cost_Benchmark_Dataset_EN.xlsx`)** — Separate English benchmark file (externalizing `99_BENCHMARK_LIBRARY` without modifying the core workbook) with **5 core scenarios (`BM-CASE-001`–`BM-CASE-005`) + 1 added `OR` vs. `AND` tolerance probe (`BM-CASE-006`)**, column-aligned paste blocks, and independently formula-calculated expected values | 

* **Try the interactive workflow:** [Launch the Browser Demo](https://hyvoid.github.io/landed-cost-calculator-excel/)

* **Get the Free or Paid Benchmark Excel Edition:** [Select Your Edition on Theseus Workshop](https://www.theseusworkshop.com/l/adxwd?utm_source=github&utm_medium=GitHub%20README&utm_campaign=readme%20new%20launch&utm_content=landed-cost-calculator)

## What It Helps You Track

Instead of managing disconnected freight forwarder invoices, black-box 3PL outputs, customs entry sheets, and retailer remittance PDFs, this toolkit maps recurring import costing and reconciliation problems to structured analytical controls.

| Import & Supply Chain Pain Point | What the Toolkit Handles | Key KPIs & Decisions Supported | Edition | 
| ----- | ----- | ----- | ----- | 
| **Understated Standard / Estimated Landed Costs** | Independently recalculates baseline landed cost per PO and SKU from raw FX, FOB, freight, duty, and local charge rules (`03_Cost_Engine`). | Expected vs. recalculated standard landed cost (`$/unit`), baseline understatement audit flag | Free Edition | 
| **Blended FX vs. Logistics Cost Overruns** | Decomposes total shipment cost variance by isolating FX movement (budget vs. actual rate) from actual ocean freight, customs duty, and port/drayage overruns with a zero-residual check (`04_Reconciliation`). | Total landed cost variance (`$` / `%`), FX vs. freight/duty/port driver attribution, residual check | Free Edition | 
| **Cryptic Retailer Remittance & Chargeback Codes** | Normalizes fragmented deduction codes across major retail chains (Woolworths, Coles, ALDI, Kmart, Big W, or custom accounts) into commercial buckets (`01_Rules_Mapping` + `04_Reconciliation`). | Standardized deduction category (Trading Terms, Co-op, DIFOT/OTIF Fines, Ullage), `CLAIM-UNKNOWN` alerts | Free Edition | 
| **Illusory "Book Gross Margin" & Missed Claim Recoveries** | Connects book margin to realized shipment costs and post-sale deductions, flagging high-value disputable claims with owner assignments and POD checklists (`05_Management_Summary`). | Book Margin (`%`) $\rightarrow$ Realized Margin (`%`) $\rightarrow$ Net Effective Margin (`%`), recoverable dispute pool (`$`) | Free Edition | 
| **Unclear 3PL / ERP Web Service Discrepancies** | Creates an independent practitioner calculation benchmark and compares it against external Web Service outputs at Shipment, Cost-Category, and SKU levels (`03_PRACTITIONER_CALC` + `04_WEBSERVICE_RECON`). | Shipment match rate, category variance, SKU-level COGS divergence, landed-cost multiplier | Paid Benchmark | 
| **Flawed Shared Logistics Cost Allocation** | Traces whether discrepancies originate from allocating shared freight, insurance, or port pools by **Gross Weight, Volume (CBM), Commercial Value, Customs Value, or Quantity**. | Allocation-basis impact on unit landed cost and SKU-level product profitability | Paid Benchmark | 
| **Inconsistent Audit Tolerances & Accounting Treatment** | Enforces dual absolute (`$`) and percentage (`%`) exception thresholds, root-cause classification, and GAAP/ASC 330 or IAS 2 capitalize-vs-expense tagging (`00_SETUP_PARAMS`, `05_VARIANCE_DIAGNOSIS`). | Exception severity status (`MATCH` / `VARIANCE` / `CRITICAL_ERROR`), root-cause distribution, capitalized inventory vs. period expense | Paid Benchmark | 
| **Testing Edge Cases & Validating Tolerance Logic** | Ships with the standalone English benchmark library **`Landed_Cost_Benchmark_Dataset_EN.xlsx`** (preserving `99_BENCHMARK_LIBRARY` outside the core workbook), containing 5 industry test cases + 1 synthetic `OR` vs. `AND` tolerance probe (`BM-CASE-006`), paste-ready column-aligned blocks, and independently formula-calculated expected values. | Repeatable UAT verification, allocation stress-testing, and `OR` vs. `AND` threshold validation without building fixtures from scratch | Paid Benchmark | 

## Quick Start Workflow

Both Excel editions follow a structured **4-stage import costing and reconciliation workflow**: configure your rules and tolerances once, paste structured commercial and logistics source data, audit the automated calculation and reconciliation layers, and act on high-impact exceptions.

### Step 1: Configure Financial Parameters, Policies & Dictionaries

Establish your reporting controls centrally rather than hardcoding rates inside formulas:

* **In the Free Edition (`01_Rules_Mapping`):** Set the reporting period, base currency (e.g., `AUD` / `USD`), budget vs. actual FX rates, duty/FTA rates, variance tolerances, deduction dollar thresholds, and `Retailer + Raw Code` deduction mappings (including recoverability flags, owners, and required evidence).

* **In the Paid Benchmark Edition (`00_SETUP_PARAMS`):** Define the Case ID, Shipment ID, base reporting currency, inventory accounting policy (e.g., ASC 330 or IAS 2), central FX rates, the allocation-basis dictionary (Weight, CBM, Commercial Value, Customs Value, Quantity), and dual audit tolerances (`TOLERANCE_ABS` and `TOLERANCE_PCT`).

### Step 2: Import Commercial Invoices, Logistics Bills & Operational Exports

Paste structured records exported from your ERP, freight forwarder, customs broker, or retailer supplier portals (e.g., SAP, NetSuite, MYOB, Cin7, Unleashed, CBP Form 7501, DAFF/ABF entries, or 3PL Web Service payloads):

* **In the Free Edition (`02_Source_Data`):** Paste PO estimates, actual container logistics/customs bills with verified received unit quantities, and gross retailer sales plus line-item remittance deductions.

* **In the Paid Benchmark Edition (`01_SKU_MASTER_INPUT` & `02_COST_POOL_INPUT`):** Load SKU master shipment attributes (quantities, weights, CBM, invoice and customs values) and external expense pools (ocean/air freight, duties, port handling, marine insurance, brokerage) tagged with explicit allocation bases and accounting treatments. To test or validate the workbook right away without altering the core file structure, copy any scenario's **column-aligned paste blocks** from the standalone **`Landed_Cost_Benchmark_Dataset_EN.xlsx`** into `01_SKU_MASTER_INPUT`, `02_COST_POOL_INPUT`, and `04_WEBSERVICE_RECON`.

### Step 3: Run Independent Calculations & Audit Multi-Level Variances

Inspect the automated reconciliation layers before relying on summary outputs:

* **In the Free Edition (`03_Cost_Engine` & `04_Reconciliation`):** Verify recalculated standard landed costs to catch omitted baseline charges, review driver-by-driver variances (FX vs. Freight vs. Duty vs. Port), confirm the zero-residual check, and resolve any `CLAIM-UNKNOWN` retailer codes.

* **In the Paid Benchmark Edition (`03_PRACTITIONER_CALC`, `04_WEBSERVICE_RECON` & `05_VARIANCE_DIAGNOSIS`):** Compare the independent practitioner benchmark against your 3PL/ERP Web Service output across Shipment, Cost-Category, and SKU levels, inspect automated root-cause classifications for flagged exceptions, and—when running benchmark tests—verify workbook results against the **independently formula-calculated expected values** inside `Landed_Cost_Benchmark_Dataset_EN.xlsx` (including `BM-CASE-006` for probing `OR` vs. `AND` tolerance logic).

### Step 4: Turn Reconciled Variances into Commercial & Audit Decisions

Move from hunting for mismatched numbers to executing targeted operational fixes:

* **In the Free Edition (`05_Management_Summary`):** Review the **SKU Margin Bridge** (e.g., an illustrative SKU dropping from `35% Book Gross Margin` to `24% Net Effective Margin`), prioritize the **Dispute Recovery Queue**, compile POD or buyer email evidence, and initiate repricing or chargeback claims.

* **In the Paid Benchmark Edition (`06_EXECUTIVE_SUMMARY`):** Review case-level match rates, net financial variance, unit landed-cost multiplier shifts, and diagnostic root-cause breakdowns—giving finance and supply chain leads auditable evidence to correct ERP allocation policies or challenge 3PL billing logic.

> **Browser Demo vs. Workbook Workflow Note:** In the [Browser Demo](https://hyvoid.github.io/landed-cost-calculator-excel/), you can walk through a guided, representative slice of **Steps 3 and 4** using sample inputs to see how landed-cost calculation and variance reconciliation work. Full rule customization (**Step 1**), batch source-data paste-in (**Step 2**), retailer deduction recovery queues, multi-basis Web Service reconciliation, the standalone benchmark dataset (`Landed_Cost_Benchmark_Dataset_EN.xlsx`), and reusable monthly close workbooks require the corresponding **Excel Edition (`.xlsx`)**.

## The Business Logic & Methodology

Landed cost accounting is rarely undone by basic addition. The real operational challenge is **allocating shared import costs across multiple SKUs, isolating currency versus logistics drivers, reconciling external system outputs, and bridging post-sale deductions** accurately enough to govern product pricing, inventory valuation, and cash recovery.

Across its two editions, this toolkit combines five complementary analytical disciplines:

* **Independent Landed-Cost Benchmarking & Reconstruction:** Establishes a transparent, rule-driven calculation baseline rather than trusting a historical spreadsheet cell or a black-box 3PL Web Service payload.

* **Multi-Basis Cost Allocation:** Evaluates how shared freight, insurance, port handling, and brokerage pools behave under different allocation denominators—gross weight, cubic volume (CBM), commercial value, customs value, or received unit quantity.

* **Multi-Level Variance Decomposition:** Separates aggregate container totals from cost-category pools and individual SKU unit economics, isolating FX movements from operational freight, duty, and port overruns.

* **Root-Cause Attribution & Dual-Threshold Control:** Classifies discrepancies into actionable root causes (allocation-basis mismatch, cost inclusion gap, FX slip, duty assumption, or rounding tail) while auditing both absolute dollar (`$`) and percentage (`%`) thresholds.

* **Deduction Classification & Margin-Bridge Analysis:** Separates agreed commercial trading terms from potentially recoverable retail compliance fines, bridging Book Gross Margin $\rightarrow$ Realized Landed Margin $\rightarrow$ Net Effective Margin.

### The Industry Logic Behind Import Landed Costing & Reconciliation (and 4 Costly Blind Spots)

> **Core Operational Principle:** In cross-border importing and wholesale distribution, a landed cost number that reconciles cleanly at the container total—or looks healthy in a departmental spreadsheet—routinely hides severe SKU-level margin distortion once allocation bases, FX timing, and post-delivery deductions are examined together.

#### 1. The "Matching Shipment Total, Broken SKU Economics" Blind Spot *(Paid Benchmark Focus)*

* **What happens in practice:** A 3PL Web Service or ERP module is signed off because its total container landed cost (e.g., `$115,000` in `BM-CASE-002`) matches the freight and supplier invoice total exactly.

* **Why the common approach fails:** Reconciling only at the shipment aggregate hides method opacity. If the 3PL allocates a `$6,000` ocean freight pool by *Commercial Value* while company accounting policy dictates *Gross Weight* (and allocates `$3,000` of port handling by *Gross Weight* instead of *Volume*), the grand total matches to the cent—yet heavy, lower-priced SKUs are severely under-costed and light, higher-priced SKUs are over-costed.

* **The consequence:** Pricing teams discount unprofitable SKUs and overprice competitive ones while believing the ERP is "reconciled."

* **How this toolkit addresses it:** `03_PRACTITIONER_CALC` and `04_WEBSERVICE_RECON` decouple reconciliation sequentially across `Shipment total` $\rightarrow$ `Cost category pool` $\rightarrow$ `SKU allocation basis` $\rightarrow$ `Unit landed cost`, transforming *"the ERP numbers differ"* into *"the total matches, but SKU-level freight diverges because the 3PL uses Commercial Value vs. our Gross Weight policy."*

#### 2. The "Unverified Baseline & Blended Cost Overrun" Blind Spot *(Free Edition Focus)*

* **What happens in practice:** Commercial teams maintain wholesale pricing off a historical book landed cost, and when total shipment costs exceed budget, leadership tells logistics to renegotiate ocean freight rates.

* **Why the common approach fails:** Historical book cells frequently omit local port drayage or updated duty rates, while a single blended variance figure lumps unhedged FX depreciation, tariff shifts, port detention, and ocean freight hikes into one undifferentiated number.

* **The consequence:** SKUs are underpriced before containers even sail, and teams chase forwarders for currency losses—or blame FX for domestic port inflation.

* **How this toolkit addresses it:** `03_Cost_Engine` independently recalculates expected standard landed cost per PO and SKU, while `04_Reconciliation` decomposes total variance explicitly into **FX, ocean freight, customs duty, and port/drayage** drivers verified by a zero-residual check.

#### 3. The "Small Dollar Difference, Massive Percentage Distortion" (and `OR` vs. `AND` Threshold) Blind Spot *(Paid Benchmark Focus)*

* **What happens in practice:** An AP reviewer waives a `$3.00` per-unit discrepancy because the absolute dollar difference looks trivial—or an automated rule passes a `$90` SKU variance simply because it represents `0.41%` of a high-value line item.

* **Why the common approach fails:** Absolute variance without percentage context misses severe erosion on low-cost SKUs (`$3` on a `$20` SKU is `15.00%`), while loose `OR`-based tolerance rules can silently waive meaningful dollar leakage on large SKU lines when percentage variance stays below `0.50%`.

* **The consequence:** Material inventory valuation and pricing errors slip past threshold reviews in both directions.

* **How this toolkit addresses it:** The Paid Benchmark Edition evaluates both `TOLERANCE_ABS` (`$`) and `TOLERANCE_PCT` (`%`), and the standalone **`Landed_Cost_Benchmark_Dataset_EN.xlsx`** includes a dedicated synthetic tolerance probe (**`BM-CASE-006`**) specifically designed to expose `OR` vs. `AND` threshold behavior.

#### 4. The "35% Book Margin vs. 24% Net Effective Margin" Illusion *(Free Edition Focus)*

* **What happens in practice:** Sales dashboards display a healthy illustrative **35% Book Gross Margin**, while Accounts Receivable either writes off all retailer remittance deductions as routine "cost of doing business" or wastes hours disputing contractual rebates.

* **Why the common approach fails:** Raw remittance codes from Woolworths, Coles, ALDI, Kmart, and Big W mix agreed commercial rebates (trading terms, co-op funding) with disputable supply-chain penalties (DIFOT/OTIF late fines, shortage claims, carton compliance charges) under inconsistent naming conventions.

* **The consequence:** Once realized landed-cost overruns and unrecovered compliance penalties are bridged together, that "healthy" **35% book margin can fall to an illustrative 24% net effective margin**—materially changing repricing, dispute, or ranging decisions.

* **How this toolkit addresses it:** `01_Rules_Mapping` normalizes `Retailer + Raw Code` pairs with recoverability flags, owners, and POD evidence checklists, while `05_Management_Summary` bridges Book Gross Margin $\rightarrow$ Realized Landed Margin $\rightarrow$ Net Effective Margin.

### Why Understanding Landed Cost Reconciliation Is Easy — But Applying It Yourself Breaks Down

In theory, adding FOB price, freight, duty, and deductions sounds like straightforward spreadsheet math. In active import operations, ad-hoc spreadsheets break down because six operational variables move out of sync:

| Interacting Factor | What Goes Wrong in a DIY Spreadsheet / Manual Process | How This Toolkit Handles It | 
| ----- | ----- | ----- | 
| **Incompatible Cost Allocation Bases** | Shared ocean freight, insurance, and brokerage are spread with one flat percentage or hidden inside a black-box 3PL API, making SKU COGS impossible to audit independently. | Paid Benchmark Edition maps each cost pool explicitly to Gross Weight, Volume (CBM), Commercial Value, Customs Value, or Quantity and compares results against external Web Service outputs. | 
| **Budget vs. Realized FX Timing** | Quotes are locked months ahead at a budget exchange rate; ad-hoc manual conversions blur currency swings with supplier or freight changes. | Centralized FX parameter tables apply consistent rates across the entire workbook and isolate FX variance explicitly from operational logistics overruns. | 
| **Container-Level Bills vs. Received Quantities** | Ocean freight, THC, and drayage arrive as lump-sum container invoices that must be allocated across verified received units—which often differ from ordered PO quantities. | Free Edition links PO estimates to actual logistics invoices and verified received unit quantities in `02_Source_Data` so `04_Reconciliation` computes consistent per-unit realized costs. | 
| **Capitalized Inventory vs. Period Expenses** | Accountants accidentally blend capitalized inventory costs with immediate period expenses (such as abnormal demurrage or post-warehouse marketing), distorting GAAP/ASC 330 inventory valuation. | Paid Benchmark Edition enforces an explicit accounting treatment tag (`Capitalize to Inventory` vs. `Period Expense`) per cost pool inside `00_SETUP_PARAMS` and `02_COST_POOL_INPUT`. | 
| **Staggered Documents & Cryptic Retailer Codes** | POs, customs entries, drayage bills, and multi-retailer remittance advices arrive weeks apart across teams, breaking VLOOKUPs and hiding new deduction codes. | Free Edition separates raw source intake from dynamic-array calculation layers and uses composite `Retailer + Raw Code` `XLOOKUP` normalization that surfaces unmapped codes as `CLAIM-UNKNOWN`. | 
| **Reconciliation Drift & Untested Audit Thresholds** | Adding a charge line creates silent formula gaps, while teams have no standardized test suite to verify whether tolerance rules, rounding tails, or duty bases behave as intended. | Built-in zero-residual checks (Free Edition) and dual `TOLERANCE_ABS` / `TOLERANCE_PCT` rules + the standalone 6-case `Landed_Cost_Benchmark_Dataset_EN.xlsx` validation suite (Paid Benchmark Edition) enforce auditable review gates. | 

### Disconnected Spreadsheets & Black-Box Calculators vs. This Toolkit

| Real-World Challenge | Ad-Hoc Spreadsheets & Black-Box 3PL Outputs | How This Toolkit Handles It | 
| ----- | ----- | ----- | 
| **Auditing Shared Logistics Allocation** | You accept a 3PL Web Service SKU cost at face value with no independent verification of Weight vs. Value vs. CBM allocation logic. | Independent practitioner benchmark makes every allocation basis explicit and reconciles Shipment, Category, and SKU levels side-by-side *(Paid Benchmark Edition)*. | 
| **Verifying Standard Landed-Cost Baselines** | Omitted port drayage or outdated duty assumptions flow silently into wholesale price lists. | Recalculates expected landed cost from scratch per PO and SKU in `03_Cost_Engine`, flagging understated baselines before pricing reviews *(Free Edition)*. | 
| **Explaining Total Cost Overruns** | Finance sees a total dollar gap without knowing whether FX, ocean freight, duty, port handling, or allocation rules caused it. | Decomposes variances into explicit operational/FX drivers *(Free Edition)* or structured root-cause diagnostic categories *(Paid Benchmark Edition)*. | 
| **Auditing Retailer Deductions & Chargebacks** | Disputable DIFOT fines and shortage claims sit buried inside promotional rebates across inconsistent retailer remittance codes. | Normalizes codes across major retail chains, separates contractual rebates from disputable claims, and builds a prioritized dispute queue with POD checklists *(Free Edition)*. | 
| **Validating Model Behavior & Tolerance Logic** | Teams test formulas ad hoc on partial live files, missing subtle rounding tails, FX slips, or `OR` vs. `AND` tolerance loopholes. | Includes the standalone `Landed_Cost_Benchmark_Dataset_EN.xlsx` library with 6 paste-ready cases (`BM-CASE-001`–`BM-CASE-006`) and independently formula-calculated ground-truth outputs *(Paid Benchmark Edition)*. | 

## Who This Toolkit Is Built For & Supported Scenarios

### Target Roles & Workflows

* **Supply Chain & Logistics Controllers *(Paid Benchmark Edition)*:** Audit 3PL freight bills, challenge opaque Web Service API outputs, verify multi-basis shared-cost allocation rules, and validate reconciliation workflows against the standalone 6-case benchmark library.

* **Cost Accountants, Financial Controllers & FP&A Analysts *(Both Editions)*:** Ensure inventory valuation aligns with GAAP/ASC 330 or IAS 2 capitalize-vs-expense rules *(Paid Benchmark Edition)*, standardize month-end PO-to-actual landed cost reconciliations, and isolate FX variance from logistics overruns *(Free Edition)*.

* **Importers, FMCG Wholesalers & E-commerce Brand Operators *(Both Editions)*:** Protect Shopify, Amazon FBA, and wholesale product margins from hidden forwarding fees, customs duties, port drayage, and post-sale retail deductions.

* **National Account Managers (NAMs) & AR Deduction Recovery Specialists *(Free Edition)*:** Enter retailer range reviews with SKU-level margin bridges and convert raw remittance statements across **Woolworths, Coles, ALDI, Kmart, and Big W** (or custom retail accounts) into prioritized chargeback dispute queues.

* **Procurement & Sourcing Teams *(Both Editions)*:** Model true unit economics and landed-cost multipliers before issuing international Purchase Orders or negotiating wholesale price increases.

### Supported Import & Supply Chain Scenarios

1. **Multi-SKU Container Cost Allocation & 3PL/ERP Web Service Auditing *(Paid Benchmark Edition)*:** When a consolidated sea or air shipment contains diverse SKUs sharing ocean freight, brokerage, marine insurance, and port charges, run an independent practitioner benchmark—validated via `Landed_Cost_Benchmark_Dataset_EN.xlsx`—to prove whether an ERP or 3PL Web Service calculation is merely "different" or methodologically flawed.

2. **Australian & FMCG Import Variance Decomposition + Retailer Deduction Recovery *(Free Edition)*:** When overseas factory POs clear customs under FX swings, freight surcharges, and local drayage bills before shipping into major retail chains (Woolworths, Coles, ALDI, Kmart, Big W), reconcile PO estimates to realized costs, separate agreed trading terms from disputable DIFOT/shortage penalties, and trace net effective SKU margin.

3. **Wholesale Price-Increase Justification & Unit Economics Review *(Both Editions)*:** Replace vague statements about "rising import costs" with component-level, auditable landed cost evidence (FOB, FX, freight, duty, port handling, allocation basis, and net margin erosion) for buyer negotiations, SKU repricing, or delisting decisions.

### Operational Scope & Governance Boundaries

* **Jurisdiction & accounting notes:** The **Free Edition** uses default rules and terminology tailored to offshore sourcing, Australian import clearance (DAFF/ABF), and Australian national retailers; teams in other jurisdictions can adapt the currency, duty, and retailer mapping tables in `01_Rules_Mapping` after verifying local customs valuation, FTA rules, and indirect tax (GST/VAT) treatments. The **Paid Benchmark Edition** supports configurable accounting policies (such as GAAP/ASC 330 and IAS 2) and standard customs entry inputs (such as CBP Form 7501) across international trade workflows.

* **Decision-support disclaimer:** Neither workbook replaces a production ERP, statutory general ledger, licensed customs brokerage or trade compliance system, tax advisory service, or formal retailer dispute portal. They do not independently verify third-party invoices, establish legal entitlement to recover a retail deduction, or file statutory customs entries. Output accuracy depends on user-supplied source records, parameter assumptions, and applicable accounting/customs regulations.

## Technical Details

<details>
<summary>For Technical Reviewers, ERP Integrators, and Excel Practitioners</summary>

### 1. Paid Benchmark Edition Architecture (`7-Sheet .xlsx` + Standalone Benchmark Dataset)

The Paid Benchmark Edition delivers **two separate `.xlsx` files**: the untouched 7-sheet core reconciliation workbook and the standalone English benchmark dataset **`Landed_Cost_Benchmark_Dataset_EN.xlsx`**.

#### Core Workbook Data Flow (`00_SETUP_PARAMS` to `06_EXECUTIVE_SUMMARY`)

The core workbook enforces a strict one-directional data flow across seven structured worksheets so parameters are never hardcoded inside downstream calculation formulas:

```text
Commercial Invoices
3PL Freight Bills
Customs Form 7501
Purchase Orders (POs)
        |
        v
+--------------------------+
| 00_SETUP_PARAMS          |
| Global parameters        |
| FX / tolerance / policy  |
+------------+-------------+
             |
       +-----+-----+
       v           v
+-------------+ +-----------------+
| 01_SKU_     | | 02_COST_POOL_   |
| MASTER_INPUT| | INPUT           |
| Shipment/SKU| | External costs  |
+------+------+ +--------+--------+
       |                 |
       +--------+--------+
                v
     +----------------------+
     | 03_PRACTITIONER_CALC |
     | Independent benchmark|
     +----------+-----------+
                |
        +-------+--------+
        v                v
+----------------+ +-------------------+
| 04_WEBSERVICE_ | | 05_VARIANCE_      |
| RECON          | | DIAGNOSIS         |
| Multi-level    | | Root-cause review |
| reconciliation | |                   |
+-------+--------+ +---------+---------+
        |                    |
        +----------+---------+
                   v
        +---------------------+
        | 06_EXECUTIVE_SUMMARY|
        | Review / audit view |
        +---------------------+
```

| Sheet | Layer Type | Analytical Role | 
| ----- | ----- | ----- | 
| `00_SETUP_PARAMS` | Parameter / Assumption | Central control for Case ID, Shipment ID, base currency, FX rates, GAAP/ASC 330 or IAS 2 accounting policy, allocation-basis dictionary, and dual audit tolerances (`TOLERANCE_ABS`, `TOLERANCE_PCT`). | 
| `01_SKU_MASTER_INPUT` | Data Input | Structured shipment and SKU master ingestion from POs, Commercial Invoices, Packing Lists, and Customs documents. | 
| `02_COST_POOL_INPUT` | Data Input | External expense pools (ocean/air freight, duty, port handling, marine insurance, customs brokerage, disbursements) with allocation-basis and capitalize-vs-expense tags. | 
| `03_PRACTITIONER_CALC` | Benchmark Calculation | Independent practitioner landed-cost execution utilizing the explicit allocation basis mapped to each cost item. | 
| `04_WEBSERVICE_RECON` | Reconciliation | Direct variance comparison of the practitioner benchmark against Web Service API output at Shipment, Cost-Category, and SKU levels. | 
| `05_VARIANCE_DIAGNOSIS` | Root-Cause Attribution | Structured auditing of material discrepancies and classification of systemic root causes (e.g., allocation-basis mismatch, FX slip, cost inclusion difference, duty assumption, rounding tail). | 
| `06_EXECUTIVE_SUMMARY` | Presentation / Reporting | Consolidated dashboard displaying case-level match rates, net financial variance, major margin deviations, and diagnostic distribution. | 

**Key Calculated Benchmark Outputs:** Total commercial value, gross weight (KG/LBS), volumetric weight (CBM), customs value, allocated freight, allocated duty, capitalized overhead, total landed cost, unit landed cost, and landed-cost multiplier.

#### Standalone Benchmark Dataset: `Landed_Cost_Benchmark_Dataset_EN.xlsx`

To keep the core 7-sheet reconciliation workbook completely clean and untouched while preserving the full functionality of the design specification's **`99_BENCHMARK_LIBRARY`** reference sheet, the Paid Benchmark Edition delivers all benchmark test fixtures in an independent, all-English Excel file: **`Landed_Cost_Benchmark_Dataset_EN.xlsx`**.

Key structural features of `Landed_Cost_Benchmark_Dataset_EN.xlsx`:

* **Externalized `99_BENCHMARK_LIBRARY` functionality:** Keeps test data cleanly separated from your production reconciliation workbook—no extra reference tabs cluttering your audit file.
* **Column-aligned paste-ready blocks:** Every scenario is organized into paste-ready zones matching the exact column layout of `01_SKU_MASTER_INPUT` (Cols `A:L`), `02_COST_POOL_INPUT` (Cols `A:F` and `I:J`), and `04_WEBSERVICE_RECON` (Web Service Total Cost input column).
* **Independently formula-calculated expected values:** Each scenario includes ground-truth benchmark totals, SKU unit landed costs, expected variances, and audit status expectations calculated via independent Excel formulas inside the dataset file for verifiable UAT and self-auditing.
* **6 complete scenarios (5 original cases + 1 added tolerance logic probe):**

| Case ID | Scenario Name | Accounting Policy & Currencies | Simulated Web Service Defect | Key Validation Target |
| :--- | :--- | :--- | :--- | :--- |
| **`BM-CASE-001`** | **Golden Baseline Standard FCL** | ASC 330 (`USD`) | None — contains only a `$0.02` rounding tail across SKUs | Sanity check & tolerance pass verification (`100.0%` match; `$58,000.00` total) |
| **`BM-CASE-002`** | **Mixed Light / Heavy / Bulky Container** | ASC 330 (`USD`) | Freight misallocated by Commercial Value (should be Gross Weight); THC misallocated by Gross Weight (should be Volume) | Tier 1/2 totals match (`$0.00`), while Tier 3 SKU variances hit `-$3,300.00` (`-5.15%`) and `+$2,400.00` (`+14.72%`) (`0.0%` match) |
| **`BM-CASE-003`** | **Accounting Capitalization Boundary** | ASC 330 (`USD`) | Ignores `Period Expense` flag, wrongly capitalizing abnormal port demurrage (`$1,600`) and post-warehouse FBA promo labeling (`$1,200`) | GAAP/ASC 330 capitalization boundary check (`-$2,800.00` net variance; `0.0%` match) |
| **`BM-CASE-004`** | **Multi-Currency & Duty Valuation Base Mismatch** | IAS 2 (`USD` / `CNY` / `EUR`) | Duty allocated by FOB instead of Customs Value; stale CNY FX rate (`0.1450` vs. `0.1380`); EUR insurance (`€1,000`) entered 1:1 as USD | Combined `Duty Base Error: CIF vs FOB` + `FX Conversion Timing/Rate Mismatch` (`-$90.00` net variance; `+$2,368.00` max SKU outlier; `0.0%` match) |
| **`BM-CASE-005`** | **Multi-PO Composite Stress Test** | ASC 330 (`USD` / `GBP` / `CAD`) | Freight misallocated by Volume instead of Gross Weight + unit cost rounded to 2 decimals before multiplying by `20,000` units | Mixed `Basis Mismatch: Weight vs Volume` + `Rounding & Decimal Tail Variance` (`+$87.80` tail on `SKU-P502`; `20.0%` match) |
| **`BM-CASE-006`** | **Tolerance Logic Probe (`OR` vs. `AND`)** *(Added — not in original source document)* | Synthetic probe (`USD`) | Synthetic defect: one SKU differs by **`$90` (`0.41%`)**, another SKU differs by **`$300` (`1.07%`)** | Explicitly tests whether dual-threshold tolerance evaluation enforces `OR` vs. `AND` logic (with `$1.00` / `0.50%` thresholds, the `$90 / 0.41%` SKU exposes the exact behavioral difference between `OR` and `AND`) |

#### Allocation Basis Reference & Dual-Threshold Reconciliation Logic

| Cost Allocation Basis | Dependent SKU Measure | 
| ----- | ----- | 
| **Gross Weight** | Total physical gross weight | 
| **Volume (Dim Weight)** | Total cubic meters (CBM) | 
| **Commercial Value** | Total purchase invoice value | 
| **Customs Value** | Total declared dutiable value | 
| **Quantity Units** | Total item count | 

**Illustrative Allocation Trap (Matching Total, Distorted SKUs):**

| Metric | Practitioner Benchmark (Gross Weight) | 3PL Web Service (Commercial Value) | 
| ----- | ----- | ----- | 
| Total freight pool | `$10,000` | `$10,000` | 
| Total landed cost | `$60,000` | `$60,000` | 
| **SKU A landed cost** | **`$18.00/unit`** | **`$16.40/unit`** | 
| **SKU B landed cost** | **`$42.00/unit`** | **`$45.20/unit`** | 

**Illustrative Dual-Threshold Sensitivity (`TOLERANCE_ABS` + `TOLERANCE_PCT`):**

| Benchmark Unit Cost | Absolute Variance | Percentage Variance Impact | 
| ----- | ----- | ----- | 
| `$1,000` | `$3` | `0.30%` (Negligible) | 
| `$100` | `$3` | `3.00%` (Noticeable) | 
| **`$20`** | **`$3`** | **`15.00%` (Critical Margin Threat)** | 

### 2. Free Edition Architecture (`5-Sheet .xlsx` — PCRA Margin Bridge & Deduction Recovery)

The Free Edition uses five sheets and a one-way dynamic-array flow from configuration and source intake to baseline recalculation, variance/deduction reconciliation, and executive margin reporting:

```text
01_Rules_Mapping -------+
   | parameters/rules   | validation and lookups
   v                    v
02_Source_Data ------> 03_Cost_Engine
   |                         | recalculated baseline
   +---------------------+---+
                         v
                 04_Reconciliation
                  | variance + claims
                  v
                05_Management_Summary
```

| Sheet | Role | Main Inputs or Outputs | 
| ----- | ----- | ----- | 
| `01_Rules_Mapping` | Parameter and mapping control | Base currency, reporting period, budget/actual FX rates, tolerances, duty/FTA mappings, retailer deduction dictionaries, validation lists. | 
| `02_Source_Data` | Source-data intake | PO and estimated costs; actual shipment freight, duty, port/drayage charges and received quantity; retailer invoices, billed quantities, and deductions. | 
| `03_Cost_Engine` | Landed-cost recalculation | Recalculated FOB value, standard duty, expected landed cost, baseline variance, audit status. | 
| `04_Reconciliation` | Cost variance and deduction review | Actual landed cost per unit, total variance, driver components (FX, freight, duty, port), residual check, normalized deduction category, recovery flag, status, evidence guidance. | 
| `05_Management_Summary` | Decision view | Net sales, margin bridge stages, margin erosion, high-impact SKU exceptions, retailer deduction and dispute recovery summaries. | 

**Core Data Groups (29 Input Fields `In-01` to `In-29`, 21 Key Outputs `Out-01` to `Out-21`):**

* `Table_FX`: currency code, budget FX rate, actual FX rate, and calculated FX movement.

* `Table_Duty`: category, HS-code prefix, default duty rate, and FTA duty rate.

* `Table_Deductions`: retailer, raw deduction code, normalized category, commercial classification, recoverability flag, action owner, and required evidence.

* `Table_PO_Est`: PO/SKU identity, ordered quantity, currency, FOB unit price, estimated freight, estimated duty rate, estimated other landed cost, and book landed cost.

* `Table_Actual_Logistics`: PO/shipment reference, actual freight, duty, port/drayage costs, and received quantity.

* `Table_Retail_Deductions`: retailer invoice and deduction records, including raw codes and amounts.

#### Formula Reference (Free Edition)

```text
Recalculated FOB (base currency) = FOB unit price * selected FX rate
Recalculated duty = recalculated FOB * applicable duty rate
Recalculated landed cost per unit
  = recalculated FOB + estimated freight per unit
    + recalculated duty + estimated other landed cost
Baseline variance = recalculated landed cost - book landed cost
```

```text
Total cost variance
  = (actual landed cost per unit - expected landed cost per unit) * actual received quantity

Freight variance = (actual freight per unit - estimated freight per unit) * actual received quantity
Duty variance    = (actual duty per unit - expected duty per unit) * actual received quantity
FX variance      = FOB amount * (actual FX rate - budget FX rate) * actual received quantity
Port variance    = (actual port cost per unit - estimated other landed cost) * actual received quantity

Residual = total variance - sum of mapped variance components
```

*Note:* A zero residual is an internal arithmetic control, not proof that source documents or economic attributions are error-free. If actual FOB price differs from expected FOB price, introduce a distinct expected FOB field or price-adjustment line to capture purchase-price variance separately.

```excel
=D15:D20-C15:C20
=SORT(UNIQUE(FILTER(A15:A20,A15:A20<>"")))
```

```text
Net sales = gross billed revenue - contractual rebates
Book gross margin = net sales - standard landed cost
Realized margin = book gross margin - landed-cost variance
Net effective profit = realized margin - non-rebate deductions
Net effective margin = net effective profit / net sales
Margin erosion = book gross margin rate - net effective margin rate
```

The Free Edition uses `XLOOKUP`, `LET`, `FILTER`, `SORT`, `UNIQUE`, `TRIM`/`UPPER`, `HSTACK`, `BYROW`, `LAMBDA`, and `CHOOSEROWS` to build composite `Retailer + Raw Code` lookups, flag unmapped codes explicitly as `CLAIM-UNKNOWN`, and prioritize qualifying flagged deductions above `Param_Tol_Deduct`.

#### Illustrative Calculation Example (Free Edition)

Assume one SKU has the following illustrative per-unit inputs across `1,000` received units:

| Item | Amount | 
| ----- | ----- | 
| FOB unit price | `US$10.00` | 
| Budget FX rate / Actual FX rate | `A$1.50` / `A$1.55` per `US$1` | 
| Estimated freight / duty rate (`5%`) / other landed cost | `A$1.20` / `A$0.75` / `A$0.60` | 
| Actual freight / duty / port & drayage | `A$1.60` / `A$0.85` / `A$0.90` | 

* **Estimated baseline:** `A$15.00 (FOB) + A$1.20 + A$0.75 + A$0.60 = A$17.55/unit`.

* **Actual realized cost:** `A$15.50 (FOB at A$1.55) + A$1.60 + A$0.85 + A$0.90 = A$18.85/unit`.

* **Total variance:** `+A$1.30/unit` (`+A$1,300` across `1,000` units), exceeding an example `A$500` absolute review threshold.

* **Driver breakdown:** FX `+A$0.50` + Freight `+A$0.40` + Duty `+A$0.10` + Port/Drayage `+A$0.30` = `+A$1.30/unit` (`Residual = A$0.00`).

### 3. Browser Demo Technical Scope

The GitHub Pages [Browser Demo](https://hyvoid.github.io/landed-cost-calculator-excel/) is a lightweight client-side walkthrough built to demonstrate the core landed-cost calculation and variance reconciliation flow on representative inputs. It intentionally omits the full 5-sheet and 7-sheet Excel architectures, multi-thousand-row batch intake, editable lookup/retailer dictionaries, multi-basis Web Service reconciliation tabs, the standalone `Landed_Cost_Benchmark_Dataset_EN.xlsx` test suite, and local workbook persistence provided by the `.xlsx` editions.

### 4. Operating Requirements, Validation Rules & Troubleshooting

* **Excel Version:** Microsoft 365 or Excel 2021+ is required for dynamic-array functions (`FILTER`, `XLOOKUP`, `SORT`, `UNIQUE`, `LET`, `HSTACK`, `BYROW`, `LAMBDA`, `CHOOSEROWS`). Older Excel versions may display `_xlfn.` errors.

* **No VBA Dependency:** Both Excel editions and the standalone benchmark dataset are 100% formula-driven with no VBA macros.

* **Data Scale (Free Edition Reference):** Recommended up to ~10,000 PO rows and ~50,000 logistics/deduction records per reporting period file (100,000 rows upper compatibility boundary; split into separate period workbooks beyond that scale).

* **Input Handling:** Always paste values into designated source-data tables; never overwrite formula anchor cells or obstruct dynamic-array spill ranges.

| Symptom | Likely Cause | First Response | 
| ----- | ----- | ----- | 
| `#SPILL!` | A value or note blocks a dynamic-array output range | Clear the obstructing cell without deleting the formula anchor | 
| Changes do not recalculate | Excel calculation mode is set to Manual | Switch calculation to Automatic or press `F9` | 
| `CLAIM-UNKNOWN` or `#N/A` | Retailer/code pair or currency/allocation code is missing from the dictionary | Add and review the mapping in `01_Rules_Mapping` (Free) or `00_SETUP_PARAMS` (Paid) | 
| `####` in amount cells | Column width is too narrow | Auto-fit the column width | 
| Non-zero variance residual / unexpected mismatch | Missing charge, quantity mismatch, or incompatible allocation basis | Check source invoices, received quantity, and allocation-basis alignment | 

</details>

## Questions, Feedback & Ongoing Product Updates

This product is maintained and improved through practical use and user feedback. If you use either edition of the toolkit, you can ask questions, suggest improvements, report issues, or follow product updates through the links below.

* **Questions & workflow fit:** [Ask a question](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/questions)

* **Ideas & improvements:** [Suggest an improvement](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/ideas)

* **Report a bug or issue:** [Open the product issue form](https://github.com/HyVoid/landed-cost-calculator-excel/issues/new?template=bug-report.yml) *(use the **Report a bug** issue form in this repository and include the edition/workbook version, affected sheet or workflow area, expected vs. actual result, and reproducible steps)*

* **Product updates & changelog:** [Follow product updates](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/product-updates)

*Privacy & data handling notice: Please use synthetic or adequately de-identified examples only. Do not publish raw workbooks, ERP exports, commercial invoices, packing lists, purchase orders, customs entries, freight bills, 3PL Web Service API credentials or payloads, supplier rates, retailer remittance files, proof-of-delivery (POD) documents, counterparty deduction codes, real SKU profitability, or personal information in public GitHub issues or discussions. For the browser demo, do not infer data storage, transmission, or retention behavior from the user interface alone—check the current implementation before testing and use synthetic data whenever uncertain.*

## About Theseus Workshop

**Practical Tools for Clearer Business Decisions.**

Theseus Workshop turns recurring operational and industry logic into editable, unlocked Excel workbooks and operational guides. We build focused spreadsheet systems for teams and independent operators who need traceable calculations in familiar tools.

- **Get this workbook (Free Edition & Paid Benchmark Edition):** [View Landed Cost Benchmark & Reconciliation Tool in the Workshop](https://www.theseusworkshop.com/l/adxwd?utm_source=github&utm_medium=GitHub%20README&utm_campaign=readme%20new%20launch&utm_content=landed-cost-calculator)
- **Explore all nine domains on GitHub:** [Business Decision Toolbox](https://github.com/HyVoid/business-decision-toolbox)
- **Publisher standards and background:** [About Theseus Workshop](https://github.com/HyVoid/HyVoid)

### Companion Tools

Explore adjacent workbooks in the Theseus Workshop catalog that support related stages of cross-border sourcing, logistics costing, wholesale pricing, and cash management:

* [**B2B-Distribution-Pricing**](https://github.com/HyVoid/B2B-Distribution-Pricing) — Calculate SKU-level landed costs, cost-to-serve, and pocket-margin price waterfalls to simulate cross-border wholesale profitability.

* [**Multi-Currency-Trade-Financial-Analyzer**](https://github.com/HyVoid/Multi-Currency-Trade-Financial-Analyzer) — Measure multi-currency trade profitability across cross-border operations after currency effects.

* [**freight-forwarder-job-costing-excel**](https://github.com/HyVoid/freight-forwarder-job-costing-excel) — Measure booking-level freight profitability by reconciling revenue, COGS, bank fees, and container costs across mixed-currency transactions.

* [**cross-entity-logistics-console**](https://github.com/HyVoid/cross-entity-logistics-console) — Consolidate customs clearance and fleet execution data into a single container-level profitability view.

* [**Warehouse-Billing-tracker**](https://github.com/HyVoid/Warehouse-Billing-tracker) — Calculate warehouse storage, handling, and transport charges into auditable customer billing statements.

* [**food-manufacturing-cost-calculator**](https://github.com/HyVoid/food-manufacturing-cost-calculator) — Allocate factory labor, utilities, overhead, and material costs to every SKU for true unit manufacturing economics.

* [**E-commerce-Profit-Margin**](https://github.com/HyVoid/E-commerce-Profit-Margin) — Reconstruct true order-level profitability by reconciling sales payouts, shipping costs, payment fees, and marketplace commissions across multi-channel e-commerce operations.

* [**rolling-cashflow-forecast**](https://github.com/HyVoid/rolling-cashflow-forecast) — Forecast future liquidity under changing operational, purchasing, and financial assumptions.

## License

The documentation and browser demo files hosted in this GitHub repository are licensed under the **Apache License 2.0**. See the [Apache License 2.0 text](https://www.apache.org/licenses/LICENSE-2.0) for the full license terms.

*Note on Excel workbook deliverables:* The downloadable **Free Edition** and **Paid Benchmark Edition** Excel workbooks (`.xlsx`), along with the standalone benchmark dataset (`Landed_Cost_Benchmark_Dataset_EN.xlsx`) distributed through Theseus Workshop, are separate deliverables governed by their applicable access and usage terms on the product page rather than the repository's Apache 2.0 license.

## Keep Thinking with Theseus Workshop

Every repository in Theseus Workshop documents the logic behind a recurring operational decision. Pick up where it helps most:

1. **Put this method to work:** [View Landed Cost Benchmark & Reconciliation Tool in the Workshop](https://www.theseusworkshop.com/l/adxwd?utm_source=github&utm_medium=GitHub%20README&utm_campaign=readme%20new%20launch&utm_content=landed-cost-calculator) to compare the Free Edition and Paid Benchmark Edition, inspect workbook previews, and download the editable Excel workbook.
2. **Read the logic behind the numbers:** [Explore the Journal](https://blog.theseusworkshop.com/) for operational guides on calculation rules, assumptions, and decision trade-offs.
3. **Look through other operational domains:** [Browse the Workshop](https://theseusworkshop.com/) to inspect editable workbooks and free starter sheets across nine domains. Buying is optional.
4. **Follow for the long term:** [Subscribe by email](https://theseusworkshop.com/subscribe) or follow the [RSS feed](https://blog.theseusworkshop.com/feed.xml) for quiet notes on new operational guides, free starter sheets, and domain workbooks.

---

**Theseus Workshop**  
*Stay Curious. Choose Thoughtfully. Deliver Reliably.*

Build the judgment everyday work rarely teaches.  
**Keep thinking with Theseus Workshop.**
