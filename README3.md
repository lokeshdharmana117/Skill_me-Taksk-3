# SurveyLens: Public Survey & Opinion Data Explorer

## Week 3 – Statistical Analysis and Machine Learning

### Project Overview
SurveyLens is a data analysis and machine learning project that explores employee survey data. This project focuses on comparing employee groups using statistical methods and building a classification model to predict employee job levels.

### Dataset Information
- Dataset: Survey_clean.csv
- Total Records: 3,025
- Total Features: 25
- Target Variable: JobLevel
- Problem Type: Multiclass Classification

### Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Scikit-learn
- Jupyter Notebook / Google Colab

### Week 3 Tasks

#### 1. Statistical Significance Testing
- Compared Junior and Senior employees.
- Calculated mean, median and standard deviation.
- Performed Welch's independent t-test.
- Calculated Cohen's d effect size.
- Interpreted statistical significance.

#### 2. Feature and Target Selection
- Selected JobLevel as the target variable.
- Selected relevant employee survey features for prediction.
- Excluded identification and potentially redundant columns.

#### 3. Data Preprocessing
- Identified numerical and categorical features.
- Handled missing values using SimpleImputer.
- Applied StandardScaler to numerical features.
- Applied OneHotEncoder to categorical features.
- Used ColumnTransformer and Pipeline.

#### 4. Train/Test Split
- Training data: 80%
- Testing data: 20%
- Random state: 42
- Used stratified splitting to preserve class distribution.

#### 5. Logistic Regression
- Built a multiclass Logistic Regression classifier.
- Trained the model using employee survey features.
- Predicted employee job levels.

#### 6. Model Evaluation
Evaluated the model using:
- Accuracy Score
- Precision
- Recall
- F1-Score
- Classification Report
- Confusion Matrix

### Research Question
Can employee job levels be predicted using demographic, workplace and employee survey information?

### Key Findings
The statistical analysis showed a difference in average experience between Junior and Senior employees.

- Junior average experience: 3.28 years
- Senior average experience: 11.06 years
- Difference: 7.78 years
- Welch's t-test indicated a statistically significant difference.

### Machine Learning Results
- Model: Logistic Regression
- Target: JobLevel
- Evaluation: Classification Report and Confusion Matrix

**Model Accuracy:** [Add your actual accuracy]

**Best Performing Category:** [Add your actual result]

**Most Challenging Category:** [Add your actual result]

### Project Structure

SurveyLens/
│
├── Survey_clean.csv
├── SurveyLens_Week3.ipynb
└── README3.md

### Conclusion
This project demonstrates how statistical analysis and exploratory data analysis can be connected to machine learning. It provides practical experience in statistical testing, data preprocessing, multiclass classification and model evaluation using Python.

### Internship
Remote Data Science Internship – SkillMe

### Author
Lokesh