# 🌎 Brazil Data Labs — Official Regulatory, EUDR, SEC, Sanctions & B2B CNPJ APIs (REST & MCP)

[![Live REST & MCP APIs](https://img.shields.io/badge/Live_APIs-80%2B_Production_Endpoints-0284c7?style=for-the-badge)](https://apify.com/brazil-data-labs)
[![MCP Compatible](https://img.shields.io/badge/MCP-Claude_%7C_Cursor_%7C_OpenAI-10b981?style=for-the-badge)](https://mcp.apify.com)
[![OpenAPI 3.0](https://img.shields.io/badge/OpenAPI-3.0.3_Specs_Included-f59e0b?style=for-the-badge)](./openapi/)

**Production-grade REST JSON APIs and Model Context Protocol (MCP) tools** connecting AI Agents, fintechs, agribusiness commodity traders, hedge funds, and compliance teams directly to **official Brazilian, US, and Global government open data**.

- **Zero HTML scraping fragility:** Direct WFS geospatial layers, XBRL financial feeds, and official government open-data registries.
- **100% LGPD & GDPR Corporate Focus:** Built strictly on public corporate (*Pessoa Jurídica*), regulatory, and institutional records.
- **Instant AI Agent Integration:** Every API works natively as an **MCP Tool** in Claude Desktop, Cursor, Windsurf, LangChain, and OpenAI Agents SDK.

---

## 🔥 Top 10 Flagship B2B APIs (OpenAPI 3.0 + MCP)

| # | API Name | Live Endpoint & Docs | OpenAPI 3.0 Spec | Primary Use Case |
| :--- | :--- | :--- | :--- | :--- |
| **01** | **Brazil EUDR Deforestation & Geospatial Polygon DDS API** | [Try Live API](https://apify.com/brazil-data-labs/brazil-eudr-geospatial-dds) | [`openapi.json`](./openapi/01-brazil-eudr-geospatial-dds.openapi.json) | Audit Brazilian farm coordinates (Lat/Lon), GeoJSON polygons & exporter CNPJs against live INPE PRODES/DETER deforestation, FUNAI Indigenous Lands & ICMBio embargoes for EU Regulation 2023/1115 (EUDR). |
| **02** | **Brazil CNPJ B2B Leads, Corporate Email, Phone, WhatsApp & QSA API** | [Try Live API](https://apify.com/brazil-data-labs/brazil-cnpj-corporate-kyc) | [`openapi.json`](./openapi/02-brazil-cnpj-corporate-kyc.openapi.json) | Enrich Brazilian companies (CNPJ) in real time with verified corporate emails, E.164 phone numbers, direct WhatsApp links, website domains, share capital, CNAE & QSA decision-makers. |
| **03** | **Brazil IBAMA Environmental Embargoes & Deforestation Fines API** | [Try Live API](https://apify.com/brazil-data-labs/brazil-ibama-esg-compliance) | [`openapi.json`](./openapi/03-brazil-ibama-esg-compliance.openapi.json) | Screen Brazilian corporate CNPJs, farms, and municipalities against official IBAMA Termos de Embargo and Autos de Infracao for ESG, EUDR, and rural credit compliance. |
| **04** | **Brazil Anti-Corruption Sanctions & Debarment (CGU CEIS/CNEP) API** | [Try Live API](https://apify.com/brazil-data-labs/brazil-cgu-anticorruption-kyc) | [`openapi.json`](./openapi/04-brazil-cgu-anticorruption-kyc.openapi.json) | Screen vendors and counterparties against Brazil's 4 federal anti-corruption registries (CEIS, CNEP Clean Company Act, CEPIM & Leniency Agreements). |
| **05** | **Brazil Slave Labor Dirty List (MTE Lista Suja) ESG Screening API** | [Try Live API](https://apify.com/brazil-data-labs/brazil-mte-slave-labor-list) | [`openapi.json`](./openapi/05-brazil-mte-slave-labor-list.openapi.json) | Official Brazilian Ministry of Labor (MTE) Forced & Slave Labor Employer Blacklist ('Lista Suja') screening API for CSDDD, EUDR, and banking KYC/AML. |
| **06** | **US OFAC & State Dept Global Sanctions, SDN & Export AML API** | [Try Live API](https://apify.com/brazil-data-labs/us-ofac-state-dept-sanctions-war-aml) | [`openapi.json`](./openapi/06-us-ofac-state-dept-sanctions-war-aml.openapi.json) | Real-time US Treasury OFAC SDN, State Department nonproliferation, ITAR defense debarments & war sanctions screening feed for fintechs and global KYB. |
| **07** | **Global LEI Corporate Registry & KYB Verification (GLEIF) API** | [Try Live API](https://apify.com/brazil-data-labs/global-lei-corporate-kyc-ubo) | [`openapi.json`](./openapi/07-global-lei-corporate-kyc-ubo.openapi.json) | Verify 3M+ global legal entities across 200+ jurisdictions via official GLEIF Legal Entity Identifier (LEI) records, BIC/ISIN mappings & registration status. |
| **08** | **US SEC Form 13F Hedge Fund & Institutional Whale Holdings API** | [Try Live API](https://apify.com/brazil-data-labs/us-sec-wall-street-13f-institutional-funds) | [`openapi.json`](./openapi/08-us-sec-wall-street-13f-institutional-funds.openapi.json) | Track Wall Street institutional asset managers, hedge funds, family offices & 13F-HR quarterly equity holdings directly from official US SEC EDGAR filings. |
| **09** | **US FDA 510(k) Medical Device Clearances & MedTech Intelligence API** | [Try Live API](https://apify.com/brazil-data-labs/us-fda-510k-medical-device-clearances) | [`openapi.json`](./openapi/09-us-fda-510k-medical-device-clearances.openapi.json) | Query official US FDA 510(k) premarket medical device clearances, applicants, advisory committees, and product codes for MedTech & healthcare B2B intelligence. |
| **10** | **Brazil B3 Public Companies Annual Financials (CVM DFP) API** | [Try Live API](https://apify.com/brazil-data-labs/brazil-b3-corporate-balance-sheets-dfp) | [`openapi.json`](./openapi/10-brazil-b3-corporate-balance-sheets-dfp.openapi.json) | Extract official annual financial statements (DFP), revenue, net income, EBITDA & balance sheet metrics of Brazilian B3 listed companies from CVM Open Data. |

---

## ⚡ Quickstart: Call Any API in 5 Seconds (cURL / Python / Node.js)

### 1. Synchronous REST API (`POST run-sync-get-dataset-items`)
```bash
curl -X POST 'https://api.apify.com/v2/acts/brazil-data-labs~brazil-cnpj-corporate-kyc/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN' \
  -H 'Content-Type: application/json' \
  -d '{"taxIds": ["53.113.791/0001-22", "33.000.167/0001-01"], "maxResults": 5}'
```

### 2. Python (`httpx` / `requests`)
```python
import requests

resp = requests.post(
    'https://api.apify.com/v2/acts/brazil-data-labs~brazil-eudr-geospatial-dds/run-sync-get-dataset-items',
    params={'token': 'YOUR_APIFY_TOKEN'},
    json={'latitude': -4.25, 'longitude': -52.50, 'radiusKm': 50, 'commodity': 'SOY', 'maxResults': 5},
    timeout=60,
)
print(resp.json())
```

### 3. Connect to Claude Desktop / Cursor / Windsurf via MCP (`mcp.json`)
```json
{
  "mcpServers": {
    "brazil-data-labs": {
      "url": "https://mcp.apify.com/?actors=brazil-data-labs/brazil-eudr-geospatial-dds,brazil-data-labs/brazil-cnpj-corporate-kyc,brazil-data-labs/brazil-ibama-esg-compliance,brazil-data-labs/brazil-cgu-anticorruption-kyc,brazil-data-labs/us-ofac-state-dept-sanctions-war-aml",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    }
  }
}
```

---

## 📚 Complete Catalog of 80 Live Regulatory, Financial & ESG APIs

| Slug | Official Title | Live Documentation |
| :--- | :--- | :--- |
| `brazil-ans-healthcare-insurers-kyc` | **Brazil Private Healthcare & Dental Insurers (ANS CADOP) API** | [Open API](https://apify.com/brazil-data-labs/brazil-ans-healthcare-insurers-kyc) |
| `brazil-b3-auditors-governance-cad-cia` | **Brazil B3 Independent Auditors, Bookkeepers & Governance API** | [Open API](https://apify.com/brazil-data-labs/brazil-b3-auditors-governance-cad-cia) |
| `brazil-b3-balance-sheet-assets-liabilities` | **Brazil B3 Corporate Balance Sheets: Assets (CVM BPA) API** | [Open API](https://apify.com/brazil-data-labs/brazil-b3-balance-sheet-assets-liabilities) |
| `brazil-b3-cash-flow-dividends-dfc` | **Brazil B3 Corporate Cash Flow & Capex Statements (CVM DFC) API** | [Open API](https://apify.com/brazil-data-labs/brazil-b3-cash-flow-dividends-dfc) |
| `brazil-b3-controlling-shareholders-fre` | **Brazil B3 Controlling Shareholders & Executive Pay (CVM FRE)** | [Open API](https://apify.com/brazil-data-labs/brazil-b3-controlling-shareholders-fre) |
| `brazil-b3-corporate-balance-sheets-dfp` | **Brazil B3 Annual Financial Statements & Income (CVM DFP) API** | [Open API](https://apify.com/brazil-data-labs/brazil-b3-corporate-balance-sheets-dfp) |
| `brazil-b3-liabilities-debt-equity-bpp` | **Brazil B3 Corporate Debt, Liabilities & Equity (CVM BPP) API** | [Open API](https://apify.com/brazil-data-labs/brazil-b3-liabilities-debt-equity-bpp) |
| `brazil-b3-material-facts-filings-ipe` | **Brazil B3 Material Facts, M&A & Corporate Filings (CVM IPE)** | [Open API](https://apify.com/brazil-data-labs/brazil-b3-material-facts-filings-ipe) |
| `brazil-b3-quarterly-earnings-itr` | **Brazil B3 Quarterly Earnings & Financials (CVM ITR) API** | [Open API](https://apify.com/brazil-data-labs/brazil-b3-quarterly-earnings-itr) |
| `brazil-bacen-credit-interest-spreads-macro` | **Brazil Central Bank Default Rates, Credit Spreads & Debt API** | [Open API](https://apify.com/brazil-data-labs/brazil-bacen-credit-interest-spreads-macro) |
| `brazil-cgu-anticorruption-kyc` | **Brazil CGU Anti-Corruption Sanctions Engine (CEIS & CNEP)** | [Open API](https://apify.com/brazil-data-labs/brazil-cgu-anticorruption-kyc) |
| `brazil-cgu-pep-screening` | **Brazil PEP & Expelled Civil Servants AML Engine (CGU)** | [Open API](https://apify.com/brazil-data-labs/brazil-cgu-pep-screening) |
| `brazil-cnpj-corporate-kyc` | **Brazil B2B Leads: CNPJ Email, Phone & WhatsApp API** | [Open API](https://apify.com/brazil-data-labs/brazil-cnpj-corporate-kyc) |
| `brazil-cptec-agro-climate-weather-risk` | **Brazil INPE / CPTEC Agribusiness & Airport Weather Risk API** | [Open API](https://apify.com/brazil-data-labs/brazil-cptec-agro-climate-weather-risk) |
| `brazil-cvm-securities-kyc` | **Brazil CVM Securities, Judicial Recovery & Sanctions API** | [Open API](https://apify.com/brazil-data-labs/brazil-cvm-securities-kyc) |
| `brazil-ddd-telecom-regional-area-codes` | **Brazil Telecom Area Codes (DDD) & Municipality Geolocation API** | [Open API](https://apify.com/brazil-data-labs/brazil-ddd-telecom-regional-area-codes) |
| `brazil-eudr-geospatial-dds` | **Brazil EUDR Geospatial Polygon & Deforestation DDS API** | [Open API](https://apify.com/brazil-data-labs/brazil-eudr-geospatial-dds) |
| `brazil-ibama-esg-compliance` | **Brazil ESG & IBAMA Embargo Compliance Engine (EUDR & KYC)** | [Open API](https://apify.com/brazil-data-labs/brazil-ibama-esg-compliance) |
| `brazil-mte-slave-labor-list` | **Brazil MTE Slave Labor Dirty List Compliance Engine** | [Open API](https://apify.com/brazil-data-labs/brazil-mte-slave-labor-list) |
| `brazil-national-banking-holidays-settlement` | **Brazil B3 & Banking Settlement Calendar (ANBIMA Holidays) API** | [Open API](https://apify.com/brazil-data-labs/brazil-national-banking-holidays-settlement) |
| `global-bis-export-control-entity-list` | **US BIS Export Control, Dual-Use & Military Entity List API** | [Open API](https://apify.com/brazil-data-labs/global-bis-export-control-entity-list) |
| `global-crossref-scientific-patents-rd-leads` | **Global Scientific, Biotech & AI R&D Research Grants (CrossRef)** | [Open API](https://apify.com/brazil-data-labs/global-crossref-scientific-patents-rd-leads) |
| `global-defillama-tvl-institutional-yields` | **Global Institutional DeFi TVL, RWA & Stablecoin Liquidity API** | [Open API](https://apify.com/brazil-data-labs/global-defillama-tvl-institutional-yields) |
| `global-earthquake-usgs-mining-catastrophe-risk` | **Global USGS Seismic, Mining & Catastrophe Bond Risk API** | [Open API](https://apify.com/brazil-data-labs/global-earthquake-usgs-mining-catastrophe-risk) |
| `global-gleif-parent-subsidiary-corporate-tree` | **Global Corporate Parent-Subsidiary & UBO Tree (GLEIF) API** | [Open API](https://apify.com/brazil-data-labs/global-gleif-parent-subsidiary-corporate-tree) |
| `global-lei-corporate-kyc-ubo` | **Global LEI Corporate Registry & KYB Verification (GLEIF) API** | [Open API](https://apify.com/brazil-data-labs/global-lei-corporate-kyc-ubo) |
| `global-maritime-airspace-security-zones` | **Global Maritime Port SecurityZones & Conflict Airspace API** | [Open API](https://apify.com/brazil-data-labs/global-maritime-airspace-security-zones) |
| `global-military-spending-sipri-defense-budget` | **Global Military Spending & Defense Budgets (SIPRI / WB) API** | [Open API](https://apify.com/brazil-data-labs/global-military-spending-sipri-defense-budget) |
| `global-npm-javascript-saas-supply-chain` | **Global NPM AI, MCP & SaaS Developer Package Radar B2B API** | [Open API](https://apify.com/brazil-data-labs/global-npm-javascript-saas-supply-chain) |
| `global-openalex-ai-semiconductor-research-labs` | **Global R&D Labs, Universities & Corporate Research (OpenAlex)** | [Open API](https://apify.com/brazil-data-labs/global-openalex-ai-semiconductor-research-labs) |
| `global-world-bank-agriculture-food-security` | **Global Agribusiness, Cereal Crop Production & Food Supply API** | [Open API](https://apify.com/brazil-data-labs/global-world-bank-agriculture-food-security) |
| `global-world-bank-corporate-tax-doing-business` | **Global Corporate Tax Rates & Commercial Burden (World Bank) API** | [Open API](https://apify.com/brazil-data-labs/global-world-bank-corporate-tax-doing-business) |
| `global-world-bank-energy-oil-renewables` | **Global Energy Consumption, Grid & Renewables (World Bank) API** | [Open API](https://apify.com/brazil-data-labs/global-world-bank-energy-oil-renewables) |
| `global-world-bank-external-debt-reserves` | **Global Sovereign FX & Gold Reserves (World Bank / IMF) API** | [Open API](https://apify.com/brazil-data-labs/global-world-bank-external-debt-reserves) |
| `global-world-bank-high-tech-exports-trade` | **Global High-Tech, Aerospace & Semiconductor Exports API** | [Open API](https://apify.com/brazil-data-labs/global-world-bank-high-tech-exports-trade) |
| `global-world-bank-macro-sovereign-risk` | **Global World Bank Macroeconomic & Sovereign Risk Indicators API** | [Open API](https://apify.com/brazil-data-labs/global-world-bank-macro-sovereign-risk) |
| `us-army-airforce-space-defense-contracts` | **US Army, Air Force & Space Force Defense Contracts API** | [Open API](https://apify.com/brazil-data-labs/us-army-airforce-space-defense-contracts) |
| `us-boem-offshore-oil-gas-wind-leases` | **US Offshore Oil, Gas, Subsea & Wind Leases (BOEM / BSEE) API** | [Open API](https://apify.com/brazil-data-labs/us-boem-offshore-oil-gas-wind-leases) |
| `us-cfpb-financial-consumer-complaints` | **US CFPB Banking, Credit & Fintech Consumer Complaints API** | [Open API](https://apify.com/brazil-data-labs/us-cfpb-financial-consumer-complaints) |
| `us-cftc-sec-crypto-derivatives-enforcement` | **US SEC & CFTC Wall Street, Crypto & Derivatives Rules API** | [Open API](https://apify.com/brazil-data-labs/us-cftc-sec-crypto-derivatives-enforcement) |
| `us-cisa-kev-cybersecurity-vulnerabilities` | **US CISA Known Exploited Vulnerabilities (KEV) & Ransomware API** | [Open API](https://apify.com/brazil-data-labs/us-cisa-kev-cybersecurity-vulnerabilities) |
| `us-clinicaltrials-biotech-pharma-pipeline` | **US ClinicalTrials.gov Biotech & Pharma Drug Pipeline API** | [Open API](https://apify.com/brazil-data-labs/us-clinicaltrials-biotech-pharma-pipeline) |
| `us-customs-cbp-import-tariffs-forced-labor` | **US Customs (CBP) & ITA Anti-Dumping Tariffs & Trade API** | [Open API](https://apify.com/brazil-data-labs/us-customs-cbp-import-tariffs-forced-labor) |
| `us-defense-aerospace-sec-contractors` | **US Top Defense & Aerospace Contractors SEC Filings API** | [Open API](https://apify.com/brazil-data-labs/us-defense-aerospace-sec-contractors) |
| `us-defense-nuclear-energy-nrc-doe` | **US Nuclear Regulatory (NRC) & Strategic Energy Security API** | [Open API](https://apify.com/brazil-data-labs/us-defense-nuclear-energy-nrc-doe) |
| `us-dhs-fema-critical-infrastructure-alerts` | **US DHS & FEMA Emergency Declarations & Disaster Risk API** | [Open API](https://apify.com/brazil-data-labs/us-dhs-fema-critical-infrastructure-alerts) |
| `us-dod-pentagon-defense-contracts` | **US Pentagon & Dept of Defense (DoD) Military Contracts API** | [Open API](https://apify.com/brazil-data-labs/us-dod-pentagon-defense-contracts) |
| `us-dol-osha-workplace-safety-labor-rules` | **US DOL & OSHA Workplace Safety, Wage & H-1B Visa Rules API** | [Open API](https://apify.com/brazil-data-labs/us-dol-osha-workplace-safety-labor-rules) |
| `us-epa-superfund-environmental-facilities` | **US EPA Environmental Compliance, Superfund & Clean Air Rules AP** | [Open API](https://apify.com/brazil-data-labs/us-epa-superfund-environmental-facilities) |
| `us-fcc-telecom-spectrum-satellite-filings` | **US FCC 5G Spectrum, Space Satellite & Telecom Regulation API** | [Open API](https://apify.com/brazil-data-labs/us-fcc-telecom-spectrum-satellite-filings) |
| `us-fda-510k-medical-device-clearances` | **US FDA 510(k) Medical Device Clearances & MedTech B2B API** | [Open API](https://apify.com/brazil-data-labs/us-fda-510k-medical-device-clearances) |
| `us-fda-adverse-drug-events-faers` | **US FDA Adverse Drug Events & Pharmacovigilance (FAERS) API** | [Open API](https://apify.com/brazil-data-labs/us-fda-adverse-drug-events-faers) |
| `us-fda-approved-drugs-ndc-directory` | **US FDA National Drug Code (NDC) & Approved Drugs Directory API** | [Open API](https://apify.com/brazil-data-labs/us-fda-approved-drugs-ndc-directory) |
| `us-fda-drug-food-device-recalls` | **US FDA Food, Drug & Medical Device Recalls (OpenFDA) API** | [Open API](https://apify.com/brazil-data-labs/us-fda-drug-food-device-recalls) |
| `us-fdic-bank-branches-commercial-real-estate` | **US FDIC Bank Branches & Commercial Real Estate Footprint API** | [Open API](https://apify.com/brazil-data-labs/us-fdic-bank-branches-commercial-real-estate) |
| `us-fdic-bank-failures-distressed-mna` | **US FDIC Failed Banks, Receiverships & Acquiring Banks M&A API** | [Open API](https://apify.com/brazil-data-labs/us-fdic-bank-failures-distressed-mna) |
| `us-fdic-banks-financial-health-kyc` | **US FDIC Insured Banks, Assets & Financial Health KYB API** | [Open API](https://apify.com/brazil-data-labs/us-fdic-banks-financial-health-kyc) |
| `us-federal-register-regulations-sanctions` | **US Federal Register Executive Orders, Sanctions & Rules API** | [Open API](https://apify.com/brazil-data-labs/us-federal-register-regulations-sanctions) |
| `us-ferc-electric-grid-lng-pipeline-filings` | **US FERC Power Grid, AI Data Center Energy & LNG Pipelines API** | [Open API](https://apify.com/brazil-data-labs/us-ferc-electric-grid-lng-pipeline-filings) |
| `us-ftc-doj-antitrust-mergers-enforcement` | **US FTC & DOJ Antitrust, M&A Merger Reviews & HSR Filings API** | [Open API](https://apify.com/brazil-data-labs/us-ftc-doj-antitrust-mergers-enforcement) |
| `us-gsa-sam-federal-it-cloud-contracts` | **US Federal IT, AI, Cloud & Cyber Contracts (USASpending) API** | [Open API](https://apify.com/brazil-data-labs/us-gsa-sam-federal-it-cloud-contracts) |
| `us-hhs-medicare-hospital-provider-directory` | **US CMS Medicare, Medicaid & Hospital Reimbursement Rules API** | [Open API](https://apify.com/brazil-data-labs/us-hhs-medicare-hospital-provider-directory) |
| `us-navy-shipbuilding-maritime-defense-contracts` | **US Navy Shipbuilding, Submarine & Naval Systems Contracts API** | [Open API](https://apify.com/brazil-data-labs/us-navy-shipbuilding-maritime-defense-contracts) |
| `us-nhtsa-auto-recalls-safety-defects` | **US NHTSA Vehicle Safety Recalls & Auto Defects Official API** | [Open API](https://apify.com/brazil-data-labs/us-nhtsa-auto-recalls-safety-defects) |
| `us-ofac-state-dept-sanctions-war-aml` | **US OFAC & State Dept War Sanctions, ITAR & Embargoes API** | [Open API](https://apify.com/brazil-data-labs/us-ofac-state-dept-sanctions-war-aml) |
| `us-sec-agribusiness-food-commodity-giants` | **Global Food, Grain Traders & Fertilizer Giants SEC API** | [Open API](https://apify.com/brazil-data-labs/us-sec-agribusiness-food-commodity-giants) |
| `us-sec-crypto-ai-tech-unicorns-filings` | **US AI, Semiconductor & Big Tech Giants SEC Filings API** | [Open API](https://apify.com/brazil-data-labs/us-sec-crypto-ai-tech-unicorns-filings) |
| `us-sec-edgar-public-companies-cik` | **US SEC EDGAR Public Companies, Tickers & CIK Master KYB API** | [Open API](https://apify.com/brazil-data-labs/us-sec-edgar-public-companies-cik) |
| `us-sec-gold-copper-lithium-mining-giants` | **Global Gold, Copper, Lithium & Uranium Mining SEC API** | [Open API](https://apify.com/brazil-data-labs/us-sec-gold-copper-lithium-mining-giants) |
| `us-sec-oil-gas-supermajors-energy-filings` | **US Oil, Gas, Offshore Drilling & LNG Supermajors SEC API** | [Open API](https://apify.com/brazil-data-labs/us-sec-oil-gas-supermajors-energy-filings) |
| `us-sec-pharma-biotech-healthcare-giants` | **US Big Pharma, GLP-1 Biotech & Healthcare Giants SEC API** | [Open API](https://apify.com/brazil-data-labs/us-sec-pharma-biotech-healthcare-giants) |
| `us-sec-reits-commercial-real-estate-giants` | **US Commercial Real Estate, Data Center & Industrial REITs API** | [Open API](https://apify.com/brazil-data-labs/us-sec-reits-commercial-real-estate-giants) |
| `us-sec-shipping-maritime-tanker-fleets` | **Global Oil Tankers, Container Shipping & Maritime SEC API** | [Open API](https://apify.com/brazil-data-labs/us-sec-shipping-maritime-tanker-fleets) |
| `us-sec-wall-street-13f-institutional-funds` | **US Wall Street 13F Hedge Funds & Asset Managers SEC Filings API** | [Open API](https://apify.com/brazil-data-labs/us-sec-wall-street-13f-institutional-funds) |
| `us-sec-wall-street-banks-private-equity-filings` | **US Wall Street Megabanks & Private Equity Giants SEC API** | [Open API](https://apify.com/brazil-data-labs/us-sec-wall-street-banks-private-equity-filings) |
| `us-sec-xbrl-company-financial-facts` | **US SEC EDGAR XBRL Corporate Assets & Balance Sheet API** | [Open API](https://apify.com/brazil-data-labs/us-sec-xbrl-company-financial-facts) |
| `us-treasury-exchange-rates-global-fx` | **US Treasury Official Foreign Exchange (FX) Rates API** | [Open API](https://apify.com/brazil-data-labs/us-treasury-exchange-rates-global-fx) |
| `us-treasury-fiscal-debt-interest-rates` | **US Treasury Interest Rates, Bonds & Sovereign Yields API** | [Open API](https://apify.com/brazil-data-labs/us-treasury-fiscal-debt-interest-rates) |
| `us-treasury-national-debt-daily-statement` | **US Treasury National Debt to the Penny & Fiscal Liquidity API** | [Open API](https://apify.com/brazil-data-labs/us-treasury-national-debt-daily-statement) |
| `us-uspto-patent-trademark-ip-notices` | **US Patent & Trademark Office (USPTO) AI & IP Regulations API** | [Open API](https://apify.com/brazil-data-labs/us-uspto-patent-trademark-ip-notices) |

---

## 📄 License & Attribution
All connectors process official public-domain / open-government data under Brazilian LAI (Law 12.527/2011), Decree 8.777/2016, IN RFB 2.119/2022, EU Open Data Directive, and US Federal Open Data mandates. Software connectors licensed for commercial API execution via [Brazil Data Labs](https://apify.com/brazil-data-labs).
