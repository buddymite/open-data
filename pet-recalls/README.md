# Pet food and pet product recalls in the US, Canada and UK, 2002 to 2026

Open data from [BuddyMite](https://buddymite.in/recalls/), the pet money and safety data site.

**Corrections, 23 December 2026.** Version 2026.12 left out 283 notices, because our filter only kept notices that name an animal. Version 2026.12.1 added 156 of them (134 US FDA, 20 Health Canada, 2 UK FSA). Version 2026.12.2 adds 127 more US FDA notices, found by reading every FDA veterinary recall the filter had left out: 744 notices instead of 461. The Zenodo record [10.5281/zenodo.25355271](https://doi.org/10.5281/zenodo.25355271) still holds version 2026.12, so use the files here. Product names were also tidied.

Version 2026.12.2. Published by BuddyMite, https://buddymite.in/recalls/

744 official recall notices for pet food, treats, medicines and other pet products from the US FDA, Health Canada and the UK Food Standards Agency, matched to 704 brands. Read on 2026-12-23.

## Files

- `notices.csv`: 744 rows
- `brand_rows.csv`: 1,226 rows
- `products.csv`: 3,937 rows
- `brands.csv`: 704 rows

CSV, UTF-8, comma separated. An empty cell means we have no figure.

## Columns

### notices.csv

| Column | Meaning |
|---|---|
| `notice_url` | The official notice. One row per notice |
| `date` | Date of the notice |
| `country, regulator` | Who published it: us-fda, health-canada or uk-fsa |
| `brands, companies, species` | Everything the notice covers, separated by semicolons |
| `hazard` | Our grouping of the reason |
| `recall_class, status, closed` | US FDA only: class, whether it is still open, and the closing date |

### brand_rows.csv

| Column | Meaning |
|---|---|
| `row_id` | One row per brand per notice |
| `notice_url, date, country, regulator` | As above |
| `brand, company, product, species, category` | What was recalled and who makes or sells it |
| `reason` | The regulator's words |
| `reason_is_cut` | yes when the reason was too long and ends in three dots: read the notice |
| `hazard` | Our grouping of the reason |
| `recall_class, status, closed, quantity, sold_where` | US FDA only |

### products.csv

| Column | Meaning |
|---|---|
| `row_id` | Links to brand_rows.csv |
| `product, lot_codes, quantity` | Products and lot codes as the FDA lists them |

### brands.csv

| Column | Meaning |
|---|---|
| `brand` | Brand name, one spelling |
| `notices, first, last` | Number of notices and their first and last dates |
| `countries, species` | Where, and for which animals |

## How it was made

Notices come from each regulator's own data. We removed food for people and farm animals, split notices that name several brands, and gave each brand one spelling. A new brand is checked by hand against the notice before it is added.

## Limits

- The regulators cover different years: health-canada from 2009; uk-fsa from 2018; us-fda from 2002. Don't compare countries by their counts.
- Count notices with notices.csv. brand_rows.csv counts a notice once per brand.
- A recall says nothing about how safe a brand is today. Big brands sell more products, so they appear more often.
- 88 of 1226 reasons are cut short (see reason_is_cut), and 26 rows list only some of their products.

## Sources and licence

- Health Canada, Recalls and safety alerts (open data): https://recalls-rappels.canada.ca/en. Open Government Licence – Canada.
- UK Food Standards Agency, Food alerts: https://www.food.gov.uk/news-alerts/search/alerts. Open Government Licence v3.0.
- US FDA, Enforcement Report (iRES), veterinary recalls since 2002: https://www.accessdata.fda.gov/scripts/ires/. Public domain (US government work).

Contains public sector information licensed under the Open Government Licence v3.0 and information licensed under the Open Government Licence – Canada. The regulators do not endorse this dataset.

This dataset is under CC BY 4.0: reuse it, also commercially, with credit to BuddyMite and a link to https://buddymite.in/recalls/. Keep the credits of the original sources above.

Cite as: Saha, Nakshatra Ranjan (2026). Pet food and pet product recalls in the US, Canada and UK, 2002 to 2026 (version 2026.12.2) [Data set]. BuddyMite. https://github.com/buddymite/open-data/tree/main/pet-recalls

Found an error? contact@buddymite.in. Corrections are listed at https://buddymite.in/corrections/.

## Links

- Interactive version: https://buddymite.in/recalls/
- DOI (all versions): https://doi.org/10.5281/zenodo.25355271
- DOI (version 2026.12, before the correction): https://doi.org/10.5281/zenodo.25355272
- GitHub (this version): https://github.com/buddymite/open-data/tree/main/pet-recalls
- Hugging Face: https://huggingface.co/datasets/buddymite/pet-recalls
- All BuddyMite data and API: https://buddymite.in/data/ and https://buddymite.in/api/
