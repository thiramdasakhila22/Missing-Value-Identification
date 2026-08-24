# Missing Value Identification – Data Analysis

## Project Overview

This project focuses on identifying and analyzing missing values in the Titanic passenger dataset using Python and Pandas.

The objective was to identify missing values, measure their extent, understand their distribution, and recommend appropriate handling strategies without removing data without justification.

## Tools Used

- Python
- Pandas
- Matplotlib
- Google Colab
- GitHub

## Dataset

The analysis was performed on the Titanic passenger dataset containing:

- 891 records
- 12 columns

## Approach

The following steps were performed:

1. Loaded the dataset using Pandas.
2. Inspected the dataset structure and data types.
3. Counted missing values for each column.
4. Calculated the percentage of missing values.
5. Created a consolidated missing-value summary.
6. Classified the data-quality impact of missing values.
7. Visualized missing values using a bar chart.
8. Calculated overall missing-data percentage.
9. Analyzed missing Age values by passenger class.
10. Analyzed missing Cabin values by passenger class.
11. Developed recommendations for handling missing values.
12. Documented key findings and data-handling considerations.

## Key Findings

- The dataset contains 891 records and 12 columns.
- A total of 866 cells contain missing values, representing approximately 8.10% of all cells.
- Missing values are concentrated in `Cabin`, `Age`, and `Embarked`.
- `Cabin` has the highest missing-value rate at 77.10%.
- `Age` has 177 missing values, representing 19.87% of the dataset.
- `Embarked` has only 2 missing values, representing 0.22%.
- Missing Age values are more common among third-class passengers.
- Cabin missingness is particularly high among second- and third-class passengers.

## Data Handling Recommendations

### Cabin

Cabin has a very high percentage of missing values. Rows should not be deleted blindly because doing so would result in substantial data loss. Further investigation, an `Unknown` category, or removal of the column may be considered depending on the analytical objective.

### Age

Age has moderate missingness. Median or group-based imputation can be considered after evaluating the distribution and relationship with other variables.

### Embarked

Only two values are missing. Mode imputation can be considered after validating that it is appropriate for the analysis.

## Important Data Quality Note

No missing values were removed during this analysis. Any deletion or imputation should be justified based on the purpose of the analysis and its potential impact on the results.

## Outcome

The analysis successfully identified the missing-value patterns and provided a data-quality assessment and recommended handling strategies. The completed analysis is available in the accompanying Jupyter Notebook.
