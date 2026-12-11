# Income ETF payouts with return of capital

Per-payout distribution history for 199 option-income and covered-call ETFs from 14 issuers,
with the share of each payout the fund estimated as return of capital (ROC), as published by the issuers.

Published by Derivative Income ETFs: https://derivativeincomeetfs.com

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25095101.svg)](https://doi.org/10.5281/zenodo.25095101)

Also on Zenodo: https://doi.org/10.5281/zenodo.25095101

- **File:** `income-etf-payouts-roc-2026-06-11.csv` (6,431 rows, UTF-8, comma-separated, one row per payout)
- **Ex-dates covered:** 2015-12-25 to 2026-06-11
- **Payouts with a return-of-capital figure:** 5,014
- **Snapshot taken:** 2026-12-11. This is a frozen release; it is not updated in place.
- **SHA-256 of the CSV:** 0ca75248f1394d49f69b2967841fbc549ad3f7146f0617dc8e94da564da5a98b

## Columns

| Column | Meaning |
|---|---|
| ticker | Fund ticker |
| fund_name | Fund name (blank for a few closed funds we have no name on file for) |
| issuer | Fund issuer |
| declared_date | Date the payout was declared, where the issuer gives it (YYYY-MM-DD) |
| ex_date | Ex-dividend date (YYYY-MM-DD) |
| record_date | Record date, where given |
| pay_date | Payment date, where given |
| amount | Payout per share in US dollars, as paid. Not adjusted for later share splits. |
| roc_pct | Estimated share of the payout that is return of capital, in percent (0-100), as stated by the fund. Blank where no figure was published. |
| source_type | Where the row was read: `issuer page` (the fund's own distribution page), `19(a) notice` or `issuer notice` (Section 19(a) notices) |
| source_url | Link to the source document or page, where we have one |

Rows by source: issuer page 3,416, 19(a) notice 2,111, issuer notice 904.

## Things to know

- **ROC figures are estimates.** Section 19(a) notices give the fund's estimate at the time of the payout. The final
  tax character is set at year end and reported on Form 1099-DIV, and it can differ. This file is not tax advice.
- **Amounts are as paid.** Funds that later did a share split or reverse split are not restated, so compare
  per-share amounts across a split with care.
- **Coverage is not complete.** Only payouts read from issuer pages or notices are included. Payouts we only know
  from third-party price feeds are left out, so some funds have gaps.
- **Six-month delay.** The newest payouts are held back; this release stops at 2026-06-11.
- **Corrections:** if you find an error, write to us through https://derivativeincomeetfs.com/contact.

## License and credit

Released under Creative Commons Attribution 4.0 (CC BY 4.0). You may share and adapt it, including commercially,
if you give credit. Suggested credit (or cite the DOI above): "Source: Derivative Income ETFs (derivativeincomeetfs.com), compiled from
issuer distribution pages and Section 19(a) notices."

Information only, not investment advice.
