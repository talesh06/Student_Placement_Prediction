# 🎓 Student Placement Prediction using Machine Learning

A Machine Learning project that predicts whether a student will get placed or not based on different academic, technical and personal performance features such as CGPA, attendance, coding skills, communication skills, internships and projects.

The project uses **Logistic Regression** to predict student placement outcomes and understand how different student features influence placement probability.

## 🤖 Algorithm Used

### Logistic Regression

Logistic Regression is a Supervised Machine Learning algorithm used for classification problems.

This project uses **Binary Logistic Regression** because it predicts whether a student belongs to one of two categories: Placed or Not Placed.

- **Independent Variables (X):** CGPA, attendance, coding score, aptitude score, communication skills, internships, projects and other features.
- **Dependent Variable (Y):** Placement Status (`placed`).

## 📊 Dataset

The project uses a Student Placement Dataset.

**Dataset Features:**

- Academic Performance (CGPA, Attendance, Backlogs)
- Technical Skills (Coding, Aptitude, Technical Score)
- Communication & Soft Skills
- Projects & Internships
- Certifications & Hackathons
- Resume & Interview Scores
- Preferred Domain
- Placement Status (Target Variable)

## ⚙️ Project Workflow

1. Imported required libraries: Pandas, NumPy and Scikit-learn.
2. Loaded the student placement dataset using Pandas.
3. Explored data using `head()`, `shape()`, `info()` and `describe()`.
4. Checked missing values and class distribution.
5. Separated independent features (X) and target variable (y).
6. Removed `student_id` because it is an identifier.
7. Split the dataset into 80% training and 20% testing.
8. Used stratified sampling to maintain class distribution.
9. Identified numerical and categorical features.
10. Handled missing values using SimpleImputer.
11. Applied StandardScaler to numerical features.
12. Applied OneHotEncoder to categorical features.
13. Used ColumnTransformer for preprocessing.
14. Created a Machine Learning Pipeline.
15. Trained the Logistic Regression model.
16. Used `class_weight='balanced'` to handle class imbalance.
17. Predicted placement outcomes using `predict()`.
18. Calculated placement probabilities using `predict_proba()`.
19. Applied a custom classification threshold of 0.35.
20. Evaluated the model using Accuracy, Precision, Recall, F1-Score and ROC-AUC.
21. Visualized performance using Confusion Matrix and ROC Curve.
22. Compared balanced and normal Logistic Regression models.
23. Predicted placement probability for a new student using custom input features.

## 📈 Model Used

### Logistic Regression

Logistic Regression is used because this project is a Binary Classification problem.

It predicts the probability of a student getting placed using the Sigmoid Function.

- Probability ≥ 0.5 → Placed

- Probability < 0.5 → Not Placed

- Uses `class_weight='balanced'` to handle class imbalance.

- Applies a custom classification threshold of 0.5.

## 📉 Model Evaluation

The model is evaluated using:

| **Metric**       | **Purpose**                                                 |
| ---------------- | ----------------------------------------------------------- |
| Accuracy         | Measures overall correct predictions                        |
| Precision        | Measures how many predicted placements are correct          |
| Recall           | Measures how many actual placed students are identified     |
| F1-Score         | Harmonic mean of Precision and Recall                       |
| ROC-AUC          | Measures the model's ability to distinguish between classes |
| Confusion Matrix | Shows correct and incorrect predictions                     |

## 🔧 Technologies & Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook / Google Colab

## 🎯 Project Goal

To build a Machine Learning classification model that predicts student placement outcomes using academic, technical and skill-based features while understanding data preprocessing, classification techniques and model evaluation.

## 📚 Learning Outcomes

- Logistic Regression.
- Binary Classification.
- Sigmoid Function.
- Data Preprocessing.
- Handling Missing Values.
- StandardScaler and OneHotEncoder.
- ColumnTransformer and Pipeline.
- Handling Class Imbalance.
- Custom Classification Threshold.
- Model Evaluation Metrics.
- Confusion Matrix and ROC Curve.
- Predicting Placement Probability.
