# Customer Segmentation using K-Means Clustering

## 📌 Project Overview
This project demonstrates Customer Segmentation using the K-Means Clustering algorithm. The objective is to group retail store customers based on their purchasing behavior using features such as Annual Income and Spending Score. Customer segmentation helps businesses understand different customer groups and create targeted marketing strategies.

## 🎯 Objectives
- Load and explore customer data.
- Perform data preprocessing and feature scaling.
- Determine the optimal number of clusters using the Elbow Method.
- Apply the K-Means Clustering algorithm.
- Visualize customer segments.
- Analyze cluster characteristics.
- Predict the cluster for a new customer.

## 🛠 Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-Learn
- Google Colab

## 📂 Dataset
The project uses the Mall Customers Dataset, which contains the following attributes:

- CustomerID
- Gender
- Age
- Annual Income (k$)
- Spending Score (1-100)

## ⚙️ Project Workflow

### 1. Data Loading
- Import dataset using Pandas.
- Display dataset structure and basic information.

### 2. Data Exploration
- Check dataset dimensions.
- Inspect column names and data types.
- Identify missing values.

### 3. Feature Selection
Selected features:
- Annual Income (k$)
- Spending Score (1-100)

### 4. Feature Scaling
- Applied StandardScaler to normalize the data.
- Improved clustering performance.

### 5. Elbow Method
- Determined the optimal number of clusters.
- Selected K = 5 based on the elbow point.

### 6. K-Means Clustering
- Trained the K-Means model.
- Assigned cluster labels to customers.

### 7. Cluster Visualization
- Visualized customer groups using scatter plots.
- Displayed cluster centroids.

### 8. Cluster Analysis
Calculated average:
- Age
- Annual Income
- Spending Score

for each cluster.

### 9. New Customer Prediction
Predicted the cluster of a new customer using:
- Annual Income
- Spending Score

## 📊 Customer Segments

### Cluster 0 – Regular Customers
Customers with moderate income and spending patterns.

### Cluster 1 – Premium Customers
Customers with high income and high spending scores.

### Cluster 2 – Target Customers
Customers with lower income but high spending behavior.

### Cluster 3 – Potential Customers
Customers with high income but relatively lower spending.

### Cluster 4 – Budget Customers
Customers with low income and low spending scores.

## 📈 Results
- Successfully segmented customers into five clusters.
- Identified different customer behavior patterns.
- Generated useful business insights.
- Predicted customer categories using the trained model.

## 📌 Conclusion
K-Means Clustering was successfully implemented to segment retail store customers based on Annual Income and Spending Score. The model grouped customers into meaningful clusters that can help businesses improve marketing strategies, customer targeting, and customer relationship management.