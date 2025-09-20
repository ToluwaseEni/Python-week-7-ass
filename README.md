Heart Disease Dataset Analysis
📌 Objective

This assignment demonstrates basic data exploration, analysis, and visualization in Python using pandas, matplotlib, and seaborn. The dataset used is the UCI Heart Disease dataset (heart_disease_uci.csv).

The goals of this assignment are to:

Load and explore a dataset in CSV format.

Perform basic statistical analysis.

Create simple visualizations to identify patterns.

Document findings and observations.

📂 Dataset

File: heart_disease_uci.csv

Source: UCI Machine Learning Repository (Heart Disease Dataset).

Key columns:

age → Patient age

sex → Patient sex

chol → Serum cholesterol (mg/dl)

thalch → Maximum heart rate achieved

trestbps → Resting blood pressure

num → Heart disease outcome (0 = no disease, 1–4 = disease severity)

🛠️ Requirements

Make sure you have the following installed:

pip install pandas matplotlib seaborn

▶️ How to Run

Place the file heart_disease_uci.csv in the same folder as the Jupyter notebook.

Open the notebook in Jupyter or VS Code.

Run all cells in order.

📊 Tasks Completed
Task 1: Load and Explore the Dataset

Loaded CSV using pandas.

Displayed first few rows (.head()).

Checked data structure, types, and missing values.

Cleaned dataset by removing rows with missing values.

Task 2: Basic Data Analysis

Descriptive statistics with .describe().

Grouped patients by heart disease outcome (num) and calculated average age.

Correlation analysis with outcome variable.

Task 3: Data Visualization

Created four visualizations with titles, labels, and legends:

Line chart – Cholesterol levels across patients by age.

Bar chart – Average cholesterol by heart disease status (num).

Histogram – Distribution of patient ages.

Scatter plot – Age vs. Maximum heart rate (thalch) colored by outcome.

📈 Findings & Observations

Most patients are between 40–60 years old.

Patients with heart disease generally have higher cholesterol.

Maximum heart rate (thalch) is lower in older patients and in those with heart disease.

The outcome variable num clearly distinguishes between no disease (0) and presence/severity of disease (1–4).

✅ Submission Notes

The notebook is self-contained and will run as long as the dataset file is in the same folder.

If the dataset is missing, the notebook will print an error instead of crashing.
