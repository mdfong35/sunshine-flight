# sunshine-flight

## Team Members
| Name | Role |
| --- | --- |
| Micalya Fong | Data Engineer |
| Aastha Prakash| Data Processing Developer |
| Anugrha Tamang | Visualization Developer |

## Problem Statement

Weather forecasts shift as storms develop, and those shifts can affect many areas, like traffic and flight delays. This project examines how an airport's monthly sunshine scores relate to flight-delay causes. Using the datasets BTS TranStats (captures the on-time performance of flights) and the  Sunshine Atlas, which captures the monthly sunshine scores and climate normals for more than 3,000 served airport destinations.


## Data Sources with URL: 


| Dataset Names | Description | URL of the source |
| BTS TranStats |  The Bureau of Transportation Statistics (BTS TranStats) is part of the US Department of Transportation and is downloaded as monthly files through the filter option. For this dataset, each of the rows represents one flight, which includes the scheduled departure time, departure time, arrival time, and delay in minutes. The full dataset is from the year of 1987 to Present. For this project, we used the year 2019 (full year), and it gave 7,422,037 records.| https://www.transtats.bts.gov/DL_SelectFields.aspx?gnoyr_VQ=FGJ&QO_fu146_anzr=b0-gvzr|
| Sunshine Atlas | The Sunshine Atlas is a dataset that is published by Zenodo, and it covers 3,833 destinations; the values are derived from long-term climate data from NASA POWER from January 2001 to December 2020. There are three files available, which are named sunshine-atlas-destinations.csv, sunshine-atlas-monthly-climate.csv, and sunshine-atlas-destinations.json. For this project, we’ll be using sunshine-atlas-monthly-climate.csv, which is roughly 0.002 GB. | https://zenodo.org/records/21630285?preview_file=undefined |


## Data Description





## Schema



## Repo Structure

