# OpenBiomechanics Baseball Hitting: High-Frequency Time-Series Storage and Analysis Pipeline

> **Usage statement**: non-commercial interview portfolio piece.
> **Data**: Driveline Baseball's [OpenBiomechanics Project](https://github.com/drivelineresearch/openbiomechanics)
> (`baseball_hitting`, release `dataset-v1`), used under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/).
> Derived results are shared under the same license and do not imply endorsement by the data provider.

https://alec-70.github.io/OpenBioMechanics/reports/html/00_pipeline_report_en.html

## What is in this repository

| File | Content |
|---|---|
| `notebooks/01_data_cleaning.ipynb` | Integrity checks, units and time alignment, data-driven filter cutoffs, gap interpolation, outliers, force-plate offset correction, event detection, trial-level QC |
| `notebooks/02_visualization.ipynb` | Derived layer (swing-cycle normalization, contact-locked alignment, discrete features) and the figures |
| `notebooks/03_factor_and_ts_analysis.ipynb` | Exploratory factor analysis at athlete level, repeated-measures checks, basic time-series tests |
| `reports/html/00_pipeline_report_en.html` | Single-file summary report across the three notebooks (figures embedded) |
| `reports/html/01_*.html` – `03_*.html` | HTML exports of the executed notebooks |

Each notebook shows its code, outputs and the decisions it records (the English decision log), so the HTML files can be read without running anything.

## What is not tracked

The source package (`src/`), scripts, tests, configuration, the raw and derived data (`data_store/`), the upstream data repository and the intermediate reports
are kept locally and listed in `.gitignore`. The notebooks import `src/` and read `data_store/`, so re-running them needs that local working copy.
