# Global Economic Performance, Population and Urbanization Analysis

**Data Analysis Capstone Project | FadaQa Tech Scholarship Program (FSP 2.0) | Group 4**

## Project Overview

This project focuses on analyzing a global dataset covering **195 countries and 35 columns** to better understand economic performance, population distribution, and urbanization patterns across countries. The main purpose of the project is to explore how countries differ in their economic and demographic characteristics, identify relationships between different indicators, compare countries, and extract meaningful insights that support a better understanding of global economic and population patterns.

The analysis is divided into two main themes:

- **Economic Performance:** Exploring Gross Domestic Product (GDP), unemployment rates, labor force participation rates, Consumer Price Index (CPI), CPI changes, tax revenue, and total tax rates to understand differences in economic performance across countries.

- **Population and Urbanization:** Exploring total population, population density, land area, urban population, and rural population to understand how populations are distributed and how urbanization levels differ across countries.

The project covers the complete data analysis process, starting with inspecting, cleaning, and preparing the raw dataset using **Microsoft Excel**, followed by writing **SQL queries using SQLite** to answer analytical questions, perform calculations, compare countries, and identify patterns and relationships. The extracted insights were then visualized using **Tableau** through two interactive dashboards combined into a story.

This project was completed collaboratively as part of the Data Analysis Track of the FadaQa Tech Scholarship Program (FSP 2.0). The final analysis, dashboards, findings, and recommendations were presented on Demo Day in front of a panel of judges working at leading companies.

## Dataset

**Source:** [Global Country Information Dataset 2023 - Kaggle](https://www.kaggle.com/datasets/nelgiriyewithana/countries-of-the-world-2023)

The original dataset contains **195 countries and 35 columns**, covering economic, demographic, geographical, environmental, healthcare, education, and employment indicators.

### Dataset Columns

| # | Column | Description |
| :---: | --- | --- |
| 1 | Country | Name of the country. |
| 2 | Density (P/Km2) | Population density measured in persons per square kilometer. |
| 3 | Abbreviation | Abbreviation or code representing the country. |
| 4 | Agricultural Land (%) | Percentage of land area used for agricultural purposes. |
| 5 | Land Area (Km2) | Total land area of the country in square kilometers. |
| 6 | Armed Forces Size | Size of the country's armed forces. |
| 7 | Birth Rate | Number of births per 1,000 people per year. |
| 8 | Calling Code | International calling code for the country. |
| 9 | Capital / Major City | Name of the capital or major city. |
| 10 | CO2 Emissions | Carbon dioxide emissions measured in tons. |
| 11 | CPI | Consumer Price Index, a measure of inflation and purchasing power. |
| 12 | CPI Change (%) | Percentage change in the Consumer Price Index compared to the previous year. |
| 13 | Currency Code | Currency code used in the country. |
| 14 | Fertility Rate | Average number of children born to a woman during her lifetime. |
| 15 | Forested Area (%) | Percentage of land area covered by forests. |
| 16 | Gasoline Price | Price of gasoline per liter in local currency. |
| 17 | GDP | Gross Domestic Product, representing the total value of goods and services produced in the country. |
| 18 | Gross Primary Education Enrollment (%) | Gross enrollment ratio for primary education. |
| 19 | Gross Tertiary Education Enrollment (%) | Gross enrollment ratio for tertiary education. |
| 20 | Infant Mortality | Number of deaths per 1,000 live births before reaching one year of age. |
| 21 | Largest City | Name of the country's largest city. |
| 22 | Life Expectancy | Average number of years a newborn is expected to live. |
| 23 | Maternal Mortality Ratio | Number of maternal deaths per 100,000 live births. |
| 24 | Minimum Wage | Minimum wage level in local currency. |
| 25 | Official Language | Official language(s) spoken in the country. |
| 26 | Out of Pocket Health Expenditure (%) | Percentage of total health expenditure paid directly by individuals. |
| 27 | Physicians per Thousand | Number of physicians per 1,000 people. |
| 28 | Population | Total population of the country. |
| 29 | Population Labor Force Participation (%) | Percentage of the population that is part of the labor force. |
| 30 | Tax Revenue (%) | Tax revenue as a percentage of GDP. |
| 31 | Total Tax Rate | Overall tax burden as a percentage of commercial profits. |
| 32 | Unemployment Rate (%) | Percentage of the labor force that is unemployed. |
| 33 | Urban Population | Number of people living in urban areas. |
| 34 | Latitude | Latitude coordinate of the country's location. |
| 35 | Longitude | Longitude coordinate of the country's location. |

## Tools and Technologies

- **Microsoft Excel:** Data inspection, cleaning, preparation, and calculated columns.

- **SQL (SQLite):** Data querying, analysis, aggregation, and country comparisons.

- **Tableau:** Data visualization, interactive dashboards, and storytelling.

## Project Files

The repository contains the following files:

- **Global Country Information Dataset 2023 (.csv):** The original Global Country Information Dataset 2023 containing 195 country records and 35 columns.

- **Global Country Information Dataset 2023 Cleaned (.xlsx):** The prepared dataset containing the selected and calculated columns used for SQL analysis and Tableau visualization.

- **SQL Queries (.sql):** The SQL queries written using SQLite to answer analytical questions, perform calculations, compare countries, and extract meaningful insights.

- **Tableau Workbook(.twbx):** The packaged Tableau workbook containing the worksheets, two interactive dashboards, and the final Tableau story.

- **Global Economic Performance Dashboard (.png):** A screenshot of the dashboard presenting key economic indicators and country comparisons.

- **Population and Urbanization Dashboard (.png):** A screenshot of the dashboard presenting population distribution, population density, and urbanization patterns.

- **Capstone Project Presentation (.pptx):** The final presentation delivered on Demo Day, covering the project objectives, methodology, analytical findings, dashboards, recommendations, and limitations.

- **README.md:** Project documentation providing an overview of the dataset, methodology, tools, findings, and team contributions.

## Project Workflow

Raw Dataset → Data Cleaning → SQL Analysis → Data Visualization → Insights and Recommendations

### 1. Data Cleaning - Microsoft Excel

Microsoft Excel was used to inspect, clean, and prepare the original dataset before proceeding with the analysis.

The data preparation process included:

- Inspecting the original dataset and understanding its structure.
- Reviewing columns and their data types.
- Identifying missing values.
- Removing irrelevant columns.
- Correcting text and formatting issues.
- Standardizing numerical values and percentages.
- Calculating new columns required for the analysis.

Although the original dataset covers several development dimensions, this project focuses on two main themes:

| Theme | Selected Columns | Calculated Columns |
| --- | --- | --- |
| Global Economic Performance | GDP, CPI, CPI_Change (%), Labor_force_participation (%), Tax_revenue (%), Total_tax_rate, Unemployment_rate | GDP_Trillions, Economic_Standout_Score |
| Population and Urbanization | Population, Density, Land_Area(Km2), Birth_Rate, Fertility_Rate, Life_expectancy, Urban_population | Rural_Population, Urban_Population_Pct, Above_Avg_Population_Flag, Large_Area_Low_Density_Flag |

The Country column was retained as a common identifier for both analysis themes.

After data cleaning, the final working dataset contained **195 country records and 21 columns**, consisting of 15 retained columns from the original dataset and 6 newly calculated columns.

---

### 2. Data Analysis - SQL (SQLite)

SQL queries were written using SQLite to answer analytical questions, perform calculations, compare countries, identify patterns, and extract meaningful insights. The analysis covered aggregations, filtering, sorting, ranking, conditional calculations, and statistical relationships.

#### Economic Performance Analysis

The economic analysis addressed questions are:

1. Which countries have the highest and lowest GDP among valid records?
2. Which countries have the highest unemployment rates?
3. What relationship, if any, is observed between GDP and unemployment?
4. How do labour force participation and tax indicators differ across selected countries?
5. Which countries stand out across more than one economic indicator?
6. Which countries have a GDP above $1 trillion?
7. Which countries have the highest labour force participation rates?
8. Which countries have negative CPI changes?
9. What is the average total tax rate across countries?

#### Population and Urbanization Analysis

The population and urbanization analysis addressed questions are:

10. Which countries have the largest populations and highest population densities?
11. Do the most populous countries also have the highest population density?
12. Which countries have the highest urban population percentages?
13. How do population, density, and urbanisation vary across the dataset?
14. What is the total population of all countries in the dataset?
15. Which countries have populations above the average?
16. What relationship exists between urbanisation and birth rates?
17. Which countries have the largest rural populations?
18. Which countries have large land areas but relatively low population densities?

---

### 3. Data Visualization - Tableau

Tableau was used to transform the analytical findings into interactive visualizations that make the data easier to understand, explore, and compare.

Two interactive dashboards were developed:

1. Global Economic Performance Dashboard
2. Population and Urbanization Dashboard

Both dashboards were combined into a Tableau story and published on **Tableau Public**.

## Tableau Dashboards

### Global Economic Performance Dashboard

![Global Economic Performance Dashboard](./global%20economic%20performance%20dashboard.png)

### Population and Urbanization Dashboard

![Population and Urbanization Dashboard](./population%20and%20urbanization%20dashboard.png)

### Tableau Public

Explore the complete interactive dashboards and story on Tableau Public:

[Global Economic Performance, Population and Urbanization Analysis](https://public.tableau.com/app/profile/sarah.tarek4856/viz/GlobalEconomicPerformancePopulationandUrbanization/Story)

## Key Findings and Insights

### Economic Performance

- The United States recorded the highest GDP at approximately **$21.43 trillion**, while Tuvalu recorded the lowest GDP at approximately **$47.27 million**.

- **16 countries** had a GDP exceeding $1 trillion.

- The United States and China recorded significantly higher GDP values than the remaining countries among the five largest economies.

- South Africa recorded the highest unemployment rate at **28.18%**, followed by Lesotho at **23.41%**.

- The correlation coefficient between GDP and unemployment was **0.0312**, indicating almost no relationship between the two indicators.

- Having a larger economy does not necessarily mean having lower unemployment.s

- Among the five largest economies, labor force participation rates ranged from **60.8% to 68%**.

- China recorded the highest total tax rate among the five largest economies at **59.2%**.

- The United Kingdom recorded the highest tax revenue as a percentage of GDP among the five largest economies at **25.5%**.

- Countries with large economies do not necessarily share similar labor and tax characteristics.

### Population and Urbanization

- The total population across the dataset was approximately **7.64 billion**, based on 194 valid population records.

- The average country population was approximately **39.38 million**.

- Only **35 countries** had populations above the average.

- China and India recorded the largest populations in the dataset.

- The average country-level population density was approximately **356.76 people per square kilometer**.

- Urbanization levels ranged from **11.43% to 100%**.

- The average urbanization percentage was approximately **58.77%** across countries with available values.

- Singapore, Monaco, and Kuwait recorded **100% urban population** in the dataset.

- India and China recorded the largest rural populations.

- A country can have a high urbanization percentage while still having a large rural population due to its total population size.

## Recommendations

Based on the analytical findings, the following recommendations were identified:

- Consider multiple economic indicators rather than relying solely on GDP when evaluating a country's economic performance.

- Analyze population density alongside total population and land area to better understand population distribution.

- Investigate unemployment using additional factors such as education, economic sectors, and demographic characteristics.

## Limitations

- Missing values reduced the number of countries available for certain comparisons.

- The analysis is based on a single cross-country dataset.

- GDP measures economic size but does not fully reflect income distribution, quality of life, or overall development.

- The dataset may not reflect the latest economic and demographic changes.

## Demo Day

The project was presented on Demo Day as part of the FadaQa Tech Scholarship Program (FSP 2.0). During the presentation, we explained the project objectives, dataset, data preparation process, SQL analysis, Tableau dashboards, key findings, limitations, and recommendations. We had the opportunity to present our work in front of a panel of judges working at leading companies. We received positive feedback and benefited from their valuable comments and suggestions.

## Team Members and Contributions

| Team Member | Contribution |
| --- | --- |
| Odunwole Ogunmuyiwa | Data Cleaning using Microsoft Excel |
| Muhammed Abdullahi | SQL Analysis |
| Nuwahereza Peter | SQL Analysis |
| Sarah Tarek | SQL Analysis and Tableau Dashboards |
| Brendalyn Musoki | Tableau Dashboards |
| Rachael Sylivia | Tableau Dashboards |
| Gideon Silas | Presentation Slides |
| Basirat Oloba | Presentation Slides |
| Uka Peace | Project Documentation and GitHub |

## Conclusion

This capstone project demonstrates the complete data analysis process, from inspecting and preparing raw data to performing SQL analysis, extracting meaningful insights, and communicating findings through interactive Tableau dashboards. The project highlights the importance of analyzing multiple indicators together rather than relying on a single measure when evaluating economic performance, population distribution, and urbanization patterns.
