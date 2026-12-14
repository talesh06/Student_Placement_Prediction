# Student Placement Prediction using Machine Learning

A Machine Learning project that predicts whether a student will get placed or not based on different academic, technical and personal performance features such as CGPA, attendance, coding score, aptitude score, communication skills, internships, projects and other placement-related factors.

The project uses **Logistic Regression** to predict student placement outcomes and understand how different student features influence placement probability.

## 🤖 Algorithm Used

### Logistic Regression

Logistic Regression is a Supervised Machine Learning algorithm used for classification problems.

This project uses **Binary Logistic Regression** because it predicts whether a student belongs to one of two categories: Placed or Not Placed.

- **Independent Variables (X):** CGPA, attendance, coding score, aptitude score, communication score, internships, projects and other features.
- **Dependent Variable (Y):** Placement Status (`placed`).
- **Output:** Placed (1) or Not Placed (0).

### Mathematical Formula

The Logistic Regression model uses the sigmoid function:

\[
P(Y=1)={1}/{1+e^{-z}}
\]

Where:

\[
z=b_0+b_1X_1+b_2X_2+......+b_nX_n
\]

The sigmoid function converts the model output into a probability between 0 and 1.

## 📊 Dataset

The project uses a student placement dataset.

**Dataset Features:**

- Age
- Gender
- CGPA
- Attendance Percentage
- Backlogs
- Coding Score
- Aptitude Score
- Communication Score
- Technical Score
- Projects Count
- Major Projects
- Internships Count
- Internship Months
- Certifications Count
- Hackathons Participated
- Hackathons Won
- Coding Platform Score
- GitHub Projects
- LinkedIn Score
- Resume Score
- Soft Skills Score
- Leadership Score
- Extracurricular Score
- Training Hours
- Mock Interview Score
- Preferred Domain
- Placed (Target Variable)

## ⚙️ Project Workflow

1. Imported required libraries: Pandas, NumPy and Scikit-learn.
2. Loaded the student placement dataset using Pandas.
3. Explored the dataset using `head()`, `shape()`, `info()` and `describe()`.
4. Checked missing values and class distribution.
5. Separated independent features (X) and target variable (y).
6. Removed `student_id` because it is an identifier, not a predictive feature.
7. Split the dataset into 80% training and 20% testing using `train_test_split()`.
8. Used stratified sampling to maintain class distribution.
9. Identified numerical and categorical features.
10. Applied SimpleImputer with median strategy to numerical features.
11. Applied StandardScaler to numerical features.
12. Applied SimpleImputer with most frequent strategy to categorical features.
13. Applied OneHotEncoder to categorical features.
14. Used ColumnTransformer to automate preprocessing.
15. Created a Machine Learning Pipeline.
16. Trained the Logistic Regression model.
17. Used `class_weight='balanced'` to handle class imbalance.
18. Predicted placement outcomes using `predict()`.
19. Calculated placement probabilities using `predict_proba()`.
20. Applied a custom classification threshold of 0.35.
21. Evaluated the model using Accuracy, Precision, Recall, F1-Score and ROC-AUC.
22. Visualized model performance using a Confusion Matrix and ROC Curve.
23. Compared the balanced Logistic Regression model with a normal Logistic Regression model.
24. Predicted the placement probability of a new student using custom input features.

## 📈 Model Used

**1. Logistic Regression**

- Binary Classification algorithm.
- Uses the Sigmoid Function to calculate placement probability.
- Predicts whether a student will be Placed or Not Placed.
- Uses `class_weight='balanced'` to handle imbalanced classes.
- Uses a custom threshold of 0.35 for classification.

## 📉 Model Evaluation

The model is evaluated using:

| **Metric** | **Purpose** |
|---|---|
| Accuracy | Measures overall correct predictions |
| Precision | Measures how many predicted placements are correct |
| Recall | Measures how many actual placed students are identified |
| F1-Score | Harmonic mean of Precision and Recall |
| ROC-AUC | Measures the model's ability to distinguish between classes |
| Confusion Matrix | Shows correct and incorrect classifications |

## 🔧 Technologies & Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook / Google Colab

## 🚀 How to Run

**1. Clone the repository**

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

**2. Install dependencies**

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

**3. Keep the dataset**

Place the student placement CSV file in the project folder and update the dataset path in the Python code if required.

**4. Run the project**

Open the notebook in Jupyter Notebook or Google Colab and execute the cells.

## 🎯 Project Goal

To build a Machine Learning classification model that predicts student placement outcomes using academic, technical and skill-based features while understanding data preprocessing, feature engineering, classification techniques and model evaluation.

## 📚 Learning Outcomes

- Logistic Regression.
- Binary Classification.
- Sigmoid Function.
- Data Preprocessing.
- Handling Missing Values using SimpleImputer.
- Numerical and Categorical Data Handling.
- StandardScaler and OneHotEncoder.
- ColumnTransformer and Pipeline.
- Handling Class Imbalance.
- Custom Classification Threshold.
- Classification Evaluation Metrics.
- Confusion Matrix and ROC Curve.
- Predicting placement probability for new students.
