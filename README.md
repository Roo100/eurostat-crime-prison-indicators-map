# Cross-National Patterns in Crime and Prison Population Indicators

This repository contains an interactive map built from Eurostat crime and prison population data.

## Project description

The map visualizes selected crime and criminal justice indicators for eight European countries:

- Denmark
- Netherlands
- Austria
- Finland
- Sweden
- Iceland
- Norway
- Switzerland

Users can navigate the map by:

- Year: 2008 or 2023
- Variable: intentional homicide, prison population, rape, sexual violence, and sexual assault

## Data sources

The data were downloaded from Eurostat:

- `crim_off_cat` — Police-recorded offences by offence category
- `crim_pris_cap` — Prison capacity and number of persons held

The downloadable CSV included in this repository contains the long-format raw-count data used to build the map.

## Files

- `index.html` — interactive map page
- `lab4_leaflet_real_map_data.csv` — dataset used for the map
- `README.md` — project description

## GitHub Pages instructions

To publish this map:

1. Create a new GitHub repository.
2. Upload `index.html`, `lab4_leaflet_real_map_data.csv`, and `README.md`.
3. Go to **Settings** → **Pages**.
4. Under **Build and deployment**, select:
   - Source: `Deploy from a branch`
   - Branch: `main`
   - Folder: `/root`
5. Click **Save**.
6. After GitHub Pages finishes publishing, the map will be available at the Pages URL.

Prepared on 2026-05-07.

## Validation and interpretation — December 18, 2026

All 56 CSV observations match the embedded map data. Pearson correlations were independently recomputed from the CSV: 2008 homicide/prison population 0.601073; 2023 homicide/prison population 0.910771; 2023 rape/sexual violence 0.985607; 2023 rape/sexual assault 0.977469. All match the published three-decimal values. No original values were changed. Independent comparison with the current Eurostat API remains pending; the attempted retrieval was unsuccessful. The original source extraction and its status flags should be retained for reproducibility.

Eurostat's [sexual violence definition](https://ec.europa.eu/eurostat/statistics-explained/index.php?title=Glossary:Sexual_violence) includes rape and sexual assault. The rape/sexual violence correlation is a part-whole correlation and cannot establish an independent relationship. All four comparisons use raw counts across eight selected countries; population size, national offence definitions, recording and reporting practices may affect the correlations. See [Eurostat's comparability guidance](https://ec.europa.eu/eurostat/web/crime/information-data). The results are exploratory and do not establish causation. No new model, rate standardization, or data update has been introduced.
