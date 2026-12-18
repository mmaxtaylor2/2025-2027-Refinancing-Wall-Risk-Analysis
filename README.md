# The 2025–2027 Refinancing Wall

Stress tests four REITs for debt that has to be refinanced in 2025–27 at higher rates, then layers on leverage and operating resilience to decide who lands in the "Red Zone."

**Model (Google Sheets, view only):** [open the model](https://docs.google.com/spreadsheets/d/1UIf8hAUptJh2spfXuyrhGxHV_eaP7zasBhPn-DdrDIo/edit?usp=sharing)

![Refinancing wall headline](assets/refi_wall_headline.svg)

## Results

At a refinancing rate 200 bps higher (8.5% vs. 6.5%):

- **Boston Properties is the most exposed.** About **67% of its debt** comes due in 2025–27, adding about 17% of FFO in annual interest, on top of 11.9x net debt/EBITDA
- **Simon Property Group:** 41% of debt reprices, about 4.7% of FFO. Also in the Red Zone
- **Equity Residential and Prologis stay outside the Red Zone,** thanks to lower repricing and stronger cash flow

## How It Works

1. **Maturity profile:** debt maturing in 2025, 2026 and 2027, plus floating-rate exposure, from company filings
2. **Stress test:** incremental interest on repricing debt as a share of FFO
3. **Resilience score:** weighted coverage, leverage, fixed-rate share and stress impact (0 to 1)
4. **Red Zone:** a company is flagged when it trips 2 of 4 tests (interest hit > 3% of FFO, leverage > 6x, repricing > 30%, resilience < 0.65)

## Files

```
memo/      executive summary
assets/    headline chart and model screenshots
```

Full framework and assumptions: [METHODOLOGY.md](METHODOLOGY.md)
