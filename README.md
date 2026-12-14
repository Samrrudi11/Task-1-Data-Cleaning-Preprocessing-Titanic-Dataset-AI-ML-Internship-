# Task-1-Data-Cleaning-Preprocessing-Titanic-Dataset-AI-ML-Internship-


task1-data-cleaning-preprocessing/
├── data/
│   ├── titanic.csv               # Raw Titanic dataset (891 rows x 12 columns)
│   └── titanic_cleaned.csv       # Preprocessed ML-ready dataset (721 rows x 9 columns)
├── screenshots/
│   ├── 01_missing_values.png     # Missing value counts before cleaning
│   ├── 02_outliers_before.png    # Boxplots of Age & Fare before IQR filtering
│   ├── 03_outliers_after.png     # Boxplots of Age & Fare after IQR filtering
│   └── 04_scaling_comparison.png # Original vs Standardized vs Normalized distributions
├── data_preprocessing.py         # End-to-end preprocessing pipeline script
├── requirements.txt              # Python dependencies
├── .gitignore
└── README.md

Preprocessing Pipeline & Results
1. Dataset Exploration
Loaded data/titanic.csv: 891 rows × 12 columns (0 duplicate rows).
Identified missing values:
Cabin: 687 missing (77.10%)
Age: 177 missing (19.87%)
Embarked: 2 missing (0.22%)

Missing Values

2. Handling Missing Values
Age: Imputed missing entries with the median (28.00), which is robust against the right-skewed age distribution.
Embarked: Imputed missing entries with the mode ('S') (most frequent embarkation port).
Dropped columns: Removed Cabin (77.10% missing) as well as non-predictive identifier/text fields (PassengerId, Name, Ticket).
Result: 0 missing values remaining.
3. Encoding Categorical Features
Sex: Converted using Label Encoding (female → 0, male → 1).
Embarked: Converted using One-Hot Encoding (pd.get_dummies(..., drop_first=True)) into binary columns Embarked_Q and Embarked_S (avoiding dummy variable trap / multicollinearity).
4. Outlier Detection & Removal (Boxplots + IQR)
Plotted boxplots for continuous numerical features (Age and Fare) before filtering.
Applied the 1.5 × IQR rule:
Age: Q1 = 22.00, Q3 = 35.00, IQR = 13.00, Bounds = [2.50, 54.50] (66 flagged values)
Fare: Q1 = 7.91, Q3 = 31.00, IQR = 23.09, Bounds = [-26.72, 65.63] (116 flagged values)
Filtered out 170 rows, resulting in 721 rows × 9 columns.
Before Outlier Removal	After Outlier Removal

Before Outliers
	
After Outliers
5. Feature Scaling (Standardization & Normalization)
Demonstrated both StandardScaler (Z-score standardization: mean ≈ 0, std ≈ 1) and MinMaxScaler (normalization to [0, 1]) on Age, Fare, SibSp, and Parch.
Applied StandardScaler to produce the final ML-ready dataset saved at data/titanic_cleaned.csv.