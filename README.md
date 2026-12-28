# Startup Profit Analysis – Multiple Linear Regression

## Project Overview

This project focuses on analysing startup spending and understanding how different business expenses are related to profitability.

The analysis explores the relationship between Research and Development (R&D) Spend, Administration, Marketing Spend and Profit using statistical techniques and data visualisation.

The project uses SQL for data access, Microsoft Excel for statistical analysis and multiple linear regression, and Tableau Public to present business insights through an interactive dashboard.

## Project Objectives

- Analyse the relationship between startup spending and profit.
- Understand the influence of R&D, Administration and Marketing expenses on profitability.
- Perform descriptive statistical analysis.
- Build a multiple linear regression model to estimate profit.
- Compare profit across different states.
- Present key findings through a Tableau dashboard.

## Tools and Technologies

| Tool | Purpose |
|---|---|
| SQL Database | Data retrieval |
| Microsoft Excel | Data analysis and regression |
| Tableau Public | Dashboard and visualisation |

## Dataset Description

The dataset contains 50 startup records with the following attributes:

- **R&D Spend:** Investment in research and development.
- **Administration:** Administrative expenditure.
- **Marketing Spend:** Marketing-related expenditure.
- **State:** Location of the startup.
- **Profit:** Profit earned by the startup.

## Project Workflow

1. Retrieved the startup data using SQL.
2. Reviewed and prepared the dataset for analysis.
3. Performed descriptive statistical analysis in Excel.
4. Applied multiple linear regression to study the relationship between spending and profit.
5. Created visualisations and KPI cards in Tableau Public.
6. Interpreted the results and developed business recommendations.

## Regression Analysis Results

The multiple linear regression model produced the following results:

| Metric | Result |
|---|---:|
| Multiple R | 0.9751 |
| R Square | 95.07% |
| Adjusted R Square | 94.75% |
| Observations | 50 |
| Significance F | 4.53 × 10⁻³⁰ |

### Key Findings

- The model explains approximately 95.07% of the variation in profit within the dataset.
- R&D Spend has a positive and statistically significant relationship with profit.
- Administration has a negative coefficient, but its relationship with profit is not statistically significant.
- Marketing Spend has a positive coefficient, but its relationship is also not statistically significant at the 5% level.
- New York recorded the highest total profit among the three states.

## Tableau Dashboard

The dashboard presents:

- Total Profit
- Average Profit
- Total R&D Spend
- Total Marketing Spend
- Profit by State
- R&D Spend vs Profit
- Marketing Spend vs Profit
- Administration vs Profit

## Conclusion

This project helped me understand how statistical analysis and data visualisation can be used to explore business performance.

The regression results highlight R&D spending as the only statistically significant predictor among the three spending variables in this dataset. The Tableau dashboard makes the main business figures and trends easier to understand.

The findings represent relationships observed in the available 50 records and should not be interpreted as proof of cause and effect.

## Project Files

- `A_Regression_Analysis.xlsx` – Excel analysis and regression workbook.
- `B_Startup_Business_Insights_PPT.pptx` – Project presentation.
- `C_Regression_Analysis_output.png` – Regression analysis output.
- `D_Startup_Business_Insights_Report.docx` – Detailed project report.
- `Project1_dataset_DATAMITES.csv` – Dataset copy.
- `Tableau_Dashboard_screenshot.png` – Dashboard screenshot.

## Author

**BHARATHI PRIYA R**

Aspiring Data Analyst

**Skills:** SQL | Microsoft Excel | Statistical Analysis | Multiple Linear Regression | Tableau Public
