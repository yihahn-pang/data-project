# Weather Analytics ELT Pipeline

Engineered a serverless ELT pipeline on AWS to extract, load, and analyze Singapore weather data.

**Tech:** Python · AWS Lambda · Amazon S3 · Amazon Redshift · Amazon CloudWatch · SQL

## Overview

An end-to-end ELT pipeline that collects daily weather data from the NOAA Climate Data Online API, lands it in S3, loads it into Redshift and models it with SQL. The analysis investigates whether precipitation intensity in Singapore is associated with temperature patterns.

## Key Features

- **Scheduled extraction:** an AWS Lambda function pulls NOAA data daily at 9:00 AM via CloudWatch Events.
- **Raw data lake:** raw CSV files stored in S3 (`pyh-data-project-bucket/raw_weather/`).
- **Automated loading:** a Redshift `COPY` command runs daily at 10:00 AM.
- **SQL modeling:** views join measurements with station and datatype metadata, filter to Singapore Changi Airport, and pivot measures into an analysis-ready dataset.
- **Metrics:** daily precipitation (mm) and average temperature (°C), plus min/max temperature and wind speed.

## Architecture

```
NOAA API → AWS Lambda → Amazon S3 → Amazon Redshift → SQL views → Analysis
```

1. **Extract:** Lambda fetches daily weather data from the NOAA API.
2. **Load:** raw data lands in S3, then loads into Redshift with `COPY`.
3. **Transform:** SQL views model the data for analysis.
4. **Analyze:** SQL-based correlation analysis of precipitation and temperature.

![Precipitation vs temperature](pyh-data-project-image.png)

## Repository Structure

```
├─ Lambda/      # Lambda function that extracts NOAA API data
├─ Redshift/    # COPY command and SQL transformation views
├─ S3/          # Extracted sample data
└─ requirements.txt
```

## Getting Started

1. Deploy the Lambda function in `Lambda/` with a NOAA CDO API token, and schedule it with CloudWatch Events.
2. Create the S3 bucket for raw files and a Redshift cluster with access to it.
3. Run `Redshift/copy.sql` to load the data, then create the views in `weather_base_vw.sql` and `weather_main_vw.sql`.
