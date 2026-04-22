# 📊 Customer Spending Analysis & Prediction (Data Science Project)

This project explores customer purchasing behavior in the **electronics domain** using a complete data science pipeline — from data preprocessing to predictive modeling and clustering.

---

## 🚀 Project Overview

The goal of this project is to:

* Analyze customer demographics and purchasing patterns
* Perform exploratory data analysis (EDA)
* Build machine learning models to predict customer spending
* Apply clustering techniques to segment customers

---

## 📁 Project Structure

```id="w0z9jm"
.
├── ids project.ipynb     # Main Jupyter Notebook
├── electronics.json      # Dataset (input data)
├── README.md
```

---

## 🧠 Workflow

### 1️⃣ Data Acquisition & Preprocessing

* Loaded dataset from JSON file
* Handled missing values
* Cleaned and formatted data
* Converted date fields to proper format

---

### 2️⃣ Exploratory Data Analysis (EDA)

* Univariate analysis of features:

  * Age
  * Purchase Amount
  * Purchase Frequency
  * Brand Affinity Score
* Visualization using:

  * Matplotlib
  * Seaborn

---

### 3️⃣ Feature Engineering

* Encoding categorical variables
* Preparing dataset for machine learning models
* Handling datetime features

---

### 4️⃣ Predictive Modeling

#### 📈 Regression Models

* Linear Regression used to predict:

  * **Average Spending Per Purchase**

#### 📊 Evaluation Metrics

* Mean Absolute Error (MAE)
* Mean Squared Error (MSE)
* R² Score

---

### 5️⃣ Clustering (Customer Segmentation)

* Applied clustering techniques on categorical data
* Used Label Encoding for preprocessing
* Grouped customers based on behavior patterns

---

## 🛠️ Technologies Used

* **Python**
* **Pandas**
* **NumPy**
* **Matplotlib**
* **Seaborn**
* **Scikit-learn**
* **Jupyter Notebook**

---

## 📌 Key Features

* 📊 End-to-end data science workflow
* 🔍 Insightful data visualizations
* 🤖 Predictive modeling using regression
* 🧩 Customer segmentation via clustering
* 🧹 Data cleaning and preprocessing

---

## 📈 Insights (Example)

* Customer spending correlates with:

  * Purchase frequency
  * Income level
  * Brand affinity
* Different customer segments exhibit distinct purchasing behaviors

---

## 🚧 Limitations

* Dataset size and quality may affect model accuracy
* Basic models used (can be improved with advanced techniques)
* Limited feature engineering

---

## 🚀 Future Improvements

* Use advanced models (Random Forest, XGBoost)
* Perform hyperparameter tuning
* Add data normalization and scaling
* Improve clustering with K-Means / DBSCAN
* Deploy model as a web app

---

## 👨‍💻 Author

**Muhammad Saif Murtaza**
FAST-NUCES

---

## 📜 License

This project is open-source and available under the MIT License.
