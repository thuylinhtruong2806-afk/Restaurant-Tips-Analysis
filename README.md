# Restaurant-Tips-Analysis

## Project Description
This project explores and analyzes the **Tips dataset** using **Python, Pandas, and Matplotlib**.  

The goal is to understand the distribution of tips and compare tipping behavior between **smokers and non-smokers** using descriptive statistics and visualizations.

The analysis is performed in a **Jupyter Notebook**, making it easy to follow step by step.

---

## Dataset Description

### Data Source
The dataset is publicly available on GitHub:  
https://raw.githubusercontent.com/RusAbk/sca_datasets/main/tips.csv

### Dataset Overview
The dataset contains information about restaurant bills and tips, including:

- `total_bill` — total bill amount (USD)
- `tip` — tip amount (USD)
- `sex` — gender of the customer
- `smoker` — whether the customer is a smoker or not
- `day` — day of the week
- `time` — lunch or dinner
- `size` — size of the dining party

### Accessing the Data
The dataset is **not stored locally** in the repository.  
It is loaded directly from the source URL using `pandas.read_csv()` inside the notebook.

---

## Main Goals
The primary objectives of this project are:

- Load and clean the dataset using Pandas
- Ensure correct data types for categorical variables
- Calculate measures of central tendency (min, max, mean, median)
- Compare tipping behavior between smokers and non-smokers
- Visualize tip distributions using histograms

---

## Results
- The majority of tips in the **whole dataset** fall between **$2 and $4**, with a few higher tips up to $10, showing a right-skewed distribution.
- **Smokers** mostly tip between **$2 and $4**, with fewer high tips compared to non-smokers, indicating **less variability** in their tipping behavior.
- **Non-smokers** also tip mostly between **$2 and $4**, but occasionally give higher tips (up to $6–$7), showing **slightly more generous and variable tipping patterns**.
- Across all groups, the **most common tip** is around **$2–$3**, highlighting a shared tipping trend.
- Side-by-side histograms clearly show that **non-smokers tend to have a wider range of tip values**, while smokers’ tips are more concentrated around the lower values.

### Visualizations
The notebook includes:
- Histogram of tip values for the **entire dataset**
- Histogram of tip values for **smokers**
- Histogram of tip values for **non-smokers**
- Side-by-side comparison of all three distributions

All calculations, charts, and interpretations are available in the Jupyter Notebook.
