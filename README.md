
# Why Do Employees Resign? — Employee Attrition Analysis

Group project code and documentation for **Data Science for Innovation** at the University of Technology Sydney (UTS).

This project explores employee attrition using the IBM HR Analytics Employee Attrition & Performance dataset. The notebook covers data loading, structural inspection, statistical profiling, missing-value checks, target class distribution, and numerical correlation analysis.

## Team Members

- **Leon Hsu**
- **Ishani Bondade**
- **Chaemin Jin**
- **Niki Miyake**

## Dataset

- **File:** `data/Employee-Attrition.csv`
- **Dataset:** IBM HR Analytics Employee Attrition & Performance
- **Dimensions:** 1,470 rows × 35 columns
- **Data Types:** 26 numerical (`int64`) and 9 categorical (`object`) columns
- **Missing Values:** 0
- **Target Variable:** `Attrition`
  - No: 1,233 (83.88%)
  - Yes: 237 (16.12%)
- **Source:** [Kaggle – IBM HR Analytics Employee Attrition & Performance](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset)

The dataset shows an imbalance between employees who stayed and those who left the organisation.

## Repository Structure

```text
employee-attrition/
├── README.md
├── requirements.txt
├── .gitignore
├── data/
│   └── Employee-Attrition.csv
├── notebooks/
    └── employee_attrition.ipynb
```

## Tools & Libraries

- **Python 3.10** – Programming environment (Google Colab)
- **Pandas** – Data loading, manipulation and inspection
- **NumPy** – Numerical operations and statistical calculations
- **Matplotlib** – Data visualisation
- **Seaborn** – Statistical visualisation and correlation heatmaps

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/IshaniBondade/employee-attrition.git
cd employee-attrition
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Run the Notebook

Open `notebooks/employee_attrition.ipynb` using either:

- Google Colab
- Jupyter Notebook
- Visual Studio Code

Run the notebook cells in sequence.

Make sure the dataset is available in the `data/` directory before running the notebook.

## Notebook Walkthrough

The notebook covers the following steps:

1. **Import Libraries:** Imports Pandas, NumPy, Matplotlib, Seaborn and other required libraries.
2. **Load Dataset:** Loads the IBM HR Analytics dataset and displays the first five records.
3. **Dataset Size and Fields:** Examines the dataset dimensions and all 35 column names.
4. **Dataset Information:** Inspects column data types, non-null counts and memory usage.
5. **Statistical Data Profiling:** Generates descriptive statistics, including mean, standard deviation, minimum, quartiles and maximum values.
6. **Missing Values Check:** Checks for missing values across all columns.
7. **Attrition Distribution:** Visualises the distribution of employees who stayed and those who left.
8. **Correlation Heatmap:** Examines relationships between numerical variables using a correlation heatmap.