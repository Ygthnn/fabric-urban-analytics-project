# Microsoft Fabric Urban Analytics Project

## Project Overview

This project was developed using Microsoft Fabric to demonstrate a complete modern data engineering and analytics workflow based on heterogeneous urban datasets.

The main goal of the project is to analyze the relationship between:

- Urban mobility (NYC Taxi trips)
- Environmental conditions (PM2.5 air quality)
- Economic indicators (USD/EUR exchange rates)

The project implements a Medallion Architecture (Bronze → Silver → Gold) using Microsoft Fabric Lakehouse, PySpark notebooks, Delta tables, and analytical transformations.

---

# Technologies Used

- Microsoft Fabric
- Lakehouse Architecture
- PySpark
- Delta Tables
- Data Engineering Pipelines
- OpenAQ API
- ECB Exchange Rate Dataset
- NYC Taxi Parquet Dataset

---

# Project Architecture

## Bronze Layer
Raw data ingestion layer.

Datasets ingested:
- NYC Taxi Parquet files
- OpenAQ PM2.5 API data
- ECB USD/EUR CSV data

Main purpose:
- Store raw unprocessed data
- Preserve original source structure

---

## Silver Layer
Data cleaning and transformation layer.

Operations performed:
- Column selection
- Null handling
- Date standardization
- Time extraction
- Schema normalization

Main purpose:
- Create analytics-ready cleaned datasets

---

## Gold Layer
Business analytics and reporting layer.

Created analytical tables:
- Gold_Taxi_Daily
- Gold_AirQuality_Daily
- Gold_FX_Daily
- Gold_Taxi_AirQuality_Correlation
- FINAL_Analytics_Table

Main purpose:
- Daily aggregations
- Correlation analysis
- Dashboard-ready datasets

---

# Datasets Used

## 1. NYC Taxi Dataset
Contains:
- Pickup/dropoff times
- Trip distances
- Passenger counts
- Fare amounts
- Revenue information

Used for:
- Mobility analysis
- Revenue analysis
- Traffic trend analysis

Source:
NYC Taxi & Limousine Commission (TLC)

---

## 2. OpenAQ Air Quality Dataset
Contains:
- PM2.5 measurements
- Daily pollution information

Used for:
- Air quality analysis
- Correlation with taxi activity

Source:
OpenAQ API v3

---

## 3. ECB Foreign Exchange Dataset
Contains:
- USD/EUR exchange rates

Used for:
- Revenue conversion
- Economic analysis

Source:
European Central Bank (ECB)

---

# ETL Process

The project follows a complete ETL workflow:

1. Extract
   - Load raw parquet, API, and CSV datasets

2. Transform
   - Clean datasets using PySpark
   - Aggregate daily metrics
   - Join heterogeneous datasets

3. Load
   - Store processed Delta tables in Gold layer

---

# Analytical Insights

The project explores:
- Daily taxi traffic trends
- PM2.5 pollution fluctuations
- Relationship between mobility and pollution
- Revenue conversion from USD to EUR
- Correlation between urban activity and environmental quality

---

# Key Features Implemented

- Bronze/Silver/Gold Medallion Architecture
- API ingestion workflow
- Parquet ingestion workflow
- CSV ingestion workflow
- Delta table storage
- Daily aggregations
- Correlation analysis
- Currency conversion
- Interactive visualizations

---

# Final Outcome

This project demonstrates how Microsoft Fabric can be used to build a scalable urban analytics platform capable of integrating mobility, environmental, and economic datasets into a unified analytical workflow.

The solution provides a strong foundation for future extensions such as:
- Weather analytics
- Traffic prediction
- Real-time streaming data
- Advanced machine learning models
- Additional smart city datasets