# Thiranex Data Cleaning & Visualization Project

## Internship Project – Data Science

**Company:** Thiranex EduTech LLP  
**Role:** Data Science Intern  
**Project:** Data Cleaning & Visualization  
**Developer:** Premkumar Senthilkumar

## Project Overview

This project focuses on cleaning, processing, analyzing, and visualizing a student performance dataset using Python and its data science libraries.

The objective is to identify data quality issues, prepare a clean dataset, explore student score patterns, and present meaningful insights through graphical visualizations.

## Objectives

- Inspect and understand the raw dataset.
- Identify missing values and duplicate records.
- Detect potential outliers in student scores.
- Perform data cleaning and preprocessing.
- Analyze student performance across different subjects.
- Create meaningful visualizations.
- Generate a cleaned dataset and summarize findings.

## Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- GitHub

## Dataset Description

**Dataset:** Students Performance in Exams

**Source:** Kaggle

Dataset Link: https://www.kaggle.com/datasets/spscientist/students-performance-in-exams

The dataset contains 1,000 student records and 8 columns.

It includes demographic information, test preparation details, and student scores in Mathematics, Reading, and Writing.

## Project Workflow

1. Dataset Collection
2. Data Loading using Pandas
3. Data Inspection and Statistical Analysis
4. Missing Value Analysis
5. Duplicate Record Detection
6. Outlier Detection using the IQR Method
7. Data Cleaning and Preprocessing
8. Data Visualization
9. Student Performance Analysis
10. Cleaned Dataset Export

## Data Cleaning

The following checks and operations were performed:

- Checked missing values.
- Identified duplicate records.
- Detected potential outliers using the Interquartile Range (IQR) method.
- Checked score values for invalid ranges.
- Created a cleaned copy of the dataset.
- Removed duplicate records if present.
- Exported the processed dataset as a CSV file.

The dataset inspection showed zero missing values and zero duplicate records.

Potential outliers were investigated without automatically removing valid student scores.

## Data Visualizations

The following visualizations were created:

### 1. Student Score Distribution
Analyzes the distribution of Mathematics, Reading, and Writing scores.

### 2. Average Marks by Subject
Compares the average student scores across the three subjects.

### 3. Correlation Heatmap
Visualizes the correlation between Mathematics, Reading, and Writing scores.

### 4. Outlier Detection Boxplot
Helps identify potential outliers and understand score distribution.

## Student Performance Analysis

The project includes:

- Gender-wise average score analysis.
- Performance comparison based on test preparation course completion.
- Overall average score calculation.
- Identification of subjects with the highest and lowest average scores.

## Project Files

| File | Description |
|---|---|
| Thiranex_Data_Cleaning_Visualization.ipynb | Complete Python notebook containing project code and analysis |
| cleaned_students_performance.csv | Processed dataset exported after cleaning |
| README.md | Project documentation |

## How to Run

1. Download the project notebook from this repository.
2. Open https://colab.research.google.com/
3. Upload the notebook to Google Colab.
4. Upload the original StudentsPerformance.csv dataset when prompted.
5. Execute the notebook cells sequentially.
6. View the analysis outputs and visualizations.
7. Download the cleaned dataset.

## Learning Outcomes

Through this project, I gained practical experience in:

- Data preprocessing and cleaning.
- Handling datasets using Pandas and NumPy.
- Statistical data exploration.
- Outlier detection techniques.
- Data visualization using Matplotlib and Seaborn.
- Extracting insights from structured data.
- Organizing and documenting a Data Science project using GitHub.

## Conclusion

This project demonstrates a complete beginner-level Data Science workflow, from raw dataset inspection and preprocessing to visualization and performance analysis.

It helped strengthen my practical understanding of Python-based data analytics and data storytelling.

---

**Completed as part of my Data Science Internship at Thiranex EduTech LLP.**
