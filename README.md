# Task 16 – Hyperparameter Tuning using GridSearchCV (Titanic Dataset)

# Objective
The objective of this task is to optimize machine learning model performance using hyperparameter tuning. GridSearchCV is used to systematically search for the best combination of parameters through cross-validation, improving model accuracy and generalization performance.

# Dataset Used
- Titanic Dataset
- Binary classification problem:
- 0 → Did Not Survive
- 1 → Survived

# Tools & Libraries
- Python
- Pandas
- NumPy
- Scikit-learn
- Joblib
- VS Code (Jupyter Notebook)

# Steps Performed
- Dataset Loading & Cleaning
- Loaded the Titanic dataset.
- Removed unnecessary columns such as PassengerId, Name, Ticket, and Cabin.
- Handled missing values in Age and Embarked columns.
- Feature & Target Separation
- Separated input features (X) and target variable (y).
- Preprocessing using ColumnTransformer
- Applied StandardScaler to numerical features.
- Applied OneHotEncoder to categorical features.
- Pipeline Creation
- Combined preprocessing and Random Forest model into a single pipeline.
- Baseline Model Training
- Trained the model using default hyperparameters and recorded performance.
- Hyperparameter Tuning
- Applied GridSearchCV with cross-validation to find optimal parameter combinations.
- Tuned parameters included:
- Number of estimators
- Maximum depth
- Minimum samples split
- Model Evaluation
- Compared performance between default and tuned models using accuracy and classification metrics.

# Key Insights
- Hyperparameter tuning improves model performance and stability.
- Cross-validation reduces the risk of overfitting.
- Pipelines ensure consistent preprocessing during tuning and evaluation.
- GridSearchCV automates parameter selection efficiently.

# Final Outcome
A Random Forest model was successfully optimized using GridSearchCV. The tuned model achieved improved performance compared to the default model, demonstrating the importance of hyperparameter optimization in machine learning workflows.

# Repository Contents
- Titanic-Dataset.csv – Dataset
- Task16_Hyperparameter_Tuning.ipynb – Notebook
- Tuned model results and evaluation output