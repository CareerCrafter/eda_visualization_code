# Task 3: Exploratory Data Analysis - Nepal Court Case Dataset

## Student Information
- **Student Name**: Kritika Poudel
- **Student ID**: [Your Student ID]
- **Course**: ITS68404 - Data Visualization
- **Assignment**: Group Assignment - Task 3 (EDA)

## Dataset
- **File Name**: `final_dataset_for_visualization.csv.csv`
- **Source**: Nepal court records
- **Records**: 12,000+ cases
- **Time Period**: 2000-2026
- **Key Variables**: case duration, total hearings, complexity score, year, court identifier

## Project Overview
This Jupyter Notebook contains Exploratory Data Analysis (EDA) for Nepal's court case dataset. The analysis identifies patterns, trends, and inefficiencies in the judicial system using 6 different visualization types.

## Visualizations in Notebook

| # | Visualization | Purpose |
|---|---------------|---------|
| 1 | Histogram | To understand the distribution shape of case durations and identify skewness |
| 2 | Box Plot | To examine duration variation across different case categories |
| 3 | Heatmap | To identify which factors have the strongest correlation with case duration |
| 4 | Scatter Plot | To explore the relationship between number of hearings and case duration |
| 5 | Line Graph | To analyze how average case duration has changed over time (trend analysis) |
| 6 | Bar Graph | To compare year-to-year performance and identify best/worst years |
| 7 | Bubble Chart | To visualize court performance by encoding case volume, duration, and hearings |
| 8 | Density Plot | To observe how the distribution of case durations has shifted across recent years |

## Key Findings
- 50% of cases resolved within 437 days
- 25% of cases take more than 2 years
- Case duration increasing by 3.2 days/year
- Hearings are strongest predictor of duration (r = 0.71)
- 7.2% of cases are outliers averaging 1,450 days

## How to Run
1. Clone this repository
2. Ensure dataset is in same folder
3. Open `visualization.ipynb` in Jupyter Notebook
4. Run all cells

## Requirements
```bash
pip install pandas numpy matplotlib seaborn jupyter

Author
Kritika Poudel