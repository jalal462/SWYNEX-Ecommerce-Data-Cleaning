# E-Commerce Dataset Cleaning and Preparation

## Project Overview
This project focuses on cleaning and preparing an e-commerce dataset as part of the SWYNEX Technologies internship Task 1.

## Dataset Information
- Original records: 40,000
- Total columns: 25
- Dataset domain: E-commerce

## Tools and Technologies
- Python
- Pandas
- NumPy
- Jupyter Notebook

## Data Cleaning Steps
1. Inspected the dataset structure and data types.
2. Identified missing values.
3. Checked and verified duplicate records.
4. Standardized text values and categorical columns.
5. Corrected formatting inconsistencies and selected spelling variations.
6. Converted numerical columns into appropriate numeric data types.
7. Converted date columns into datetime format.
8. Handled missing numerical values using median imputation.
9. Replaced missing categorical values with "Unknown".
10. Preserved unavailable customer feedback, customer IDs, and date values as missing.

## Final Results
- Original dataset: 40,000 rows × 25 columns
- Cleaned dataset: 40,000 rows × 25 columns
- Duplicate rows: 0
- Remaining missing values: 6,069

## Output
The cleaned dataset is saved as:

`E-commerce_dataset_Cleaned.csv`

## Conclusion
The dataset was cleaned and prepared for further analysis while retaining all original records and columns. Remaining missing values were preserved where filling them could introduce inaccurate information.