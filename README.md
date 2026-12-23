# Metlabs Regulatory Index

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.23873539.svg)](https://doi.org/10.5281/zenodo.23873539)

Regulatory assessment of **122 jurisdictions** (97 countries and territories, 23 US states and 2 UAE emirates) for businesses that provide crypto-asset services or tokenize assets. Each row links to the full guide on [metlabs.io](https://metlabs.io/en/blockchain-regulation/), which cites the regulator, the law in force and the latest regulatory change. This repository holds the first published snapshot of the data, its metadata and the script that publishes new versions to the mirrors.

- **Ranking:** [Most crypto-friendly countries](https://metlabs.io/en/blockchain-regulation/crypto-friendly-countries/)
- **Methodology:** [How the index is calculated](https://metlabs.io/en/blockchain-regulation/#metodologia)
- **Change log:** [Crypto regulation changes by country](https://metlabs.io/en/blockchain-regulation/changes/) ([RSS](https://metlabs.io/feeds/blockchain-regulation-en.xml))
- **Spanish:** [Índice Regulatorio de Metlabs](https://metlabs.io/regulacion-blockchain/)
- **Also on:** [Zenodo](https://doi.org/10.5281/zenodo.23873539) · [Hugging Face](https://huggingface.co/datasets/Pablogomezgzl/metlabs-regulatory-index) · [Kaggle](https://www.kaggle.com/datasets/pablogomezgzl/metlabs-regulatory-index)

## Data files

| File | Format |
|---|---|
| [`data/blockchain-regulation-index.csv`](data/blockchain-regulation-index.csv) | CSV (RFC 4180), one row per jurisdiction |
| [`data/blockchain-regulation-index.json`](data/blockchain-regulation-index.json) | JSON with dataset metadata and the same records |

The always-current files live at `https://metlabs.io/data/blockchain-regulation-index.csv` and `.json`, regenerated from the guides on every deploy. A [monthly workflow](#publishing-the-mirrors) checks whether the CSV has changed and, if so, publishes a new version on Zenodo (with its own DOI), the same files on Hugging Face and Kaggle, and a [release](https://github.com/MetlabsBlockchain/blockchain-regulation-index/releases) with both files here. The `data/` folder holds the snapshot of the first release (`v2026.11.01`) and the workflow does not update it.

## Columns

In the CSV, missing values are empty; in the JSON, they are `null`.

| Column | Description |
|---|---|
| `jurisdiction`, `jurisdiction_es` | Name in English and Spanish |
| `code` | ISO 3166-1 alpha-2 code; `US-<STATE>` and `AE-<EMIRATE>` with the full name for sub-regions (for example, `US-NEW-YORK`, `AE-DUBAI`) |
| `region_type` | `country`, `us-state` or `uae-emirate` |
| `parent_code` | Parent country of a sub-region (`US`, `AE`); empty for countries |
| `status` | Assessment: `favorable`, `neutral`, `restrictive` (unfavourable) or `prohibited` |
| `score` | Weighted score from 0 to 100; empty when comparable evidence is missing and for sub-regions |
| `rank` | Position among scored countries (ties share a position); empty when there is no score |
| `clarity`, `access`, `tokenization`, `services`, `international` | Level 0-4 in each dimension (weights 25/25/20/20/10); empty for sub-regions and for dimensions without a published level |
| `gate` | Barrier that limits the score: `none`, `restricted` (caps it at 49), `prohibited` (sets it to 0) or `unverified` (evidence pending, no score); empty for sub-regions |
| `confidence` | Confidence in the evidence: `high`, `medium` or `limited` (`high` does not appear in the `v2026.11.01` snapshot); empty for sub-regions |
| `scope` | Applicable framework scope (for example, European Union); empty when not recorded |
| `authorities` | Competent authorities, separated by `;`; empty when not recorded |
| `last_regulatory_change` | Date of the latest regulatory change recorded in the guide |
| `assessed_at` | Date of the index assessment |
| `last_reviewed` | Date of the latest editorial review of the guide |
| `methodology_version` | Version of the scoring methodology |
| `guide_url`, `guide_url_es` | Guide in English and Spanish |

The score describes the environment for private businesses. It is not investment advice and does not replace the legal analysis of each project.

## Repository structure

| Path | Contents |
|---|---|
| [`data/`](data/) | First-release snapshot in CSV and JSON |
| [`datapackage.json`](datapackage.json) | Data Package descriptor for the CSV |
| [`CITATION.cff`](CITATION.cff) | Citation metadata |
| [`.zenodo.json`](.zenodo.json) | Zenodo metadata |
| [`huggingface/`](huggingface/) | Dataset card and a copy of the CSV |
| [`kaggle/dataset-metadata.json`](kaggle/dataset-metadata.json) | Kaggle dataset metadata |
| [`scripts/publish_mirrors.py`](scripts/publish_mirrors.py) | Publishes new versions to Zenodo, Hugging Face and Kaggle |
| [`.github/workflows/publish-mirrors.yml`](.github/workflows/publish-mirrors.yml) | Runs the script monthly and creates the GitHub release |

## Publishing the mirrors

The workflow runs on the 2nd of each month at 07:41 UTC and can also be started manually. The script:

1. Downloads the current CSV and JSON from `https://metlabs.io/data/` to `out/` (ignored by Git).
2. Compares the MD5 checksum of the CSV with the latest Zenodo version and stops if they match.
3. Publishes a new Zenodo version with both files and this `README.md`, then uploads both files to Hugging Face and Kaggle.
4. Writes `out/published`, which tells the workflow to create the GitHub release `vYYYY.MM.DD`.

To run it locally, use Python 3 (the workflow uses 3.12) from the repository root. The script itself only needs the standard library; the Kaggle upload calls the official Kaggle CLI.

> **Warning:** there is no dry-run mode. If the CSV has changed, the script publishes to the real mirrors. A local run does not create the GitHub release.

```sh
pip install kaggle six
python scripts/publish_mirrors.py
```

| Environment variable | Purpose |
|---|---|
| `ZENODO_TOKEN` | Zenodo API token (secret) |
| `ZENODO_RECORD` | ID of any version of the Zenodo record |
| `HF_TOKEN` | Hugging Face token (secret) |
| `HF_REPO` | Hugging Face dataset, as `owner/name` |
| `KAGGLE_DATASET` | Kaggle dataset, as `owner/slug` |
| `KAGGLE_USERNAME` | Kaggle user, read by the Kaggle CLI (stored as a secret in the workflow) |
| `KAGGLE_API_TOKEN` | Kaggle API token, read by the Kaggle CLI (secret) |

The workflow file sets the values that are not secret.

## License and citation

[CC BY 4.0](LICENSE): you may share and adapt the data, including commercially, as long as you credit Metlabs and link to the source. Suggested citation:

> Metlabs (2026). *Metlabs Regulatory Index* [Data set]. Zenodo. https://doi.org/10.5281/zenodo.23873539

See also [`CITATION.cff`](CITATION.cff). Corrections: [metlabs.io/en/contact](https://metlabs.io/en/contact/).
