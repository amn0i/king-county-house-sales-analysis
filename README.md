
# King County House Sales – Data Analysis & Decision Support

## Project Overview
This project explores residential house sales in King County, Washington, USA, using Microsoft Excel.

The main objective is to analyze housing data, identify patterns, investigate relationships between property characteristics and selling prices, and support data-driven decision-making.

## Dataset
- **Source:** Kaggle – House Sales in King County
- **Original Records:** 21,613
- **Records Analyzed:** 6,000
- **Original Features:** 21
- **Tool:** Microsoft Excel

## Project Objectives
- Explore and understand the dataset.
- Perform data cleaning and preprocessing.
- Analyze relationships between housing attributes.
- Apply descriptive statistical methods.
- Investigate correlations and build a linear regression model.
- Present findings through data visualization.

## Methodology

### 1. Data Preprocessing
- Random sampling of 6,000 records.
- Feature selection.
- Missing values and duplicate checks.
- Data validation.
- Creation of a new feature: `price_per_sqft`.

### 2. Descriptive Statistics
Applied statistical measures including:
- Mean, Median, and Mode.
- Variance and Standard Deviation.
- Range and Interquartile Range (IQR).
- Skewness and Kurtosis.

### 3. Correlation and Regression Analysis
Investigated the relationship between living area (`sqft_living`) and house price (`price`).

**Key Results:**
- Pearson Correlation (r): 0.7030
- R-squared (R²): 0.4943
- Regression Equation:

`Price = -48,840.15 + 283.41 × sqft_living`

The analysis identified a strong positive linear relationship between living area and selling price.

## Key Findings
- Living area has a strong positive association with house prices.
- Construction grade is also strongly associated with selling prices.
- Larger houses generally tend to have higher selling prices.
- Living area explains approximately 49.43% of the variation in house prices in the sample.
- Other factors, such as construction grade and location, may influence property prices.

## Tools & Skills
- Microsoft Excel
- Data Analysis
- Data Cleaning and Preprocessing
- Descriptive Statistics
- Statistical Analysis
- Pearson Correlation
- Linear Regression
- Data Visualization
- Decision Support Systems

## Conclusion
This project demonstrates how statistical analysis and data visualization can transform raw data into meaningful insights that support informed decision-making in the real estate sector.

---

**Project Type:** Academic Data Analysis Project  
**Course:** IT475 – Decision Support Systems
