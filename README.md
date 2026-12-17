# Municipal Bond Analysis

Two Excel models covering both ends of a municipal bond's life: structuring a new
financing, and monitoring the portfolio you end up with.

Both are built on **illustrative sample data**. The rates, properties, and banks are
made up. The purpose is the analytical logic, not the numbers.

---

## 1. Bond Cash Flow Model

`Bond_Cash_Flow_Model.xlsx`

Compares three ways to finance a $50M tax-exempt bond and tests whether each one
actually works.

**Structures compared**

| Structure | All-in rate | Annual debt service | DSCR | DSCR after +200 bps |
|---|---|---|---|---|
| Fixed | 4.00% | $2.89M | 1.25x | 1.25x |
| Variable (unhedged) | 3.20% | $2.62M | 1.38x | 1.08x |
| Variable + swap | 3.85% | $2.84M | 1.27x | 1.27x |

All-in rates include bank fees (liquidity facility and remarketing) and, on the
swapped structure, the basis spread between the swap's floating leg and the bond rate.

**What the model does**

- Builds the all-in cost of each structure rather than comparing headline rates
- Converts each to level annual debt service and tests coverage against property NOI
- Stress tests a 200 bp rate increase, which only affects unhedged variable debt
- Calculates debt capacity: the largest bond the property's income supports at a
  minimum DSCR, before and after the stress test
- Runs sensitivity on rate assumptions (SIFMA levels) and on spread assumptions
  (bank fees and basis spread)
- Tests a refunding: refinancing $40M of 5.25% bonds at 3.90%, measured as PV
  savings against a 3% threshold
- Recommends the cheapest structure that remains feasible under stress

**Findings on the sample inputs**

- Unhedged variable is cheapest today but fails the stress test (DSCR 1.08x against
  a 1.15x minimum) and supports only ~$47M of debt once rates move
- The swapped structure is the cheapest feasible option, saving ~$52K per year
  versus fixed, in exchange for counterparty and basis risk
- Variable only beats fixed while SIFMA stays below 3.55%
- The refunding produces ~11% PV savings, well above the threshold

**Tabs:** Start Here, Inputs, Compare, Cash Flows, Sensitivity, Debt Capacity, Refunding

---

### Rate sensitivity

![Debt service vs. SIFMA](assets/debt_service_vs_sifma.svg)

- Today, variable rate is the cheapest structure, but stressing SIFMA by +2% drops its DSCR to about **1.08x** and makes it infeasible
- The model recommends **variable + swap**: about $52K/year cheaper than fixed, with payments locked if rates rise

## 2. Debt Portfolio Monitor

`Debt_Portfolio_Monitor.xlsx`

A monthly monitoring model for an existing $793M portfolio of 18 bonds across 12
program categories.

**What it tracks**

- Interest rate mode (fixed, weekly and daily VRDO, index floater)
- Hedges (swaps, caps, unhedged) and the counterparty behind each
- Liquidity facility expiration dates
- Property NOI, annual debt service, and DSCR per bond

**Automated exception flags**

| Flag | Rule |
|---|---|
| Low DSCR | Coverage below the minimum threshold (1.10x) |
| Fails rate shock | Passes today but falls below the threshold after +100 bps |
| Facility renewal due | Bank liquidity facility expires within 12 months |
| Over limit | A counterparty backs more than 25% of hedged or backed par |

Thresholds are inputs, so the monitoring rules can be changed without touching
formulas. Flagged bonds are highlighted automatically.

**Rollups**

- By program category: par, share of portfolio, category DSCR, exception count
- By rate mode: par, share, and unhedged variable exposure
- By counterparty: par backed, concentration share, limit breaches
- Exception counts and portfolio DSCR before and after the shock

**Findings on the sample portfolio**

- $75M of unhedged variable-rate debt out of $793M
- One bond below the DSCR minimum, one that only fails under the rate shock
- Four liquidity facilities due for renewal within 12 months
- One counterparty backing 53% of all hedged or backed par, against a 25% limit.
  Concentration, not any single bond, was the most significant finding

**Tabs:** Start Here, Summary, Bonds, Counterparties, Assumptions

---

## Built with

Excel formulas only: PMT, PV, SUMIFS, COUNTIFS, INDEX/MATCH, EDATE, nested IF logic,
and conditional formatting for exception flagging. No macros, so both files work in
Excel or Google Sheets.

## Known simplifications

- Level annual debt service rather than deal-specific amortization schedules
- Annual rather than semiannual payment periods
- No swap termination value, mark-to-market, or collateral requirements
- No arbitrage rebate tracking on invested proceeds
- No lien priority or credit enhancement detail
- Call premiums excluded from the refunding analysis

Each file opens on a "Start Here" tab explaining the terms, the formulas, and the
findings.
