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

## 📸 Screenshots of Project Output

Below are the screenshots showing the results of my World Happiness Report 2019 Data Analysis project.

### Screenshot 1
![Project Output 1](https://github.com/user-attachments/assets/bae4511e-15b4-4500-93be-2b595b6f8af5)

### Screenshot 2
![Project Output 2](https://github.com/user-attachments/assets/7de1c4e5-c86c-4c73-bc27-d868c5bf6704)

### Screenshot 3
![Project Output 3](https://github.com/user-attachments/assets/b98d7189-0deb-431d-97d3-78f61b71e61b)

### Screenshot 4
![Project Output 4](https://github.com/user-attachments/assets/ceab8331-f97b-4899-a94e-fb6a354f087e)

### Screenshot 5
![Project Output 5](https://github.com/user-attachments/assets/588fa170-87dd-43e3-907d-d5a1c2799e04)

### Screenshot 6
![Project Output 6](https://github.com/user-attachments/assets/74da0d62-3440-458b-9b17-2704fa9201b9)

### Screenshot 7
![Project Output 7](https://github.com/user-attachments/assets/fabe3f77-f7eb-47ff-8cbd-6789d58ba2f1)

### Screenshot 8
![Project Output 8](https://github.com/user-attachments/assets/ed44cb06-2465-44f2-bea1-2880db3371e8)

### Screenshot 9
![Project Output 9](https://github.com/user-attachments/assets/894fb95b-c317-4a0c-971a-5b60cde1ae87)

### Screenshot 10
![Project Output 10](https://github.com/user-attachments/assets/1e42a529-e03e-4feb-a4b6-9473ef180254)

### Screenshot 11
![Project Output 11](https://github.com/user-attachments/assets/426654b9-1337-449b-a635-f0a5a9cc7f52)




##  Data Source and Attribution

Dataset: [World Happiness Report on Kaggle](https://www.kaggle.com/datasets/unsdsn/world-happiness). Refer to the dataset page for its original description and usage terms.

##  Author

**Nakul Babariya**  
