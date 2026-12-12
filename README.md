# SOPAL: Regional segmentation of Trenggalek Regency

Python notebook and input data for the article
"Febriana et al. (2026), [judul artikel]", which segments the 14 sub-districts
of Trenggalek Regency, Indonesia, using principal component analysis (PCA) and
K-Means clustering on 29 indicators (17 health, 7 education, 5 livability; data year 2024).

The segmentation is a descriptive aid for cross-sector planning, not a ranking of places.

## How to run
1. Open `notebooks/TGX_ver_9_data_input_terbaru.ipynb` in Google Colab or Jupyter.
2. Upload `data/data_input_terbaru.xlsx` when asked (or place it in the same folder).
3. Run all cells. Tables and figures are saved to `output_sopal/`.

## Notes on units
Health workforce indicators (H1–H9) are stored per 1,000 population; the article reports
them per 10,000 (multiply by 10). Z-scores and clusters are unaffected.

## Data sources
Satu Data Statistik Sektoral Kabupaten Trenggalek (https://satudata.trenggalekkab.go.id/).
Cluster assignments and indicators can also be downloaded from https://cerdaswarga.my.id/.

## Citation
Febriana, F. N., et al. (2026). [judul, jurnal]. [DOI]. Code archive: [Zenodo DOI].
