# Fiscal Year 2049 Income Statement Dashboard

An interactive P&L dashboard built from a 12-month general ledger export for a tree-nut grower, huller and processor ("NutCo"). The fiscal year shown runs April 2048 – March 2049.

**[Open the live dashboard](https://colemcbee.github.io/Fiscal-Year-2049-Income-Statement-Dashboard/)**

You can also download `index.html` and open it in any browser. It's a single self-contained file that works offline, makes no network requests and needs no installs.

## What's inside

- **Overview:** headline KPIs (revenue, gross margin, operating income, EBITDA and net income), monthly trend charts and a bridge from revenue to net income.
- **Income statement:** a monthly or quarterly view. Expand any statement line into its GL accounts, then click an amount to see the transactions behind it.
- **Revenue & cost drivers:** product revenue mix, the largest cost accounts, cost by site and by cost center, and the biggest month-over-month swings.
- **Transactions:** search, filter and sort all 35,858 journal lines.

Every view can be filtered by site and department, and the dashboard supports light and dark mode and printing.

## Data and method

- **Source data:** a GL workbook with statement, account and transaction levels for each site. It was parsed into one dataset in which every transaction ties to its account and every account ties to its statement line.
- **Reconciliation:** before anonymization, the rebuilt statement matched the source workbook's summary for every line in every month, net income included.

## Anonymization

The data is real but disguised:

- **Names:** the company, sites and counterparties are renamed.
- **Account numbers:** replaced with a new numbering scheme.
- **Transaction descriptions:** reduced to generic categories such as accrual, vendor invoice and reclassification.
- **Dates:** moved to a fictional fiscal year, 2049.
- **Amounts:** rescaled with many undisclosed multipliers. Each statement line has its own multiplier, and each account has a second one on top. Dollar figures, margins and mix are therefore illustrative and don't reflect any real company's results, but the statement still adds up from transactions to accounts to totals.
