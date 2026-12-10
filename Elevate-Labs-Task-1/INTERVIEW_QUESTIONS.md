# Interview Questions — Task 1: Data Cleaning & Preprocessing

1. **What are the different types of missing data?**
   - **MCAR (Missing Completely At Random):** Missingness is unrelated to any data values.
   - **MAR (Missing At Random):** Missingness is related to other observed variables, but not the missing value itself.
   - **MNAR (Missing Not At Random):** Missingness depends on the missing value or an unobserved factor.

2. **How do you handle categorical variables?**
   Convert categories into numerical representations. Common methods are label encoding for ordered categories and one-hot encoding for nominal categories. Rare categories may also be grouped when appropriate.

3. **What is the difference between normalization and standardization?**
   - **Normalization (Min-Max scaling):** Usually rescales values to a fixed range such as 0 to 1.
   - **Standardization (Z-score scaling):** Transforms values using (x - mean) / standard deviation, giving approximately zero mean and unit standard deviation.

4. **How do you detect outliers?**
   Common methods include boxplots, the IQR rule, Z-scores, and scatterplots. In the IQR method, values below Q1 - 1.5 × IQR or above Q3 + 1.5 × IQR are flagged.

5. **Why is preprocessing important in ML?**
   It improves data quality, handles missing or inconsistent values, converts data into a usable format, and puts features on comparable scales. This can help models learn more reliably.

6. **What is one-hot encoding vs label encoding?**
   One-hot encoding creates a separate binary column for each category. Label encoding assigns an integer to each category. One-hot encoding is generally safer for nominal categories because label encoding can imply a false order.

7. **How do you handle data imbalance?**
   Use stratified train/test splits, class weights, oversampling (such as SMOTE on training data only), undersampling, or suitable evaluation metrics such as precision, recall, F1-score, and PR-AUC. Do not rebalance the test set.

8. **Can preprocessing affect model accuracy?**
   Yes. Appropriate preprocessing can improve model performance and stability. Incorrect preprocessing, such as removing valid outliers, using unsuitable imputation, or leaking test information into training, can reduce performance.
