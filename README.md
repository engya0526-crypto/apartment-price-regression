# 🏠 Apartment Price Regression

A machine learning project to predict apartment prices using regression techniques, with a full preprocessing pipeline built in Python and scikit-learn.

---

## 📌 Problem Statement

Given a dataset of apartments with features like size, location, number of bedrooms/bathrooms, furnishing status, and parking availability — the goal is to **predict the apartment price** (a continuous value), making this a **Regression** problem.

---

## 📂 Dataset

| Feature | Description |
|---|---|
| `Size_sqm` | Apartment size in square meters |
| `Bedrooms` | Number of bedrooms |
| `Bathrooms` | Number of bathrooms |
| `Distance_to_Center_km` | Distance to city center |
| `Location_Type` | Type of location (e.g., urban, suburban) |
| `Furnishing_Status` | Furnished / Semi / Unfurnished |
| `Parking` | Parking availability |
| `Price` | 🎯 Target variable |

- Total Samples: **2000**
- Features used after cleaning: **13**

---

## ⚙️ Preprocessing Pipeline

### 1️⃣ Train-Test Split
- 80% Training / 20% Testing
- `random_state=1` for reproducibility

### 2️⃣ Handle Missing Values
- **Numerical columns** → filled with **Median** (robust to outliers)
- **Categorical columns** → filled with **Mode**

### 3️⃣ Remove Outliers (Train Only)
- Used **IQR (Interquartile Range)** method
- Removed values outside `[Q1 - 1.5×IQR, Q3 + 1.5×IQR]`

### 4️⃣ Encoding
- Applied **One-Hot Encoding** to categorical features
- Used `handle_unknown='ignore'` to handle unseen categories in test data

### 5️⃣ Scaling
- Applied **StandardScaler** to numerical features
- Fitted on train set only → transformed both train and test

---

## 🛠️ Tech Stack

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-orange?logo=scikit-learn)
![Pandas](https://img.shields.io/badge/Pandas-Data-green?logo=pandas)
![NumPy](https://img.shields.io/badge/NumPy-Array-blue?logo=numpy)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-red)

---

## 🚀 How to Run

```bash
# 1. Clone the repo
git clone https://github.com/engya0526-crypto/apartment-price-regression.git

# 2. Install dependencies
pip install pandas numpy scikit-learn matplotlib openpyxl

# 3. Open the notebook
jupyter notebook Regression_project_Final.ipynb
```

---

## 👤 Author

**engya0526-crypto**  
[GitHub Profile](https://github.com/engya0526-crypto)
