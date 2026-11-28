# sunshine-flight

## Team Members
| Name | Role |
| --- | --- |
| Micalya Fong | Data Engineer |
| Aastha Prakash| Data Processing Developer |
| Anugrha Tamang | Visualization Developer |

## Problem Statement

Weather forecasts shift as storms develop, and those shifts can affect many areas, like traffic and flight delays. This project examines how an airport's monthly sunshine scores relate to flight-delay causes. Using the datasets BTS TranStats (captures the on-time performance of flights) and the  Sunshine Atlas, which captures the monthly sunshine scores and climate normals for more than 3,000 served airport destinations.


## Data Sources with URL

| Dataset Name | Description | URL of the Source |
|---|---|---|
| BTS TranStats | The Bureau of Transportation Statistics (BTS) is part of the US Department of Transportation. Its TranStats site provides data as monthly files through a filter option. Each row represents one flight and includes the scheduled departure time, actual departure time, arrival time, and delay in minutes. The full dataset covers 1987 to the present. For this project, we used the full year of 2019, which gave 7,422,037 records. | https://www.transtats.bts.gov/DL_SelectFields.aspx?gnoyr_VQ=FGJ&QO_fu146_anzr=b0-gvzr |
| Sunshine Atlas | Sunshine Atlas is a dataset published on Zenodo that covers 3,833 destinations. Its values are derived from long-term NASA POWER climate data from January 2001 to December 2020. It includes three files: `sunshine-atlas-destinations.csv`, `sunshine-atlas-monthly-climate.csv`, and `sunshine-atlas-destinations.json`. For this project, we use `sunshine-atlas-monthly-climate.csv`, which is roughly 0.002 GB. | https://zenodo.org/records/21630285 |

## Data Description





## Schema



## Repo Structure

