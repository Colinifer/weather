## Automated Tufte-style weather graphs

This repository was cloned from [@jdjohn215](https://github.com/jdjohn215/milwaukee-weather/) and creates the weather graphs below (inspired by [Edward Tufte](https://www.edwardtufte.com/bboard/q-and-a-fetch-msg?msg_id=00014g)) using R's {{ggplot2}} package. Updated data is pulled directly from NOAA's servers in CSV format. The entire process is automated using Github Actions.

This repo may be useful in three ways.

1. replicating or adapting this graph for a different weather station
2. learning more about data viz with ggplot2
3. learning more about Github Actions with R

Full disclosure: I'm a novice Github Actions user. This repo reflects my best understanding of Github Actions, and I plan to update it as my skills improve.

### Philadelphia Int'l Airport (`USW00013739`)

![Daily High Temperature in Philadelphia](graphs/DailyHighTemp_USW00013739.png)
![Cumulative Annual Precipitation in Philadelphia](graphs/AnnualCumulativePrecipitation_USW00013739.png)
![Monthly Precipitation Totals in Philadelphia](graphs/MonthlyPrecipitationTotals_USW00013739.png)

### Baltimore-Washington Int'l Airport (`USW00093721`)

![Daily High Temperature at Baltimore-Washington Int'l Airport](graphs/DailyHighTemp_USW00093721.png)
![Cumulative Annual Precipitation at Baltimore-Washington Int'l Airport](graphs/AnnualCumulativePrecipitation_USW00093721.png)
![Monthly Precipitation Totals at Baltimore-Washington Int'l Airport](graphs/MonthlyPrecipitationTotals_USW00093721.png)

### Hyannis Barnstable Muni Airport (`USW00094720`)

![Daily High Temperature at Hyannis Barnstable Muni Airport](graphs/DailyHighTemp_USW00094720.png)
![Cumulative Annual Precipitation at Hyannis Barnstable Muni Airport](graphs/AnnualCumulativePrecipitation_USW00094720.png)
![Monthly Precipitation Totals at Hyannis Barnstable Muni Airport](graphs/MonthlyPrecipitationTotals_USW00094720.png)

### West Palm Beach Int'l Airport (`USW00012844`)

![Daily High Temperature at West Palm Beach Int'l Airport](graphs/DailyHighTemp_USW00012844.png)
![Cumulative Annual Precipitation at West Palm Beach Int'l Airport](graphs/AnnualCumulativePrecipitation_USW00012844.png)
![Monthly Precipitation Totals at West Palm Beach Int'l Airport](graphs/MonthlyPrecipitationTotals_USW00012844.png)

### Ft. Lauderdale Int'l Airport (`USW00012849`)

![Daily High Temperature at Ft. Lauderdale Int'l Airport](graphs/DailyHighTemp_USW00012849.png)
![Cumulative Annual Precipitation at Ft. Lauderdale Int'l Airport](graphs/AnnualCumulativePrecipitation_USW00012849.png)
![Monthly Precipitation Totals at Ft. Lauderdale Int'l Airport](graphs/MonthlyPrecipitationTotals_USW00012849.png)

### Danbury Muni Airport (`USW00054734`)

![Daily High Temperature at Danbury Muni Airport](graphs/DailyHighTemp_USW00054734.png)
![Cumulative Annual Precipitation at Danbury Muni Airport](graphs/AnnualCumulativePrecipitation_USW00054734.png)
![Monthly Precipitation Totals at Danbury Muni Airport](graphs/MonthlyPrecipitationTotals_USW00054734.png)

## About this data

NOAA provides daily data for weather stations in the [Global Historical Climatological Network](https://www.ncei.noaa.gov/products/land-based-station/global-historical-climatology-network-daily) (GHCN). 

**Citation:**

Menne, M.J., I. Durre, B. Korzeniewski, S. McNeal, K. Thomas, X. Yin, S. Anthony, R. Ray, R.S. Vose, B.E. Gleason, and T.G. Houston, 2012: Global Historical Climatology Network - Daily (GHCN-Daily), Version 3.26. NOAA National Climatic Data Center. [http://doi.org/10.7289/V5D21VHZ](http://doi.org/10.7289/V5D21VHZ) [February 21, 2022].

## Accessing data for a different station

For every weather station in the daily GHCN, NOAA maintains a file with the station's entire daily history. Each day, they append a new record. In my observation, records are typically lagged by a few days.

Each weather station is assigned a unique indicator. The full list of station names, coordinates, and unique IDs is [available here](https://www1.ncdc.noaa.gov/pub/data/ghcn/daily/ghcnd-stations.txt).

I use the station at Philadelphia's International Airport, whose code is `USW00013739`. This station's comprehensive daily dataset is available at `https://www1.ncdc.noaa.gov/pub/data/ghcn/daily/by_station/USW00014839.csv.gz`. Simply substitute the code of a different station to retrieve its data instead.

Refer to `R/Retrieve_GHCN_USW00013739.R` for a demonstration of downloading and processing this dataset. See [NOAA's documentation](https://www1.ncdc.noaa.gov/pub/data/ghcn/daily/readme.txt) for detailed descriptions of the original variable definitions.


## Replicating or altering the graph

The image `graphs/DailyHighTemp_USW00013739.png` is created by `R/BuildDailyHigh.R`. See the README in [/graphs](/graphs) for a step-by-step tutorial.

## Automatic Updating with Github Actions

At a high level, the automated workflow:

(1) runs the script to retrieve the updated data

(2) commits the updated dataset to the repository

(3) runs the scripts to build the graphs

(4) commits the graph to the repository. All this takes less than 1 minute per run.

See the README in [/.github/workflows](/.github/workflows) for a line-by-line discussion of the workflow file.

