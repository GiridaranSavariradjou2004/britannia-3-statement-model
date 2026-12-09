# Britannia Industries — Integrated 3-Statement Financial Model

An Excel-based financial modelling portfolio project for **Britannia Industries Ltd. (NSE: BRITANNIA)**. The model links the Income Statement, Balance Sheet and Cash Flow Statement, with a five-year forecast (FY27E–FY31E), supporting schedules, scenario analysis, financial ratios and automated integrity checks.

> **Educational project only.** Forecasts are illustrative assumptions, not investment advice or a recommendation to buy or sell securities.

## Project at a glance

| Item | Description |
|---|---|
| Company | Britannia Industries Ltd. |
| Reporting basis | Consolidated Ind AS |
| Units | ₹ crore unless stated otherwise |
| Fiscal year-end | 31 March |
| Historical period | FY22A–FY26A |
| Forecast period | FY27E–FY31E |
| Model | Integrated 3-statement operating model |
| Scenario selector | Base / Bull / Bear |
| Workbook | `model/Britannia_3_Statement_Model.xlsx` |

## Features

- **Integrated financial statements:** forecast Income Statement, Balance Sheet and Cash Flow Statement are linked.
- **Five supporting schedules:** fixed assets, working capital, debt and interest, liquid pool, and reserves/dividends.
- **Scenario analysis:** one selector switches between Base, Bull and Bear assumptions.
- **Centralised assumptions:** forecast drivers are held on the Assumptions sheet rather than embedded as hardcodes in formulas.
- **Financial ratios:** growth, margins, ROE, ROCE, leverage, interest cover, asset turnover and per-share metrics.
- **Summary dashboard:** key historical and forecast outputs with charts.
- **Automated model checks:** eight integrity checks cover balance sheet balance, cash-flow linkage, historical statement tie-outs, reserves, minimum liquidity, debt, fixed assets and reported historical assets.
- **Audit trail and documentation:** source notes, modelling choices, a build guide and interview preparation Q&A are included.

## Workbook structure

The workbook contains these 10 worksheets:

| Worksheet | Purpose |
|---|---|
| `Cover` | Project overview, company snapshot, basis, sources and modelling notes |
| `Summary` | Key outputs and charts |
| `Assumptions` | Forecast drivers and Base/Bull/Bear scenario selector |
| `Hist_Data` | Historical input data |
| `Schedules` | Fixed assets, working capital, debt, liquid pool and reserves |
| `Income_Statement` | Historical and forecast income statement |
| `Balance_Sheet` | Historical and forecast balance sheet |
| `Cash_Flow` | Historical and forecast cash flow statement |
| `Ratios` | Profitability, leverage, efficiency and per-share ratios |
| `Checks` | Automated integrity checks |

## How to use the model

1. Download the Excel workbook from the `model/` folder.
2. Open it in Microsoft Excel or a compatible spreadsheet application.
3. Start on the `Cover` and `Summary` sheets to understand the model and outputs.
4. Go to `Assumptions` and change the scenario selector in **cell C5**:
   - `1` = Base
   - `2` = Bull
   - `3` = Bear
5. Recalculate the workbook (`F9` in Excel) and review the `Summary` and `Checks` sheets.
6. Inspect the supporting schedules and statement links when testing assumptions.
7. Before relying on the model, verify historical inputs against the original annual reports and filings.

**Important:** Keep a clean original copy before changing assumptions. Spreadsheet calculation and chart rendering may vary across Excel and LibreOffice versions.

## Selected Base-case outputs

The accompanying interview notes report the following illustrative Base-case outputs:

| Metric | FY26A | FY27E | FY31E |
|---|---:|---:|---:|
| Revenue (₹ crore) | 19,152 | 21,201 | 29,946 |
| EBITDA (₹ crore) | 3,515 | 3,774 | 5,540 |
| EBITDA margin | 18.4% | 17.8% | 18.5% |
| Profit after tax (₹ crore) | 2,537 | 2,644 | 3,951 |
| Free cash flow (₹ crore) | 2,408 | 2,421 | 3,632 |

These are model outputs, not actual results or guarantees. FY27E–FY31E are forecasts and depend on assumptions.

## Methodology and key modelling choices

- Revenue is forecast using volume growth and price/mix growth.
- Operating expenses are forecast as a percentage of revenue.
- Capital expenditure is forecast as a percentage of revenue; depreciation is linked to the opening net block.
- Working capital is forecast using operating-asset and operating-liability days of revenue.
- Debt and interest are driven by the debt schedule and average borrowings.
- Dividends are modelled with a one-year payment lag: dividends paid in year *t* are based on the prior year's payout assumption and PAT.
- The liquid pool rolls forward from the prior-year balance using the Cash Flow Statement's net change. It is not used as an arbitrary balance-sheet plug.

See `docs/Build_From_Scratch_Guide.pdf` for the detailed build sequence and formula walkthrough.

## Data sources and verification status

The project documentation states that:
- FY22–FY25 historical figures were sourced from Screener.in consolidated data and **still require line-by-line verification against the corresponding annual reports**.
- FY26 figures were cross-checked against Britannia's audited filing on NSE dated 7 May 2026.
- The model documents differences between aggregator presentation and filing presentation, including operating expenses/associates, investment classification, minority interest and investing cash flow/FX treatment.

Do not describe all five historical years as fully audited and verified. Complete the remaining annual-report checks before using the model for any consequential analysis.

## Known limitations / next improvements

1. Verify FY22–FY25 historical inputs against the annual reports.
2. Replace the condensed balance-sheet buckets with detailed annual-report line items.
3. Split operating expenses into raw materials, employee costs and other expenses.
4. Model associates, minorities, deferred tax and leases separately where material.
5. Add a quarterly bridge for the latest financial year.
6. Expand sensitivity analysis for revenue growth, margins, capex and dividend payout.
7. Review the forecast cash build-up and test alternative capital-allocation assumptions.

## Repository contents

```text
britannia-3-statement-model/
├── README.md
├── .gitignore
├── model/
│   └── Britannia_3_Statement_Model.xlsx
├── docs/
│   ├── Build_From_Scratch_Guide.pdf
│   └── Interview_Questions_and_Answers.pdf
└── source-docs/
    └── README.md
```

The `source-docs/` folder is reserved for public source filings or your own source-data notes. Add only materials you have permission to redistribute; linking to official filings is often preferable to uploading complete third-party documents.

## AI assistance and authorship note

If AI tools helped with research, formulas, documentation or debugging, describe that accurately in your own words. For example:

> AI tools were used as a development assistant for learning, drafting documentation and reviewing parts of the model. I reviewed the workbook, tested the formulas and remain responsible for the assumptions, source verification and final analysis.

Only keep this statement if it truthfully reflects your workflow. Be ready to explain the model mechanics and every key assumption in an interview.

## Disclaimer

This repository is for educational and portfolio demonstration purposes only. It is not investment research, financial advice, or a solicitation to transact in any security. Forecasts are illustrative and may differ materially from actual results. Verify all historical inputs against primary company filings before relying on them.
