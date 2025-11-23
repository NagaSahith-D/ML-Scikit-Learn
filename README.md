## Scikit-Learn Exercises
This section covers the practical machine learning workflows I completed while learning and applying Scikit-Learn, the most popular machine learning library in Python.
Throughout these exercises, I practiced building both classification and regression models, performing data preprocessing, conducting feature engineering, evaluating model performance, and exporting trained models for reuse.
## Tasks
• Understanding the complete workflow of machine learning with scikit-learn

• Performing data preprocessing for both numerical and categorical features

• Building classification models using algorithms like Logistic Regression, KNN, SVC, and Random Forest

• Building regression models using Ridge Regression, SVR, and Random Forest Regressor

• Performing hyperparameter tuning using RandomizedSearchCV

• Handling missing values and converting categorical variables into machine-readable formats

• Evaluating models using R², MAE, MSE, accuracy, precision, recall, F1-score

• Visualizing model performance using confusion matrix and ROC curves

• Saving and loading models using joblib and pickle

## Classification Workflow (Heart Disease Prediction)

• Loaded the heart-disease dataset and explored the structure using .head(), .info(), and .describe().

• Identified input features (X) and target (y), and split them into training and testing sets.

• Trained baseline models including Logistic Regression, KNN, LinearSVC, SVC, and RandomForestClassifier.

• Evaluated and compared model accuracy using loops and bar charts.

• Performed hyperparameter tuning for Logistic Regression using RandomizedSearchCV and cross-validation.

• Generated detailed evaluation metrics: Confusion Matrix, Classification Report, Precision, Recall, F1-Score, ROC Curve.
 
• Used RocCurveDisplay.from_estimator to visualize the model’s performance.      

• Calculated cross-validated precision, recall, and accuracy scores.
        
• Saved the best classifier using joblib, reloaded it, and verified predictions.

## Regression Workflow (Car Price Prediction)

• Loaded the car-sales.csv dataset and inspected missing values and data types.

• Built a baseline RandomForestRegressor to establish initial R² performance.

• Separated numeric and categorical features for preprocessing.

• Used SimpleImputer for filling numeric values with median and categorical values with most frequent.

• Applied OneHotEncoder for categorical feature encoding.

• Combined preprocessing steps using ColumnTransformer.

• Built full ML pipelines using Pipeline: (preprocessor + model).
 
• Trained multiple regression models: Ridge Regression, Linear SVR, RBF SVR, Random Forest Regressor.
 
• Compared R² performance across models.

• Evaluated predictions using MAE, MSE, and R² metrics.

• Saved and reloaded the entire regression pipeline using pickle.

## Key Syntax and Concepts Used

• train_test_split()
(Splitting dataset into training & testing sets)

• RandomForestClassifier(), RandomForestRegressor()
(Ensemble-based ML models)

• LogisticRegression(), KNeighborsClassifier(), SVC()
(Classification algorithms)

• Ridge(), SVR()
(Regression algorithms)

• RandomizedSearchCV()
(Hyperparameter tuning with cross-validation)

• classification_report, confusion_matrix, accuracy_score
(Classification metrics)

• mean_absolute_error, mean_squared_error, r2_score
(Regression metrics)

• RocCurveDisplay.from_estimator()
(ROC visualization)

• SimpleImputer, OneHotEncoder
(Preprocessing transformers)

• ColumnTransformer
(Combine transformations for different feature types)

• Pipeline()
(Build end-to-end automated workflows)

• joblib.dump(), joblib.load()
(Saving classification models)

• pickle.dump(), pickle.load()
(Saving regression pipelines)

## Model Evaluation Techniques Practiced

• For Classification: Accuracy, Precision, Recall, F1, Confusion Matrix, ROC Curve, Cross-Validation.

• For Regression: R² Score, MAE, MSE.

## Final Understanding

Through these scikit-learn exercises, I learned how to build complete ML pipelines, preprocess data, evaluate models correctly, compare multiple algorithms, and save/load ML models for reuse. These skills form the foundation of real-world data science and machine learning workflows.

