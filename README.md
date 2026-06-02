# Smart-Cart-Clustering-Sytem
Smart Cart is a customer segmentation project for an e-commerce platform. It uses unsupervised machine learning to group customers into distinct behavioral clusters based on their demographics, purchasing habits, and engagement data. The goal is to help the business better understand its customer base and tailor marketing strategies accordingly.

# 🛒 Smart Cart - Customer Segmentation

## Overview
Smart Cart is a machine learning project that performs **customer segmentation** for an e-commerce platform using clustering algorithms. By analyzing customer demographics, spending behavior, and purchase history, the project identifies distinct customer groups to enable targeted marketing and personalized experiences.

---

## 📊 Dataset
- **File:** `smartcart_customers.csv`
- **Features include:** Year of birth, income, education, marital status, purchase amounts across categories (wine, fruits, meat, fish, sweets, gold), number of children/teens, customer join date, and campaign responses.

---

## 🔧 Tech Stack
- **Language:** Python
- **Libraries:** `pandas`, `matplotlib`, `seaborn`, `scikit-learn`, `kneed`

---

## 🚀 Project Pipeline

### 1. Data Preprocessing
- Handled missing values in the `Income` column using median imputation.

### 2. Feature Engineering
- Derived `Age` from `Year_Birth`
- Computed `Customer_Tenure_Days` from the join date
- Aggregated individual category spending into `Total_Spending`
- Combined kids and teens into `Total_Children`
- Simplified `Education` into 3 levels: Undergraduate, Graduate, Postgraduate
- Simplified `Marital_Status` into `Living_With`: Partner / Alone

### 3. Outlier Removal
- Removed customers with `Age > 90` and `Income > 600,000`

### 4. Encoding & Scaling
- Applied **One-Hot Encoding** on categorical features (`Education`, `Living_With`)
- Applied **StandardScaler** for feature normalization

### 5. Dimensionality Reduction
- Used **PCA** to reduce features to 2D and 3D for visualization (~32% variance captured in 2D)

### 6. Optimal K Selection
- **Elbow Method** with `KneeLocator` to find the inflection point
- **Silhouette Score** analysis across K = 2–10
- Combined dual-axis plot to compare both metrics

### 7. Clustering
- **KMeans Clustering** (k=4)
- **Agglomerative Clustering** (k=4, Ward linkage)

### 8. Cluster Characterization
- Visualized clusters using scatter plots (Income vs Total Spending)
- Generated a **cluster summary** with mean statistics per group

---

## 📈 Results
4 customer segments were identified, differentiated primarily by income level and total spending behavior. These clusters can be used to target high-value customers, re-engage low spenders, and design loyalty programs.

---
