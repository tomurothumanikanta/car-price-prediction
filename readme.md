# 🚗 Ford Car Price Prediction

A Machine Learning project that predicts the price of Ford cars based on features such as model, year, transmission, mileage, fuel type, tax, MPG, and engine size.

The project includes Exploratory Data Analysis (EDA), categorical feature encoding, feature scaling, Linear Regression, and model evaluation using R² and Adjusted R².

## 📌 Project Overview

The goal of this project is to build a regression model that can estimate the price of a Ford car based on its characteristics.

The dataset contains information about Ford cars, including their technical specifications and prices.

## 📊 Features Used

The following features are used to predict the car price:

* `model` – Ford car model
* `year` – Manufacturing year
* `transmission` – Type of transmission
* `mileage` – Car mileage
* `fuelType` – Type of fuel
* `tax` – Vehicle tax
* `mpg` – Miles per gallon
* `engineSize` – Engine size

### Target Variable

* `price` – Price of the Ford car

## 🔍 Exploratory Data Analysis

The project performs EDA to understand the relationship between car features and price.

Visualizations include:

* Price distribution histogram
* Correlation heatmap
* Year vs. price boxplot
* Mileage vs. price scatter plot
* Engine size vs. price boxplot
* Transmission vs. price analysis
* Fuel type vs. price boxplot
* Car model vs. price analysis

## 🧹 Data Preprocessing

The following preprocessing techniques were explored:

### One-Hot Encoding

Categorical features such as:

* Model
* Transmission
* Fuel Type

are converted into numerical columns using One-Hot Encoding.

### Label Encoding

Label Encoding was also implemented for categorical variables to convert them into numerical values.

### Feature Scaling

`StandardScaler` is used to standardize numerical features.

The numerical features include:

* Year
* Mileage
* Tax
* MPG
* Engine Size

## 🤖 Machine Learning Model

### Linear Regression

Linear Regression is used as the main regression algorithm to predict car prices.

The dataset is divided into:

* **80% Training Data**
* **20% Testing Data**

The model is trained using the training dataset and evaluated on the test dataset.

## 📈 Model Evaluation

The model is evaluated using:

### R² Score

R² measures how well the model explains the variation in car prices.

### Adjusted R² Score

Adjusted R² considers the number of predictors in the model and provides a more adjusted measure of model performance.

The project calculates both metrics for the trained Linear Regression model.

## 🛠️ Technologies Used

* Python
* NumPy
* Pandas
* Matplotlib
* Seaborn
* Scikit-learn
* Jupyter Notebook

## 📁 Project Structure

```text
Ford-Car-Price-Prediction/
│
├── car.ipynb
├── ford.csv
└── README.md
```

## ⚙️ Installation

Clone the repository:

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

Go to the project directory:

```bash
cd Ford-Car-Price-Prediction
```

Install the required libraries:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```

## ▶️ Run the Project

Start Jupyter Notebook:

```bash
jupyter notebook
```

Then open:

```text
car.ipynb
```

Run the cells sequentially to perform data analysis, preprocessing, model training, and evaluation.

## 🔄 Machine Learning Workflow

```text
Ford Car Dataset
       ↓
Data Loading
       ↓
Data Inspection
       ↓
Exploratory Data Analysis
       ↓
Missing Value Checking
       ↓
Categorical Encoding
       ↓
Feature Scaling
       ↓
Train-Test Split
       ↓
Linear Regression
       ↓
Prediction
       ↓
R² Score
       ↓
Adjusted R² Score
```

## 📚 Dataset

The project uses a Ford car price dataset containing information about Ford vehicles and their prices.

The notebook loads the dataset as:

```python
df = pd.read_csv("ford.csv")
```

## ⚠️ Disclaimer

This project is created for educational and machine learning practice purposes. The predicted prices should not be considered official market valuations.

## 👨‍💻 Author

**Tomurothu manikanta**

## ⭐ Support

If you found this project useful, consider giving the repository a ⭐ on GitHub.
