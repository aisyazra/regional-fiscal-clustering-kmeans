# Regional Fiscal Clustering Using K-Means

## Project Overview

This project applies K-Means Clustering to group nine regencies and cities within the BAKORWIL III Malang working area based on their regional revenue and expenditure characteristics.

The analysis aims to identify similarities and differences in regional fiscal characteristics using unsupervised machine learning.

## Research Objectives

- Analyze regional revenue and expenditure patterns.
- Identify similarities among nine regencies and cities.
- Determine the optimal number of clusters using the Elbow Method.
- Visualize regional fiscal characteristics through clustering.

## Dataset

The study uses secondary data from *Jawa Timur Dalam Angka 2024*, published by Statistics Indonesia (BPS).

- **Geographical scope:** BAKORWIL III Malang working area
- **Observations:** 9 regencies and cities
- **Data period:** 2023 (as described in the methodology)

### Variables

| Variable | Description |
|---|---|
| Regional Revenue | Realization of regional revenue |
| Regional Expenditure | Realization of regional expenditure |
| Expenditure-to-Revenue Ratio | Ratio of expenditure to revenue |

## Methodology

The analysis was conducted using the following steps:

1. **Data Preparation:** Organizing regional revenue and expenditure data.
2. **Feature Engineering:** Calculating the expenditure-to-revenue ratio.
3. **Data Standardization:** Applying Z-score standardization to revenue and expenditure.
4. **Multicollinearity Assessment:** Calculating the Variance Inflation Factor (VIF).
5. **Optimal Cluster Selection:** Applying the Elbow Method.
6. **Clustering:** Implementing K-Means with three clusters.
7. **Distance Calculation:** Measuring Euclidean distances between observations and cluster centroids.
8. **Visualization:** Presenting clustering results using scatter plots.

## Clustering Results

The analysis identified three clusters:

| Cluster | Fiscal Classification | Regions |
|---|---|---|
| 1 | Very High | Surabaya City |
| 2 | Medium | Sidoarjo Regency, Malang Regency, Pasuruan Regency |
| 3 | Low | Blitar Regency, Malang City, Blitar City, Pasuruan City, Batu City |

## Tools & Technologies

- R
- RStudio
- ggplot2
- ggrepel

### Elbow Method Result

![Elbow Method](image/elbow-method.png)

### Regional Cluster Map

The map illustrates the distribution of the three clusters across the BAKORWIL III Malang working area.

![Regional Cluster Map](image/regional-cluster-map.png)

## Notes

The original analysis script contains the regional data directly. The raw dataset is not distributed separately in this repository.

## Project Context

Statistical research project conducted as part of an internship at BAKORWIL III Malang.


