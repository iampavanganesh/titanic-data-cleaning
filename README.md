# Task 1: Data Cleaning & Preprocessing

Cleaning the Titanic dataset to make it ready for machine learning.

## Steps
1. Explored shape, data types, missing values and duplicates.
2. Filled `Age` with the median by class and sex, `Embarked` with the mode, and replaced `Cabin` with a `HasCabin` flag.
3. Dropped `PassengerId`, `Name` and `Ticket`.
4. Label-encoded `Sex` and one-hot encoded `Embarked`.
5. Plotted boxplots and removed `Age` and `Fare` outliers with the IQR rule.
6. Standardized the numeric features (min-max normalization shown for comparison).

## Files
- `Data_Cleaning_Preprocessing.ipynb`: code, outputs and interview answers
- `Titanic-Dataset.csv`: raw data
- `Titanic-Cleaned.csv`: cleaned data

## Run
`pip install pandas numpy matplotlib seaborn scikit-learn jupyter`, then open the notebook and run all cells.
