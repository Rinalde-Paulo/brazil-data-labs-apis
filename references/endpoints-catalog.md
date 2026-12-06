# Brazil Data Labs — Complete Regulatory & Financial Endpoint Reference

## 1. Unified RapidAPI Enterprise Suite
- **Portal & Subscriptions:** https://rapidapi.com/RinaldedePaulo/api/brazil-global-regulatory-eudr-sec-cnpj-suite
- **Interactive OpenAPI / Swagger UI:** https://rinalde-paulo.github.io/brazil-data-labs-apis/
- **GitHub Repository:** https://github.com/Rinalde-Paulo/brazil-data-labs-apis

## 2. Recommended Compliance Output Workflow for AI Agents
When presenting regulatory, KYB, or ESG screening results to end users:
1. **Cite Official Source & Timestamp:** Always preserve the `sourceRegistry`, `fetchedAt`, and official document identifiers (`CNPJ`, `LEI`, `CIK`, `Auto de Infracao`, or `SDN UID`) returned in the JSON payload.
2. **Distinguish Zero Hits vs. Positive Matches:** Clearly separate clean verifications (`0` active sanctions/embargoes found) from flagged compliance alerts.
3. **Corporate Data Scope:** All endpoints process strictly public institutional, corporate (*Pessoa Juridica*), geospatial, and government regulatory records in compliance with LGPD and GDPR transparency principles.

## 3. Extended 80+ API Ecosystem Slugs (`brazil-data-labs/<slug>`)

### Brazil Corporate, Financial, Tax & ESG
- `brazil-cnpj-corporate-kyc` — CNPJ B2B Leads: Corporate Email, Phone, WhatsApp & QSA
- `brazil-eudr-geospatial-dds` — EUDR Geospatial Polygon & Deforestation DDS Auditor
- `brazil-ibama-esg-compliance` — IBAMA Environmental Embargoes & Deforestation Fines
- `brazil-cgu-anticorruption-kyc` — CGU Anti-Corruption Sanctions (CEIS, CNEP, CEPIM)
- `brazil-cgu-pep-screening` — Politically Exposed Persons (PEP) & Civil Servant Debarments
- `brazil-mte-slave-labor-list` — Ministry of Labor Forced/Slave Labor Dirty List (*Lista Suja*)
- `brazil-b3-corporate-balance-sheets-dfp` — B3 / CVM Annual Financial Statements (DFP)
- `brazil-b3-quarterly-earnings-itr` — B3 / CVM Quarterly Earnings (ITR)
- `brazil-b3-cash-flow-dividends-dfc` — B3 / CVM Cash Flow & Capex Statements (DFC)
- `brazil-b3-controlling-shareholders-fre` — B3 / CVM Controlling Shareholders & Executive Pay (FRE)
- `brazil-b3-material-facts-filings-ipe` — B3 / CVM Material Facts & M&A Filings (IPE)
- `brazil-bacen-credit-interest-spreads-macro` — Central Bank of Brazil Credit Spreads & Macro Series
- `brazil-ans-healthcare-insurers-kyc` — ANS Private Healthcare Insurers Registry (CADOP)
- `brazil-cvm-securities-kyc` — CVM Securities Participants & Judicial Recovery

### United States Regulatory, Wall Street, Defense & Healthcare
- `us-ofac-state-dept-sanctions-war-aml` — US Treasury OFAC SDN & State Dept Export Sanctions
- `us-sec-wall-street-13f-institutional-funds` — US SEC Form 13F Institutional Holdings
- `us-fda-510k-medical-device-clearances` — US FDA 510(k) Premarket Medical Device Clearances
- `us-fda-adverse-drug-events-faers` — US FDA FAERS Pharmacovigilance & Recalls
- `us-clinicaltrials-biotech-pharma-pipeline` — ClinicalTrials.gov Biotech & Pharma Pipeline
- `us-cisa-kev-cybersecurity-vulnerabilities` — US CISA Known Exploited Vulnerabilities (KEV)
- `us-dod-pentagon-defense-contracts` — US DoD Military Procurement Contracts
- `us-epa-echo-environmental-violations` — US EPA ECHO Industrial Compliance & Fines
- `us-ferc-eia-power-grid-energy` — US Energy Grid & Generation Intelligence
- `us-uspto-ai-deep-tech-patents` — US Patent & Trademark Office Deep-Tech Filings

### Global KYB, Trade, Macro & Supply Chain
- `global-lei-corporate-kyc-ubo` — Global GLEIF Legal Entity Identifier (3M+ Entities)
- `global-gleif-parent-subsidiary-corporate-tree` — Global Ultimate Beneficial Ownership & Corporate Trees
- `global-bis-export-control-entity-list` — US BIS Dual-Use & Export Control Entity List
- `global-world-bank-macro-sovereign-risk` — World Bank Sovereign Risk & Macroeconomic Indicators
- `global-defillama-tvl-institutional-yields` — Institutional DeFi TVL, RWA & Stablecoin Liquidity
- `global-earthquake-usgs-mining-catastrophe-risk` — USGS Seismic & Mining Asset Catastrophe Risk
