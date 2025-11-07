# GDP Data Analysis Project

## Overview

This project performs an extensive analysis of global GDP data using Python. It includes data cleaning, exploratory data analysis, GDP growth calculation, visualization using Seaborn and Plotly, and automated bulk chart generation in HTML format.

## Features

* Loading and inspecting GDP dataset
* Handling missing values
* Computing GDP growth rate for each country
* Generating statistical summaries
* Plotting GDP trends for:

  * Arab World
  * India
  * United States
  * China
  * Japan
  * World
* Comparing GDP/GDP growth between selected countries
* Bulk generation of GDP and GDP-growth charts for all countries
* Saving plots as interactive HTML files
* Creating directories for organized output

## Requirements

```
pandas
seaborn
matplotlib
plotly
os
```

Install required libraries:

```
pip install pandas seaborn matplotlib plotly
```

## Files Generated

* `GDP.html` – Global GDP trend
* `GD_INDIA.html` – India GDP trend
* `gdp/` – Individual GDP charts for every country
* `gdpwithrespectto80/` – GDP charts scaled to 80 trillion
* `gdp_growth/` – Individual GDP growth charts
* `gdpgrowth without outliers.html` – Growth comparison for complete datasets

## Key Operations

### 1. Load Dataset

```
df = pd.read_csv("gdp.csv")
```

### 2. Calculate GDP Growth Rate

Growth computed as:

```
((current_year - previous_year) / previous_year) * 100
```

### 3. Plot Using Seaborn

```
sns.lineplot(data=a, x="Year", y="Value")
```

### 4. Plot Using Plotly

```
fig = px.line(df1, x="Year", y="Value", title="GDP")
pyo.plot(fig, filename="GDP.html")
```

### 5. Bulk Graph Generation

Loops used to create hundreds of HTML line charts:

```
for country in df["Country Name"].unique():
    fig = px.line(a, x="Year", y="Value")
    pyo.plot(fig, filename=f"gdp/{country}.html", auto_open=False)
```

## Directory Structure

```
project/
│-- gdp.csv
│-- GDP.html
│-- GD_INDIA.html
│-- count.html
│-- gdp/
│-- gdpwithrespectto80/
│-- gdp_growth/
│-- script.py
│-- README.md
```

## Conclusion

This project provides a reproducible workflow for large-scale GDP analysis using Python, making it easy to compare nations, study GDP evolution, and generate automated visual insights.
