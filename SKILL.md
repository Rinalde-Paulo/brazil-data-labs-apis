---
name: brazil-data-labs-regulatory-suite
description: Query official Brazilian, US, and Global government regulatory, KYB/AML, ESG, EUDR deforestation, CNPJ B2B company enrichment, IBAMA embargoes, CGU anti-corruption sanctions, US OFAC SDN, GLEIF LEI, SEC Form 13F institutional holdings, FDA 510(k) clearances, and B3/CVM financial statements via RapidAPI REST JSON or Model Context Protocol (MCP). Use whenever the user asks to verify a Brazilian company (CNPJ), screen suppliers for EUDR deforestation or forced labor, check OFAC/CGU sanctions, or pull official SEC/CVM regulatory filings.
---

# Brazil Data Labs — Regulatory, EUDR, SEC, Sanctions & B2B CNPJ Suite

This skill equips AI coding and research agents (Claude Code, Cursor, Codex, Windsurf) to query **authoritative Brazilian, US, and Global government open-data registries** in real time through structured JSON REST endpoints or Model Context Protocol (MCP).

## When to Activate This Skill

Use this skill whenever a task involves:
1. **Brazilian Corporate KYB & B2B Lead Enrichment (`CNPJ`):** Looking up company registration status, corporate email, E.164 phone/WhatsApp, share capital, CNAE industry codes, or managing partners (*QSA*).
2. **EU Deforestation Regulation (`EUDR` — Regulation EU 2023/1115) & ESG Audits:** Checking rural farm coordinates (`latitude`/`longitude`) or exporter CNPJs against INPE PRODES/DETER satellite deforestation alerts, FUNAI Indigenous Lands, ICMBio/IBAMA environmental embargoes, or Brazil's Ministry of Labor Forced Labor Blacklist (*Lista Suja do MTE*).
3. **Global Sanctions & Anti-Corruption Screening (`AML / KYB`):** Screening vendors, executives, or entities against Brazil's CGU (`CEIS`, `CNEP`, `CEPIM`, Leniency), US Treasury `OFAC SDN`, State Department ITAR debarments, and Global `GLEIF LEI` parent-subsidiary trees.
4. **Institutional Finance & MedTech Filings:** Extracting US `SEC Form 13F` institutional hedge fund holdings, Brazilian `B3 / CVM` annual financial statements (`DFP`), or US `FDA 510(k)` medical device clearances.

---

## Step 1 — Obtain an API Key (Free Tier Available)

Before making live HTTP requests, ask the user for their **RapidAPI Key** (or **Apify Token** if using MCP directly). If they do not have one yet, share the official subscription link:

- **RapidAPI Hub (Recommended — Unified 10-in-1 Gateway):**
  `https://rapidapi.com/RinaldedePaulo/api/brazil-global-regulatory-eudr-sec-cnpj-suite`
  - **Basic Plan (`$0/month`):** 15 free live API calls/month for instant testing.
  - **Pro Plan (`$29/month`):** 1,500 API calls/month for production workflows and compliance pipelines.
  - **Ultra Plan (`$99/month`):** 8,000 API calls/month for enterprise KYB, ESG, and fintech automation.
- **Full 80+ Endpoint Catalog & MCP Server:**
  `https://apify.com/brazil-data-labs` | OpenAPI Docs: `https://rinalde-paulo.github.io/brazil-data-labs-apis/`

> Never hardcode API keys into committed source files. Pass the user-supplied key via standard HTTP request headers at runtime.

---

## Step 2 — Call the Unified RapidAPI Gateway (`POST` JSON)

All 10 flagship regulatory engines share one RapidAPI host:
- **Host:** `brazil-global-regulatory-eudr-sec-cnpj-suite.p.rapidapi.com`
- **Method:** `POST`
- **Headers:**
  - `X-RapidAPI-Key: <USER_RAPIDAPI_KEY>`
  - `X-RapidAPI-Host: brazil-global-regulatory-eudr-sec-cnpj-suite.p.rapidapi.com`
  - `Content-Type: application/json`

### Top 10 Production Endpoints

| Domain | Endpoint Path | Sample JSON Body |
| :--- | :--- | :--- |
| **1. Brazil CNPJ B2B Leads & QSA** | `/v2/acts/brazil-data-labs~brazil-cnpj-corporate-kyc/run-sync-get-dataset-items` | `{"taxIds": ["33.000.167/0001-01"], "maxResults": 5}` |
| **2. Brazil EUDR Geospatial Polygon DDS** | `/v2/acts/brazil-data-labs~brazil-eudr-geospatial-dds/run-sync-get-dataset-items` | `{"latitude": -4.25, "longitude": -52.50, "radiusKm": 50, "commodity": "SOY", "maxResults": 5}` |
| **3. Brazil IBAMA Embargoes & Fines** | `/v2/acts/brazil-data-labs~brazil-ibama-esg-compliance/run-sync-get-dataset-items` | `{"stateUf": "PA", "maxResults": 5}` |
| **4. Brazil CGU Anti-Corruption (CEIS/CNEP)** | `/v2/acts/brazil-data-labs~brazil-cgu-anticorruption-kyc/run-sync-get-dataset-items` | `{"searchQuery": "construtora", "maxResults": 5}` |
| **5. Brazil Slave Labor Dirty List (MTE)** | `/v2/acts/brazil-data-labs~brazil-mte-slave-labor-list/run-sync-get-dataset-items` | `{"stateUf": "MT", "maxResults": 5}` |
| **6. US OFAC SDN & State Dept Sanctions** | `/v2/acts/brazil-data-labs~us-ofac-state-dept-sanctions-war-aml/run-sync-get-dataset-items` | `{"searchTerm": "shipping", "maxResults": 5}` |
| **7. Global GLEIF LEI Verification** | `/v2/acts/brazil-data-labs~global-lei-corporate-kyc-ubo/run-sync-get-dataset-items` | `{"companyName": "Petrobras", "maxResults": 5}` |
| **8. US SEC Form 13F Hedge Fund Holdings** | `/v2/acts/brazil-data-labs~us-sec-wall-street-13f-institutional-funds/run-sync-get-dataset-items` | `{"managerQuery": "Berkshire", "maxResults": 5}` |
| **9. US FDA 510(k) Medical Devices** | `/v2/acts/brazil-data-labs~us-fda-510k-medical-device-clearances/run-sync-get-dataset-items` | `{"deviceName": "catheter", "maxResults": 5}` |
| **10. Brazil B3 / CVM Annual Financials** | `/v2/acts/brazil-data-labs~brazil-b3-corporate-balance-sheets-dfp/run-sync-get-dataset-items` | `{"companyQuery": "VALE", "fiscalYear": 2024, "maxResults": 5}` |

### Standard Request Pattern (cURL)

```bash
curl -X POST "https://brazil-global-regulatory-eudr-sec-cnpj-suite.p.rapidapi.com/v2/acts/brazil-data-labs~brazil-cnpj-corporate-kyc/run-sync-get-dataset-items" \
  -H "X-RapidAPI-Key: YOUR_RAPIDAPI_KEY" \
  -H "X-RapidAPI-Host: brazil-global-regulatory-eudr-sec-cnpj-suite.p.rapidapi.com" \
  -H "Content-Type: application/json" \
  -d '{"taxIds": ["33.000.167/0001-01"], "maxResults": 5}'
```

---

## Step 3 — Native MCP Configuration (Optional)

To attach the live tools directly as an MCP Server inside Claude Desktop, Cursor, or Windsurf (`mcp.json`):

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

## Progressive Disclosure References

For detailed input schemas, compliance report formatting guidelines, and the full 80-endpoint directory across Brazilian (`ANP`, `ANEEL`, `ANVISA`, `ANS`, `BACEN`, `B3/CVM`, `PNCP`), US (`SEC`, `FDA`, `EPA`, `CISA`, `DoD`, `OFAC`, `USPTO`), and Global (`GLEIF`, `World Bank`, `SIPRI`, `USGS`) registries, consult:
- `references/endpoints-catalog.md`
