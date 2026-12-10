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
1. Loaded the CSV using Pandas and inspected sample rows, dimensions, data types, summary statistics, and missing-value counts.
2. Imputed missing `Age` and `Fare` values with their medians and missing `Embarked` values with the mode.
3. Converted `Sex` and `Embarked` into numerical columns using one-hot encoding.
4. Detected `Fare` outliers with the Interquartile Range (IQR) rule and removed flagged rows for demonstration.
5. Applied Min-Max normalization and Z-score standardization to numerical features.
6. Saved the processed dataset and preprocessing summary into `outputs/` when the notebook is run. A summary CSV is included in the repository.

### Results from this run
- Original rows: 250
- Rows after IQR outlier removal: 228
- Missing values remaining after imputation: 0
- Fare outliers removed: 22

See `outputs/preprocessing_summary.csv` for the recorded summary. The notebook generates `outputs/processed_titanic_sample.csv` when executed.

### How to run
1. Install the dependencies: `pip install -r requirements.txt`.
2. Open `Task_1_Data_Cleaning_Preprocessing.ipynb` in Jupyter or Google Colab.
3. Make sure the `data/` folder is available beside the notebook (or use the included CSV path fallback).
4. Run all cells from top to bottom.

### Important notes
- Outliers should be investigated before deletion; an extreme value may be valid.
- In a predictive ML workflow, fit imputers and scalers on the training split only, then apply them to validation/test data to avoid data leakage.
- This notebook demonstrates preprocessing techniques; it does not train a prediction model.

### Deliverables
- Notebook: `Task_1_Data_Cleaning_Preprocessing.ipynb`
- Dataset: `data/titanic_sample.csv`
- Result summary: `outputs/preprocessing_summary.csv`
- Generated processed dataset: `outputs/processed_titanic_sample.csv` (created by running the notebook)
- Interview answers: `INTERVIEW_QUESTIONS.md`
