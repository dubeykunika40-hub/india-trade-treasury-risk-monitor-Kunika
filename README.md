# India's Trade & Treasury Risk Monitor (Group 6 – Individual Capstone)

**Student Name:** Kunika  
**Roll Number:** 2620982623  
**Course:** MBA Applied Finance – Generative AI & Data Analytics  
**Group:** Group 6 (Individual Capstone Repository)  
**Submission Date:** 24 December 2026  

## 1. Project Overview
This individual capstone repository integrates India’s macroeconomic external-sector indicators—merchandise and services trade flows, USD/INR spot and volatility, foreign exchange reserves, and macro variables (Brent crude, inflation, repo rate, US 10-year yields)—into a corporate treasury risk monitoring framework covering **68 months (April 2021 – November 2026)**. My individual case study translates these macro trends into firm-level FX exposure management and hedging triggers for a hypothetical unhedged USD 100,000 corporate payable.

## 2. Objectives
* Analyze India’s merchandise and services exports, imports, and trade balances across FY2021-22 to FY2026-27 (partial year).
* Measure how effectively India’s services trade surplus offsets merchandise trade deficits.
* Track USD/INR directional depreciation, annualised volatility, and 3-month forward premiums.
* Evaluate foreign exchange reserves and import cover as country-level external liquidity buffers.
* Examine descriptive correlations between FX movements and macroeconomic indicators.
* Stress-test a hypothetical unhedged USD 100,000 payable across ±1%, ±3%, and ±5% exchange rate shocks.

## 3. Verified Data Sources
* **Merchandise Trade:** [DGCI&S](https://www.dgciskol.gov.in/), [Ministry of Commerce](https://commerce.gov.in/), and [TRADESTAT](https://tradestat.commerce.gov.in/) (including PIB Release dated 14 December 2026)
* **Services Trade, FX Rates, Reserves, NEER/REER, Forward Premium, Repo Rate:** [RBI DBIE](https://data.rbi.org.in/) and [Reserve Bank of India](https://www.rbi.org.in/)
* **CPI Inflation:** [MoSPI](https://www.mospi.gov.in/)
* **WPI Inflation:** [Office of Economic Adviser](https://eaindustry.nic.in/)
* **Brent Crude Oil:** [US EIA](https://www.eia.gov/)
* **US 10-Year Treasury Yield:** [US Treasury](https://home.treasury.gov/)

## 4. NotebookLM Workspace
* **Individual NotebookLM Link:** [India Trade & Treasury Risk Monitor – Kunika](https://notebooklm.google.com/notebook/d6704039-dc74-45f2-ae91-35a7d1002971)

## 5. Repository Deliverables
* `G6_2620982623_Kunika_Report.pdf` — Individual Capstone Project Report (Case Study)
* `G6_2620982623_Kunika_Colab.ipynb` — Group Google Colab Analysis Notebook
* `G6_2620982623_Kunika_PPT.pptx` — Group Capstone Presentation
* `G6_2620982623_Kunika_PromptLog.pdf` — Group Prompt Engineering Log & AI-Use Declaration

## 6. Tools Used
* **Python (Google Colab):** `pandas`, `numpy`, `matplotlib`
* **Microsoft Excel / Google Sheets:** Dataset structuring and financial-year verification
* **NotebookLM:** Individual source synthesis and topic overview
* **Perplexity / Google Search:** Authentic dataset discovery and source URL verification
* **GitHub:** Version-controlled portfolio and capstone submission

## 7. Key Findings
* **Data Audit Discipline:** Zero missing cells or duplicate months; exact `0.00` reconciliation on trade balances. Flagged a methodological discrepancy between supplied import cover (`0.92` months median) and simplified import cover (`10.99` months median) for official RBI verification, and noted that November 2026 services trade figures are provisional estimates per the PIB Release.
* **Widening Trade Imbalance:** Monthly merchandise deficit peaked at **-$49.63bn** in November 2026 while the services offset declined to **32.4%** (down from `101.56%` in March 2026).
* **Currency & Volatility Pressure:** USD/INR average spot rose from **74.52** (Apr 2021) to **93.53** (Nov 2026; closing spot **94.04**), with annualised volatility climbing to **4.77%** by November 2026.
* **External Liquidity:** FX reserves reached **$747.01bn** in November 2026, though simplified merchandise import cover tightened to **8.15 months**.
* **Macro Co-Movements:** Monthly FX changes correlated most strongly with Brent crude (`0.38`) and WPI inflation (`0.32`).
* **Corporate FX Sensitivity (USD 100,000 Payable):** Baseline cost is **INR 9,404,000** at 94.04. A **+3% to +5%** rupee depreciation increases cash outflow by **INR 2.82 lakh to INR 4.70 lakh**, compared to an average 3-month forward premium of **2.06%**.

## 8. Recommendations
1. **Tiered Forward Hedging:** Lock in forward cover for near-term USD payables as volatility rises (`4.77%`) while 3-month forward premiums remain near ~2%.
2. **Macro Early-Warning Triggers:** Tighten corporate hedge ratios when Brent crude spikes, services offset falls below 50%, or simplified import cover drops below 9 months.
3. **Separate Sovereign vs. Corporate Liquidity:** Treat national FX reserves (`$747.01bn`) as a macro stability indicator rather than a substitute for firm-level liquidity and credit lines.

## 9. Individual Contribution
* Conducted independent source verification and built an individual NotebookLM research workspace for external-sector indicators.
* Authored an original individual case-study report translating Group 6’s macroeconomic notebook into a corporate treasury FX risk and hedging framework.
* Audited data consistency (stock vs. flow discipline, partial-year FY2026-27 isolation, provisional estimate identification, and import-cover discrepancy flagging) and structured the public GitHub portfolio.

## 10. Skills Acquired
* Financial time-series data auditing and stock-vs-flow validation in Python (`pandas`, `numpy`).
* Macroeconomic and treasury risk interpretation (trade balances, FX volatility, forward premiums, and reserve adequacy).
* Corporate FX exposure stress-testing and scenario modelling.
* AI-assisted research synthesis, prompt verification, and technical portfolio documentation on GitHub and NotebookLM.
