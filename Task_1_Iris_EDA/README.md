# Task 1: Exploratory Data Analysis (EDA) on Iris Dataset

This directory contains the code and documentation for Task 1 of the AI/ML internship.

## Task Objective
The goal of this task is to perform an Exploratory Data Analysis (EDA) on the classic Iris flower dataset. This involves checking the dataset's shape, structures, summary statistics, missing values, and generating various plots to visualize the distributions and relationships between features across different species.

## Dataset Used
* **Dataset Name:** Iris Dataset
* **Source:** Loaded directly via `seaborn.load_dataset('iris')`
* **Size:** 150 rows, 5 columns
* **Features:**
  * `sepal_length` (float)
  * `sepal_width` (float)
  * `petal_length` (float)
  * `petal_width` (float)
  * `species` (categorical: `setosa`, `versicolor`, `virginica`)

## Methodology & Visualizations
Since this task is focused on data exploration and visualization rather than prediction, no machine learning models were applied. The following analyses were conducted:
1. **Summary Statistics:** Inspected shape, columns, info (data types, null counts), and basic stats (`df.describe()`).
2. **Scatter Plots:**
   * **Petal Length vs. Petal Width:** Colored by species to analyze clustering behavior.
   * **Sepal Length vs. Sepal Width:** Colored by species.
3. **Histograms:**
   * Distribution of `petal_length` with Kernel Density Estimate (KDE).
   * Distribution of `petal_length` separated/hue by `species`.
4. **Box Plots:**
   * Box plots of all numerical features.
   * Box plot of `petal_length` grouped by `species` to see the spread and identify outliers.

## Key Results and Findings
* **Species Separability:** 
  * The scatter plots and distributions reveal that the **Setosa** species is completely linearly separable from **Versicolor** and **Virginica** based on both petal length and petal width.
  * Versicolor and Virginica show some overlap in their distributions, though they remain reasonably distinct, with Virginica generally having larger petal and sepal dimensions than Versicolor.
* **Distribution Shape:**
  * The distribution of petal length is strongly bimodal. The first peak (around 1.0–2.0 cm) corresponds to the Setosa species, while the second peak (around 3.0–7.0 cm) contains both Versicolor and Virginica.
  * Sepal length and width exhibit approximately normal distributions.
* **Data Quality:**
  * The dataset contains 150 non-null values with no missing data or structural anomalies.
