# Municipal Bond Analysis

**Skills:** Excel (formulas only, no macros) · debt structuring · DSCR · interest rate swaps · refunding analysis · portfolio monitoring

**Keywords:** Debt structuring · Debt service coverage (DSCR) · Interest rate swaps · Refunding analysis · Portfolio monitoring

Two Excel models covering both ends of a municipal bond's life: structuring a new financing and monitoring the portfolio afterward. Both use made-up sample data that I built to practice the workflow.

![Debt service vs. SIFMA](assets/debt_service_vs_sifma.svg)

**1. Bond Cash Flow Model:** three ways to finance a $50M tax-exempt bond

| Structure | All-in rate | Annual debt service | DSCR | DSCR after +200 bps |
|---|---|---|---|---|
| Fixed | 4.00% | $2.89M | 1.25x | 1.25x |
| Variable (unhedged) | 3.20% | $2.62M | 1.38x | **1.08x** |
| Variable + swap | 3.85% | $2.84M | 1.27x | 1.27x |

- **Unhedged variable is cheapest today but fails the stress test** (1.08x against a 1.15x minimum)
- **Variable plus a swap is the cheapest option that still passes,** about $52K a year cheaper than fixed
- **Refunding $40M of 5.25% bonds at 3.90%** saves about 11% in present value, well above a 3% threshold

**2. Debt Portfolio Monitor:** monthly checks on a $793M portfolio of 18 bonds, with flags for low DSCR, rate-shock failures, expiring bank backstops and bank concentration

- **One bank backs 53% of the hedged debt** against a 25% limit, the biggest issue in the portfolio
- **Other flags:** one bond below the minimum DSCR, one that fails only under a rate shock, and four bank backstops due for renewal within 12 months

**Notes:** both workbooks open on a "Start Here" tab. Model logic, flag rules and simplifications: [METHODOLOGY.md](METHODOLOGY.md).

## Pipeline

```mermaid
flowchart LR
    S0["Inputs tab<br/>rates, NOI, terms"]
    S1["Debt service<br/>3 structures"]
    S2["DSCR and<br/>+200 bps stress"]
    S3["Debt capacity<br/>and refunding"]
    S4["Portfolio monitor<br/>exception flags"]
    S0 --> S1 --> S2 --> S3 --> S4
```
