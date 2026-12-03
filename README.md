# Loneliness and Frequent Mental Distress Among U.S. Adults (BRFSS 2025)

## Project Description

This repository includes the dataset and R Markdown code for my Advanced Data Analysis
final project. The project examines whether loneliness is associated with frequent
mental distress (14 or more days of poor mental health in the past 30 days) among
adults aged 18 and older, after adjusting for age, sex, race and ethnicity, education
and marital status, and whether sex or race and ethnicity modify this association.

The data come from the 2025 Behavioral Risk Factor Surveillance System (BRFSS), Centers
for Disease Control and Prevention (CDC), for the states that asked the loneliness
question in the Social Determinants module:
https://www.cdc.gov/brfss/annual_data/annual_2025.html. BRFSS data are public and
de-identified.

## Files Included

- `data/brfss2025_loneliness_extract.csv`: dataset used for the analysis (all
  respondents in the states that asked the loneliness question, 11 variables). It is an
  extract of the full CDC file (`LLCP2025.XPT`), which is too large for GitHub.
- `analysis.Rmd`: R Markdown code for the full analysis
- `README.md`: this file

Running the code creates an `output/` folder with the result tables and figures.

## What the Code Does

- Makes the data extract from the CDC file (section 0; runs only if the extract is missing)
- Reads in the dataset and checks that all needed variables are present
- Cleans and recodes variables: frequent mental distress, loneliness (never, rarely,
  sometimes, usually, always) and covariates; sets "don't know" and "refused" to missing
- Defines the analytic sample (complete data on loneliness, mental health days and
  covariates) and shows the sample flow
- Sets up the BRFSS survey design (strata, primary sampling units, final weight)
- Creates a table of weighted characteristics by loneliness level (Table 1)
- Estimates the weighted prevalence of loneliness, and of frequent mental distress by
  loneliness level, with a Rao-Scott chi-square test
- Fits survey-weighted logistic regression models to estimate odds ratios, unadjusted
  (Model 1) and adjusted for age, sex, race and ethnicity, education and marital status
  (Model 2), and compares the models with a design-based Wald test
- Tests for effect modification by sex and by race and ethnicity (interaction terms,
  Wald tests) and gives stratum-specific odds ratios
- Checks model assumptions (multicollinearity, influential observations, linearity of age)
- Runs a sensitivity analysis with loneliness as a linear trend (never = 0 to always = 4)
- Summarizes missing data
- Creates figures: sample flow diagram, prevalence of frequent mental distress by
  loneliness, and unadjusted and adjusted odds ratios

## How to Run the Code

1. Download or clone this repository to your computer.
2. Install R and the packages used:
   `install.packages(c("haven", "dplyr", "tidyr", "survey", "car", "knitr", "rmarkdown"))`
3. Open `analysis.Rmd` in RStudio.
4. Make sure your working directory is set to the folder where the files are saved
   (Session > Set Working Directory > To Source File Location).
5. Knit the file, or run the chunks in order. The extract in `data/` is used if present;
   to rebuild it, put `LLCP2025.XPT` in the project folder and delete the extract.

Analysis run in R 4.5.2 with survey 4.5, dplyr 1.2.1, tidyr 1.3.2, haven 2.5.5,
car 3.1-3, rmarkdown 2.30 and knitr 1.51.

## Author

- Name: Leslie Odjawo
- Course: Advanced Data Analysis, Bursky School of Public Health, Washington University in St. Louis
- Date: December 2026
