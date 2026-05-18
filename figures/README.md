# Figures Directory

This folder contains all figures generated for the honors thesis on Arctic rain-on-snow-on-ice (ROSI) events using CESM2 Large Ensemble (CESM2-LE) simulations and observational/reanalysis datasets.

## Folder Contents

Figures are organized by analysis type and correspond to results presented in the thesis manuscript, including spatial maps, regional analysis, time series, and supplemental figures. 

## Data Sources

Figures were generated using:
- **CESM2 Large Ensemble (CESM2-LE)** climate model output
- **ERA5 reanalysis** data
- **NSIDC observational** data
- Regridded sea ice, snow, rain, and temperature datasets

## Reproducibility

All figures in this directory are reproducible using the analysis scripts provided in the repository. Scripts for figure generation are located in the corresponding analysis notebooks and Python scripts.

General workflow:
1. Process and regrid CESM2-LE and observational datasets
2. Apply event thresholds (sea ice, snow, rain)
3. Compute annual and seasonal statistics
4. Generate figures for manuscript visualization

## Notes
- Final publication-quality figures are saved as `.png` and `.pdf` files.
- Intermediate test figures may not correspond to manuscript versions.
- Figure numbering in filenames may not exactly match thesis figure numbers.
