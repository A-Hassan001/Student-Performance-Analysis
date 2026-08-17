# Student Performance EDA

Exploratory Data Analysis of student performance data using Python, focusing on academic scores, demographics, family context, and study-related factors.

## Project Overview

This project performs a structured exploratory analysis of student performance data to identify patterns, distributions, and relationships within the dataset.

The analysis includes data inspection, data-quality checks, descriptive statistics, visualization, group comparisons, and correlation analysis.

## Objectives

- Understand the structure and quality of the dataset.
- Analyze Math, Reading, and Writing performance.
- Explore student demographic characteristics.
- Examine relationships between family-related factors and academic performance.
- Identify meaningful patterns for further analysis.
- Prepare the dataset for potential statistical analysis or machine learning.

## Dataset

The dataset contains **30,641 student records** and **15 variables** covering academic performance, demographics, family context, and other student-related characteristics.

Key variables include:

- Math score
- Reading score
- Writing score
- Gender
- Ethnic group
- Parent education
- Parent marital status
- Lunch type
- Test preparation
- Weekly study hours
- Transport means
- Number of siblings

## Analysis Performed

### 1. Data Loading & Inspection

- Loaded the dataset using Pandas.
- Reviewed dataset dimensions and columns.
- Inspected data types and sample records.
- Identified categorical and numerical variables.

### 2. Data Quality Analysis

- Checked missing values.
- Checked duplicate records.
- Reviewed numerical ranges and descriptive statistics.
- Identified variables requiring additional preprocessing.

### 3. Descriptive Statistics

Calculated summary statistics for numerical variables, including:

- Mean
- Median
- Standard deviation
- Minimum
- Maximum

Average academic scores:

| Subject | Average Score |
|---|---:|
| Math | 66.6 |
| Reading | 69.4 |
| Writing | 68.4 |

### 4. Demographic Analysis

Analyzed student distributions across:

- Gender
- Ethnic groups
- Parent education
- Parent marital status

The gender distribution is relatively balanced, with **15,424 female** and **15,217 male** students.

### 5. Academic Performance Analysis

Visualized the distributions of:

- Math scores
- Reading scores
- Writing scores

Boxplots were used to examine central tendency, spread, and potential outliers.

### 6. Family Context Analysis

The analysis compares academic performance across parent education and parent marital-status categories.

One of the clearest patterns is that students in higher parent-education categories generally show higher average academic scores.

### 7. Relationship Analysis

The notebook also includes analysis of relationships between academic performance and selected student characteristics, including:

- Weekly study hours
- Test preparation
- Lunch type
- Academic subject correlations

## Key Findings

- Reading has the highest average score among the three academic subjects.
- Math has the lowest average score.
- Gender representation is nearly balanced.
- Parent education shows noticeable differences in average academic performance.
- Parent marital status shows comparatively smaller differences in average scores.
- Academic score distributions are broadly similar across Math, Reading, and Writing.
- Several contextual variables contain missing values and should be handled carefully before further modeling.

> **Note:** These findings are descriptive and indicate associations within the dataset. They should not be interpreted as evidence of causal relationships.

## Technologies Used

- **Python**
- **Pandas**
- **NumPy**
- **Matplotlib**
- **Seaborn**
- **Jupyter Notebook**

## Project Structure

```text
student-performance-eda/
│
├── student_performance_eda_improved_final.ipynb
├── README.md
├── student_performance_business_report.pdf
├── student_performance_business_presentation.pptx
└── eda_charts/
