# The 2025–2027 Refinancing Wall

**Skills:** Google Sheets · debt maturity analysis · interest rate stress testing · REIT credit analysis · scoring models

**Keywords:** Refinancing risk · Interest rate risk · Debt maturity analysis · Credit analysis · Stress testing

I wanted to see which REITs get hurt most when debt taken out at low rates has to be refinanced in 2025–27. I built the maturity profiles for four REITs from their filings, repriced the maturing debt at a higher rate, and flagged a "Red Zone" for the ones that fail too many tests.

**Model (Google Sheets, view only):** [open the model](https://docs.google.com/spreadsheets/d/1UIf8hAUptJh2spfXuyrhGxHV_eaP7zasBhPn-DdrDIo/edit?usp=sharing)

![Refinancing wall headline](assets/refi_wall_headline.svg)

**What I found** (refinancing at 8.5% instead of 6.5%)
- **Boston Properties is the most exposed.** About 67% of its debt comes due in 2025–27, and the extra interest equals about 17.5% of FFO. Its net debt is already 7.65x EBITDA, above the 6x test
- **Simon Property Group** reprices 41% of its debt, costing about 4.7% of FFO. It also lands in the Red Zone
- **Equity Residential and Prologis stay out of it,** with less debt repricing and stronger cash flow behind it

**How the Red Zone works:** a REIT is flagged when it trips 2 of 4 tests: extra interest above 3% of FFO, net debt above 6x EBITDA, more than 30% of debt repricing, or a resilience score below 0.65.

**Notes:** the stress test measures extra interest against FFO, the cash flow measure REITs report. Leverage uses each company's own reported net debt to EBITDA at year-end 2024 (BXP 7.65x, Simon 5.2x, Equity Residential 4.38x, Prologis 4.6x), with the source in the sheet. The executive summary is in `memo/` and the full framework is in [METHODOLOGY.md](METHODOLOGY.md).

## Pipeline

```mermaid
flowchart LR
    S0["10-K debt schedules<br/>maturities 2025–27"]
    S1["Repricing stress<br/>+200 bps"]
    S2["Extra interest<br/>as % of FFO"]
    S3["Resilience score<br/>0 to 1"]
    S4["Red Zone<br/>2 of 4 tests"]
    S0 --> S1 --> S2 --> S3 --> S4
```
