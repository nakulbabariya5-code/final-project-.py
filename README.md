# 🌍 World Happiness Report 2019: Data Analysis with Python

##  Project Overview

This project explores the **World Happiness Report 2019** dataset using Python. It compares happiness scores across countries and examines relationships between happiness and economic, social, and well-being indicators.

The analysis is designed as a beginner-friendly exploratory data analysis (EDA) project. It demonstrates a complete workflow, from importing a CSV file and preparing the data to building visualizations and interpreting patterns.

**Main question:** How do happiness scores differ between countries, and which measured factors are associated with those scores?

##  Objectives

- Load and inspect a real-world CSV dataset.
- Understand the structure and meaning of its columns.
- Check missing values and duplicate country records.
- Prepare consistent, readable column names.
- Compare countries by happiness score.
- Visualize score distributions and relationships between factors.
- Use correlation analysis to explore linear associations.
- Save cleaned data and charts for reporting.

##  Dataset

**Dataset:** World Happiness Report, 2019  
**Source:** [Kaggle: World Happiness Report](https://www.kaggle.com/datasets/unsdsn/world-happiness)  
**Input file:** `2019.csv`  
**Original dataset size:** 156 rows and 9 columns

The original file includes an overall rank, a country or region name, a happiness score, and several indicators. The notebook renames selected columns and works with eight columns after dropping the rank field.

### Columns used in the analysis

| Notebook column | Meaning |
| --- | --- |
| `Country` | Country or region name |
| `Happiness` | Happiness score |
| `GDP` | GDP per capita indicator |
| `Social_Support` | Social support indicator |
| `Life_Expectancy` | Healthy life expectancy indicator |
| `Freedom` | Freedom to make life choices indicator |
| `Generosity` | Generosity indicator |
| `Corruption` | Perceptions of corruption indicator |

> These indicator columns reflect the measures provided by the dataset. They should not be interpreted as raw GDP amounts or life expectancy in years without checking the dataset documentation.

## 🛠️ Technologies Used

| Tool | Purpose |
| --- | --- |
| Python | Data analysis programming |
| pandas | Reading, cleaning, sorting, and summarizing data |
| Matplotlib | Creating and saving plots |
| Seaborn | Statistical visualizations |
| Jupyter Notebook | Running and documenting the analysis |
| CSV | Storing the original and cleaned datasets |



### 3. Clean and prepare the data

The notebook:

1. Checks the number of missing values in each column.
2. Removes rows with missing values.
3. Removes duplicate entries based on `Country`.
4. Sorts countries by `Happiness` in descending order.
5. Resets the index.
6. Exports the result to `cleaned_happiness_2019.csv`.

In the notebook output inspected for this project, all eight selected columns had **zero missing values**, and **156 rows** remained after cleaning.

### 4. Explore and visualize

The project uses charts to compare happiness scores and examine how other indicators vary with them. The visualizations below are useful additions to the notebook; include the corresponding chart images in the repository if you want them displayed on GitHub.

## 📊 Visualizations

### Top 10 Happiest Countries: Bar Chart

Compares the happiness scores of the ten highest-scoring countries. This chart is useful for ranking and direct comparisons.

### Happiness Score Distribution: Histogram

Groups happiness scores into intervals to show how frequently different score ranges occur across the dataset.

### GDP vs. Happiness: Scatter Plot

Places GDP per capita indicators on the horizontal axis and happiness scores on the vertical axis to explore their relationship. A visible trend suggests association, not causation.

### Happiness Score Distribution: Box Plot

Summarizes the median, spread, and potential outliers in happiness scores.

### Correlation Between Factors: Heatmap

Shows pairwise correlations among numeric columns, helping identify positive and negative linear relationships. Correlation values range from -1 to +1.

### Top 15 Countries: Line Chart

Connects the happiness scores of the top fifteen countries in ranking order. Because countries are categories rather than time points, the line should be read as a ranked comparison, not a time trend.

### Optional Pie Chart

A pie chart can show each of the top five countries' *share of the sum of their five happiness scores*. This does **not** mean each country's share of global happiness, so the chart must be labeled carefully.

##  Skills Practiced

- Working with CSV files
- pandas DataFrames and column selection
- Data cleaning and duplicate removal
- Sorting and selecting top records
- Exploratory data analysis
- Matplotlib and Seaborn charting
- Correlation analysis
- Communicating findings clearly
- Organizing a project for GitHub


##  Data Source and Attribution

Dataset: [World Happiness Report on Kaggle](https://www.kaggle.com/datasets/unsdsn/world-happiness). Refer to the dataset page for its original description and usage terms.

##  Author

**Nakul Babariya**  
