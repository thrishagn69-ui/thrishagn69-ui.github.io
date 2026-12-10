# Elevate Labs AI & ML Internship — Task 1

## Data Cleaning & Preprocessing

### Objective
Prepare raw data for machine learning by inspecting the dataset, handling missing values, encoding categorical features, detecting/removing outliers, and scaling numerical features.

### Dataset
`data/titanic_sample.csv` is a **synthetic Titanic-inspired practice dataset** created for this task. It contains 250 passenger-like records and intentionally includes missing values and a few high-fare observations to demonstrate preprocessing. It is not the original historical Titanic passenger manifest.

### Tools
- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- scikit-learn

### Steps performed
1. Loaded the CSV using Pandas and inspected rows, shape, data types, summary statistics, and null counts.
2. Filled missing `Age` and `Fare` values with their medians and missing `Embarked` values with the mode.
3. Converted `Sex` and `Embarked` into numerical columns using one-hot encoding.
4. Detected extreme `Fare` values using the Interquartile Range (IQR) rule and removed rows outside the bounds for demonstration.
5. Applied Min-Max normalization and StandardScaler standardization to numerical features.
6. Saved the processed dataset and a preprocessing summary in `outputs/`.

### How to run
Install dependencies with `pip install -r requirements.txt`, then open `Task_1_Data_Cleaning_Preprocessing.ipynb` in Jupyter or Google Colab and run all cells.

### Important note
Outlier removal is not always automatically correct. Extreme values should be investigated before deletion because they may be valid observations. When training a predictive model, fit preprocessing transformers on training data only to avoid data leakage.

### Deliverables
- Notebook: `Task_1_Data_Cleaning_Preprocessing.ipynb`
- Dataset: `data/titanic_sample.csv`
- Generated outputs: `outputs/`
- Interview answers: `INTERVIEW_QUESTIONS.md`
