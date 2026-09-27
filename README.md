# 🏠 House Price Prediction

A beginner-friendly machine learning project that predicts house prices using regression algorithms and provides an interactive web application built with Streamlit.

## 📌 Project Overview

House price prediction is a supervised machine learning regression problem.

In this project, house information such as:

* Area
* Number of bedrooms
* Number of bathrooms
* Number of stories
* Parking spaces
* Main road access
* Guest room
* Basement
* Air conditioning
* Preferred area
* Furnishing status

is used to train machine learning models that predict the estimated price of a house.

The project includes both a Jupyter/Google Colab notebook for machine learning experimentation and a Streamlit application for making predictions through a web interface.

---

## 🎯 Objectives

* Understand a real-world regression problem
* Perform exploratory data analysis
* Preprocess numerical and categorical data
* Train multiple regression models
* Compare model performance
* Save the trained machine learning model
* Build an interactive prediction application using Streamlit

---

## 🛠️ Technologies Used

| Technology   | Purpose                 |
| ------------ | ----------------------- |
| Python       | Programming             |
| Pandas       | Data processing         |
| NumPy        | Numerical operations    |
| Matplotlib   | Data visualization      |
| Scikit-learn | Machine learning        |
| Joblib       | Model serialization     |
| Streamlit    | Web application         |
| Google Colab | Model development       |
| VS Code      | Application development |
| Git & GitHub | Version control         |

---

## 🤖 Machine Learning Models

The project experiments with the following regression algorithms:

1. Linear Regression
2. Decision Tree Regressor
3. Random Forest Regressor

The models are compared using:

* MAE — Mean Absolute Error
* RMSE — Root Mean Squared Error
* R² Score

---

## 📊 Project Workflow

```text
Dataset
   ↓
Data Exploration
   ↓
Data Cleaning
   ↓
Feature Selection
   ↓
Categorical Encoding
   ↓
Train/Test Split
   ↓
Train ML Models
   ↓
Evaluate Models
   ↓
Select/Save Model
   ↓
Streamlit Application
   ↓
House Price Prediction
```

---

## 📂 Project Structure

```text
house_price_prediction/
│
├── data/
│   └── Housing.csv
│
├── models/
│   └── house_price_model.pkl
│
├── notebooks/
│   └── House_Price_Prediction.ipynb
│
├── app.py
├── requirements.txt
├── README.md
└── .gitignore
```

---

## 🚀 Installation

Clone the repository:

```bash
git clone https://github.com/goudalija44-cloud/house-price-prediction.git
```

Move into the project directory:

```bash
cd house-price-prediction
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

Install the required packages:

```bash
pip install -r requirements.txt
```

---

## ▶️ Run the Application

Start the Streamlit application:

```bash
streamlit run app.py
```

The application will open in your browser.

---

## 🖥️ Application Screenshots

### Home Page

Add your screenshot here:

```text
screenshots/home.png
```

![House Price Predictor](screenshots/home.png)

### Prediction Result

Add another screenshot here:

```text
screenshots/prediction.png
```

![Prediction Result](screenshots/prediction.png)

---

## 📓 Machine Learning Notebook

The complete machine learning workflow is available in:

```text
notebooks/House_Price_Prediction.ipynb
```

The notebook contains:

* Dataset exploration
* Data preprocessing
* Data visualization
* Model training
* Model evaluation
* Model comparison
* House price prediction
* Model saving

---

## 📈 Results

The trained models are evaluated using MAE, RMSE and R².

The actual scores obtained during experimentation are included in the notebook.

> Model performance depends on the dataset, preprocessing steps and model configuration. This project is intended as an educational machine learning project rather than a professional real-estate valuation system.

---

## 🔮 Future Improvements

* Hyperparameter tuning
* Cross-validation
* Additional feature engineering
* Improved UI/UX
* Interactive data visualizations
* Model deployment
* Support for additional datasets
* Better error handling and input validation

---

## 👩‍💻 Author

**Shubhashree R. Gouda**

GitHub: `https://github.com/goudalija44-cloud`

---

## ⭐ If you found this project useful

Feel free to explore the repository, use the code for learning, or suggest improvements.
