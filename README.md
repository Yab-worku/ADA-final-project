# Metropolitan vs Nonmetropolitan Residence and Late-Stage Hodgkin Lymphoma Diagnosis Among US Adults: SEER 2012-2021

Yabsra Worku | Advanced Data Analysis final project | MPH, Washington University in St. Louis

## Objective
To determine whether nonmetropolitan residence is associated with late-stage Hodgkin lymphoma (HL) diagnosis compared with metropolitan residence.

## Data
SEER Research Data, 17 Registries, Nov 2025 Sub (2000-2023), linked to County Attributes - Time Dependent (1990-2024) Income/Rurality. National Cancer Institute, released April 2026.
SEER data are **not included** in this repository (SEER Research Data Use Agreement). Access can be requested at https://seer.cancer.gov/data/.

## Methods
- **Design:** cross-sectional analysis of population-based registry data
- **Population:** adults (18+) diagnosed with HL (ICD-O-3 9650-9667), 2012-2021
- **Exposure:** nonmetropolitan (RUCC 4-9) vs metropolitan (RUCC 1-3) county of residence
- **Outcome:** late-stage HL (Ann Arbor III-IV vs I-II)
- **Covariates:** age group, sex, race/ethnicity, year of diagnosis
- **Stage harmonization:** Ann Arbor stage (2012-2015), Derived SEER Combined Stage Group (2016-2017), Derived EOD 2018 Stage Group (2018-2021)
- **Analysis:** crude and multivariable logistic regression; diagnostics (VIF, Cook's distance, DFBETAs, Hosmer-Lemeshow); sensitivity analyses restricted to 2018-2021 and adjusted for county median household income
#Study population
![Flow chart](output/fig0_flowchart.png)
## Key findings

- Analytic sample: 18,621 adults (1,862 nonmetropolitan)
- Late-stage diagnosis: 46.6% metropolitan vs 46.8% nonmetropolitan
- Nonmetropolitan residence was not associated with late-stage HL (aOR 1.03, 95% CI 0.93-1.14); results were similar in sensitivity analyses
- Older age, male sex, and Non-Hispanic Black and Hispanic race/ethnicity were associated with higher odds of late-stage diagnosis

![Forest plot](output/fig1_forest.png)

## Tables
![Table 1](output/table1.png)
![Table 2](output/table2.png)
![Table 3](output/table3.png)


## Repository structure
- `scripts/` - R Markdown: data cleaning, analysis, tables, figures
- `output/` - tables (.docx, .png) and figures (.png)

## How to reproduce
1. Request SEER Research Data access and install SEER*Stat
2. In SEER*Stat, create a Case Listing session: Year of diagnosis 2012-2021; Histology recode - broad groupings = 9650-9669 Hodgkin lymphomas; malignant behavior; known age. Export as CSV with labels.
3. Update the file path in `scripts/datacleaning.Rmd` and knit

R packages: tidyverse, gtsummary, gt, flextable, webshot2, DiagrammeR, car, ResourceSelection, ggstats