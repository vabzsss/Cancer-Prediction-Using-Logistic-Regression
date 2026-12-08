# Cancer Prediction Using Logistic Regression

## 📌 Project Overview

Cancer Prediction Using Logistic Regression is a Machine Learning project developed using Python to predict whether a tumor is **Benign (Non-Cancerous)** or **Malignant (Cancerous)** based on medical diagnostic features.

The project uses Logistic Regression, a supervised Machine Learning classification algorithm, to analyze tumor-related data and classify cases into two categories.

The project includes Exploratory Data Analysis (EDA), data preprocessing, data visualization, feature analysis, model training, and performance evaluation.

## 🎯 Objectives

- Predict whether a tumor is benign or malignant.
- Apply Logistic Regression for binary classification.
- Analyze medical diagnostic features.
- Perform data cleaning and preprocessing.
- Evaluate classification model performance.

## ✨ Key Features

### 1. Data Preprocessing
- Handle missing values.
- Check and remove duplicate records.
- Encode categorical variables if required.
- Perform feature scaling where necessary.
- Prepare data for model training.

### 2. Exploratory Data Analysis (EDA)
- Analyze the distribution of tumor classifications.
- Visualize relationships between different medical features.
- Perform correlation analysis.
- Identify important features affecting predictions.
- Understand patterns in the dataset.

### 3. Machine Learning Model
- Implement Logistic Regression.
- Split the dataset into training and testing sets.
- Train the classification model.
- Predict tumor classifications using test data.

### 4. Model Evaluation
Evaluate the model using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- ROC Curve and AUC (if implemented)

## 🛠️ Technologies Used

**Programming Language**
- Python

**Libraries**
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

**Machine Learning Algorithm**
- Logistic Regression

**Development Tools**
- Jupyter Notebook
- VS Code
- Git & GitHub

## 📊 Dataset

The project can use the Breast Cancer Wisconsin Diagnostic Dataset.

The dataset contains numerical features extracted from digitized images of breast mass samples.

Some important features include:

| Feature | Description |
|---|---|
| Radius | Mean distance from center to perimeter points |
| Texture | Variation in gray-scale values |
| Perimeter | Tumor boundary measurement |
| Area | Tumor area |
| Smoothness | Local variation in radius lengths |
| Compactness | Perimeter-related compactness measurement |
| Concavity | Severity of concave portions |
| Symmetry | Tumor shape symmetry |
| Diagnosis | Benign (B) or Malignant (M) |

**Target Variable:** Diagnosis

- B = Benign
- M = Malignant

## 🔄 Project Workflow

1. Import required Python libraries.
2. Load the breast cancer dataset.
3. Understand the dataset structure.
4. Perform Exploratory Data Analysis.
5. Clean and preprocess the data.
6. Analyze feature correlations.
7. Select relevant features.
8. Split the dataset into training and testing sets.
9. Apply feature scaling if required.
10. Train the Logistic Regression model.
11. Evaluate model performance.
12. Predict tumor classifications.

## 🤖 Logistic Regression

Logistic Regression is a supervised Machine Learning algorithm used for classification problems.

In this project, Logistic Regression estimates the probability of a tumor belonging to a particular class and classifies it as benign or malignant based on a decision threshold.

## 📈 Expected Outcome

The trained model predicts whether a tumor is benign or malignant based on the input diagnostic features.

The project demonstrates the application of Machine Learning classification techniques in medical data analysis.

**Note:** This project is developed for educational purposes and is not intended for actual medical diagnosis.

## 📂 Project Structure

```text
Cancer-Prediction-Using-Logistic-Regression/
│
├── dataset/
│   └── breast_cancer.csv
│
├── notebooks/
│   └── cancer_prediction.ipynb
│
├── README.md
├── requirements.txt
└── .gitignore
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone <your-repository-url>
cd Cancer-Prediction-Using-Logistic-Regression
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Run Jupyter Notebook

```bash
jupyter notebook
```

Open `cancer_prediction.ipynb` and execute the notebook cells.

## 🚀 Future Enhancements

- Develop a web-based prediction interface.
- Integrate additional classification algorithms for comparison.
- Improve model performance through hyperparameter tuning.
- Deploy the model using Flask or Streamlit.

## 👨‍💻 Contributors

Developed as a Machine Learning project.

## 📄 License

This project is developed for educational and learning purposes.
