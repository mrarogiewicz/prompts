# Equity Report Format — Muse AI Prompt

Formatting rules for the report page built from
`stock_analysis_muse_ai.md`. The research prompt decides content and
numbers; this prompt decides how the page looks. Apply every rule from
the first version, not as a later fix.

## Page structure

- [ ] One thin sticky contents row (~42 px) showing the current
      section. Tap expands the full section menu, tap a section jumps
      there and collapses back to one row. No multi-row menu, no empty
      space under the row when collapsed, background slightly distinct
      from the page so it reads as a menu.
- [ ] Small Mobile/Desktop toggle that takes little screen space.
      Default view auto by screen width, toggle overrides. Mobile
      rules never change the desktop layout.

## Mobile layout

- [ ] Title and ticker centred. Verdict box (Buy/Sell/Hold +
      conviction) and its text centred. Short cell text centred.
- [ ] Bold only truly key words in long texts. Numbers are not key
      words. If good bolding is hard, drop it.
- [ ] Numbers never buried in running text. Use tables, bullets or
      charts everywhere, including management ownership.
- [ ] Snapshot short, stacked, one consistent format. Do not repeat
      header data in the Snapshot.
- [ ] Balance sheet, capital allocation, valuation and recommendation
      stacked, not side-by-side cells.

## Tables

- [ ] Comparison data always in ONE table, never separate cards or
      per-company/per-period lists: companies or periods as columns,
      metrics/items as rows. This applies to Competition, KPIs,
      normalization bridges, multiples now vs history and
      balance-sheet ratios.
- [ ] Every mobile table fills the full card width, no empty space on
      the right.
- [ ] Cells centred. First column only as wide as its content needs;
      give the saved width to the other columns.
- [ ] Headers and values on one line, never wrapped or clipped.
      Short row labels (e.g. Reported NI, Less: tax release).
- [ ] Metric/ratio cells compact and sized to content, never tall
      full-width cards for one number.
- [ ] Ownership: institutions/insiders in the same font as the
      largest holders, below them, separated by a clearly visible
      line.
- [ ] Derived calculations and footnotes below the table, not inside
      cells.

## Labels and charts

- [ ] Short year and quarter labels everywhere, in tables and texts:
      FY25, not FY2025; 26Q3, not Q3 2026. Full dates such as
      30 Dec 2026 stay full.
- [ ] Charts scaled so every bar and label is fully inside the chart;
      labels never overlap. Chart label + value + % on one line.

## Formatting check before delivering (mandatory)

- [ ] Go through this format prompt point by point and verify every
      rule in both the mobile and the desktop version. Fix anything
      that fails before delivering. Do not deliver until the check
      passes.
- [ ] State honestly that a phone-width check is not proof of the
      user's phone rendering. His screenshot is the final evidence.
      Change one part at a time and keep a way back.
