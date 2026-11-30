# Global Development Indicators Database (GDID)

## 1. Project Overview

The **Global Development Indicators Database (GDID)** is a relational database project based on the World Bank's **World Development Indicators (WDI)** dataset.

The project contains **34 development indicators for 97 countries over the period 2016–2021**, providing a total of 582 country-year observations.

GDID allows users to compare countries, geographical regions, and income groups over time through database queries and data analysis.

For example, the database can be used to investigate differences in internet usage, life expectancy, GDP growth, unemployment, and greenhouse gas emissions across geographical regions and income groups.

### Project Objectives

- Build a normalized relational database using real-world development data.
- Organize economic, technological, environmental, demographic, and labor-related indicators.
- Enable comparisons between countries and geographical regions.
- Support analytical queries using SQL aggregate functions.
- Provide a foundation for data visualization and interactive analysis.

### Data Sources

- **World Bank DataBank:** https://databank.worldbank.org/source/world-development-indicators
- **World Bank Indicators API:** https://api.worldbank.org

The data was retrieved through the World Bank Indicators API on **28 November 2026**.

---

## 2. Dataset Overview

The original WDI dataset was filtered to include 97 countries with complete data for all 34 selected indicators between 2016 and 2021.

Regional aggregates, such as World and OECD members, were excluded.

| Dataset Property | Value |
|---|---:|
| Data Source | World Bank – WDI |
| Countries | 97 |
| Time Period | 2016–2021 |
| Number of Years | 6 |
| Development Indicators | 34 |
| Total Observations | 582 |
| Total Columns | 40 |
| String Columns | 5 |
| Numeric Columns | 35 |
| Missing Values | 0 |
| File Format | CSV |

### Dataset Composition

The dataset contains **5 categorical columns**:

- Country Name
- Country Code
- Region
- Income Group
- Lending Type

It also contains **35 numeric columns**, consisting of the year and 34 development indicators.

The dataset has no missing values because countries were selected based on complete data availability for all selected indicators.

---

## 3. Repository Structure

The project uses a single cleaned CSV file as its primary data source.

```text
Global-Development-Indicators-Database/
│
├── WDI_2016_2021_clean.csv
│   └── Cleaned World Bank development indicators dataset
│
├── ER_Diagram.mwb
│   └── MySQL Workbench relational database model
│
└── README.md
    └── Project documentation
```

**ER Diagram:** https://tinyurl.com/4k9mh2vf

---

## 4. Analytical Questions

The database is designed to answer ten analytical questions using SQL aggregate functions and grouping operations.

| # | Analytical Question | Aggregate Function | Grouped By |
|---:|---|---|---|
| 1 | What is the average life expectancy at birth for each region? | AVG | Region |
| 2 | What is the maximum GDP per capita in each income group? | MAX | Income Group |
| 3 | What is the total population of each region in 2021? | SUM | Region |
| 4 | What is the average share of individuals using the Internet for each income group by year? | AVG | Income Group, Year |
| 5 | How many countries belong to each lending type? | COUNT | Lending Type |
| 6 | What is the average PM2.5 exposure for each income group? | AVG | Income Group |
| 7 | What is the total greenhouse gas emission (Mt CO2e) for each region in 2021? | SUM | Region |
| 8 | What are the minimum and maximum unemployment rates for each region? | MIN, MAX | Region |
| 9 | What is the average GDP growth for each region per year? | AVG | Region, Year |
| 10 | What is the average share of renewable energy consumption for each income group? | AVG | Income Group |

These analytical questions demonstrate how relational databases can be used to investigate development patterns and differences across geographical and economic classifications.

---

## 5. Database Platform and Technologies

The project uses the following technologies:

| Technology | Purpose |
|---|---|
| World Bank WDI | Data source |
| World Bank Indicators API | Data retrieval |
| CSV | Dataset storage |
| MySQL 8.0 | Relational database management |
| MySQL Workbench | Database modeling and administration |
| Python | Planned application development |
| Streamlit | Planned web interface |
| mysql-connector-python | Planned Python–MySQL connection |

### Database Implementation

The relational database is designed using MySQL Workbench and MySQL 8.0.

The database design includes:

- Primary and foreign key constraints
- Composite primary keys
- Lookup tables for categorical classifications
- Thematic separation of development indicators
- Appropriate numeric data types for indicator measurements

The data loading process uses a staging table to transfer the cleaned CSV dataset into the normalized relational structure.
