# Business Insights for Property Development in Sydney NSW

## Project Overview
This project presents an end-to-end business analytics workflow conducted in Microsoft Excel on a Sydney real estate sales dataset. The objective of the analysis is to transform raw, uncleaned property records into actionable insights to support real estate investment decisions—specifically evaluating property price distributions, structural drivers of house size, and price differences across property types.

## Methodology & Analytical Workflow

### 1. Data Cleaning & Preparation
* Filtered the raw dataset down to a targeted sample of **290 records** and audited all 18 columns for anomalies.
* Identified and removed **5 invalid entries** (e.g., impossible property types, negative bedroom counts, future build years, and zero land size), resulting in a clean dataset of **285 valid property records**.

### 2. Data Integration (Lookup Functions)
* Enriched the primary property dataset by mapping suburbs to their corresponding **Council Areas** from an external reference sheet.
* Implemented and cross-verified exact-match formulas using both **`VLOOKUP`** and **`XLOOKUP`** to ensure data integrity.

### 3. Exploratory Data Analysis (EDA)
* Computed comprehensive summary metrics for property prices: **Mean ($1,730,031)**, **Median ($1,753,338)**, **Standard Deviation ($714,928)**, **IQR ($1,219,956)**, and **Skewness (-0.17)**.
* Visualized price dispersion and symmetry using **Histograms** and **Box-and-Whisker Plots**.

### 4. Statistical Inference & Modelling
* **One-Sample Hypothesis Test:** Tested whether average house prices significantly exceed $1.675M ($\alpha = 0.05$).
* **Correlation Analysis:** Measured the linear relationship between the number of bathrooms and total house area ($r = -0.1368$).
* **Multiple Linear Regression:** Modelled house area (sqm) as a function of bedrooms and bathrooms ($R^2 = 0.6561, F = 269.01, p < 0.001$), supported by a multi-variable bubble chart.
* **Two-Sample t-Test (Unequal Variances):** Compared mean prices between Apartments ($1.64M) and Houses ($1.80M).
* **One-Way ANOVA:** Evaluated price variance across four distinct property categories—Apartments, Townhouses, Houses, and Villas.

## Key Analytical Findings
* **Price Distribution:** Property prices span from **$421,760 to $2,975,534** with a near-zero skewness (-0.17), indicating a roughly symmetric distribution free of extreme distortion.
* **Drivers of House Area:** The regression model explains **~65.6%** of the variance in house size. Bedroom count is a highly significant positive driver (+56.91 sqm per bedroom, $p < 0.05$), whereas bathroom count alone is not statistically significant ($p = 0.12$) when holding bedrooms constant.
* **Property Type Pricing:** Both the two-sample t-test ($p = 0.15$) and One-Way ANOVA ($F = 1.21, p = 0.31$) indicate no statistically significant difference in average prices across property types within this sample, suggesting location (suburb/council area) may play a stronger role in pricing.

## Tools & Excel Features Used
* **Microsoft Excel**
* **Data Analysis ToolPak** (Descriptive Statistics, t-Test, ANOVA, Regression)
* **Formulas:** `XLOOKUP`, `VLOOKUP`, `AVERAGE`, `MEDIAN`, `STDEV`, `VAR`, `QUARTILE`, `SKEW`
* **Data Visualization:** Histograms, Box Plots, Scatter Plots with Trendlines, and Bubble Charts

## License & Usage 
**Copyright (c) 2026 Mukeshraj. All rights reserved.**

This project is published for portfolio and showcase purposes only. No license is granted to use, copy, modify, merge, publish, distribute, sublicense or sell any part of the original work without prior written permission from the copyright holder.

This notice does not limit rights granted under GitHub's Terms of Service (such as viewing and forking public repositories) or rights provided by law. Third-party data and materials remain the property of their respective owners.

The work is provided "as is", without warranty of any kind.
