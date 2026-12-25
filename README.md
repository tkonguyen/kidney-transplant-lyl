# Life Years Lost After Kidney Transplantation

### Differences by Donor Type and Diabetes Status Relative to the Dutch General Population

**Statistical Consulting | Leiden University | Academic Year 2026–2027**

## Project Overview

This project investigates the number of life years lost following
kidney transplantation in the Netherlands relative to the general
Dutch population matched by age, sex and calendar year.

The study uses a retrospective cohort of 18,057 adult kidney-only
transplant recipients recorded in the Netherlands Organ Transplant
Registry (NOTR) between December 1999 and September 2025.

The primary objective is to quantify survival deficits over fixed
follow-up periods and describe differences across clinically
relevant recipient groups.

## Research Objectives

- Estimate mean life years lost within 5, 10 and 15 years after
  kidney transplantation.
- Examine differences by donor type and diabetes classification.
- Describe differences by age at transplantation and sex.
- Assess the robustness of the estimates through sensitivity analyses.

## Statistical Methods

The analyses include:

- Data preparation and cohort selection.
- Descriptive analysis of recipient characteristics.
- Kaplan–Meier estimation of observed survival.
- Estimation of expected survival using Dutch population life tables.
- Estimation of life years lost using the Andersen (2017) estimator.
- Bootstrap estimation of 95% confidence intervals.
- Age- and sex-stratified analyses.
- Sensitivity analyses.

### Sensitivity Analyses

| Analysis | Description |
|---|---|
| S1 | Alternative handling after loss to follow-up |
| S2 | Restriction to first-time kidney transplant recipients |
| S3 | Exclusion of recipients with conflicting registry diagnoses |

## Repository Structure

| File | Description |
|---|---|
| `analysis.R` | Main R script for data preparation, statistical analyses and visualisation |
| `sessionInfo.txt` | R session information and package versions |
| `README.md` | Project documentation and instructions for reproducibility |
| `.gitignore` | Rules for excluding local data and generated files from version control |

## Software Requirements

The analyses were performed using the following software:

| Software | Version |
|---|---|
| R | 4.4.0 |
| survival | 3.8-3 |
| relsurv | 2.3-3 |

### Required R Packages

```r
library(haven)
library(dplyr)
library(survival)
library(relsurv)
library(ggplot2)
library(tidyr)
library(stringr)
library(cbsodataR)
```

The script also uses `scales` and optionally `rstudioapi`
when executed interactively in RStudio.

Additional information about the computational environment
is provided in `sessionInfo.txt`.


## Data Availability

This study uses two data sources.

### Kidney Transplant Registry Data

Individual-level kidney transplant data were obtained from
the Netherlands Organ Transplant Registry (NOTR).

These data are confidential and are not included in this
repository. Reproducing the numerical results requires
authorised access to the underlying registry data.

### General Population Life Tables

Age-, sex- and calendar-year-specific mortality probabilities
were retrieved directly from Statistics Netherlands (CBS)
using the `cbs_get_data()` function from the `cbsodataR`
package in R.

- Data source: Statistics Netherlands (CBS)
- Database: CBS StatLine
- Table identifier: `37360ned`
- Study period: 2000–2025

The population life table was prepared separately before
the main analysis and saved as `cbs_lifetable.csv`.
The extraction and preprocessing steps are not included
in `analysis.R`.

The prepared life table contains four variables:

| Variable | Description |
|---|---|
| `age` | Age in years |
| `sex` | Sex |
| `year` | Calendar year |
| `q` | Annual probability of death |


## Reproducibility

To reproduce the analyses:

1. Download the analysis script.
2. Install the required R packages.
3. Prepare the authorised input datasets in a separate local
   working directory.
4. Place the analysis script and the required input files in
   the same working directory.
5. Open `analysis.R` in RStudio.
6. Run the complete script in sequential order.

The script uses the following input filenames:

- `Life_time_lost.sav`
- `cbs_lifetable.csv`

The analyses use a random seed of `2026` and 200 bootstrap
replications per fitted model where bootstrap inference is applied.

Generated datasets, fitted model objects and analysis outputs
should remain in the authorised local research environment.

## Main Outputs

The analysis script generates:

- Descriptive summaries of the study population.
- Estimates of life years lost with 95% confidence intervals.
- Observed and expected survival curves.
- Cumulative life years lost curves.
- Age- and sex-stratified estimates.
- Sensitivity analysis results.

## Authors

- Yuxiao Jing
- Dengguang Zou
- Thi Kim Oanh Nguyen



This repository accompanies a Statistical Consulting project
conducted at Leiden University during the academic year 2026–2027.
