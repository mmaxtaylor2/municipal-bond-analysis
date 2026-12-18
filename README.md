# Municipal Bond Analysis

Two Excel models covering both ends of a municipal bond's life: structuring a new financing, and monitoring the portfolio afterward. Both use **illustrative sample data**.

![Debt service vs. SIFMA](assets/debt_service_vs_sifma.svg)

## 1. Bond Cash Flow Model

Compares three ways to finance a $50M tax-exempt bond:

| Structure | All-in rate | Annual debt service | DSCR | DSCR after +200 bps |
|---|---|---|---|---|
| Fixed | 4.00% | $2.89M | 1.25x | 1.25x |
| Variable (unhedged) | 3.20% | $2.62M | 1.38x | **1.08x** |
| Variable + swap | 3.85% | $2.84M | 1.27x | 1.27x |

- **Unhedged variable is cheapest today but fails the stress test** (1.08x vs. a 1.15x minimum)
- **Variable + swap is the cheapest option that still works:** about $52K/year cheaper than fixed
- **Refunding:** refinancing $40M of 5.25% bonds at 3.90% saves about 11% in present value

## 2. Debt Portfolio Monitor

Monthly monitoring for a $793M portfolio of 18 bonds, with automatic exception flags (low DSCR, rate-shock failures, liquidity facility renewals, counterparty concentration).

- **One counterparty backs 53% of hedged par** against a 25% limit. That concentration was the biggest finding
- **Other flags:** one bond below minimum DSCR, one that fails only under a rate shock, and four facilities due for renewal within 12 months

## Files

- `Bond_Cash_Flow_Model.xlsx`
- `Debt_Portfolio_Monitor.xlsx`

Both use Excel formulas only (no macros) and open on a "Start Here" tab.

Full model logic, flag rules and simplifications: [METHODOLOGY.md](METHODOLOGY.md)
