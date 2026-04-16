# A/B Test Segmentation Analysis

End-to-end A/B test and user segmentation analysis using Python, bootstrap inference, and power analysis to identify high-potential user groups.

## Project overview

This project analyzes an experimental dataset to evaluate treatment impact on revenue-related outcomes and identify user segments where the test variant performs better than control.

The workflow includes:
- data quality checks
- feature grouping and segment engineering
- uplift analysis for ARPU and conversion
- bootstrap confidence intervals
- power analysis for segment-level testing
- export of final analytical outputs for reporting

## Business question

Which user segments show the strongest response to the experimental treatment, and where should the product team prioritize further rollout or follow-up testing?

## Dataset

The dataset is stored in compressed format:

`data/dataset.csv.gz`

It contains user-level observations with:
- experiment split assignment (`split_group`)
- revenue outcomes (`amount_7d`, `amount_30d`)
- demographic and behavioral attributes such as gender, age group, country, device, browser, OS, and traffic type

## Methods

### 1. Data cleaning and validation
- checked duplicate users / duplicated rows
- standardized categorical fields
- validated experiment split structure

### 2. Feature engineering
Created grouped and interaction-based segments, including combinations such as:
- gender × device
- gender × age
- country × age
- country × device

### 3. Experiment metrics
Compared control and test groups using:
- ARPU
- conversion rate
- ARPPU
- revenue by segment
- relative lift

### 4. Statistical validation
Used bootstrap resampling to estimate uncertainty around ARPU differences and evaluate segment-level significance.

### 5. Power analysis
Estimated required sample sizes to detect target lifts across different segments.