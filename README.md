# SOPAL: Regional segmentation of Trenggalek Regency

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25111657.svg)](https://doi.org/10.5281/zenodo.25111657)

Python notebook and input data for the article
"Febriana et al. (2026), [article title]", which segments the 14 sub-districts
of Trenggalek Regency, Indonesia, using principal component analysis (PCA) and
K-Means clustering on 29 indicators (17 health, 7 education, 5 livability; data year 2024).

The segmentation is a descriptive aid for cross-sector planning, not a ranking of places.

## Repository contents

| Path | Description |
|---|---|
| `notebooks/TGX_ver_9_data_input_terbaru.ipynb` | Full analysis: PCA, Horn parallel analysis, k = 2–10 validity measures, k = 4 profiles, stability (random starts, bootstrap Jaccard, leave-one-out), sensitivity analysis, domain shares, data-quality checks, and all figures |
| `data/data_input_terbaru.xlsx` | Analysis input: 14 sub-districts × 29 indicators (Sheet1) |
| `data/INPUT_3DOMAIN.xlsx` | Raw counts (sheet `03_RAW_COMBINED`), the earlier 36-indicator set (`04_INDICATORS_36`), and metadata |
| `requirements.txt` | Python packages |

## How to run

**Google Colab:** open the notebook, run all cells, and upload `data/data_input_terbaru.xlsx` when asked.

**Locally:**
```bash
pip install -r requirements.txt
cd notebooks
jupyter notebook TGX_ver_9_data_input_terbaru.ipynb
```
The notebook finds the data files in the current folder, `data/`, or `../data/`.
Tables and figures are written to `output_sopal/`. Settings: z-score with population SD (divisor n),
PCA retaining at least 90% of variance (7 components), K-Means with `random_state = 42` and `n_init = 50`.
A full run takes a few minutes on a laptop.

## How the 29 indicators derive from the raw data

All 29 indicators in `data_input_terbaru.xlsx` can be recomputed from sheet `03_RAW_COMBINED` of
`INPUT_3DOMAIN.xlsx` (ratios of counts to population, children under five, live births, pupils, teachers,
or number of houses). Values above their logical limit (facility-based delivery, sanitation, drinking water,
electricity connections) are kept as published and handled in the sensitivity analysis.

## Notes on units

Health workforce indicators (H1–H9) are stored **per 1,000 population**. The article reports them
**per 10,000** (multiply by 10); the notebook does this for the cluster-profile table.
Z-scores and cluster results are not affected.

## Data sources

Satu Data Statistik Sektoral Kabupaten Trenggalek (https://satudata.trenggalekkab.go.id/).
Indicators and cluster assignments can also be downloaded from the CERDAS V2 dashboard (https://cerdaswarga.my.id/).
Citizen report data are not included because they are not public.

## Citation

Febriana, F. N., et al. (2026). [Article title]. [Journal]. [DOI]. Code archive: https://doi.org/10.5281/zenodo.25111657.

## License

Code: MIT License (see `LICENSE`). The data come from public government statistics;
please cite the original sources.
