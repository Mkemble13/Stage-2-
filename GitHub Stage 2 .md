## **FX Hedge Model: Technical Specification (Stage 2\)**

**Prepared for: U.S. Tech Services Inc. – FX Hedge Model** 

**Date:** November 7, 2025 

### **1\. Problem Statement**

U.S. Tech Services Inc. is scheduled to receive a **€12,500,000** payment in 12 months from a European client. Since the firm reports in U.S. dollars, this euro-denominated receivable creates **FX translation risk**. A weakening of the EUR/USD exchange rate before conversion would reduce the dollar value received.

* **Current Value:** At the 1-year forward rate of **1.0910 EUR/USD**, the receivable is valued at approximately **$13.64 million**.  
* **Risk Example:** A 5% depreciation of the euro (from 1.09 to about 1.04) would reduce cash inflows by over **$650,000**, directly impacting FY2026 revenue and cash flow forecasts.

**Objective:** Define the structure, inputs, and calculation flow for a hedge model to evaluate three alternative hedging strategies:

1. **Forward Contract**   
2. **Money Market Hedge**   
3. **EUR Put Option Hedge** 

The model's output will enable the Treasury team to compare hedge effectiveness, cost, and USD certainty for recommendations.

---

### **2\. Inputs (Known Variables)**

The model relies on the following known variables, which will be editable by the user in Stage 3

| Variable | Value | Units | Source / Assumption |
| :---- | :---- | :---- | :---- |
| **EUR Receivable Amount** | €12,500,000 | EUR | Contracted customer payment  |
| **Time to Receipt** | 12 months | Years | Contract terms  |
| **Spot Rate (Today)** | 1.0850 | USD per EUR | Bloomberg placeholder  |
| **1-Year Forward Rate** | 1.0910 | USD per EUR | Market quote  |
| **USD 1-Year Interest Rate** | 4.75% | Annual % | Fed H.15 placeholder  |
| **EUR 1-Year Interest Rate** | 3.25% | Annual % | ECB placeholder  |
| **EUR Put Option Premium** | $0.017 | USD per EUR | Dealer quote  |
| EUR Call Option Premium (for collar, if tested) | $0.022 | USD per EUR | Dealer quote  |
| Option Maturity | 12 months | Years | European-style assumption  |
| Transaction Costs | 0 | USD | Simplified assumption  |
| Corporate Tax Effects | Ignored | – | Not modeled in Stage 2  |

---

### **3\. Assumptions & Constraints**

* **Interest Rates:** Use a simple annualized **ACT/360 basis** with no compounding beyond a 1-year horizon.  
* **Hedge Ratio:** Forward and Money Market hedges are assumed to be **fully notional-matched** (100% hedge ratio).  
* **Options:** Assumed **European style**, exercised only at maturity.  
* **Modeling Simplifications:** The model assumes **no credit spreads, margin requirements, or bid-ask adjustments**.  
* **Scope:** No early termination, rollover, or restructuring mechanics are modeled.  
* **Evaluation Basis:** Hedging evaluation focuses on **cash-flow certainty** and is performed in **nominal USD terms** (not discounted). Accounting treatment (ASC 815\) is deferred to a later stage.

---

### **4\. Calculation Flow**

4.1 Forward Hedge 

* Lock in a forward contract today at **1.0910 USD/EUR**.  
* **USD Proceeds at Maturity:** €12,500,000 × 1.0910.  
* **Cost/Outcome:** No premium or financing cost; the outcome is **constant** regardless of the spot rate at maturity

4.2 Money Market Hedge 

1. **Calculate Present Value (PV) of EUR:** $PV(€) \= €12,500,000 \\ (1 \+ {EUR rate})$.  
2. **Today:** Borrow the PV amount in euros and convert the borrowed euros to USD at the **spot rate (1.0850)**.  
3. **Invest:** Invest the USD proceeds at the **U.S. interest rate** for 1 year.  
4. **At Maturity:** The EUR receivable repays the euro loan, and the maturing USD deposit represents the hedge value.

4.3 Options Hedge (Long EUR Put) 

* **Action:** Purchase a put option to sell €12.5M at the chosen strike (assume strike near forward).  
* **Premium Cost:** Premium paid today \= €12.5M × $0.017 \= **$212,500**.  
* **Payoff at Maturity:**  
  * If spot \< strike → **Exercise put**, receive strike × €12.5M in USD.  
  * If spot \> strike → **Let option expire**, convert at spot, keeping the upside.  
* **Net Payoff:** USD received – premium cost.  
* **Breakeven FX Level:** $\\text{strike} – (\\text{premium} \\div \\text{notional EUR})$.

---

### **5\. Outputs & Metrics**

Tables 

* Side-by-side hedge comparison (Forward vs. MM vs. Option).  
* Net USD proceeds under three spot rate scenarios: **−5%, base, and \+5%**.  
* Premium/financing cost summary.

Charts 

* Payoff diagram of the **EUR put hedge vs. the unhedged exposure**.  
* Scenario bar chart showing **USD outcomes** for all hedges.  
* Sensitivity table heatmap (X \= spot rate, Y \= hedge type).

Key Metrics 

* **Hedge Certainty Band** (range between min and max USD outcomes).  
* **Cost to Hedge** (premium or interest differential).  
* **Dollar at Risk** if unhedged vs. hedged.  
* **Option Breakeven FX Rate**.

---

### **6\. Sensitivity & Scenario Plan**

The model will test hedge performance across the following scenarios:

| Scenario | EUR/USD at Maturity | % Move |
| :---- | :---- | :---- |
| **Bear Case** | Spot – 5% | EUR depreciation  |
| **Base Case** | Forward-implied rate (1.09) | No change  |
| **Bull Case** | Spot \+ 5% | EUR appreciation  |

**Optional Stress Tests**:

* ±10% spot moves.  
* Interest rate shift of ±100 bps.  
* Option strike adjustments (ATM, 2% OTM, 5% OTM).

Outputs will be visualized using a data table with conditional formatting, a payoff curve for the option hedge, and a tornado chart showing sensitivity ranking.

---

### **7\. Limitations & Stage 3 Setup**

Excluded from Stage 2 

* Hedge accounting (OCI vs P\&L timing).  
* Counterparty credit risk / CSA margining.  
* Transaction fees, bid-ask spreads.  
* Multi-period rolling hedge structures.  
* Probability-weighted FX forecasts.

Stage 3 Excel Build Will Add 

* Full input sheet with rate overrides.  
* Automatic forward-parity cross-check.  
* Scenario toggle \+ dynamic charting.  
* VBA or formula-driven payoff engine (if required).  
* Recommendation output tab for the final report.

