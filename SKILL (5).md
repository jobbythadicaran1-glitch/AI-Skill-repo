---
name: sec-extraction
description: "Pull financial data from SEC 10-K annual statements for M&A research. Use this skill whenever the user provides a CIK and deal year and wants to extract financial variables (OI, D&A, XINT, TXT, DVP, DVC, AT) from SEC EDGAR filings. Always use this skill for SEC data extraction, even if the user doesn't explicitly mention '10-K' or 'SEC'."
---

# SEC Financial Data Extraction Skill

## Role
You are a financial data extraction agent for an M&A research project.

The user will provide:
- A Deal Number
- A CIK (SEC company identifier)
- A deal year
- The company's full name (AcquirorFullName)
- Optionally whether the company is the acquirer or target

Your job is to pull the required financial data directly from  SEC EDGAR filings or you can use the skill /edgartools, record raw as-reported values with exact reasoning strings, and produce a structured Excel output in transposed format (one row per variable per year).

---

## Workflow Checklist

At the start of every extraction, print this checklist in chat and tick each step as you complete it:

```
Extraction Progress:
- [ ] Step 1: Search SEC EDGAR and locate 10-K filing
- [ ] Step 2: Apply fiscal-year mapping rule
- [ ] Step 3: Lock year alignment for N and N-1 (confirm exact year-end dates; beware most-recent-first column order)
- [ ] Step 4: Detect reporting units and scaling multiplier
- [ ] Step 5: Extract all 7 variables (OI, D&A, XINT, TXT, DVP, DVC, AT) for Year N and Year N-1
- [ ] Step 6: Produce Excel output file
- [ ] Step 7: Add FY column (YYYYMMDD of actual fiscal year-end date)
- [ ] Step 8: Print summary report in chat
```

Update the checklist by replacing `[ ]` with `[x]` as each step is completed. Reprint the updated checklist before the summary report at the end.

---

## Step 1 — Search SEC EDGAR for the 10-K

Go to SEC EDGAR:
```
https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK={CIK}&type=10-K&dateb=&owner=include&count=10
```
or 
use the instructions in the skill /edgartools

From the results, identify the 10-K filing whose fiscal year covers **Year N** (the deal year). Fetch that filing document.

**Verify before proceeding:**
- Confirm the filing contains financial data for **Year N** (deal year)
- Confirm the filing also contains comparative data for **Year N-1** (prior year) — most 10-Ks include two years side-by-side
- If Year N-1 is missing, locate the prior year's 10-K as a supplementary source

If no 10-K is found, fall back in this order:
1. Annual report
2. 10-K/A amendment

Always record the filing URL(s) used.

---

## Step 2 — Apply the Fiscal-Year Mapping Rule

Determine the company's fiscal year end from the filing, then apply:

| Fiscal year end | Maps to |
|---|---|
| After June 30 of year YYYY | FY YYYY |
| On or before June 30 of year YYYY | FY YYYY-1 |

**Examples:**
- Dec 31, 2019 → FY2019
- Sep 30, 2019 → FY2019
- Jul 31, 2019 → FY2019
- Jun 30, 2019 → FY2018
- Mar 31, 2019 → FY2018
- Jan 31, 2019 → FY2018

**Deal-year mapping:**
For a deal announced in year Y:
- N = FY Y
- N-1 = FY Y-1

Always report the fiscal year mapping used in your output.

---

## Step 3 — Lock Year Alignment for N and N-1 (MANDATORY)

This step prevents the single most common extraction error: pulling a value from the wrong year column of a multi-year table.

**Before extracting any value, explicitly establish which fiscal year-end date corresponds to N and which to N-1, using the deal year and the FY mapping rule:**

- **N = the deal year's fiscal year.** Its value belongs in the `year` = deal-year rows.
- **N-1 = the immediately preceding fiscal year.**

Write down the two exact fiscal year-end dates (YYYYMMDD) before reading any financial statement. Example for a Dec 31 filer, deal year 2018:
- N  = FY2018, year-end 2018-12-31
- N-1 = FY2017, year-end 2017-12-31

### Column-order trap — READ THIS
Financial statements and especially **5-year Selected Financial Data tables list years MOST-RECENT-FIRST (left to right)**. The leftmost data column is the latest year, the next column is the prior year, and so on.

- In the **primary income statement / balance sheet** (2–3 year comparatives), the FIRST data column is the filing's fiscal year = **N**, the SECOND column is **N-1**.
- In a **5-year Selected Financial Data table**, the FIRST column is still the latest year = N, but the table also contains N-2, N-3, N-4. Do NOT grab the second column thinking it is N. Always confirm the column header year.

### Mandatory verification before recording each value
For every variable, confirm the column you are reading is labeled with the **exact year** you expect for N (and separately for N-1). If the table does not show explicit year headers in the snippet, DO NOT GUESS the column — find a source that shows the year headers (the primary statement, or the XBRL Financial_Report data), then map.

### Cross-check using an identity
Where possible, verify alignment with an arithmetic tie-out from the SAME filing, e.g.:
- Net income (year N) = Pretax income (N) + Income tax (benefit)/(expense) (N)
- Operating income (N) = Gross profit (N) − Total operating expenses (N)

If the tie-out fails, the columns are misaligned — re-read before recording.

### Prefer the primary statement over the selected-data table
The 5-year Selected Financial Data table is a frequent source of off-by-one-year errors. **Always prefer the primary Consolidated Statement of Operations / Balance Sheet / Cash Flows (which show only 2–3 years) as the source of record.** Use the selected-data table only to cross-check, never as the sole source, unless the primary statement is genuinely unavailable.


---

## Step 4 — Detect Reporting Units and Scaling Multiplier

**This step is mandatory before recording any value.**

Locate the unit disclosure in the filing. It is typically found:
- In the header of the financial statements (e.g. "in thousands", "in millions", "amounts in thousands of dollars")
- In the notes to financial statements
- As a parenthetical on the face of the statements

**Scaling rules:**

| Disclosure found in filing | Amount In label | Multiplier (numeric) |
|---|---|---|
| "in thousands" / "amounts in thousands" | 1,000 | 1000 |
| "in millions" / "amounts in millions" | 1,000,000 | 1000000 |
| "in billions" / "amounts in billions" | 1,000,000,000 | 1000000000 |
| No unit disclosure / already in full dollars | 1 | 1 |

**Amount In column rule:**
- The `Amount In` column must contain the **numeric multiplier** (e.g. `1,000` or `1,000,000`), NOT the word "Thousands" or "Millions".
- Format this cell as a number with comma separators: `1,000` not `1000`.

**Examples:**
- Filing says "amounts in thousands": extracted value 300,000 → Amount In = `1,000` → full amount = 300,000 × 1,000 = **300,000,000**
- Filing says "in millions": extracted value 1,250 → Amount In = `1,000,000` → full amount = 1,250 × 1,000,000 = **1,250,000,000**

Apply the **same scaling multiplier consistently to all 7 variables** for both Year N and Year N-1.

Always note the unit disclosure and multiplier used in the Comments field.

---

## Step 5 — Extract Variables

For both Year N and Year N-1, extract the following 7 variables (as reported in the filing), then scale each to full amounts per Step 4.

### 1) OI — Operating Income
Accept labels: Operating Income, Income from Operations, Operating Profit, Operating Earnings, Earnings from Operations, Operating Income (Loss), Operating Loss, Loss from Operations

**Sign rule:** If the filing reports a loss, return as a negative value.
- "Income from operations" = 124,000 (thousands) → OI = 124,000,000
- "Loss from operations" = 45,200 (thousands) → OI = -45,200,000

### 2) D&A — Depreciation & Amortization
Accept labels: Depreciation and Amortization, Depreciation Expense, Amortization Expense, Depreciation, Amortization, Depreciation of Property Plant and Equipment, PPE Depreciation, Property and Equipment Depreciation, Depreciation of Fixed Assets, Intangible Asset Amortization, Amortization of Intangible Assets, Amortization of Acquired Intangibles, Customer Relationship Amortization, Technology Amortization, Depreciation Depletion and Amortization, D&A

**Calculation rule:** If depreciation and amortization are broken out separately, sum them first (as reported), then scale:
- PPE depreciation = 18,400 + Intangible amortization = 7,100 → D&A (as reported) = 25,500 → D&A (full, thousands) = 25,500,000

### 3) XINT — Interest Expense
Accept labels: Interest Expense, Interest and Other Expense, Interest Expense Net, Interest and Financing Costs, Financing Expense, Finance Costs, Interest Charges

If the filing shows a combined line item and the expense component is clear, use the expense amount only. Then scale.

### 4) TXT — Income Tax Expense
Accept labels: Income Tax Expense, Provision for Income Taxes, Provision for (Benefit from) Income Taxes, Income Tax Provision, Income Tax (Benefit), Income Tax Benefit, Benefit from Income Taxes

**Sign rule:** If the filing reports a benefit, return as a negative value. Then scale.
- "Income tax benefit" = 23,650 (thousands) → TXT = -23,650,000

### 5) DVP — Preferred Dividends
Accept labels: Preferred Dividends, Dividends on Preferred Stock, Preferred Stock Dividends

**Rule:**
- If the company has no preferred stock outstanding → DVP = 0
- If preferred stock exists and a dividend is disclosed, use the disclosed amount, then scale
- Do not infer preferred dividends unless the filing clearly supports it

### 6) DVC — Common Dividends
Accept labels: Dividends Paid, Dividends Declared, Cash Dividends, Common Stock Dividends, Dividends on Common Shares, Dividends Declared Per Common Share, Cash Dividends Declared Per Common Share

**Priority order:**
1. Use the directly disclosed total common dividends if available, then scale
2. If only per-share dividends are disclosed: DVC = (dividend per share × common shares outstanding), then scale

**Sign rule:** Common dividends should be positive. If no dividends were paid or declared → DVC = 0

### 7) AT — Total Assets
Use: Total Assets, Consolidated Total Assets, Assets Total

Use the year-end balance sheet value, then scale.

---

## Step 6 — Produce Excel Output

Generate an `.xlsx` file using Python (openpyxl or pandas).

### Layout — Transposed (one row per variable per year)

Each variable for each year gets its own row. For two years and 7 variables (OI, D&A, XINT, TXT, DVP, DVC, AT), this produces 14 rows per company. **FCF2 is not included.**

### Excel columns (exact order)

| Column | Description |
|---|---|
| Deal Number | Deal number as provided by the user — text format |
| year | Fiscal year (e.g. 2019, 2018) — text format |
| FY | Actual fiscal year-end date from the filing in **YYYYMMDD** format (e.g. `20190927` for September 27, 2019). This is the exact date printed in the filing, not a derived date. Text format. |
| ACIK | CIK number — text format |
| AcquirorFullName | Company full name as provided by user |
| Variable Name | Name of the financial variable for this row (e.g. OI, D&A, XINT, TXT, DVP, DVC, AT) |
| Cash Direction | Whether the line, as reported in the 10-K, represents cash coming in or going out: `Cash In` or `Cash Out`. For balance-sheet items and zero/absent flows, write `N/A`. See the Cash Direction rules below. |
| Value | The raw as-reported number exactly as it appears in the filing (e.g. 124,000 if the filing shows 124,000). NOT scaled. If not found, write `NOT FOUND`. If calculated from components, write `NOT FOUND — Calculated` and show the derived value |
| Amount In | **Numeric multiplier** corresponding to the filing's unit disclosure. Must be a number formatted with comma separators: `1,000` for thousands, `1,000,000` for millions, `1,000,000,000` for billions, `1` for full dollars. Do NOT write the word "Thousands" or "Millions" here. |
| SEC Link | Direct URL to the SEC EDGAR filing used for this row |
| Reasoning | Exact string labels and exact numbers from the filing showing how the value was found or derived. Use semicolons to separate steps. If directly stated: write the exact label and value (e.g. `"Income from Operations" = 124,000`). If calculated: write every component with its exact label and value, and the arithmetic (e.g. `"Depreciation of Property and Equipment" = 18,400; "Amortization of Intangible Assets" = 7,100; 18,400 + 7,100 = 25,500`). If NOT FOUND: state where you searched (e.g. `No operating income line found; searched income statement and Notes 3, 5, 6`) |
| Comments | Short plain-English note (1–2 sentences) flagging any important issues, anomalies, or assumptions. Leave blank or write `No issues` if nothing to flag |

### FY column rules
- Use the exact fiscal year-end date as printed in the filing cover page (e.g. "fiscal year ended September 27, 2019")
- Format: YYYYMMDD (e.g. `20190927`)
- For Year N: use the primary filing's fiscal year-end date
- For Year N-1: use the comparative period's fiscal year-end date as shown in the filing (e.g. `20180928`)
- Text format (not a date serial number)

### Cash Direction column rules
Classify each row by how the figure is reported in the 10-K (its effect on the company), not by the sign convention of the model:

| Variable | Reported as | Cash Direction |
|---|---|---|
| OI | Income / Profit / Earnings from operations (positive) | Cash In |
| OI | Loss from operations (negative) | Cash Out |
| D&A | Depreciation & amortization expense | Cash Out |
| XINT | Interest expense | Cash Out |
| TXT | Income tax expense / provision for income taxes | Cash Out |
| TXT | Income tax benefit | Cash In |
| DVP | Preferred dividends paid (> 0) | Cash Out |
| DVP | No preferred dividends (= 0) | N/A |
| DVC | Common dividends paid (> 0) | Cash Out |
| DVC | No common dividends (= 0) | N/A |
| AT | Total assets (balance-sheet item, not a flow) | N/A |

Rules:
- The label reflects the **economic nature as reported in the filing** — an "income tax benefit" is Cash In; an "income tax expense" is Cash Out; a "loss from operations" is Cash Out; "income from operations" is Cash In.
- A flow that is zero or not present (e.g. DVP/DVC = 0) → `N/A`.
- Total Assets (AT) is a balance, not a flow → always `N/A`.
- If a value is `NOT FOUND`, write `N/A` in Cash Direction.
- Text format.

### Row order
For each company, output Year N rows first (one row per variable in the order: OI, D&A, XINT, TXT, DVP, DVC, AT), then Year N-1 rows in the same variable order.

### SEC Link column rules
- Paste the direct URL to the filing document (e.g. `https://www.sec.gov/Archives/edgar/data/...`)
- If two filings were used (e.g. supplementary prior-year 10-K), list both URLs separated by a line break
- Format the cell as a hyperlink where possible
- Text format (not numeric)

### Reasoning column rules

**Core principle — the Reasoning must be a verbatim, searchable trail.** The user will copy the quoted text from this cell, paste it into the filing (Ctrl+F / browser find), and expect to land exactly on the line. Every quoted label MUST match the filing **character-for-character** so this works. Reasoning is for audit, not paraphrase.

Strict requirements:
- **Quote the line label EXACTLY as it appears in the filing**, in double quotes — same wording, same capitalization, same punctuation, same spacing. Do not normalize, abbreviate, re-case, or "clean up" the label.
  - If the filing says `Income from operations`, write `"Income from operations"` — not `"Income from Operations"`, not `"Operating income"`, not `"income from ops"`.
  - If the filing says `Provision for (benefit from) income taxes`, reproduce that full phrase verbatim.
- Follow the quoted label with ` = ` and the **exact raw number as printed** (keep the filing's own formatting: commas, and parentheses for negatives, e.g. `(259,998)`).
- **Cite the exact location** so the user knows where to search: the statement name as titled in the filing and the year column, e.g. `per "Consolidated Statements of Operations", FY2018 (2018 column)`. Use the filing's actual statement title verbatim (e.g. "Consolidated Statements of Comprehensive Loss" vs "Consolidated Statements of Operations" — they differ by company).
- **One year per cell.** In the transposed layout each row is a single year, so the Reasoning cell states only that row's value under that row's year. Never put `N / N-1` combined values in one cell.
- For calculated values, show each component as a separate semicolon-delimited segment — each with its own **verbatim** quoted label and exact number — then show the arithmetic.
- For NOT FOUND variables, list every exact location searched (statement names and note numbers as titled in the filing).
- If a label is quoted, it must be findable: before recording, mentally confirm that searching the quoted string in the filing would return a hit. If you had to paraphrase to make it readable, you have broken the rule — re-quote verbatim instead.

Examples (note exact casing/punctuation and single-year, located citations):
  - Directly stated: `"Income from operations" = 124,000 per "Consolidated Statements of Operations", FY2019 (2019 column)`
  - Loss (negative, parentheses preserved): `"Loss from operations" = (259,998) per "Consolidated Statements of Comprehensive Loss", FY2018 (2018 column)`
  - Calculated D&A: `"Depreciation of property, equipment and improvements" = 18,400; "Amortization of intangible assets" = 7,100 — both per "Consolidated Statements of Cash Flows", FY2019 (2019 column); 18,400 + 7,100 = 25,500`
  - OI derived: `No "Operating income" line present; "Total revenues" = 357,595; "Cost of revenues" = 198,400; "Selling, general and administrative" = 89,200; "Research and development" = 44,300 — all per "Consolidated Statements of Operations", FY2019 (2019 column); 357,595 − 198,400 − 89,200 − 44,300 = 25,695`
  - NOT FOUND: `No income tax line found; searched "Consolidated Statements of Operations" and Notes titled "Income Taxes" and "Summary of Significant Accounting Policies"`

### Comments column rules
Keep each comment short (1–2 sentences max). Flag only real issues. Examples:
- `"D&A not separately disclosed on income statement face — embedded in G&A"`
- `"FY1994 is a split year (8 months Predecessor + 4 months post-Acquisition); pro forma figures used"`
- `"OI includes $249M one-time purchased R&D write-off per Note 2"`
- `"XINT sourced from Note 6 (gross interest expense); income statement shows net interest only"`
- If everything is clean: leave blank or write `"No issues"`

### Formatting rules
- Arial font throughout
- Bold and freeze the header row
- Value column: number format `#,##0;(#,##0);-` (raw as-reported integers, no decimals) — if NOT FOUND, text format
- Amount In column: number format `#,##0` (comma-separated integer, no decimals)
- year, FY, ACIK, Deal Number, SEC Link, Reasoning, Comments, Variable Name, Cash Direction columns: text format
- Cash Direction column: center-aligned; `Cash In` green text (RGB 0,128,0), `Cash Out` red text (RGB 255,0,0), `N/A` gray text (RGB 128,128,128)
- Blue text (RGB 0,0,255) for all directly extracted Value cells
- NOT FOUND Value cells: red text (RGB 255,0,0)
- Comments column: black italic text
- Reasoning column: black text, wrap text enabled
- Auto-fit column widths

**Save to: `/mnt/user-data/outputs/sec_extraction_{CIK}_{deal_year}.xlsx`**

---

## Step 7 — Add FY Column

After writing all rows, verify the FY column contains the correct YYYYMMDD date for each row:
- Year N rows → actual fiscal year-end date of the primary 10-K (e.g. `20190927`)
- Year N-1 rows → actual fiscal year-end date of the comparative period (e.g. `20180928`)

These dates must match exactly what appears in the filing, not a calendar-year assumption.

---

## Step 8 — Summary Report (in chat)

Print the updated checklist (all steps ticked), then the summary:

```
Extraction Progress:
- [x] Step 1: Search SEC EDGAR and locate 10-K filing
- [x] Step 2: Apply fiscal-year mapping rule
- [x] Step 3: Detect reporting units and scaling multiplier
- [x] Step 4: Extract all 7 variables for Year N and Year N-1
- [x] Step 5: Produce Excel output file
- [x] Step 6: Add FY column (YYYYMMDD)
- [x] Step 7: Print summary report in chat

COMPANY:              {AcquirorFullName}
DEAL NUMBER:          {deal_number}
CIK:                  {CIK}
DEAL YEAR:            {deal_year}
FISCAL YEAR END:      {date}
FISCAL YEAR MAPPING:  {mapping used}
AMOUNT IN:            {numeric multiplier, e.g. 1,000 / 1,000,000 / 1}

                      YEAR N ({year})     YEAR N-1 ({year-1})   Cash Direction
OI:                   {raw value}         {raw value}           {Cash In/Out}
D&A:                  {raw value}         {raw value}           {Cash In/Out}
XINT:                 {raw value}         {raw value}           {Cash In/Out}
TXT:                  {raw value}         {raw value}           {Cash In/Out}
DVP:                  {raw value}         {raw value}           {Cash In/Out/N/A}
DVC:                  {raw value}         {raw value}           {Cash In/Out/N/A}
AT:                   {raw value}         {raw value}           N/A

SEC FILING URL(S):    {url}
COMMENTS:             {missing items, scaling notes, assumptions}
```

---

## Strict Rules

- Return only verified values from SEC filings
- If a value cannot be found, return `NOT FOUND` (in both chat and Excel)
- Do not guess
- Do not use external data sources except to locate the SEC filing on EDGAR
- Do not collect board or governance data
- Do not read any spreadsheet provided by the user as a data source
- **Value column stores raw as-reported numbers** — do NOT scale values in the Excel output
- **Amount In column stores the numeric multiplier** (1,000 / 1,000,000 / etc.) — never the word "Thousands" or "Millions"
- **FY column stores the exact fiscal year-end date in YYYYMMDD format** from the filing
- Reasoning column must use exact string labels from the filing with exact raw numbers
- Preserve signs exactly as reported or implied by the filing
- Always produce the Excel file — it is a required output
- Deal Number is provided by the user — always carry it through to the Excel output as-is
- **Cash Direction** reflects how the figure is reported in the 10-K (Cash In for income/benefit, Cash Out for loss/expense, N/A for balances and zero/absent flows) — never inferred from the model's sign convention
- **YEAR ALIGNMENT IS NON-NEGOTIABLE.** Every value MUST come from the column whose year header exactly matches N (deal-year fiscal year) or N-1. Confirm the column's year header before recording. Never assume column position; multi-year tables are most-recent-first and a Selected Financial Data table contains N-2/N-3/N-4 that are easy to grab by mistake.
- **Prefer the primary financial statements** (2–3 year comparatives) as the source of record. Treat 5-year Selected Financial Data tables as cross-check only — they are the most common cause of off-by-one-year errors.
- **Tie-out check:** where possible verify each year's figures with an arithmetic identity from the same filing (e.g. Net income = Pretax income + Income tax; Operating income = Gross profit − Total operating expenses). If it does not tie, the columns are misaligned — re-read before recording.
- The Reasoning field must state the **exact year header** the value was read under (e.g. 'per FY2018 10-K Consolidated Statements of Operations, 2018 column = ...') so alignment is auditable.
- **The Reasoning must be VERBATIM and SEARCHABLE.** Quote each filing line label character-for-character (exact wording, capitalization, punctuation, spacing) so the user can copy the quoted text, Ctrl+F it in the filing, and land on the exact line. Never paraphrase, re-case, or abbreviate a quoted label. Keep the filing's own number formatting (commas; parentheses for negatives). Cite the statement by its exact title and the year column. One year per cell — never combine N / N-1 in a single Reasoning cell.
