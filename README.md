**Sunshine-flight Group Project**  
Aastha Prakash, Micayla Fong, Anugrha Tamang


**Problem Statement**

Weather forecasts shift as storms develop, and those shifts can affect many areas, like traffic and flight delays. This project examines how an airport's monthly sunshine scores relate to flight-delay causes. Using the datasets BTS TranStats (captures the on-time performance of flights) and the  Sunshine Atlas, which captures the monthly sunshine scores and climate normals for more than 3,000 served airport destinations.

**Datasets:**  
**Source 1:** BTS TranStats: Airline On Time Performance Data: On-Time : Reporting Carrier On-Time Performance (1987-present)  
URL: [Download page](https://www.transtats.bts.gov/DL_SelectFields.aspx?gnoyr_VQ=FGJ&QO_fu146_anzr=b0-gvzr)  
Records: 7,422,037  

```
BTS On-Time Performance 2019
records: 7422037
```

```
Schema:
 0  MONTH                    int64
 1  ORIGIN_AIRPORT_ID        int64
 2  ORIGIN_AIRPORT_SEQ_ID    int64
 3  ORIGIN_CITY_MARKET_ID    int64
 4  ORIGIN                   str
 5  DEST_AIRPORT_ID          int64
 6  DEST_AIRPORT_SEQ_ID      int64
 7  DEST_CITY_MARKET_ID      int64
 8  DEST                     str
 9  DEP_DELAY                float64
10  ARR_DELAY                float64
11  CANCELLED                float64
12  CARRIER_DELAY            float64
13  WEATHER_DELAY            float64
14  NAS_DELAY                float64
15  SECURITY_DELAY           float64
16  LATE_AIRCRAFT_DELAY      float64
```

```
First 5 rows:
   MONTH  ORIGIN_AIRPORT_ID  ORIGIN_AIRPORT_SEQ_ID  ORIGIN_CITY_MARKET_ID ORIGIN  DEST_AIRPORT_ID  DEST_AIRPORT_SEQ_ID
0      1              10135                1013505                  30135    ABE            10397              1039707
1      1              10135                1013505                  30135    ABE            10397              1039707
2      1              10135                1013505                  30135    ABE            10397              1039707
3      1              10135                1013505                  30135    ABE            10397              1039707
4      1              10135                1013505                  30135    ABE            10397              1039707
```


```
DEST_CITY_MARKET_ID DEST  DEP_DELAY  ARR_DELAY  CANCELLED  CARRIER_DELAY  WEATHER_DELAY  NAS_DELAY  SECURITY_DELAY  LATE_AIRCRAFT_DELAY
              30397  ATL      -12.0      -26.0        0.0            NaN            NaN        NaN             NaN                  NaN
              30397  ATL       -9.0        0.0        0.0            NaN            NaN        NaN             NaN                  NaN
              30397  ATL       -8.0      -20.0        0.0            NaN            NaN        NaN             NaN                  NaN
              30397  ATL       -8.0      -12.0        0.0            NaN            NaN        NaN             NaN                  NaN
              30397  ATL       -8.0       -9.0        0.0            NaN            NaN        NaN             NaN                  NaN
```

Below is the disk usage of both data sources outputted as additional information, but the satisfaction of the size requirement is completed by our first dataset with over 7 million records.

```
flights_2019_combined.csv: 0.534 GB
sunshine-atlas-monthly-climate.csv: 0.002 GB
```

**Source 2:** Sunshine Atlas: monthly sunshine scores and climate normals for 3,833 airport-served destinations (sunshine-atlas-monthly-climate.csv)  
URL: [url](https://zenodo.org/records/21630285?preview_file=undefined)  
Records: 45,996  

```
Sunshine Atlas monthly climate
records: 45996
```

```
Schema:
0  iata               str
1  city               str
2  country_code       str
3  month              str
4  sunshine_score     int64
5  day_high_c         int64
6  night_low_c        int64
7  rain_mm            int64
8  midday_uv_index    int64
9  sea_temp_c         float64
```

```
First 5 rows:
  iata         city country_code month  sunshine_score  day_high_c  night_low_c  rain_mm  midday_uv_index  sea_temp_c
0  ADD  Addis Ababa           ET   Jan              95          24            7       12               12         NaN
1  ADD  Addis Ababa           ET   Feb              92          25            9       27               13         NaN
2  ADD  Addis Ababa           ET   Mar              87          25           10       56               13         NaN
3  ADD  Addis Ababa           ET   Apr              81          25           11       90               13         NaN
4  ADD  Addis Ababa           ET   May              81          25           12       89               12         NaN
```


**Repo Structure**
```
├── create_rdds.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

1. `create_rdds.ipynb`: Sets up GCS credentials, then it loads the sunshine and flight data into two RDDs by splitting each line at commas. 
Lastly it savesto `gs://sunshine-flight/processed/sunshine` and `gs://sunshine-flight/processed/flights`.


Join Plan: 2 options - Per flight or per airport  
Per Flight

1. Join the flights and sunshine data on ORIGIN(flights) = iata (sunshine) and also join on MONTH= month. Many to one relationship: many flights will share one sunshine row for their departing airport and month.
2. Join the flights and sunshine data on DEST(flights) = iata (sunshine) and also join on MONTH= month. Many to one relationship: many flights will share one sunshine row for their arriving airport and month. Combined with the first join, each flight will have an origin and destination sunshine score.

Per Airport

3. After flights are summarized into one row per ORIGIN and MONTH pair, join ORIGIN = iata and MONTH = month. One to one relationship: one entry per airport month pair used for airport level analysis.

**Analysis Goals + Spark operations**
- How does an airport’s monthly sunshine score relate to its flight delay rate?
  - **join** to combine the data on the iata code and month
  - **map** and **reduceByKey** to calculate flight delay rates for airports
- How does the relationship between sunshine and flight delays vary by month and climate region?
  - **map** to organize flight data by month / climate region
  - **reduceByKey** to calculate average delays by month / climate region
  - **filter** to examine specific months / climate regions
- Are arrival delays more correlated with the climate at a flight’s origin or destination?
  - **join** to combine data and add sunshine scores for both the arrival and departure airports of each flight
  - **map** to organize flights by origin and destination sunshine scores
  - Compare correlation
- Do airports with lower sunshine scores experience a larger proportion of weather-related flight delays?
  - **join** to combine flight data with sunshine scores
  - **map** and **reduceByKey** to calculate total weather-related delay minutes and total delay minutes for each airport / month → calculate proportion of delay minutes to total delay minutes
  - **filter** to examine flights with higher proportion of weather-delayed delay
  - Compare this across all the airports with different sunshine scores



**Run order**
| Order | Notebook Name |
|---|---|
| **1** | 01_create_rdds |
| **2** | 02_eda |
| **3** | 03_viz_heatmaps_map |
| **4** | 04_viz_delay_histogram |


**Efficiency techniques**
| Notebook | Cell | What Changed | How/why Efficiency Improves |
|---|---|---|---|
| 01_create_rdds | Cells: 4, 6 | Kept only cols needed for further analysis when creating the rdds | Each shuffled record is smaller and all further data processing and visualization only deals with necessary data |
| 02_eda | Cell: 4 | Used .cache to store the rdd in memory | When the rdd is used later- it doesn't have to reread from gcs and split again but uses the saved rdd |
| 02_eda | Cell: 6 | | |
| 03_viz_heatmaps_map | Cell: 3 | Used reduceByKey instead of groupByKey | Counts are combined before shuffling |
| 03_viz_heatmaps_map | Cell: 3 | Kept only the 4 values needed per record before aggregating | The records are minimized before shuffling |
| 03_viz_heatmaps_map | Cell: 3 | Used cache() on airport_month and stats | Both are used for the heatmap and map cells, so it's only computed once |
| 03_viz_heatmaps_map | Cell: 5 | Filtered to the top 20 airports before collect() | Reduces the number of flights that reach the driver |
| 03_viz_heatmaps_map | Cell: 5 | Drew both heatmaps from the same cached stats | Data is aggregated and collected just once |
| 03_viz_heatmaps_map | Cell: 7 | Broadcast the airport coordinates instead of shuffling | Avoids a join shuffle |
| 03_viz_heatmaps_map | Cell: 7 | Used reduceByKey() | Aggregated to one row before collect() |
| 04_viz_delay_histogram | Cell: 2 | Kept only the sunshine score and the departure delay per record, and filtered the delays to -30 to 120 minutes | Fewer and smaller records go into the shuffle |
| 04_viz_delay_histogram | Cell: 4 | Used reduceByKey to count the flights per (sunshine group, 5-minute delay bin) | Counts are combined within each of the partitions before they are shuffled |
| 04_viz_delay_histogram | Cell: 4 | Called collect(), which is only on the bin counts that are aggregated | Only a few of the rows reach the driver, not every flight |


**Cluster Specification**
| Item | Specification |
|---|---|
| **Databricks Runtime** | 18 LTS (Scala 2.13, Spark 4.1.0) |
| **Number of workers** | 0 (single-node cluster; the driver runs all tasks locally) |
| **Driver type** | n2-standard-4 (16 GB memory, 4 cores) |
| **Worker type** | None (single node) |
| **Spark configs changed** | None (cluster uses Databricks defaults) |

**Setup**
- Install packages from `requirements.txt` as cluster libraries.
- GCP credentials are set as environment variables on the cluster
  (the credentials notebook is not in this repo).


**Responsibilities and Weekly Plan:**

**Roles & data ownership (each member):**
- Member Name:
  - Micayla: 1
  - Anugrha: 3
  - Aastha: 2

| Member Name | Role | Owns |
|---|---|---|
| 1. Micayla | Data Engineer | Dataset 1 (sunshine-atlas-monthly-climate.csv). Uploads both datasets to Cloud Storage and saves them. Also owns the final summary report. |
| 2. Aastha | Data Processing Developer | Dataset 2 (Airline On-Time Performance Data): helps with cleaning, Spark Joins, and identifying trends in Databricks. Also owns the final summary report. |
| 3. Anugrha | Visualization Developer | Visualization of the outcome on Databricks & GitHub in the README section. Also owns the final summary report. |

**Weekly Plan For Each Member**

| Members | Week 1 (Nov 9 - 15) | Week 2 (Nov 16 - 22) | Week 3 (Nov 23 - 29) | Week 4 (Nov 30 - Dec 6) | Week 5 (Dec 7 - 13) | Week 6 (Dec 14 - 16) |
|---|---|---|---|---|---|---|
| 1 | Confirm that the datasets are combined into one full dataset<br><br>**Deliverable:** Full dataset exists on the disk | Upload the full dataset (merged dataset) to the Cloud Storage bucket and save it<br><br>**Deliverable:** The existing files are in the bucket in the correct GCP project ID | Convert the full dataset into a file format for data Processing.<br><br>**Deliverable:** The converted files are now saved to the bucket. | Verify that there is a join match rate to see that the data is aligned.<br>**Deliverable:** A match rate in Spark | Process the data & visuals<br><br>**Deliverable:** Data Processing and Visualization on Databricks. Work on the final report | Fix any issues in the code or key errors. Take a final review of the final report.<br><br>**Deliverable:** Final review of the final report |
| 2 | Test that both datasets are joined in Spark<br><br>**Deliverable:** Working on the join in the sampled data | Make sure the data is loaded into Databricks<br><br>**Deliverable:** Code that includes the data being loaded | Clean the data by removing duplicated/null values.<br>**Deliverable:** Cleaning the dataset | Complete the Spark join and data by groups<br>**Deliverable:** Joined dataset + grouped results | Process the data & visuals<br>**Deliverable:** Data Processing and Visualization on Databicks Work on the final report | Fix any issues in the code or key errors. Take a final review of the final report.<br><br>**Deliverable:** Final review of the final report |
| 3 | Make sure the GitHub repo has been created, along with a README file including a GCP project ID.<br><br>**Deliverable:** Existing GCP project ID and GitHub repo link | Start by deciding what visual would be best for this project and which would be closely aligned to the project goals<br><br>**Deliverables:** Choose the visualization with the other group members | Write the README file and include the data section about the two datasets.<br><br>**Deliverable** README file + data section | Create a visual from the given sampled data to understand the features<br><br>**Deliverable:** First visual and see if there are improvements needed. | Process the data & visuals<br><br>**Deliverable:** Data Processing and Visualization on Databricks Work on the final report | Fix any issues in the code or key errors. Take a final review of the final report.<br><br>**Deliverable:** Final review of the final report |

**Meetings**
- Fridays from 1:30-2:30 (in person)

**Contract**
- Aastha Prakash (11/6/2026)
- Micayla Fong (11/6/2026)
- Anugrha Tamang (11/6/2026)
