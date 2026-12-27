# 🎓 Student Dropout Prediction Using Machine Learning

## 📌 Project Overview

Student dropout is a significant challenge faced by higher-education institutions. Identifying students who may be at risk of discontinuing their education can help institutions understand academic difficulties and develop appropriate student-support strategies.

This project explores the application of **Machine Learning** to classify students based on their academic outcomes using demographic, admission, socioeconomic, and academic-performance information.

The project uses supervised machine-learning algorithms to classify students into three categories:

- **Dropout** – Students who discontinued their studies.
- **Enrolled** – Students who remained enrolled.
- **Graduate** – Students who successfully completed their programme.

Three machine-learning classification algorithms are implemented and compared to evaluate their predictive performance.

## 🎯 Project Objectives

- Analyse student academic data using Exploratory Data Analysis (EDA).
- Understand patterns and factors associated with student academic outcomes.
- Perform data cleaning and preprocessing.
- Apply categorical encoding and numerical feature scaling.
- Build and train multiple machine-learning classification models.
- Evaluate model performance using different evaluation metrics.
- Compare the results and identify the best-performing model.

## 📊 Dataset Information

The project uses the **Predict Students' Dropout and Academic Success** dataset.

**Dataset source:** UCI Machine Learning Repository

- Total records: 4,424
- Predictor attributes: 36
- Target variable: `Target`
- Classification type: Multiclass Classification
- Target categories: Dropout, Enrolled, Graduate

The dataset includes:

- Demographic information
- Admission details
- Previous educational qualifications
- Socioeconomic indicators
- Academic performance
- Macroeconomic indicators

### Dataset Links

- [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/697/predict+students+dropout+and+academic+success)
- [Kaggle Dataset](https://www.kaggle.com/datasets/thedevastator/higher-education-predictors-of-student-retention)

## 🛠️ Technologies and Libraries Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Google Colab | Development environment |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Machine learning and evaluation |

## ⚙️ Project Workflow

The project follows a supervised machine-learning workflow consisting of the following steps:

1. **Data Collection:** Loading the student dataset from the UCI repository.
2. **Data Inspection:** Understanding the dataset structure, columns, and data types.
3. **Data Cleaning:** Checking missing values and duplicate records.
4. **Exploratory Data Analysis:** Visualizing student outcome distributions, age distribution, and academic performance.
5. **Feature and Target Separation:** Separating predictor variables from the target variable.
6. **Train-Test Split:** Dividing the dataset into 80% training data and 20% testing data using stratified sampling.
7. **Data Preprocessing:**
   - One-Hot Encoding for categorical variables.
   - StandardScaler for numerical variables.
   - ColumnTransformer for combining preprocessing steps.
8. **Model Training:** Training three classification algorithms.
9. **Model Evaluation:** Evaluating predictions using classification metrics and confusion matrices.
10. **Model Comparison:** Comparing the results to identify the strongest overall model.

## 🤖 Machine Learning Algorithms

The following algorithms were implemented:

### 1. Logistic Regression
A supervised classification algorithm used to estimate the probability of different student outcome categories.

### 2. Decision Tree Classifier
A tree-based classification algorithm that makes predictions through a sequence of feature-based decisions.

### 3. Random Forest Classifier
An ensemble-learning algorithm that combines multiple decision trees to improve classification performance and generalization.

## 📈 Model Evaluation

The models were evaluated using the following performance metrics:

- Accuracy
- Precision
- Recall
- F1-Score
- Macro F1-Score
- Confusion Matrix

### Model Performance Comparison

The following results were obtained on the test dataset:

| Model | Accuracy | Weighted F1 | Macro F1 |
|---|---:|---:|---:|
| Logistic Regression | 76.84% | 76.1% | 69.7% |
| Decision Tree | 67.80% | 67.8% | 61.7% |
| Random Forest | 76.38% | 74.4% | 65.9% |

### Key Findings

- Logistic Regression achieved the highest overall accuracy of approximately **76.84%**.
- Random Forest achieved competitive performance with approximately **76.38% accuracy**.
- Decision Tree achieved approximately **67.80% accuracy**.
- The Enrolled category was the most difficult class for all three models to classify correctly.
- The results demonstrate why accuracy alone is not sufficient for evaluating an imbalanced classification problem.

**Best Overall Model: Logistic Regression**

Based on the reported accuracy, weighted F1-score, and macro F1-score, Logistic Regression performed best in this particular experiment.

## 📉 Limitations

- The dataset represents a specific higher-education institutional context.
- The target classes are imbalanced.
- The models struggle to identify the Enrolled category.
- Extensive hyperparameter tuning was not performed.
- Evaluation was based on a single stratified train-test split.
- Academic information from the first and second semesters means this experiment does not establish an admission-stage early-warning system.

## 🚀 Future Scope

The project can be improved through:

- Handling class imbalance using class weights and resampling techniques.
- Hyperparameter optimization using GridSearchCV or RandomizedSearchCV.
- Applying Stratified Cross-Validation.
- Developing early-warning models for different academic stages.
- Incorporating attendance and student engagement information.
- Applying model interpretability techniques.
- Evaluating fairness, privacy, and reliability before real-world use.

## ▶️ How to Run the Project

The project was developed using Python in Google Colab.

1. Clone or download this repository.
2. Open the project Jupyter Notebook (`.ipynb`) in Google Colab.
3. Make sure the required Python libraries are installed.
4. Run the notebook cells sequentially.
5. The notebook loads the dataset and performs preprocessing, model training, and evaluation.
6. Review the generated visualizations and model comparison results.

### Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```


## 👩‍💻 Author

**Diti Shah**

Bachelor of Computer Applications (BCA)  
Third Year  
Academic Year: 2026–2027

## 📚 References

1. Realinho, V., Machado, J., Baptista, L., & Martins, M. V. (2022). *Predicting Student Dropout and Academic Success*. Data, 7(11), 146. https://doi.org/10.3390/data7110146
2. UCI Machine Learning Repository – Predict Students' Dropout and Academic Success.
3. Kaggle – Predict Students' Dropout and Academic Success.

---

⭐ If you find this project interesting, feel free to explore the repository!
