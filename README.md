# OBBBA Tax Data 2026–2027

Machine-readable federal tax data for the **One Big Beautiful Bill Act (P.L. 119-21)** era: tax year 2026 official brackets and standard deductions, projected 2027 numbers, and every OBBBA statutory deduction amount (overtime premium, tips, car loan interest, senior deduction, SALT ratchet) with phase-down rules and verified sources.

Content sites lag this data by months. This dataset is versioned, source-labeled, and updated when the IRS publishes official numbers.

## Why this exists

The 2025 tax law added four new above-the-line deductions and rewrote the SALT cap with a ratchet and a 30%-of-MAGI phase-down. Most calculators and articles still run 2025 numbers or quietly mix official and projected figures. Every number here carries a source tag, and 2027 projection numbers are labeled as projections so you never accidentally ship them as law.

## Data files

| File | Contents |
|---|---|
| `data/obbba-tax-data-2026-2027.json` | Full dataset: brackets, standard deductions, SALT cap + phase-down, OBBBA deduction caps and phase-outs, 1099 threshold |
| `data/tax-brackets-2026-2027.csv` | Flat bracket table (year, filing status, floor, ceiling, marginal rate) for spreadsheets and pandas |

## Key numbers at a glance

- **Overtime premium deduction**: $12,500 cap ($25,000 MFJ), phase-down $100/$1,000 MAGI over $150k ($300k MFJ), non-exempt W-2 employees only, 2025–2028 window
- **Tips deduction**: $25,000 flat cap, same phase-down
- **Car loan interest**: $10,000 cap, phase-out from $100k ($200k MFJ)
- **Senior deduction**: $6,000 per person 65+, phase-down from $75k ($150k MFJ)
- **SALT cap**: $40,000 (2025) → $40,400 (2026) → $40,804 (2027), +1%/yr through 2029, back to $10,000 in 2030; reduced 30% of MAGI over $500k/$505k, floored at $10k
- **Form 1099-NEC threshold**: $600 → $2,000 (2026 payments)

## Sources

- 2026 official: IRS Rev. Proc. 2025-32 / IR-2025-103 — https://www.irs.gov/pub/irs-drop/rp-25-32.pdf
- 2027 projected: Wolters Kluwer (Sept 2026 CPI) — https://wolterskluwer.com/en/expert-insights/projected-2027-federal-tax-brackets
- Statutory amounts: P.L. 119-21, 26 U.S.C. §164(b)(7), IRS Notice 2025-69

## Tools that use this data

- **OBBBA Calculators** — free calculators for overtime, tips, SALT/MAGI, senior, and car loan interest deductions, no sign-up: https://obbbacalculators.com/
  - Overtime: https://obbbacalculators.com/overtime/
  - SALT + MAGI: https://obbbacalculators.com/magi-salt-deduction/
  - 2027 brackets: https://obbbacalculators.com/2027-tax-brackets/

## 中文说明

美国 2025 年新税法（OBBBA，公法 119-21）机器可读数据集：2026 官方税率表、2027 预测值、加班费/小费/车贷利息/老年人四项新扣除额与递减规则、SALT 上限棘轮。每个数字带来源标签。配套免费计算器：https://obbbacalculators.com/

## License

- Data: [ODbL 1.0](https://opendatacommons.org/licenses/odbl/summary/) (attribution required)
- Example code and scripts: MIT

## Citing

See `CITATION.cff`.
