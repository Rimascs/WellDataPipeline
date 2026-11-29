<div align="center">

<img src="docs/banner.svg" alt="Generic Well Log Preparation Pipeline" width="100%">

# Generic Well Log Preparation Pipeline

**Data Engineering · Python · Data Quality · Privacy-Aware Data Preparation**

![Python](https://img.shields.io/badge/Python-0B192B?style=for-the-badge&logo=python&logoColor=5EEAD4)
![Pandas](https://img.shields.io/badge/Pandas-0B192B?style=for-the-badge&logo=pandas&logoColor=5EEAD4)
![NumPy](https://img.shields.io/badge/NumPy-0B192B?style=for-the-badge&logo=numpy&logoColor=5EEAD4)
![Data](https://img.shields.io/badge/Data-Synthetic-0D9488)

[Portfolio](https://rimas-alqahtani.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/rimascs/)

</div>

> [!IMPORTANT]
> Documentation-only portfolio showcase. No source code or raw datasets are included. All figures and reported validation results are from a separate synthetic demonstration. No company endorsement is implied. External publication is subject to applicable confidentiality and intellectual property permissions.

## Overview

A Python pipeline for preparing heterogeneous well-log, mud-gas and formation-top datasets for subsequent analysis. The demonstration generates synthetic inputs, discovers files, measures depth sampling intervals, merges datasets, evaluates data quality, imputes missing measurements and produces visual summaries and CSV exports.

The original project was developed during my 2026 petroleum engineering applications internship at Saudi Aramco. This showcase describes a separate synthetic demonstration, not an operational company system.

## My contribution

- Developed a Python-based data preparation workflow using Pandas.
- Worked on dataset validation, cleaning, integration and privacy-aware transformations.
- Produced data quality summaries and visualizations for technical review.

## Conceptual workflow

```mermaid
flowchart LR
 A[Synthetic inputs] --> B[Data preparation]
 B --> C[Integration]
 C --> D[Quality checks]
 D --> E[Privacy-aware processing]
 E --> F[Analysis and visualization]
```

## Demonstrated capabilities

- Integration of well-log, mud and formation-top datasets.
- Data quality assessment, missing-value handling and validation.
- Identifier pseudonymization and numerical transformation demonstrations.
- Automated reporting and visual profiling.

## Validation run — synthetic demonstration

| Metric | Observed result |
|---|---:|
| Generated wells | 10 |
| Input CSV files | 30 |
| Merged rows | 17,353 |
| Merged columns | 21 |
| Missing cells before imputation | 143,137 |
| Missing cells after combined imputation | 71,917 |
| Per-well validation | 10/10 passed |
| Global validation | Passed in the separate demonstration |
| GR–VSH maximum normalized difference | 2.177 × 10⁻⁷ |
| GR–VSH fitted R² (rounded to six decimals) | 1.000000 |
| Generated visualizations | 7 |

Missing cells remain because some curves are entirely absent from individual wells. The validation covers implemented checks only; it is not a certification of geological correctness or readiness for modeling. The GR–VSH relationship is mathematically derived, not independent predictive-model accuracy.

## Visualizations

All figures below were regenerated from the separate synthetic demo with generic well identifiers. Formation labels are illustrative; no operational measurements are shown.

### Missing values per column
![Missing values](docs/figures/01_missing_per_column.png)

### Data coverage span
![Coverage](docs/figures/02_span_per_well.png)

### Formation and curve missingness
![Heatmap](docs/figures/03_heatmap_formation_column.png)

### Curve availability by well
![Well radar](docs/figures/04_radar_per_well.png)

### Curve availability by formation
![Formation radar](docs/figures/05_radar_per_formation.png)

### Complete and incomplete samples
![Completeness](docs/figures/06_complete_per_well.png)

### GR–VSH relationship before and after transformation
![GR VSH](docs/figures/07_crossplot_gr_vsh.png)

The transformed GR scale is illustrative and must not be interpreted as physical API units.

## Documentation

- [Validation results and limitations](RESULTS.md)
- [Confidentiality and data privacy](DATA_PRIVACY.md)

This is a documentation-only repository; installation and execution instructions are intentionally excluded.

## Ownership

Original project rights remain with the applicable rights holders. No license to the original implementation is granted. Third-party materials remain subject to their respective terms.

## Contributor

**Rimas Alqahtani** — Computer Science, Cybersecurity Track

[Professional Portfolio](https://rimas-alqahtani.vercel.app/) · [GitHub](https://github.com/Rimascs)
