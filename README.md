# Services Readings — Business Intelligence Project

## About the Project

This project explores how operational readings can be transformed into useful information through Business Intelligence.

The dataset is synthetic and was created specifically for this portfolio project. It contains approximately three months of readings, from May 1 to July 29, 2026, for three services:

- Water
- Electricity
- Gas

The data includes different meters and locations, with each meter having its own descriptive name.

The goal of the project is to understand what the numbers are telling us, find patterns over time, and identify situations that may require further attention.

---

## Data Preparation

The original data was organized into separate Excel sheets.

I used Power Query to transform the data into a structure that could be analyzed more easily.

The main transformations were:

- Kept the date and meter information as reference columns.
- Used **Unpivot** to transform the reading columns into rows.
- Standardized the data types.
- Converted readings to `Decimal Number`.
- Converted the reading timestamp into a date.
- Removed empty or invalid reading records.
- Combined the service data using **Append Queries**.

The resulting table is `FACT_READINGS`.

The intermediate staging queries are not loaded into the final model since they are only needed during the transformation process.

---

## Data Model

The project uses a **Star Schema**.

### Fact Table

`FACT_READINGS`

Contains the individual readings:

- `ReadingDate`
- `MeterLocation`
- `Reading`
- `ServiceType`
- `ServiceArea`

### Dimension Tables

`DIM_LOCATIONS`

Contains the unique meters and their corresponding locations.

`Dim_Date`

A date table created with DAX and used for time-based analysis.

`DIM_SERVICES`

This dimension is being developed to provide information about how each service should be interpreted.

---

## Understanding the Readings

One of the main considerations in this project is that the `Reading` column does not represent the same thing for every service.

### Water and Electricity

These services use cumulative meter readings.

For example:

`100 → 105 → 112`

The difference between consecutive readings can be used to calculate the consumption between those readings.

### Gas

Gas readings represent the percentage of content in the tank at the time of the reading.

For example:

`80% → 72% → 65%`

The tank capacity in liters is not available, so the readings cannot be converted into absolute liters consumed.

For this reason, the Gas analysis will focus on changes in tank level, possible refilling events, time between events, and recurring patterns.

---

## Initial Analytical Direction

The project is being developed around questions that can help understand what is happening in the data.

For Gas, some of the questions I will investigate are:

- How many meters are being monitored?
- Which meters tend to have lower tank levels?
- Which meters experience the largest decreases?
- Which meters experience significant increases?
- Can large increases be used to identify possible refilling events?
- How much time passes between possible refills?
- Which meters show recurring patterns over several weeks?

The goal is to explore these questions first and use the results to guide the dashboard.

---

## Planned Dashboard

The final Power BI report will be organized into two main pages.

### Consumption Overview

A high-level view of the services and their behavior over time.

### Analysis & Anomalies

A deeper view focused on changes, patterns, and situations that may require further investigation.

The dashboard will be built after defining the questions and metrics that are actually useful for the data.

---

## Tools

- Power BI Desktop
- Power Query
- DAX
- Microsoft Excel
- GitHub
- Visual Studio Code

---

## Project Status

**Current stage: Data Modeling & Analytical Exploration**

### Completed

- [x] Synthetic dataset
- [x] Power Query transformations
- [x] Multi-column Unpivot
- [x] Append Queries
- [x] Fact table
- [x] Location dimension
- [x] Date dimension
- [x] Star Schema
- [x] Initial DAX measures
- [x] Initial analytical questions

### Next Steps

- [ ] Complete the Services dimension
- [ ] Define Gas-specific metrics
- [ ] Analyze Gas behavior
- [ ] Identify possible refilling events
- [ ] Analyze weekly patterns
- [ ] Analyze Water
- [ ] Analyze Electricity
- [ ] Build the Consumption Overview
- [ ] Build the Analysis & Anomalies page
- [ ] Document the findings

---

## Project Goal

The main goal of this project is not only to create a Power BI dashboard, but to practice the process of going from raw data to meaningful questions, analysis, and insights.

# Data

The dataset used for this project is synthetic and was created specifically for portfolio purposes.

The source data was organized into separate sheets for each service and transformed in Power Query before being loaded into the final data model.

The Excel source file is not included in this repository.
