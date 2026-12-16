# SAP BDC Spend 360 — Spend Intelligence

A reference implementation showing how to turn **SAP Business Data Cloud (BDC)
Standard Data Products** into a live, AI-powered **Spend Intelligence** app on
Snowflake — using a **medallion architecture**, a governed **semantic view**, a
**Cortex Agent**, and a self-contained **Snowflake Native App** (React + Express
on Snowpark Container Services), deployable across multiple regions.

Zero ETL. Zero copy. Full SAP business context — **enriched** with supplier risk,
ESG/diversity, category taxonomy, and savings.

## Links
| | |
|---|---|
| Public demo (no login, static snapshot) | https://sfc-gh-dfreriks.github.io/sap-bdc-spend-public/ |
| Source (this repo) | https://github.com/sfc-gh-dfreriks/sap-bdc-spend-360 |
| Native App listing | `ORGDATACLOUD$INTERNAL$SPEND_360_ORG` on the Internal Marketplace (US, EU, APAC) |
| Use cases | [`docs/USE_CASES.md`](docs/USE_CASES.md) |

## What's in here
```
sap-bdc-spend-360/
├── sql/     01_l0_sources.md · 02_l1_curated_views · 03_l2_analytics_enrichment · 04_semantic_view · 05_cortex_agent
├── app/     Native App package (manifest, setup.sql, service_spec, snowflake.yml)
├── service/app/  React (Vite) client + Express server + Dockerfile
├── scripts/ build_and_push · migrate_data · deploy_native_app (first install) · upgrade_native_app (patches) · create_org_listing
├── tools/   load_fx_rates (ECB rates) · spend_facts + build_presales_kit + build_decks (presales kit) · build_asset_index
├── presales_kit/Presales kit: decks, Word guides, walkthrough video (see Presales kit)
└── docs/    ARCHITECTURE.md · INSTALL.md · DEMO_GUIDE.md · USE_CASES.md · demo deck (.pptx)
```

## Architecture at a glance
`SAP BDC Procurement (L0)` → `SAP_BDC_L1 curated views (L1)` →
`ANALYTICS spend + risk/ESG/savings (L2)` → `SAP_SPEND_360_ANALYTICS semantic view` →
`SAP_SPEND_ANALYST` (Snowflake CoWork) + Native App (Ask Cortex). Detail: [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md).

## Spend Intelligence coverage
Total spend visibility (PO + non-PO), spend **classification/taxonomy**,
**savings** pipeline, supplier **risk**, and **sustainability/diversity** — plus
AI/semantic + KPIs. See the coverage table in [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md).

## The app
A React dashboard: **Ask Cortex** (first in the sidebar), **Executive Dashboard** (second, and the
page the app opens on), **Categories, Suppliers, Supplier Risk, Sustainability & Diversity, Savings
Pipeline, Contract Compliance, Purchase Orders, BDC Sources & Lineage**. The bundled
`SAP_SPEND_360_ANALYTICS` semantic view also backs the `SAP_SPEND_ANALYST` Cortex Agent, which you
query in Snowflake CoWork.

**Ask Cortex.** Every data page has an **Ask Cortex about <page>** button under its
header with two suggested questions, and the **Ask Cortex** page takes any question.
The server gathers live facts for that page from the app's own tables (in the selected
reporting currency) and asks Snowflake Cortex (`SNOWFLAKE.CORTEX.COMPLETE`, default model
`claude-sonnet-4-5`, override with `CORTEX_MODEL`) for a markdown analysis. Calls run
as a background job: `POST /api/ask-cortex` returns an id, the client polls
`GET /api/ask-cortex/:id` every 2 s. The public build shows pre-baked answers for each
page's default question.

## Currency conversion
Each company buys in its own currency (USD, EUR, JPY), and `DT_SPEND_360.SPEND` is
stored in document currency. A **Reporting Currency** switch (USD · EUR · JPY)
converts every PO line at the **ECB reference rate for its PO date**, on every page.
Rates come from `ANALYTICS.FX_RATES_DAILY` / `FX_RATES_CALENDAR`, loaded by
`tools/load_fx_rates.py` (api.frankfurter.dev) and bundled into the Native App
package by `scripts/migrate_data.py`. Supplier and savings values are re-derived
from the converted spend. The semantic view and agent still read native amounts,
so ask the agent per company or grouped by currency.

## Live reference deployment
Region-scoped organization listing (`ORGDATACLOUD$INTERNAL$SPEND_360_ORG`), 3 regions:

| Region | App URL |
|--------|---------|
| North America | https://aszht4-sfsenorthamerica-dfreriks-aws1-w2.snowflakecomputing.app |
| EMEA | https://eb3ite-sfseeurope-dfreriks-eu-demo.snowflakecomputing.app |
| APAC | https://ebhbbd-sfseapac-sap-data-product-demo.snowflakecomputing.app |

> URLs are the internal reference deployment; consumers get their own URL on install.

## Note on enrichment data
The supplier-risk, ESG, category-hierarchy and savings tables carry
**representative demo values** aligned to SAP Spend Intelligence. In production
these are fed by SAP BDC enrichment and third-party providers (D&B, ESG feeds,
market indices).

## Presales kit

The kit is published in [`presales_kit/`](presales_kit/) (10 files; all data is synthetic). The builders write to
`~/Documents/SAP/Presales_Kits/Spend_360_Presales_Kit/`; copy the result into `presales_kit/` and commit after a rebuild.

| File | What it is |
|---|---|
| [`00_Presales_Overview.pptx`](presales_kit/00_Presales_Overview.pptx) | Overview deck for the customer conversation |
| [`00_START_HERE.docx`](presales_kit/00_START_HERE.docx) | What is in the kit and the order to use it |
| [`01_Management_Summary.docx`](presales_kit/01_Management_Summary.docx) | One-page business summary |
| [`02_Demo_Scripts_by_Persona.docx`](presales_kit/02_Demo_Scripts_by_Persona.docx) | Click-by-click demo scripts for each persona |
| [`03_SE_Quick_Start.docx`](presales_kit/03_SE_Quick_Start.docx) | Get the demo running fast |
| [`05_Architecture_and_Install.docx`](presales_kit/05_Architecture_and_Install.docx) | Architecture and installation detail |
| [`06_Setup_and_Access.docx`](presales_kit/06_Setup_and_Access.docx) | Accounts, the Native App listing and access |
| [`07_SAP_Spend_360_Demo_Guide.pptx`](presales_kit/07_SAP_Spend_360_Demo_Guide.pptx) | Demo guide deck |
| [`SAP_Spend_360_Demo.pptx`](presales_kit/SAP_Spend_360_Demo.pptx) | Demo deck |
| [`SAP_Spend_360_Walkthrough.mp4`](presales_kit/SAP_Spend_360_Walkthrough.mp4) | Narrated walkthrough video |

## Usage attribution

Every Snowflake session the Native App opens is tagged, so its use can be tracked in the account's own query history.
The server (`service/app/server/src/services/snowflake.ts`) runs `ALTER SESSION SET QUERY_TAG` on connect with:

```json
{"wm":"sf_solutions","uc":"sap_spend_360","v":"V1","dep":"native_listing","cmp":"app_server"}
```

`uc` names the app, `dep` the deployment (`native_listing` inside the Native App) and `cmp` the component. The agent `SAP_SPEND_ANALYST` and the `SAP_SPEND_360` database also
carry the object tag `MFG_ADMIN.USAGE.WC_USE_CASE`, which covers work without a session tag (dynamic-table refreshes,
agent calls from Snowflake CoWork). To see usage:

```sql
SELECT DATE_TRUNC(day, START_TIME)::DATE AS day, COUNT(*) AS queries, COUNT(DISTINCT USER_NAME) AS users
FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY
WHERE TRY_PARSE_JSON(QUERY_TAG):uc::STRING = 'sap_spend_360'
  AND START_TIME >= DATEADD(day, -30, CURRENT_TIMESTAMP())
GROUP BY 1 ORDER BY 1;
```

The tag is attribution, not enforcement, and `ACCOUNT_USAGE` lags by up to about 45 minutes.

## Security notes
- No credentials committed. Scripts read key-pair connections from
  `~/.snowflake/connections.toml` by name; `.gitignore` excludes `*.p8`, `.env`, `connections.toml`.

## Sibling projects
`sap-bdc-finance-360` · `sap-bdc-supply-chain-360` · `sap-bdc-people-360` · `sap-bdc-sales-360` · `sap-bdc-working-capital-360`
