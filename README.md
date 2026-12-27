# European Buyer Screen: Florida Healthcare Business

A sell-side buyer screen that identifies and ranks five European strategic acquirers for a hypothetical Florida healthcare business, built entirely from public sources.

**[Read the full buyer screen (PDF)](https://github.com/LewisRedmond/Florida-Healthcare-Buyer-Screen/blob/main/report/Lewis%20Redmond%20Buyer%20Screen%2020-12-2026.pdf)**

---

## Overview

On a sell-side M&A mandate, one of the first things an adviser needs is a list of who is most likely to buy the business. This project builds that list for a hypothetical target:

> A Florida hearing care clinic group or direct-to-consumer medical supplies business with **$10–40m revenue**, serving Florida's older population, 22.8% of whom are aged 65 or over (US Census Bureau, 2025).

Each buyer is assessed on its recent US acquisitions, deal sizes, stated strategy and links to Florida, then given a High, Medium or Low fit rating.

## Key findings

| Buyer | Country | Most relevant US deal | Fit | Why |
| --- | --- | --- | :---: | --- |
| Amplifon | Italy | Safe in Sound / SISH Tucson (2025) | **H** | Repeatedly buys $15–20m-revenue hearing care businesses, the target's size, though so far only its own franchisees |
| Demant | Denmark | TruEAR, Central Florida (2025) | **H** | Has bought Florida hearing clinics three times since 2021 and says it wants more presence there |
| Coloplast | Denmark | Comfort Medical, Coral Springs FL (2016) | **M** | Owns a Florida direct-to-consumer platform a small supplier could be added to, but the deal is nine years old |
| Sonova | Switzerland | Alpaca Audiology (2022) | **L** | Only US deal found was a $120m-revenue platform, three to twelve times the target's revenue |
| Getinge | Sweden | Healthmark Industries (2023) | **L** | Sells to hospitals rather than patients, with no Florida presence found |

**Summary:** Amplifon and Demant are the strongest fits. Coloplast is a credible buyer for a direct-to-consumer supplier. Sonova (deal size too large) and Getinge (hospital-focused) are unlikely buyers.

The full table, with deal sizes, buyer rationale, target descriptions and a source for every row, is in the [report](https://github.com/LewisRedmond/Florida-Healthcare-Buyer-Screen/blob/main/report/Lewis%20Redmond%20Buyer%20Screen%2020-12-2026.pdf). The same data is in [`data/buyer_screen.csv`](https://github.com/LewisRedmond/Florida-Healthcare-Buyer-Screen/blob/main/data/buyer_screen.csv).

## Method

1. **Define the target:** sector, location, revenue range and what makes it attractive.
2. **Build a longlist:** European healthcare companies with US acquisitions, found through buyer press releases, trade press and deal databases.
3. **Record deal facts:** target, date, price or "undisclosed", and what the target did.
4. **Capture the stated rationale:** what each buyer said it wanted, in its own words where possible.
5. **Assess fit on five criteria:** deal size, geography, capability, recency and stated strategy.
6. **Check figures against more than one source,** preferring the buyer's own announcement.

More detail is in [METHODOLOGY.md](https://github.com/LewisRedmond/Florida-Healthcare-Buyer-Screen/blob/main/METHODOLOGY).

## Repository structure

```
florida-healthcare-buyer-screen/
├── README.md
├── METHODOLOGY.md        How buyers were found and assessed
├── REFERENCES.md         Full Harvard reference list
├── data/
│   └── buyer_screen.csv  The buyer screen as structured data
└── report/
    ├── Lewis_Redmond_Buyer_Screen_20-12-2026.pdf
    └── Lewis_Redmond_Buyer_Screen_20-12-2026.docx
```

## Skills demonstrated

- Sell-side buyer identification and screening
- Cross-border M&A research (European acquirers of US businesses)
- Comparable deal research and simple valuation reference points (e.g. 17.1x EBITDA for Getinge / Healthmark)
- Source verification and Harvard referencing
- Presenting research for a decision-maker on one page

## Limitations

- **The target is hypothetical.** No real company was approached or assessed.
- **Most deal values are undisclosed,** so size fit for Amplifon and Demant rests on target revenue, not price.
- **Gaps still open:** whether Amplifon owns Florida stores or has bought a non-franchisee, and whether Sonova or Coloplast have made US bolt-on deals since 2022.

## Disclaimer

Prepared from public information only for educational and portfolio purposes. It is not investment advice, and it is not affiliated with or endorsed by any company named. Figures are as reported in the cited sources, accessed December 2026.

## Author

**Lewis Redmond**, BSc Economics, University of Bath
[LinkedIn](https://www.linkedin.com/in/lewis-redmond1/)
