# 🏠 House Price Prediction using Linear Regression

## 📌 Project Overview

This project focuses on predicting house sale prices using **Linear Regression**, a supervised machine learning algorithm.

The main objective is to practice the fundamental machine learning workflow, including Exploratory Data Analysis (EDA), data preprocessing, feature selection, model training, and model evaluation.

## 📊 Dataset

- **Dataset:** Ames Housing Dataset
- **Source:** [Kaggle – House Prices Dataset](https://www.kaggle.com/datasets/lespin/house-prices-dataset)
- **Target Variable:** `SalePrice`
- **Training Dataset:** 1,460 rows and 81 columns

The dataset contains information about residential properties in Ames, Iowa, USA.

## 🛠️ Technologies & Libraries

- Python 3.12
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## ⚙️ Project Workflow

1. **Data Loading:** Imported the dataset using Pandas.
2. **Exploratory Data Analysis (EDA):** Explored dataset structure, distributions, missing values, and feature relationships.
3. **Feature Selection:** Selected relevant numerical and categorical features.
4. **Data Preprocessing:**
   - Handled missing values using median and mode imputation.
   - Applied One-Hot Encoding to categorical features.
5. **Train-Validation Split:** Divided the training data into 80% training and 20% validation sets.
6. **Model Training:** Implemented Linear Regression using Scikit-learn.
7. **Model Evaluation:** Evaluated predictions using MAE, MSE, RMSE, and R².

## 📈 Model Evaluation

The Linear Regression model achieved the following results on the validation dataset:

| Evaluation Metric | Result |
|---|---:|
| Mean Absolute Error (MAE) | 21,001.43 |
| Mean Squared Error (MSE) | 1,164,993,489.90 |
| Root Mean Squared Error (RMSE) | 34,132.00 |
| R² Score | 0.8481 |

**R² Score: 84.81%**

The model explains approximately 84.81% of the variation in house sale prices in the validation dataset.

## 📁 Project Structure

```text
House-price-prediction/
│
├── archive/
│
├── Dataset/
│   └── Raw Data/
│       ├── sample_submission.csv
│       ├── test.csv
│       └── train.csv
│
├── Notebook/
│   └── house_prediction_notebook.ipynb
│
├── .gitignore
└── README.md
```

## 🚀 How to Run the Project

### 1. Clone the repository

```bash
git clone https://github.com/saimkabirdev-svg/House-price-prediction.git
```

### 2. Navigate to the project directory

```bash
cd House-price-prediction
```

### 3. Install the required libraries

```bash
py -3.12 -m pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```

### 4. Launch Jupyter Notebook

```bash
py -3.12 -m notebook
```

### 5. Open the notebook

Navigate to the `Notebook` folder and open `house_prediction_notebook.ipynb`.

## 🎯 Learning Outcomes

Through this project, I practiced:

- Exploring and understanding a real-world dataset.
- Selecting numerical and categorical features.
- Handling missing values.
- Applying One-Hot Encoding.
- Splitting data into training and validation sets.
- Implementing Linear Regression using Scikit-learn.
- Evaluating regression models using different performance metrics.

## 🔮 Future Scope

This project establishes a foundation in supervised machine learning and regression.

Possible future improvements include experimenting with additional features and exploring other regression algorithms.

## 👨‍💻 Author

**Muhammad Saim**

- GitHub: [saimkabirdev-svg](https://github.com/saimkabirdev-svg)
- Project Repository: [House Price Prediction](https://github.com/saimkabirdev-svg/House-price-prediction)

---

*Built as part of my journey toward becoming a Machine Learning Engineer.*