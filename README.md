This project provides an in-depth analysis of housing affordability in London, focusing on the ratio of median house prices to median earnings (and lower quartile ratios) across 32 London boroughs from 2002 to 2025 (including projections). The analysis aims to identify trends, compare affordability across different boroughs, and understand the dynamics of housing accessibility in the UK's capital.

## Table of Contents

- [Project Description](#project-description)
- [Dataset](#dataset)
- [Key Research Questions](#key-research-questions)
- [Key Findings](#key-findings)
- [Limitations](#limitations)
- [How to Run the Analysis](#how-to-run-the-analysis)
- [Dependencies](#dependencies)

## Project Description

Housing affordability is a critical socio-economic issue in London. This analysis delves into historical and projected data to reveal how the cost of housing has evolved relative to average incomes. By examining both median and lower quartile ratios, the project sheds light on the challenges faced by typical households and those at the lower end of the income spectrum in securing housing within London.

The notebook covers:
1.  **Data Loading and Cleaning**: Processing raw Excel data, handling missing values, and preparing the dataset for analysis.
2.  **Overall London Trends**: Visualizing the general trajectory of affordability across all boroughs.
3.  **Borough-level Comparisons**: Identifying the most and least affordable boroughs and understanding the geographical disparities.
4.  **Affordability Dynamics**: Analyzing the variability (Interquartile Range) of affordability within boroughs.
5.  **Long-term Deterioration**: Concluding whether affordability has improved or worsened over the study period.
6.  **Discussion of Limitations**: Acknowledging the constraints and nuances of using price-to-earnings ratios as affordability metrics.

## Dataset

The primary dataset used for this analysis is `ratio-house-price-earnings-residence-based.xlsx`. This Excel file contains several sheets, but the analysis specifically utilizes:
-   `Median Earnings to Prices ratio`: Contains data on the ratio of median house prices to median annual earnings.
-   `Lower Quartile ratio`: Contains data on the ratio of lower quartile house prices to lower quartile annual earnings.

Both sheets provide data for various geographical areas, but the analysis is filtered to focus exclusively on the 32 designated London boroughs.

## Key Research Questions

This analysis addresses the following questions:

1.  **How have London house prices changed relative to earnings?**
2.  **Which boroughs have the highest and lowest affordability pressures?**
3.  **Has affordability improved or deteriorated over the period studied?**
4.  **What is the distribution of affordability across all boroughs, and how does variability differ between the most and least affordable areas?**

## Key Findings

1.  **Overall Deterioration**: London's housing affordability has significantly worsened. The average median house price-to-earnings ratio across all boroughs more than doubled from approximately 7.2 in 2002 to a peak of around 14.5 in 2017-2018. Although there's a slight projected moderation, current affordability remains substantially worse than at the turn of the millennium.

2.  **Stark Borough Disparities**: Central and West London boroughs like Kensington and Chelsea (average ratio > 20), Westminster, and Camden consistently rank as the least affordable. Conversely, outer East and South East boroughs such as Bexley, Barking and Dagenham, and Havering remain the relatively most affordable.

3.  **Increased Volatility in Less Affordable Areas**: The least affordable boroughs (e.g., Kensington and Chelsea, Westminster) exhibit higher Interquartile Ranges (IQRs) in their affordability ratios, indicating greater year-on-year fluctuations and market unpredictability.

4.  **Widespread Challenge**: Even historically affordable boroughs have seen a considerable increase in their ratios, confirming that housing unaffordability is a systemic issue across London, not confined to exclusive areas.

## Limitations

It is important to acknowledge that the analysis, while insightful, has limitations:

*   **Exclusion of Rental Data**: The primary dataset focuses on house prices, omitting critical rent-to-earnings ratios, which are vital for many London residents.
*   **Median vs. Actual Income/Prices**: The use of *median* earnings and *median* house prices provides a general overview but can mask significant disparities. Individual affordability varies greatly based on income brackets, household composition (e.g., single earner vs. dual earner), and specific housing types (e.g., flats vs. houses).
*   **Household vs. Individual Earnings**: The data typically uses individual earnings, but housing decisions are often made at a household level. A household with two median earners would find housing significantly more affordable than a single median earner, which isn't fully captured by simple ratios.
*   **Cost of Living (Beyond Housing)**: Affordability is not just about housing but also encompasses other essential expenditures like transport, utilities, food, and childcare. A high house price-to-earnings ratio might be partially offset or exacerbated by other local living costs, which are not considered in this analysis.
*   **Quality and Size of Housing**: The ratios don't account for the quality, size, or condition of the housing units. A 'more affordable' borough might offer smaller or lower-quality housing for the given price/rent, which could still lead to poor living conditions.
*   **Mortgage Rates and Lending Criteria**: For homeowners, actual affordability is heavily influenced by interest rates, mortgage terms, deposit requirements, and lending criteria, none of which are reflected in the simple price-to-earnings ratio. Changes in these factors can dramatically alter the real cost of homeownership.
*   **Wealth and Savings**: First-time buyers often rely on family wealth or significant savings for deposits. Earnings alone do not capture the ability to accumulate a down payment, which is a major barrier to homeownership in high-cost areas like London.
*   **Inflation and Real vs. Nominal Values**: While ratios account for relative changes, the impact of general inflation on purchasing power is not explicitly detailed, which can affect the perceived affordability over time.

## How to Run the Analysis

To replicate this analysis:

1.  **Clone the Repository**: Clone this GitHub repository to your local machine or open it in a Colab environment.
2.  **Upload Data**: Ensure the `ratio-house-price-earnings-residence-based.xlsx` file is in the same directory as the notebook or update the `file_path` variable in the notebook to its correct location.
3.  **Run the Notebook**: Open and execute the Jupyter Notebook (`london_housing_affordability_analysis.ipynb`) cell by cell.

## Dependencies

The analysis requires the following Python libraries:

-   `pandas` (for data manipulation)
-   `numpy` (for numerical operations)
-   `matplotlib` (for plotting)
-   `seaborn` (for enhanced visualizations)

You can install these using pip if you don't already have them:

```bash
pip install pandas numpy matplotlib seaborn
