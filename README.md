# Task 1: Exploring & Visualizing the Iris Dataset

## Objective
Understand the structure, distribution, and relationships in the Iris dataset through basic exploratory data analysis (EDA) and visualizations.

## Dataset
- **Dataset:** Iris dataset (available in seaborn)
- **Features:** 
  - `sepal_length`, `sepal_width`, `petal_length`, `petal_width`, `species`
- **Rows:** 150

## Steps Performed
1. **Load the Dataset** using Pandas and Seaborn.
2. **Inspect the Dataset**:
   - Shape, column names, first 5 rows.
3. **Visualizations**:
   - Scatter plot (`sepal_length` vs `sepal_width`) colored by species.
   - Histogram of `petal_length` to observe distribution.
   - Box plot of `petal_length` across species to check spread and outliers.

## Key Insights
- Scatter plots show clear separation between species based on petal and sepal dimensions.
- Petal length distribution is skewed and differs across species.
- Box plots reveal differences in median and variation for each species, highlighting potential outliers.

## Libraries Used
- pandas
- seaborn
- matplotlib
