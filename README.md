# CHD Mortality Trend Analysis - Scotland (2003-2022)

R (tidyverse, ggplot2) - R Markdown - ScotPHO data

Analysis of premature coronary heart disease (CHD) mortality across Scotland's 14 NHS health boards over 20 years, written for public health stakeholders and non-technical audiences.

## Objective

Show how premature CHD mortality rates changed between 2003 and 2022, and identify which NHS health boards have consistently higher rates, to support awareness and resource-allocation decisions.

## Data

Age-sex standardised premature CHD mortality rates (under 75) per 100,000 population, by NHS health board, from the Scottish Public Health Observatory (ScotPHO). The dataset reports mortality only, without risk factors or demographic breakdowns, which is noted as a limitation in the report.

## Method

- Cleaned and standardised the ScotPHO extract in R (dplyr, stringr): renamed fields, removed redundant "NHS" prefixes, selected key variables
- Transformed the data two ways: national yearly averages across boards, and long-term board averages across years
- Visualised the national trend as a line plot with year-on-year increase/decrease markers, and board comparisons as a ranked bar chart (ggplot2)

## Key findings

- A sustained long-term decline in premature CHD mortality from 2003, with the national average roughly halving by 2019
- A post-2020 uptick, flagged as an emerging trend that warrants further investigation
- Greater Glasgow & Clyde shows the highest long-term average mortality; Shetland the lowest

## Repository contents

| File | Contents |
| --- | --- |
| `HDS_FatemaIma.Rmd` | R Markdown source: cleaning, transformation, analysis, visualisation |
| `HDS_FatemaIma.pdf` | Rendered report |
| `ScotPHO.xlsx` | ScotPHO data extract used in the analysis |

Data source: [Scottish Public Health Observatory](https://scotland.shinyapps.io/ScotPHO_profiles_tool/)
