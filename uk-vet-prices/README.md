# UK vet prices 2026: published prices at 1,484 practices

Open data from [BuddyMite](https://buddymite.in/costs/vet-prices-uk/), the pet money and safety data site. Mirror of the Zenodo record [10.5281/zenodo.25353297](https://doi.org/10.5281/zenodo.25353297); the Zenodo record is the citable original.

Version 2026.12. Published by BuddyMite, https://buddymite.in/costs/vet-prices-uk/

What 1,484 UK vet practices publish as their own prices for 31 services, read on 2026-12-17, six days before UK law made large vet groups publish a standard list (23 December 2026). 40,579 prices, in pounds. The state before that date can't be collected again.

## Files

- `practices.csv`: 1,484 rows
- `prices.csv`: 40,579 rows (in the Zenodo record it is packed in `prices.zip`)
- `summary.csv`: 397 rows

CSV, UTF-8, comma separated. An empty cell means we have no figure.

## Columns

### practices.csv

| Column | Meaning |
|---|---|
| `practice_id` | Our number for the practice, valid inside this version |
| `practice` | Name on its own page |
| `company` | Group that owns it |
| `postcode, town` | From the practice's own page |
| `region, district` | From the postcode |
| `price_list_url` | The page we read |
| `prices_found` | How many of the services had a price |

### prices.csv

| Column | Meaning |
|---|---|
| `practice_id` | Links to practices.csv |
| `service_id, service` | One of our standard services |
| `price_gbp` | Published price in pounds |

### summary.csv

| Column | Meaning |
|---|---|
| `service_id, service` | One of our standard services |
| `region` | UK region, or all of the UK. Groups under 10 practices are left out |
| `practices` | Practices with this price |
| `lowest, quarter_pay_less_than, median, quarter_pay_more_than, highest` | Spread of the prices: minimum, first quartile, median, third quartile, maximum |

## How it was made

We read the public price page of every practice of IVC Evidensia (840), CVS (323), Medivet (321). A script matched each company's wording to one list of 31 services. A second program read 250 practices again another way and compared 2,331 prices: none differed.

## Limits

- These are three large groups, not all UK vets. Independent practices and other groups are not in this version.
- Practices of one group often share a price, so the summaries weigh each group by how many practices it has.
- A published price is for a standard case. Your bill can differ.
- What a price includes can differ between companies.

## Sources and licence

Prices and addresses: the practices' own public pages. Regions: postcodes.io, contains OS data © Crown copyright and database right, contains Royal Mail data © Royal Mail copyright and database right, contains National Statistics data © Crown copyright and database right, Open Government Licence v3.0.

This dataset is under CC BY 4.0: reuse it, also commercially, with credit to BuddyMite and a link to https://buddymite.in/costs/vet-prices-uk/. Keep the credits of the original sources above. CC BY 4.0 covers our compilation; each price is as the practice published it.

Cite as: Saha, Nakshatra Ranjan (2026). UK vet prices 2026: published prices at 1,484 practices (version 2026.12) [Data set]. BuddyMite. https://doi.org/10.5281/zenodo.25353298

Found an error? contact@buddymite.in. Corrections are listed at https://buddymite.in/corrections/.

## Cite

Saha, Nakshatra Ranjan (ORCID [0009-0005-1033-3823](https://orcid.org/0009-0005-1033-3823)). 2026. *UK vet prices 2026: published prices at 1,484 practices* (version 2026.12) [Data set]. BuddyMite. https://doi.org/10.5281/zenodo.25353298

```bibtex
@dataset{saha_2026_uk_vet_prices,
  author    = {Saha, Nakshatra Ranjan},
  title     = {UK vet prices 2026: published prices at 1,484 practices},
  year      = {2026},
  version   = {2026.12},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.25353298},
  url       = {https://doi.org/10.5281/zenodo.25353297}
}
```

## Links

- Interactive version: https://buddymite.in/costs/vet-prices-uk/
- DOI (all versions): https://doi.org/10.5281/zenodo.25353297
- DOI (this version, 2026.12): https://doi.org/10.5281/zenodo.25353298
- GitHub mirror: https://github.com/buddymite/open-data/tree/main/uk-vet-prices
- Hugging Face: https://huggingface.co/datasets/buddymite/uk-vet-prices
- All BuddyMite data and API: https://buddymite.in/data/ and https://buddymite.in/api/
