# 🛍️ Customer Behavior Analysis Using K-Means Clustering

## 📌 Project Overview

This project demonstrates the application of **Machine Learning (Unsupervised Learning)** to segment retail customers based on their purchasing behavior. By applying the **K-Means Clustering** algorithm, customers are grouped into meaningful segments using demographic and transactional features, enabling businesses to understand customer profiles and develop targeted marketing strategies.

The project covers the complete data analytics workflow, including **data preprocessing, exploratory data analysis (EDA), feature scaling, clustering, visualization, and business insight generation**.

---

## 🎯 Project Objectives

- Analyze customer purchasing behavior using retail transaction data.
- Perform comprehensive **Exploratory Data Analysis (EDA)**.
- Clean and preprocess data for machine learning.
- Apply **K-Means Clustering**, an **Unsupervised Machine Learning** algorithm.
- Identify customer segments based on purchasing characteristics.
- Generate actionable business insights for personalized marketing.

---

## 📂 Dataset Information

- **Dataset Name:** Customer Shopping Dataset
- **Total Records:** 50,000
- **Total Features:** 10
- **Dataset Type:** Retail Customer Transactions

### Dataset Features

| Feature | Description |
|----------|-------------|
| Invoice No | Unique transaction identifier |
| Customer ID | Unique customer identifier |
| Gender | Customer gender |
| Age | Customer age |
| Category | Purchased product category |
| Quantity | Number of items purchased |
| Price | Purchase amount |
| Payment Method | Payment mode |
| Invoice Date | Purchase date |
| Shopping Mall | Mall where purchase occurred |

---

# 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook
- Excel Power Query

---

# 📚 Machine Learning Concepts

### 🔹 Unsupervised Learning

Unsupervised Learning identifies hidden structures and relationships within unlabeled data. Since no target variable exists, the algorithm automatically discovers customer groups based on similarities.

### 🔹 K-Means Clustering

K-Means is a centroid-based clustering algorithm that partitions customers into distinct groups by minimizing the distance between customers and their assigned cluster centroid.

### 🔹 Feature Scaling

Numerical features were standardized using **StandardScaler** to ensure each feature contributed equally during clustering.

---

# 📊 Exploratory Data Analysis (EDA)

The following analyses were performed:

- Dataset Overview
- Missing Value Analysis
- Duplicate Record Check
- Statistical Summary
- Age Distribution
- Gender Distribution
- Product Category Analysis
- Payment Method Analysis
- Shopping Mall Analysis
- Price Distribution
- Quantity Distribution

---

# ⚙️ Machine Learning Workflow

```
Raw Dataset
      │
      ▼
Data Cleaning (Excel Power Query)
      │
      ▼
Exploratory Data Analysis (EDA)
      │
      ▼
Feature Selection
      │
      ▼
Feature Scaling (StandardScaler)
      │
      ▼
Elbow Method
      │
      ▼
K-Means Clustering
      │
      ▼
Customer Segmentation
      │
      ▼
Cluster Interpretation
      │
      ▼
Business Recommendations
```

---

# 📈 Features Used for Clustering

The following numerical features were selected:

- Age
- Quantity
- Price

These features were standardized before training the K-Means model.

---

# 📷 Project Visualizations

## 🔹 Elbow Method

*Determines the optimal number of clusters using the Within-Cluster Sum of Squares (WCSS).*

<p align="center">
  <img src="images/elbow_method.png" width="700">
</p>

---

## 🔹 Customer Segmentation

*Visualization showing the distribution of customers across different clusters.*

<p align="center">
  <img src="images/customer_segments.png" width="700">
</p>

---

## 🔹 Cluster Summary

*Summary statistics of each customer cluster including average age, spending, quantity purchased, and dominant characteristics.*

<p align="center">
  <img src="images/cluster_summary.png" width="900">
</p>

---

# 👥 Customer Segments

| Cluster | Customer Segment | Characteristics |
|----------|------------------|-----------------|
| 0 | Premium Shoppers | High spending and high purchase quantity |
| 1 | Senior Regular Customers | Older customers with moderate spending |
| 2 | Young Budget Customers | Younger customers with lower spending |
| 3 | Young Frequent Buyers | Younger customers purchasing multiple items |
| 4 | Senior Budget Customers | Older customers with lower purchase values |

---

# 📊 Business Insights

- Premium Shoppers contribute the highest revenue and are suitable for VIP programs and premium product recommendations.
- Young Budget Customers are price-sensitive and respond well to promotional offers and discounts.
- Young Frequent Buyers provide opportunities for cross-selling and bundle offers.
- Senior Regular Customers exhibit stable purchasing behavior and are ideal candidates for loyalty programs.
- Senior Budget Customers prefer affordable products and value-driven promotions.

---

# 💼 Business Impact

This customer segmentation model helps businesses:

- Improve customer understanding
- Enable personalized marketing campaigns
- Increase customer retention
- Optimize promotional strategies
- Support data-driven business decisions
- Identify high-value customer groups

---

# 📁 Project Structure

```
Customer-Behavior-KMeans-Clustering
│
├── 📄 Customer Shopping Data.xlsx
├── 📓 Customer Behaviour Using K-Means Clustering.ipynb
├── 📄 README.md
│
├── images
│   ├── elbow_method.png
│   ├── customer_segments.png
│   └── cluster_summary.png
│
└── requirements.txt
```

