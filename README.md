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