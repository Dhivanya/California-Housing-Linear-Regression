# California Housing Price Prediction using Linear Regression

## 📌 Project Overview

This project uses the **California Housing Dataset** from Scikit-learn to predict the **Median House Value (MedHouseVal)** using the **Linear Regression** algorithm.

The project includes Exploratory Data Analysis (EDA), data visualization, model training, and performance evaluation to understand the factors that influence house prices.

---

## 🎯 Objective

* Perform Exploratory Data Analysis (EDA)
* Identify relationships between housing features
* Train a Linear Regression model
* Predict median house values
* Evaluate the model using regression metrics

---

## 📂 Dataset

* **Dataset:** California Housing Dataset
* **Source:** Scikit-learn (`sklearn.datasets.fetch_california_housing`)
* **Records:** 20,640
* **Features:** 8
* **Target Variable:** `MedHouseVal`

---

## 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Jupyter Notebook

---

## 📊 Exploratory Data Analysis (EDA)

The following analyses were performed:

* Checked dataset structure
* Checked missing values
* Generated descriptive statistics
* Plotted feature distributions using Histograms
* Created Correlation Heatmap
* Visualized relationships using Scatter Plots
* Detected outliers using Boxplots

---

## 🤖 Machine Learning Model

**Algorithm Used**

* Linear Regression

### Workflow

1. Load Dataset
2. Data Exploration
3. Data Visualization
4. Feature Selection
5. Train-Test Split
6. Model Training
7. Prediction
8. Model Evaluation

---

## 📈 Model Evaluation

The model was evaluated using:

* Mean Squared Error (MSE)
* R² Score

These metrics measure the prediction error and how well the model explains the variation in house prices.

---

## 🔍 Key Insights

* Median Income (`MedInc`) showed the strongest positive relationship with house prices.
* Geographic location (Latitude and Longitude) also influenced housing prices.
* Population and Average Occupancy contained several outliers.
* The dataset contained no missing values.

---

## 📁 Project Structure

```text
California-Housing-Linear-Regression/
│
├── California_Housing_Linear_Regression.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

---

## 🚀 How to Run the Project

1. Clone the repository.

2. Install the required libraries.

```bash
pip install -r requirements.txt
```

3. Open the notebook.

```bash
jupyter notebook California_Housing_Linear_Regression.ipynb
```

4. Run all cells sequentially.

---

## 📚 Learning Outcomes

Through this project, I learned:

* Data preprocessing
* Exploratory Data Analysis (EDA)
* Data visualization
* Correlation analysis
* Linear Regression
* Model evaluation using MSE and R² Score

---

## 👩‍💻 Author

**Dhivanya**

Electronics and Communication Engineering (ECE) Student

Aspiring Data Analyst | Machine Learning Enthusiast
