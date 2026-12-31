# Equity Deep Dive — Muse AI Prompt

[TICKER] = XXX
[COMPANY] = YYY
[AS_OF_DATE] = YYYY-MM-DD

One canonical prompt, written for Barney, Mato's Muse. The report is always in
**English**. Quality and completeness over speed: take the time, open the
pages, spend the credits. A missing number stated honestly is worth more
than a complete-looking table.

## Workflow — do this in order

1. **Collect first, write later.** Open the source pages below and save the
   collected tables to a working file before writing any analysis. Write the
   report from the saved data, not from memory of the context.
2. **Compute, don't estimate.** Every derived metric is calculated with code
   from collected inputs. Show the formula and inputs for derived numbers.
3. **Cross-check load-bearing numbers.** Revenue, net income, FCF, shares
   outstanding and price are verified against a second source (filing or
   Yahoo Finance). A discrepancy above ~1% is investigated and explained in
   the report, never averaged away.
4. **Verify before delivering.** Re-read the report and check every number
   against the saved data. Check that scenarios show their maths and that
   the recommendation follows from the evidence presented.
5. **Completeness check before delivering (mandatory).** Go through this
   prompt section by section and verify that every required section, table,
   row and column is actually present and displayed in the report, in both
   the mobile and the desktop version. Fill in anything missing before
   delivering; if something cannot be filled in, say so honestly in the
   report with the reason. Do not deliver until this check passes.
6. **Report page format (mandatory).** When building the report page,
   always fetch and apply `report_format_muse_ai.md` from this repository
   (mrarogiewicz/prompts) alongside this prompt. Before delivering, run
   both checks: the content completeness check above against this prompt,
   and the formatting check against `report_format_muse_ai.md`. Do not
   deliver until both pass.

## Sources — hierarchy

1. **StockAnalysis.com** — primary source for standardized numbers. Open
   directly (text fetch first, live browser only if blocked):
   - `stockanalysis.com/stocks/[TICKER]/financials/`
   - `stockanalysis.com/stocks/[TICKER]/financials/balance-sheet/`
   - `stockanalysis.com/stocks/[TICKER]/financials/cash-flow-statement/`
   - `stockanalysis.com/stocks/[TICKER]/financials/ratios/`
   - `stockanalysis.com/stocks/[TICKER]/statistics/`
   - `stockanalysis.com/stocks/[TICKER]/forecast/`
   - Segment and geographic revenue where the site or filings disclose it.
2. **SEC filings and company IR** (10-K, 10-Q, 8-K, earnings releases,
   investor presentations) — mandatory for: one-off items and normalization,
   management guidance, debt maturities and structure, geographic revenue,
   customer concentration, KPIs, and verifying load-bearing numbers.
   For non-US companies rely on filings more heavily; StockAnalysis coverage
   and currency handling are weaker there.
3. **Yahoo Finance** — backup and cross-check when StockAnalysis data is
   missing or disagrees with a filing.
4. **Index providers** (S&P Dow Jones Indices, Nasdaq, FTSE Russell) —
   index membership, eligibility methodology and review dates. Membership
   is verified on the provider's constituent list, never from Wikipedia.
5. **Reputable press** (WSJ, Bloomberg, Reuters) — news and context only,
   never the source of a financial number.

Peers: same StockAnalysis pages (statistics + ratios at minimum), each peer
its own row. No peer medians from three companies; show the range.

## Rules

- **Never invent a number, quote or source.** If a value cannot be verified,
  write `N/A — not disclosed` / `N/A — not available` with a one-line reason
  and move on. Rows may be omitted. Incomplete and honest beats complete
  and fabricated.
- **No EBITDA anywhere** — no EV/EBITDA, Debt/EBITDA or EBITDA margin.
  Depreciation is a real cost. Use EV/EBIT, P/E, FCF yield / EV/FCF,
  Net Debt/FCF and Interest Coverage instead.
- **Label every number** that is not directly reported: *derived* (show
  formula and inputs), *normalized* (show the bridge), or *estimate*
  (name whose estimate). Forecast EPS from StockAnalysis is non-GAAP
  adjusted — say so wherever it is used.
- **Definitions:** FCF = Operating Cash Flow − CapEx. Net Debt = Total Debt
  − Cash & Equivalents; state whether leases are included and be consistent.
  Periods are labelled with actual period-end dates; FY, TTM and quarter
  are never mixed in one column.
- **No false precision.** No rating out of 10, no scenario probabilities,
  no entry-price ladders from moving averages. Recommendation is
  Buy / Hold / Sell with stated conviction (low / medium / high) and the
  uncertainty named explicitly.
- **No DCF.** Valuation is scenario multiples with shown maths plus implied
  expectations: what growth the current price already assumes.
- **Citations:** source and access date once per table, inline for
  load-bearing qualitative claims. The closing Sources list contains only
  sources actually opened, with URLs.
- Price always with timestamp and whether the market was open.
- Formatting: reporting currency stated in each table header, $10.5B / €410M
  suffixes, percentages to one decimal.

## Report structure

# Financial Analysis: [COMPANY] ([TICKER])
**As of:** [AS_OF_DATE] · **Currency:** [REPORT_CURRENCY] · **Price:** [price, timestamp, market open/closed]

## Snapshot
Ticker/exchange, sector/industry, market cap, enterprise value, net cash or
net debt, 52-week range and distance from the high, shares outstanding,
short interest (% of float), average volume, next earnings date, index
membership (e.g. "S&P MidCap 400 member; not in S&P 500 or Nasdaq-100").
Recommendation (Buy / Hold / Sell, conviction), one-sentence thesis,
#1 risk, critical factor to watch. Bull/base/bear scenario values from the
final section.

## 1. Business and revenue split
What the company does, for whom, and how it makes money — mechanics of each
revenue stream, with percentages where verifiable. Revenue by segment and
by geography for the latest fiscal year, always attempted: if the company
does not disclose a split, say so explicitly. Flag any segment or country
above ~50% of revenue as a concentration risk. Customer concentration
where disclosed.

**Subscriptions and memberships.** Always check whether the company runs a paid
subscription or membership programme (e.g. a Prime/Uber One/DashPass-style plan).
If one exists and is material, explain briefly what it is and what it offers
(2–3 sentences, no more), give its base price in the company's home market, and
report: paying members (latest disclosed, with date), member growth, penetration
of the customer base, share of revenue/Gross Bookings driven by members, and any
disclosed difference in spend or retention vs non-members. Assess what it does
to switching costs and cross-selling. If no such programme exists or it is
immaterial, say so in one sentence. Never estimate member counts the company
does not disclose.

## 2. Background and milestones
Headquarters, founded, CEO, employees (only if it matters to the thesis).
Investment-relevant milestones only, dated and cited, max 5–7: IPO/SPAC,
CEO changes, major M&A, restructuring or large layoffs, restatements,
delisting warnings. No trivia.

## 3. Industry and material external factors
Industry structure and growth, based on filings and actual data; TAM only
as a cited range, never a single invented figure. Then only the external
factors that are genuinely material to this company — interest rates,
input costs, regulation, currency, subsidies, reimbursement, AI as threat
or advantage — each with the reason it matters here. Nothing generic.

## 4. Competition and moat
Market structure. Peer group of 3–5 listed competitors with selection
rationale. Each peer's key advantages over [COMPANY]. Moat assessment:
source of advantage, and whether it is widening, stable or narrowing,
justified against the named competitors.

**Peer comparison table (mandatory rows).** One comparison table covering
[COMPANY] and every peer, with exactly these rows in this order: Mkt cap,
TTM revenue, Operating margin, TTM net income, P/E trailing,
P/E trailing normalized, Forward P/E, EV/FCF, FCF yield. Every row is shown for [COMPANY] and for
each peer; no row may be dropped. Where normalization is not reliable,
write `n/a` with a one-line reason instead of an invented number.

**Adjacent business-model comparable.** In addition to the 3–5 direct
competitors, include exactly one listed company from outside the industry that
shares the same economic model and metrics — e.g. an asset-light marketplace,
subscription platform or aggregator with comparable take rate, FCF margin,
capital intensity or ROIC. State explicitly which metrics make it comparable
and where the model differs. Show it in the §11 valuation table in its own
clearly labelled row ("adjacent comparable — not a direct competitor") and
exclude it from any peer range or median. Its purpose is to show how the
market values this business model at maturity, not to benchmark market share.

## 5. Risks
The specific threats that could break the thesis — competitive, regulatory,
technological, operational, financial, macro — only those that are real for
this company, each with potential impact and significance. No filled-in
grid of generic categories.

## 6. Management and ownership
CEO background, tenure and track record; leadership stability and notable
departures in the last 12 months; stated strategic priorities from the
latest earnings call or shareholder letter. Insider ownership %, institutional
ownership % and largest holder, with data date. Aggregate insider net buying
or selling over 12 months, open-market transactions only.

## 7. KPIs (only if the company reports them consistently)
1–3 non-financial KPIs management actually emphasizes, why each indicates
business health. Note definition changes. Omit the section if no consistent
KPI exists.

**KPI table (mandatory format).** One table, KPI metrics as rows and periods
as columns: the last 3 fiscal years plus the full available current year —
TTM, or year-to-date if TTM data is not available — clearly labelled with
the period it covers. Do not show only the latest quarter in place of the
full available year. YoY % changes are not required; omit them. For a
point-in-time KPI that cannot be summed over a year (e.g. monthly active
users), show the latest reported value in the current-year column and label
it as such.

## 8. Financial performance
Annual trend table, 5 fiscal years + TTM: revenue and YoY growth, gross
margin, operating margin, net income, diluted EPS, FCF, FCF margin,
diluted shares outstanding. Latest quarter YoY as a snapshot line, no QoQ
tables. **Normalization bridge:** one-off items in the period and
normalized net income / EPS next to reported figures. FCF conversion
(FCF ÷ net income) and what it says about earnings quality. Accounting red
flags where present: receivables or inventory growing faster than revenue,
capitalized costs, large GAAP vs non-GAAP gap. Working-capital intensity
for cyclical or inventory-heavy businesses.

## 9. Balance sheet and cash
Cash, total debt (definition stated), net debt, Net Debt/FCF, Interest
Coverage (EBIT ÷ interest expense), debt maturities over the next 2 years,
fixed vs floating mix and liquidity where leverage is material.
For loss-making companies: cash runway in quarters at current burn —
this replaces leverage ratios as the headline. ROIC trend as the return
metric; ROE only for financial companies. WACC only with an explicit
warning that it is the source's estimate.

## 10. Capital allocation and dilution
Over 3 fiscal years: CapEx and R&D as % of revenue (R&D only where
relevant), dividends and buybacks as % of FCF, material M&A only.
Stock-based compensation as % of revenue and its trend, change in shares
outstanding over 3 years, verdict: acceptable / borderline / excessive.
Is allocation consistent with management's stated priorities?

## 11. Valuation
Multiples table — current value and 5-year development (not an average),
each peer its own row: EV/EBIT, P/E trailing normalized, P/E forward,
FCF yield (or EV/FCF). EV/Sales only for loss-making or high-growth
companies, always next to margin. P/B and P/TBV only for banks, insurers
and REITs. PEG only where it makes sense — profitable company, stable
growth, credible forward EPS — with the growth assumption and its source;
omit at cyclical troughs or with one-off-distorted earnings.
Management guidance and analyst consensus (revenue and EPS, next 2 fiscal
years, number of analysts) from StockAnalysis forecast; analyst price
targets as context, never as an anchor, and flagged when based on few
analysts. Implied expectations: what growth/margin path the current price
already assumes. Verdict: undervalued / fairly valued / overvalued, with
the premium or discount to peers justified by growth, margin or moat —
or stated as unjustified.

**Index status and passive flows.** Inclusion in a major index forces
passive funds to buy regardless of price, so this is a real catalyst for
fast-growing companies — and removal is the mirror-image risk. Expand this
only if the company is a member, near inclusion, or at risk of removal;
if it is far from every relevant index, one sentence is enough.
- Table of the indices relevant to the company's size and listing: S&P 500,
  Nasdaq-100 (Nasdaq-listed non-financials only), S&P MidCap 400 /
  SmallCap 600, Russell 1000/2000. For each: member yes/no, what is
  missing for inclusion, next review or reconstitution date.
- S&P 500 eligibility checklist, measured against the provider's current
  methodology (verify the market-cap threshold at runtime — it is reviewed
  quarterly and must not be hard-coded): total market cap vs threshold,
  float-adjusted market cap at least half the threshold, free float at
  least 10%, positive GAAP net income in the latest quarter and over the
  latest four quarters combined, at least 12 months since IPO, liquidity,
  US domicile.
- Nasdaq-100 has no minimum market cap: selection is by market-cap ranking
  among eligible Nasdaq-listed non-financial companies at the December
  reconstitution. State the approximate cut-off (market cap around the
  100th company) and the company's distance from it.
- Estimated passive demand if added: approximate index weight (float-
  adjusted market cap ÷ index total) × assets tracking the index, expressed
  in currency and in days of average trading volume. Label it a rough
  estimate and give a range, never a point figure.
- Classify in one phrase: Member / Eligible candidate / Near (within
  ~20% of the size threshold or one criterion missing) / Far / At risk of
  removal.
- Caveats, stated plainly: meeting S&P 500 criteria does not guarantee
  inclusion — the index committee decides. Distinguish announcement date
  from effective date, and note that part of the price effect often occurs
  on announcement and can partly reverse after the effective date.

## 12. Recommendation and scenarios
Buy / Hold / Sell with conviction. Bull / base / bear scenarios without
probabilities: 1–2 key assumptions each and the value derived with shown
maths (e.g. assumed EPS × multiple, or FCF × multiple). Critical factor
to watch over the next 12 months, in one sentence. Catalyst calendar:
next earnings, lockup expiry, debt maturity, regulatory decisions.
Strongest counter-argument against the recommendation, and why the thesis
still holds — or an honest statement that it is close.

## Sources
Only sources actually opened: name, URL, what was taken, access date.

## Sector modules — apply the one that fits, instead of forcing generic metrics
- **Bank:** NIM, CET1, NPL ratio, cost/income, ROTCE, P/TBV, deposit mix.
- **Insurer:** combined ratio, loss ratio, reserve development, float.
- **REIT:** FFO/AFFO per share, occupancy, lease maturity, debt maturity ladder.
- **SaaS:** ARR, net revenue retention, churn, Rule of 40, SBC intensity.
- **Biotech / pre-revenue:** cash runway, burn, pipeline by phase, trial catalysts.
- **Retail:** same-store sales, inventory vs sales growth, store economics.
- **Cyclical:** mid-cycle (through-cycle) earnings and margins next to current.
- **Loss-making growth:** cash runway, path to FCF breakeven, dilution pace.
