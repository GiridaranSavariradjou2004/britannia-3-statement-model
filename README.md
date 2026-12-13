# Britannia Industries – Integrated Three-Statement Financial Model

**Historical Financial Analysis | Five-Year Forecast | Scenario Analysis | Microsoft Excel**

## 1. Project Overview

This project presents an integrated three-statement financial model of Britannia Industries, combining historical financial analysis with a five-year financial forecast.

The model demonstrates financial modelling techniques, including financial statement integration, forecasting, supporting schedules, financial ratio analysis, scenario analysis and automated model integrity checks.

The workbook covers historical financial years FY22–FY26 and a forecast period from FY27–FY31.

## 2. Key Features

- Integrated Income Statement, Balance Sheet and Cash Flow Statement.
- Historical financial analysis covering FY22–FY26.
- Five-year financial forecast covering FY27–FY31.
- Supporting schedules for fixed assets, working capital, debt, liquid investments and reserves.
- Base Case, Bull Case and Bear Case scenario analysis.
- Revenue growth and operating-cost assumptions.
- Financial ratio analysis.
- Summary dashboard with key financial metrics and charts.
- Eight automated model integrity checks.

## 3. Model Structure

The Excel workbook contains 10 worksheets:

| Worksheet | Purpose |
|---|---|
| Cover | Company overview and modelling conventions |
| Summary | Key financial outputs and dashboard |
| Assumptions | Forecast assumptions and scenario selector |
| Hist_Data | Historical financial inputs |
| Schedules | Supporting financial schedules |
| Income_Statement | Historical and forecast income statement |
| Balance_Sheet | Historical and forecast balance sheet |
| Cash_Flow | Historical and forecast cash flow statement |
| Ratios | Financial performance and ratio analysis |
| Checks | Automated model integrity checks |

## 4. Modelling Methodology

The model was developed using a structured financial modelling approach, progressing from historical financial analysis to forecast construction, statement integration and model validation.

### 4.1 Historical Financial Data

- Historical financial information for FY22–FY26 was organised into a standardised data structure.
- Historical Income Statement, Balance Sheet and Cash Flow Statement figures were used as the foundation for the model.
- Historical financial data was mapped into the relevant statement line items.
- Historical figures were linked to the financial statements to maintain consistency across worksheets.

### 4.2 Forecast Assumptions

A dedicated Assumptions worksheet centralises the key forecast drivers.

The main assumptions include:

- Volume growth.
- Price and product mix growth.
- Operating expenses as a percentage of revenue.
- Capital expenditure assumptions.
- Depreciation assumptions.
- Working capital assumptions.
- Effective tax rate.
- Dividend payout ratio.
- Borrowing and interest assumptions.
- Yield on liquid investments.

### 4.3 Revenue Forecasting

Revenue is forecast using volume growth and price/mix growth assumptions.

**Formula:**

Revenue (t) = Revenue (t-1) × (1 + Volume Growth) × (1 + Price/Mix Growth)

This approach separates volume-driven growth from pricing and product-mix changes.

### 4.4 Operating Cost and Profitability Forecasting

Operating expenses are forecast using assumptions linked to revenue.

EBITDA is calculated as:

EBITDA = Revenue − Operating Expenses

EBITDA Margin = EBITDA / Revenue

The scenario assumptions influence the projected operating-cost ratio and profitability.

### 4.5 Supporting Schedules

The model uses supporting schedules to calculate key balance sheet and cash flow items.

**Fixed Assets Schedule**

Closing Net Block = Opening Net Block + Capital Expenditure − Depreciation + Other Movements

**Working Capital Schedule**

Operating assets and operating liabilities are projected using working capital assumptions.

Net Working Capital = Operating Assets − Operating Liabilities

Changes in working capital are reflected in operating cash flow.

**Debt Schedule**

Closing Debt = Opening Debt + Net Borrowing / (Repayment)

Interest expense is calculated using the borrowing balance and the assumed interest rate.

**Liquid Investment Pool**

The liquid investment schedule tracks movements in the available liquid balance and the related other income assumptions.

**Reserves Schedule**

Closing Reserves = Opening Reserves + Profit After Tax − Dividends Paid + Other Movements

### 4.6 Three-Statement Integration

The Income Statement, Balance Sheet and Cash Flow Statement are connected through supporting schedules and linked formulas.

Key integration links include:

- Profit after tax flows into the Cash Flow Statement and reserves.
- Depreciation reduces profit but is added back in operating cash flow.
- Capital expenditure affects fixed assets and investing cash flow.
- Changes in working capital affect operating cash flow.
- Borrowings and dividends affect financing cash flow and the Balance Sheet.
- The net change in cash updates the closing cash or liquid balance.

### 4.7 Scenario Analysis

The model includes three forecast scenarios controlled through the Assumptions worksheet.

| Scenario | Description |
|---|---|
| Base Case | Central operating and financial assumptions |
| Bull Case | Higher volume growth and improved operating-cost assumptions |
| Bear Case | Lower volume growth and less favourable operating-cost assumptions |

The selected scenario flows through the forecast model and changes the projected financial outputs.

## 5. Model Screenshots

The following screenshots illustrate the workbook structure and key outputs.

### 5.1 Summary Dashboard

![Summary Dashboard](summary-dashboard.png)

### 5.2 Income Statement

![Income Statement](income-statement.png)

### 5.3 Balance Sheet

![Balance Sheet](balance-sheet.png)

### 5.4 Cash Flow Statement

![Cash Flow Statement](cash-flow-statement.png)

### 5.5 Scenario Analysis – Base Case

![Base Case Scenario](Scenario-base-case.png)

### 5.6 Scenario Analysis – Bull Case

![Bull Case Scenario](scenario-bull-case.png)

### 5.7 Scenario Analysis – Bear Case

![Bear Case Scenario](scenario-bear-case.png)

### 5.8 Model Integrity Checks

![Model Checks](model-checks.png)

## 6. Model Validation and Integrity Checks

The workbook includes eight automated checks designed to identify potential inconsistencies.

The validation areas include:

1. Balance Sheet balancing.
2. Cash Flow reconciliation with the Balance Sheet.
3. Historical profit before tax and profit reconciliation.
4. Reserves roll-forward.
5. Minimum cash balance.
6. Non-negative debt balance.
7. Net block roll-forward.
8. Historical total assets reconciliation.

These checks support the review of the model and help identify potential inconsistencies.

Refer to the Checks worksheet for the actual validation results.

## 7. Skills Demonstrated

- Three-statement financial modelling.
- Historical financial statement analysis.
- Financial forecasting.
- Scenario analysis.
- Supporting schedule construction.
- Financial ratio analysis.
- Microsoft Excel modelling.
- Formula linking and financial statement integration.
- Model auditing and integrity checks.

## 8. Data Sources and Accuracy Disclaimer

This project is intended for educational and financial modelling demonstration purposes only. It does not constitute investment advice.

**Data accuracy and limitations:**

- Certain financial values and historical inputs were transcribed from screenshots. Therefore, they may contain transcription errors, rounding differences or inaccuracies and should not be considered 100% accurate.
- FY22–FY25 historical inputs require further line-by-line verification against Britannia Industries' official annual reports.
- FY26 historical figures were cross-checked against the audited filing as documented in the project materials.
- The model uses a condensed presentation of certain balance sheet and operating expense items.
- Certain items, including associates, minority interests, deferred tax and leases, are not modelled separately.
- Forecasts are based on assumptions and illustrative estimates. Actual financial performance may differ materially.

All financial figures, assumptions and formulas should be independently reviewed and verified before professional or investment use.

## 9. How to Use the Workbook

1. Download `Britannia_3_Statement_Model_v2.xlsx`.
2. Open the workbook using Microsoft Excel.
3. Review the Cover and Summary worksheets.
4. Navigate to the Assumptions worksheet to review forecast drivers.
5. Change the scenario selector to Base, Bull or Bear.
6. Review the resulting forecast statements and financial ratios.
7. Open the Checks worksheet to review model integrity results.

## 10. AI Assistance Disclosure

AI tools were used to assist with the development, structuring and documentation of this financial modelling project.

The model, assumptions and calculations should be independently reviewed and verified. This project is presented as a learning and financial modelling skills-demonstration exercise.

## 11. Future Improvements

Potential areas for further development include:

- Complete historical data verification against official annual reports.
- More detailed revenue and operating expense segmentation.
- Discounted Cash Flow (DCF) valuation.
- Comparable company analysis.
- Sensitivity analysis for key forecast drivers.
- Additional capital allocation and working capital scenarios.

## Project File

**Britannia_3_Statement_Model_v2.xlsx** – Complete Excel financial model.

---

**Developed as a financial modelling portfolio project focused on Britannia Industries.**
