# Dataset Information

## Project Datasets Overview

This project integrates multiple heterogeneous datasets to analyze the relationship between urban mobility, environmental conditions, and economic indicators using Microsoft Fabric.

The datasets were ingested into the Lakehouse architecture and processed through Bronze, Silver, and Gold layers.

---

# 1. NYC Taxi Dataset

## Description
The NYC Taxi dataset contains detailed information about taxi trips in New York City, including trip timestamps, distances, passenger counts, and fare information.

The dataset was used as the primary mobility data source for analyzing urban transportation patterns and taxi demand trends.

---

## Source
NYC Taxi & Limousine Commission (TLC)

Official Website:
https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page

---

## File Format
Parquet

---

## Time Period Used
January 2023

---

## Important Columns

| Column Name | Description |
|---|---|
| tpep_pickup_datetime | Pickup timestamp |
| tpep_dropoff_datetime | Dropoff timestamp |
| passenger_count | Number of passengers |
| trip_distance | Distance of trip |
| fare_amount | Taxi fare amount |
| tip_amount | Tip paid |
| total_amount | Total payment |
| PULocationID | Pickup location ID |
| DOLocationID | Dropoff location ID |

---

## Main Use Cases
- Daily taxi demand analysis
- Revenue analysis
- Mobility trend analysis
- Correlation with PM2.5 pollution levels

---

# 2. OpenAQ Air Quality Dataset

## Description
The OpenAQ dataset provides environmental monitoring data, including PM2.5 pollution measurements collected from monitoring stations in New York City.

The dataset was used to analyze air quality conditions and their relationship with urban mobility patterns.

---

## Source
OpenAQ API v3

Official Website:
https://openaq.org

API Documentation:
https://docs.openaq.org

---

## Data Access Method
REST API with API key authentication

---

## Time Period Used
January 2023

---

## Selected Monitoring Location
CCNY (Location ID: 384)

---

## Selected Sensor
PM2.5 Sensor ID: 673

---

## Important Columns

| Column Name | Description |
|---|---|
| value | PM2.5 measurement value |
| parameter.name | Pollutant type |
| parameter.units | Measurement units |
| period.datetimeFrom.local | Measurement timestamp |

---

## Main Use Cases
- Daily PM2.5 analysis
- Environmental trend monitoring
- Correlation with taxi traffic

---

# 3. ECB Exchange Rate Dataset

## Description
The ECB dataset contains historical USD/EUR exchange rates published by the European Central Bank.

The dataset was used to convert taxi revenues from USD into EUR for additional economic analysis.

---

## Source
European Central Bank (ECB)

Official Website:
https://www.ecb.europa.eu

Dataset URL:
https://data-api.ecb.europa.eu/service/data/EXR/D.USD.EUR.SP00.A?format=csvdata

---

## File Format
CSV

---

## Time Period Used
January 2023

---

## Important Columns

| Column Name | Description |
|---|---|
| TIME_PERIOD | Exchange rate date |
| OBS_VALUE | USD/EUR exchange rate |

---

## Main Use Cases
- Currency conversion
- Revenue analysis in EUR
- Economic analytics integration

---

# Data Engineering Workflow

The datasets were processed using a Medallion Architecture:

## Bronze Layer
Raw ingested datasets stored in original format.

## Silver Layer
Cleaned and standardized datasets prepared for analysis.

## Gold Layer
Aggregated and business-ready analytical datasets used for reporting and visualization.

---

# Final Analytical Dataset

The final analytics table combines:
- Taxi mobility metrics
- PM2.5 air quality metrics
- USD/EUR exchange rates

This unified dataset enables cross-domain analytics and correlation analysis inside Microsoft Fabric.

---

# Notes

- NYC Taxi data was processed using PySpark and Delta tables.
- OpenAQ API data required API authentication and JSON normalization.
- ECB exchange rate data was filtered to January 2023.
- Missing FX values on non-business days were handled using forward-fill imputation.