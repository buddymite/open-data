# BuddyMite open data

Open datasets behind [buddymite.in](https://buddymite.in), the pet money and safety data site: pet food and product recalls, UK vet prices, and measured facts on dog and cat breeds and exotic pets. Each dataset is archived on Zenodo with a DOI and mirrored on Hugging Face.

| Dataset | Folder | DOI (all versions) | Hugging Face | On the site |
|---|---|---|---|---|
| UK vet prices 2026: published prices at 1,484 practices | [`uk-vet-prices/`](uk-vet-prices/) | [10.5281/zenodo.25353297](https://doi.org/10.5281/zenodo.25353297) | [buddymite/uk-vet-prices](https://huggingface.co/datasets/buddymite/uk-vet-prices) | https://buddymite.in/costs/vet-prices-uk/ |
| Pet food and pet product recalls in the US, Canada, the UK, France and the EU, 2002 to 2026 | [`pet-recalls/`](pet-recalls/) | [10.5281/zenodo.25355271](https://doi.org/10.5281/zenodo.25355271) | [buddymite/pet-recalls](https://huggingface.co/datasets/buddymite/pet-recalls) | https://buddymite.in/recalls/ |
| Dog and cat breeds and exotic pets: lifespan, weight, trade and study findings, 2026 | [`pet-breeds-and-species/`](pet-breeds-and-species/) | [10.5281/zenodo.25356781](https://doi.org/10.5281/zenodo.25356781) | [buddymite/pet-breeds-and-species](https://huggingface.co/datasets/buddymite/pet-breeds-and-species) | https://buddymite.in/data/ |

Each folder has its own README with the columns, how the data was made, its limits and the credits of the original sources. CSV, UTF-8, comma separated; an empty cell means no figure. Version 2026.12, read on 2026-12-17; `pet-recalls/` is newer (version 2026.12.3, read on 2026-12-25). `uk-vet-prices/prices.csv` is the unpacked `prices.zip` of the Zenodo record.

Also: the BuddyMite JSON API at https://buddymite.in/api/ and the data page https://buddymite.in/data/.

## Licence

All three datasets are under [CC BY 4.0](LICENSE): reuse them, also commercially, with credit to BuddyMite and a link to the dataset's page on buddymite.in. Keep the credits of the original sources listed in each folder's README. Found an error? contact@buddymite.in; corrections are listed at https://buddymite.in/corrections/.

## How to cite

Cite the Zenodo DOI of the dataset you used (see [CITATION.cff](CITATION.cff); GitHub's "Cite this repository" button uses it). Author: Nakshatra Ranjan Saha, ORCID [0009-0005-1033-3823](https://orcid.org/0009-0005-1033-3823).

### UK vet prices 2026: published prices at 1,484 practices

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

### Pet food and pet product recalls in the US, Canada and UK, 2002 to 2026

```bibtex
@dataset{saha_2026_pet_recalls,
  author    = {Saha, Nakshatra Ranjan},
  title     = {Pet food and pet product recalls in the US, Canada and UK, 2002 to 2026},
  year      = {2026},
  version   = {2026.12},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.25355272},
  url       = {https://doi.org/10.5281/zenodo.25355271}
}
```

### Dog and cat breeds and exotic pets: lifespan, weight, trade and study findings, 2026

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
