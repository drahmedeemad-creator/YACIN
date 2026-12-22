# YACIN – Yellow Analytical Cost INdex

A free web tool that computes the full cost of analysing one real sample with an analytical method and turns it into a 0–100 score with a 90% uncertainty range.

Red rates analytical performance (RAPI), green the environment (AGREE, GAPI), blue practicality (BAGI) and violet innovation (VIGI). Yellow, the colour of gold, rates money.

## What it does

The user answers 12 questions taken from facts a method paper normally reports (instrument, batch layout, solvent volume and grade, standards, consumables, lab-made materials, run time, auxiliary equipment, hands-on time and waste type). YACIN then computes ten cost items per real sample:

C1 solvents and common reagents · C2 standards and high-value reagents · C3 consumables · C4 lab-made materials · C5 main instrument (capital and service) · C6 auxiliary equipment · C7 energy · C8 gases · C9 analyst labour · C10 waste disposal.

Calibrators, QCs, blanks and system-suitability runs are spread over the real samples of the batch.

## Score

S = (100/3) × (log10 500 − log10 C), limited to 0–100, where C is the cost per real sample in USD. A cost of 0.50 USD scores 100 and 500 USD scores 0.

| Score | Band | Cost per real sample (USD) |
| --- | --- | --- |
| 75–100 | Low cost | ≤ 2.81 |
| 50–74 | Moderate cost | 2.81–15.8 |
| 25–49 | High cost | 15.8–88.9 |
| 0–24 | Very high cost | > 88.9 |

By default every score uses one fixed reference price list (December 2026, a base year), so the same method gets the same score in any country and in any year. Each price and its source is listed in the tool's "Reference prices" tab. Users may switch to "My own prices" and edit any price, the wage or the electricity tariff; such results are labelled "Custom prices" and shown beside the reference score. A 90% range comes from 2,000 seeded random draws. An optional local-currency figure gives the cost in the user's own lab and does not change the score.

## Outputs

- Coin pictogram with a legend of the ten cost items (PNG)
- One-page PDF report with all answers
- CSV export
- Comparison of up to 10 methods: ranking, score chart with 90% ranges, pairwise "which is cheaper" matrix, PDF and CSV

## Links

- Main: https://drahmedeemad-creator.github.io/YACIN/
- Mirror: https://yacin-tool.pages.dev/
- Archive (DOI): https://doi.org/10.5281/zenodo.25512486

## Use offline

Open `index.html` in any modern browser. It is a single file with no server and no outside library. Answers are saved only in the user's browser.

## Authors

Ahmed Emad F. Abbas (corresponding author, dr.ahmedeemad@gmail.com), Omkulthom Al Kamaly, Abdullah H. Alluhayb, Sayed M. Saleh, Galal Magdy, Michael K. Halim.

## License

MIT, see LICENSE.
