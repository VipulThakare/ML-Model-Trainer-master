# ML-Model-Trainer-master
A no-code Machine Learning web application built with Python and Streamlit that allows users to upload CSV datasets, select ML algorithms, train models, evaluate performance using accuracy and classification reports, and download trained models for future use.
# 🧠 ML Model Trainer – No-Code Machine Learning Platform

## 📌 Project Overview

ML Model Trainer is a Python-based web application developed using Streamlit that allows users to train Machine Learning models without writing complex code.

Users can upload their own CSV datasets, select a target column, choose a Machine Learning algorithm, train the model, view its accuracy, and download the trained model for future use.

The application is designed to make Machine Learning easier and more accessible for students, beginners, and data science enthusiasts.

## 🚀 Features

- 📂 **Dataset Upload:** Upload CSV datasets directly from your computer.
- 🎯 **Target Selection:** Select the target column for prediction.
- 🤖 **Multiple ML Algorithms:** Choose from different Machine Learning algorithms.
- ⚙️ **Automatic Label Encoding:** Converts categorical data into numerical values.
- 🧠 **Model Training:** Train Machine Learning models using training datasets.
- 📊 **Model Evaluation:** Calculate model accuracy and classification reports.
- 💾 **Model Saving:** Automatically save trained models in `.pkl` format.
- 📥 **Model Download:** Download trained models for future use.

## 🤖 Supported Machine Learning Algorithms

1. Logistic Regression
2. Decision Tree Classifier
3. Random Forest Classifier

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core Programming Language |
| Streamlit | Web Application Interface |
| Pandas | Dataset Handling |
| Scikit-learn | Machine Learning Algorithms |
| Joblib | Model Saving |
| NumPy | Numerical Computing |

## 📂 Project Structure

```text
ML-Model-Trainer/
│
├── app.py                 # Streamlit application
├── model_trainer.py       # Model training and evaluation
├── utils.py               # Utility module
├── requirements.txt       # Project dependencies
│
├── models/                # Saved trained models
│   └── *.pkl
│
├── uploads/               # Dataset upload directory
│
└── README.md              # Project documentation
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Navigate to the Project Directory

```bash
cd ML-Model-Trainer
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

### 4. Activate the Virtual Environment

**Windows:**
```bash
venv\Scripts\activate
```

**Linux / macOS:**
```bash
source venv/bin/activate
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

### 6. Run the Application

```bash
streamlit run app.py
```

The application will open in your web browser.

## 🔄 How It Works

1. Open the ML Model Trainer application.
2. Upload a dataset in CSV format.
3. Preview the uploaded dataset.
4. Select the target column.
5. Choose a Machine Learning algorithm.
6. Click on the **Train Model** button.
7. The application splits the dataset into training and testing sets.
8. The selected algorithm trains on the dataset.
9. View the model accuracy.
10. Download the trained model as a `.pkl` file.

## 📊 Model Evaluation

The application uses Scikit-learn evaluation techniques, including:

- Accuracy Score
- Classification Report

The dataset is divided into 80% training data and 20% testing data.

## 🔮 Future Enhancements

- Add more Machine Learning algorithms.
- Implement data visualization and performance charts.
- Add missing-value handling and advanced preprocessing.
- Introduce hyperparameter tuning.
- Add model comparison functionality.
- Develop a prediction interface for new datasets.
- Integrate Flask or FastAPI for model deployment.

## 🎯 Project Objective

The main objective of this project is to simplify the Machine Learning model training process through an easy-to-use web interface. It helps users experiment with different algorithms and understand basic model training and evaluation without requiring extensive programming knowledge.

## 👨‍💻 Author

**Vipul Thakare**

B.Tech – Computer Science Engineering (Data Science)

G.H. Raisoni College of Engineering and Management, Jalgaon

GitHub: [Vipul Thakare](https://github.com/)

---

⭐ If you find this project useful, consider giving it a star!
