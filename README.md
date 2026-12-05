# Health Insurance Cost Analysis

## Project Overview

An exploratory statistical analysis investigating demographic, geographic, and health-related factors associated with individual medical charges.

Originally developed for my Statistical Modeling course in Fall 2025, this project was independently revisited and expanded in December 2026 to incorporate advanced regression techniques, robust statistical inference, and predictive model evaluation.

## Project Objectives

- Investigate the relationship between geographic region, number of children, and medical charges.
- Examine additional explanatory variables and potential confounding factors.
- Evaluate nonlinear relationships and interaction effects.
- Compare regression models based on statistical inference, diagnostic performance, and predictive accuracy.

## Dataset

The analysis uses the [Medical Cost Personal Datasets](https://www.kaggle.com/datasets/mirichoi0218/insurance) from Kaggle.

- **Observations:** 1,338
- **Variables:** 7
- **Response variable:** Medical charges
- **Predictors:** Age, sex, BMI, number of children, smoking status, and geographic region

## Tools and Technologies

- **Language:** R
- **Packages:** tidyverse, ggplot2, lmtest, sandwich
- **Development environment:** RStudio / Posit Cloud
- **Documentation:** Quarto
- **Version control:** GitHub

## Statistical Methodology

- Exploratory data analysis
- Simple and multiple linear regression
- Logarithmic transformation
- Polynomial regression
- Interaction and threshold effects
- Regression diagnostics
- Breusch–Pagan testing
- HC3 robust standard errors
- Robust Wald tests
- Gamma generalized linear regression
- Duan's smearing estimator
- Five-fold cross-validation

## Key Findings

- Expanding the original analysis increased R² from 3.60% to 78.53% in the comparison between Models 4 and 8 on the log-transformed response scale.
- Each additional child was associated with approximately 9.06% higher estimated mean medical charges in the final Gamma model.
- The Southeast and Southwest exhibited significantly lower estimated mean medical charges than the Northeast after controlling for other predictors.
- The interaction between smoking status and the BMI threshold of 30 was statistically significant.
- Insufficient evidence was found for an interaction between region and number of children in the original model comparison.

## Model Performance

Gamma regression demonstrated stronger predictive performance than the final log-transformed linear regression model during five-fold cross-validation.

| Metric | Log-Linear Regression | Gamma Regression | Error Reduction |
|---|---:|---:|---:|
| MAE | $5,100.36 | $4,205.66 | 17.54% |
| RMSE | $10,107.74 | $8,114.00 | 19.72% |

## Project Files

| File | Description |
|---|---|
| `insurance.csv` | Dataset used throughout the analysis |
| `original_analysis.qmd` | Original 2025 statistical analysis |
| `original-report.pdf` | Original course report |
| `revised_analysis.qmd` | Extended and reproducible statistical analysis |
| `revised_analysis.html` | Interactive statistical report |
| `revised_analysis.pdf` | Downloadable revised report |

**[View Revised Report (PDF)](revised_analysis.pdf)**

## Reproducing the Analysis

Clone or download this repository, open the R project, and install the required packages:

```r
install.packages(c("tidyverse", "lmtest", "sandwich"))
```

Open `revised_analysis.qmd` in RStudio and render the document using Quarto.

## Limitations and Future Work

The analysis remains exploratory due to its observational dataset, unresolved regression diagnostic concerns, and lack of independent external validation.

Future research could incorporate additional socioeconomic and demographic variables to investigate healthcare disparities while considering data representativeness, ethical interpretation, and statistical bias.

## Personal Reflection

Revisiting this project allowed me to move beyond foundational regression modeling and develop a deeper understanding of statistical inference, model assumptions, feature engineering, model selection, and predictive evaluation.

It reinforced my interest in applying data science and statistics to better understand healthcare and socioeconomic disparities.
