# Urban Heat Inequality in New York City
### Tree Canopy, Neighborhood Income, and Land Surface Temperature

**Author:** Sarah Abdelrahman

**Course:** DATA 606 – Statistics and Probability, CUNY School of Professional Studies | **Term:** Fall 2026

**Instructor:** Jason Bryer, Ph.D. 

**🌐 Live report:** [View the interactive report](https://sarahcunyms2026-source.github.io/DATA606-Final-Project-NYC-Urban-Heat/DATA606_Final_Project_NYC_Urban_Heat.html)

## Overview
Extreme heat is the deadliest weather hazard in New York City, and its burden is not distributed evenly. This project examines whether tree-canopy coverage and median household income are associated with land surface temperature across 2,190 NYC census tracts.

## Key Findings
- Tracts with below-median canopy were on average **0.39 °C hotter** (Welch t = 4.74, p < 0.001; 95% CI: 0.23–0.55 °C).
- Holding income constant, each additional percentage point of canopy was associated with a **0.066 °C** lower surface temperature.
- Holding canopy constant, each additional $10,000 in median income was associated with a **0.052 °C** lower surface temperature.
- The model explains 7.0% of the variation (R²). The canopy effect remained significant in all robustness checks, while the income effect was not significant once 119 influential tracts were excluded.

## Methods
Welch two-sample t-test, multiple linear regression, and robustness checks: variance inflation factors (VIF), Cook's distance, Moran's I for spatial autocorrelation, and neighborhood-clustered standard errors.

## Repository Contents
| File | Description |
|------|-------------|
| `DATA606_Final_Project_NYC_Urban_Heat.Rmd` | R Markdown source code |
| `DATA606_Final_Project_NYC_Urban_Heat.html` | Knitted report with interactive maps ([view live](https://sarahcunyms2026-source.github.io/DATA606-Final-Project-NYC-Urban-Heat/DATA606_Final_Project_NYC_Urban_Heat.html)) |
| `Abdelrahman_DATA606_Slides.pptx` | Presentation slides |
| `Abdelrahman_DATA606_Abstract.pdf` | Project abstract |
| `nyc_heat_tracts_snapshot.csv` | Tract-level data |
| `nyc_heat_tracts_geometry.geojson` | Census tract boundaries |

## Data Source
NYC_HVI_Sampat ArcGIS feature layer: 2020 census tracts, satellite-derived land surface temperature, 2017 tree-canopy coverage, and American Community Survey median household income.

## Limitations
This is an observational, cross-sectional, ecological study. The results describe associations at the tract level, not causal effects or individual-level relationships.
