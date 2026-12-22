# Dog and cat breeds and exotic pets: lifespan, weight, trade and study findings, 2026

Open data from [BuddyMite](https://buddymite.in/data/), the pet money and safety data site. Mirror of the Zenodo record [10.5281/zenodo.25356781](https://doi.org/10.5281/zenodo.25356781); the Zenodo record is the citable original.

Version 2026.12. Published by BuddyMite, https://buddymite.in/data/

Measured facts on 247 dog and cat breeds and 99 other pets, from hamsters to crocodiles and spiders, with the number of animals behind each figure where the source gives it, and 619 findings from published studies. Put together on 2026-12-17.

## Files

- `breeds.csv`: 247 rows
- `breed_growth.csv`: 271 rows
- `breed_city_licences.csv`: 935 rows
- `breed_shelter_stays.csv`: 142 rows
- `pets.csv`: 99 rows
- `pet_us_imports.csv`: 1,792 rows
- `pet_us_import_totals.csv`: 80 rows
- `pet_laws.csv`: 45 rows
- `study_findings.csv`: 619 rows

CSV, UTF-8, comma separated. An empty cell means we have no figure.

## Columns

### breeds.csv

| Column | Meaning |
|---|---|
| `breed_id, breed, species, origin, other_names` | The breed |
| `lifespan_median_years, lifespan_low, lifespan_high, lifespan_deaths` | Dogs: age half of the breed reach, its 95% range, and deaths counted (McMillan 2024, UK) |
| `from_birth_years, from_birth_low, from_birth_high, from_birth_deaths` | Dogs: average life from birth, with its 95% range (Teng 2022, UK) |
| `cat_age_at_death_median, cat_middle_half_low, cat_middle_half_high, cat_deaths` | Cats: our count of ages at death in UK vet records of 2019 (data of Teng and others 2024) |
| `male_kg_median, male_kg_p10, male_kg_p90, male_n, female_kg_median, female_kg_p10, female_kg_p90, female_n` | Adult weight in medicine reports to the US FDA: median, 10th and 90th percentile, and number of animals |
| `any_sex_kg_median, any_sex_n` | The same for both sexes together, where there are too few to split |

### breed_growth.csv

| Column | Meaning |
|---|---|
| `breed_id` | Links to breeds.csv |
| `age_months` | Age |
| `male_kg_median, female_kg_median, weights_counted` | Median weight at that age in the FDA reports |

### breed_city_licences.csv

| Column | Meaning |
|---|---|
| `breed_id` | Links to breeds.csv |
| `city, as_of` | City register and its date |
| `licensed, rank, share_percent` | Licensed animals of the breed, its place and its share |

### breed_shelter_stays.csv

| Column | Meaning |
|---|---|
| `breed_id` | Links to breeds.csv |
| `shelter, from, to` | Shelter and period |
| `stays` | Stays of animals recorded as this breed |
| `adopted_percent, returned_to_owner_percent, moved_percent, put_down_percent` | How the stays ended |
| `median_days_to_adoption, adopted_adults_counted` | Wait of the adults that were adopted |

### pets.csv

| Column | Meaning |
|---|---|
| `pet_id, pet, group, scientific_names` | The animal |
| `oldest_on_record_years, oldest_where, oldest_is_doubtful` | Oldest single animal on record. This is not a usual lifespan |
| `adult_grams, pregnancy_or_incubation_days, young_per_litter_or_clutch, litters_per_year, female_maturity_days, birth_grams` | From AnAge, build 15 |

### pet_us_imports.csv

| Column | Meaning |
|---|---|
| `pet_id` | Links to pets.csv |
| `year` | 2022 ends in June |
| `live_animals` | Live animals imported by the US |

### pet_us_import_totals.csv

| Column | Meaning |
|---|---|
| `pet_id` | Links to pets.csv |
| `live_animals, shipments` | Total since 2000 |
| `wild, ranched, bred, unknown` | Where the importer said the animals came from |
| `last_year` | Last period in the data |
| `top_origins` | Countries of origin with the number of animals |

### pet_laws.csv

| Column | Meaning |
|---|---|
| `pet_id` | Links to pets.csv |
| `place, rule, source_url` | Our short wording of the rule, with the law itself. Not legal advice |

### study_findings.csv

| Column | Meaning |
|---|---|
| `breed_or_pet_id` | Links to breeds.csv or pets.csv |
| `finding, topic` | One plain sentence in our words |
| `study, authors, year, journal, study_url` | Where it was published |

## How it was made

Scripts collected each source and worked out the medians. Every number in a study finding was checked by a script against the study's abstract.

## Limits

- The two lifespan figures for dogs measure different things and should not be averaged.
- Breeds in city registers and shelters are named by owners and staff, not proven by papers or tests.
- Weights come from animals in medicine reports, so some were ill.
- Imports count animals that crossed the US border, as declared by the importer. Fish, crabs and centipedes end in 2014. Most fish are declared with no name, so fish totals are minimums.
- The findings are short. Read the study before you rely on one.

## Sources and licence

- Dog lifespans: McMillan and others 2024, https://doi.org/10.1038/s41598-023-50458-w, CC BY 4.0. Teng and others 2022, https://doi.org/10.1038/s41598-022-10341-6, CC BY 4.0.
- Cat ages at death: Teng and others 2024, https://doi.org/10.1177/1098612X241234556, CC BY 4.0.
- Weights: US FDA, openFDA animal and veterinary events, CC0. The FDA does not endorse this dataset.
- City registers: New York City (open data, no restrictions on use), Seattle (public domain), Cambridge MA (PDDL), and Toronto, Edmonton and Calgary. Contains information licensed under the Open Government Licence, Toronto, the Open Government Licence, City of Edmonton, and the Open Government Licence, City of Calgary.
- Shelters: Montgomery County MD and Austin TX (public domain), San José CA (CC0), Louisville KY (PDDL).
- Oldest ages, weights and breeding: AnAge build 15, Human Ageing Genomic Resources, CC BY 3.0.
- US imports: Marshall and others 2025, https://doi.org/10.5281/zenodo.14982583, CC BY 4.0. Fish, crabs and centipedes: EcoHealth Alliance LEMIS data, https://doi.org/10.5281/zenodo.3565869, CC BY 4.0.

This dataset is under CC BY 4.0: reuse it, also commercially, with credit to BuddyMite and a link to https://buddymite.in/data/. Keep the credits of the original sources above.

Cite as: Saha, Nakshatra Ranjan (2026). Dog and cat breeds and exotic pets: lifespan, weight, trade and study findings, 2026 (version 2026.12) [Data set]. BuddyMite. https://doi.org/10.5281/zenodo.25356782

Found an error? contact@buddymite.in. Corrections are listed at https://buddymite.in/corrections/.

## Cite

Saha, Nakshatra Ranjan (ORCID [0009-0005-1033-3823](https://orcid.org/0009-0005-1033-3823)). 2026. *Dog and cat breeds and exotic pets: lifespan, weight, trade and study findings, 2026* (version 2026.12) [Data set]. BuddyMite. https://doi.org/10.5281/zenodo.25356782

```bibtex
@dataset{saha_2026_pet_breeds_and_species,
  author    = {Saha, Nakshatra Ranjan},
  title     = {Dog and cat breeds and exotic pets: lifespan, weight, trade and study findings, 2026},
  year      = {2026},
  version   = {2026.12},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.25356782},
  url       = {https://doi.org/10.5281/zenodo.25356781}
}
```

## Links

- Interactive version: https://buddymite.in/data/
- DOI (all versions): https://doi.org/10.5281/zenodo.25356781
- DOI (this version, 2026.12): https://doi.org/10.5281/zenodo.25356782
- GitHub mirror: https://github.com/buddymite/open-data/tree/main/pet-breeds-and-species
- Hugging Face: https://huggingface.co/datasets/buddymite/pet-breeds-and-species
- All BuddyMite data and API: https://buddymite.in/data/ and https://buddymite.in/api/
