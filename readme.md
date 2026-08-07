# Game Sales Analysis Dashboard

## Overview

This project analyzes video game sales data using **AWS** and **Power BI**. The dataset is stored in Amazon S3, cataloged using AWS Glue, and queried through AWS Athena. The data is then connected to Power BI using ODBC and the native AWS Athena connector to build an interactive sales dashboard.

## Tools Used

- Amazon S3
- AWS Glue Crawler
- AWS Athena
- AWS IAM
- ODBC Driver
- Power BI Desktop

## Data Connection

- Stored dataset in Amazon S3.
- Created an AWS Glue Crawler to catalog the data.
- Queried the data using AWS Athena.
- Connected Power BI using:

  - ODBC Driver with AWS Access Keys
  - Native AWS Athena connector

## Second Method For Data Connection

- **Native AWS Athena Connector**

  - Connected directly to AWS Athena using Power BI's built-in Amazon Athena connector with AWS credentials.

## Dashboard Pages

### 1. Regional Sales (Bookmarks)

Displays sales by region using bookmark buttons.

### 2. Regional Sales (Slicer)

Displays sales by region using a slicer for interactive filtering.

### 3. Genre Sales Matrix

Compares game sales across different genres using a matrix visual.

### 4. Genre Sales Trend

Shows sales trends for each genre using a line chart.
