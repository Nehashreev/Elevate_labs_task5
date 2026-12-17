# Elevate_labs_task5
Elevate labs internships fifth task
# Titanic Dataset – Exploratory Data Analysis (EDA)

## Project Overview

This project focuses on performing Exploratory Data Analysis (EDA) on the Titanic passenger dataset using Python.

The objective is to analyse passenger information, identify patterns and understand the factors associated with passenger survival.

## Task Details

- **Project:** Task 5 – Exploratory Data Analysis
- **Domain:** Data Analytics
- **Dataset:** Titanic Passenger Dataset
- **Tools:** Python, Jupyter Notebook
- **Libraries:** Pandas, NumPy, Matplotlib, Seaborn

## Objectives

- Understand the dataset structure.
- Identify and analyse missing values.
- Perform data cleaning and preprocessing.
- Explore numerical and categorical variables.
- Analyse passenger survival patterns.
- Identify relationships between different variables.
- Create meaningful visualizations and derive insights.

## Dataset Description

The dataset contains 891 passenger records and 12 columns.

Important features include:

| Column | Description |
|---|---|
| Survived | Survival status (0 = No, 1 = Yes) |
| Pclass | Passenger class |
| Sex | Passenger gender |
| Age | Passenger age |
| Fare | Ticket fare |
| SibSp | Number of siblings/spouses aboard |
| Parch | Number of parents/children aboard |
| Embarked | Port of embarkation |

## Tools and Technologies

- Python
- Jupyter Notebook
- Pandas – Data manipulation and analysis
- NumPy – Numerical operations
- Matplotlib – Data visualization
- Seaborn – Statistical visualization

## Steps Performed

1. Imported the required Python libraries.
2. Loaded and explored the Titanic dataset.
3. Checked dataset dimensions and data types.
4. Identified missing values and duplicate records.
5. Analysed numerical and categorical variables.
6. Created visualizations to understand passenger distributions.
7. Performed survival analysis based on gender and passenger class.
8. Created a correlation heatmap.
9. Generated a pairplot to examine relationships between numerical variables.
10. Summarized the findings and insights.

## Key Findings

- The dataset contains 891 passenger records.
- 342 passengers survived (38.38%).
- 549 passengers did not survive (61.62%).
- Female passengers had a survival rate of 74.20%.
- Male passengers had a survival rate of 18.89%.
- First-class passengers had a survival rate of 62.96%.
- Third-class passengers had a survival rate of 24.24%.
- The Cabin column had approximately 77.10% missing values.
- The Age column had approximately 19.87% missing values.
- No duplicate rows were identified.

## Visualizations

The project includes:

- Missing-value analysis
- Age distribution histogram
- Gender distribution
- Age boxplot
- Fare boxplot
- Passenger survival distribution
- Survival analysis by gender
- Survival analysis by passenger class
- Fare comparison by survival status
- Correlation heatmap
- Pairplot

## Project Structure

```text
Elevate_Labs_Task5_EDA/
│
├── Titanic_EDA.ipynb
├── train.csv
├── Titanic_EDA_Final_Report.pdf
├── README.md
│
└── Screenshots/
```

## How to Run the Project

1. Clone or download this repository.
2. Install the required Python libraries:

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

3. Open Jupyter Notebook:

```bash
jupyter notebook
```

4. Open `Titanic_EDA.ipynb`.
5. Ensure `train.csv` is in the same directory as the notebook.
6. Run the notebook cells sequentially.

## Conclusion

This project demonstrates the use of Python for Exploratory Data Analysis.

Through data cleaning, statistical exploration and visualization, important patterns associated with Titanic passenger survival were identified.

The project helped develop practical skills in data analysis, data visualization, Python programming and analytical interpretation.

## Skills Demonstrated

- Python Programming
- Data Cleaning
- Exploratory Data Analysis
- Pandas and NumPy
- Matplotlib and Seaborn
- Data Visualization
- Statistical Analysis
- Data Interpretation

---

**Project completed as part of the Elevate Labs Data Analyst Internship Task 5.**
