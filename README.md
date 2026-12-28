# 🛒 SmartCart — Customer Segmentation System

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

## 📌 Project Overview

SmartCart is an end-to-end unsupervised machine learning project designed to segment e-commerce customers based on their purchasing behaviour, demographics, engagement levels and spending patterns.

The project transforms raw customer data into meaningful customer segments to support personalised marketing, customer retention and data-driven business decisions.

## 🎯 Business Problem

Generic marketing strategies fail to address the diverse needs of customers, resulting in:

- Inefficient marketing campaigns
- Missed opportunities to retain high-value customers
- Limited understanding of customer behaviour
- Difficulty identifying disengaged customers

This project addresses these challenges through machine learning-based customer segmentation.

## 📊 Dataset Overview

- Customer records: 2,240
- Original attributes: 22
- Learning type: Unsupervised Learning
- Dataset categories:
  - Customer demographics
  - Purchasing behaviour
  - Purchase frequency
  - Customer engagement
  - Customer feedback

## ⚙️ Machine Learning Workflow

```mermaid
graph TD
    A[Raw Customer Dataset] --> B[Data Cleaning]
    B --> C[Feature Engineering]
    C --> D[Exploratory Data Analysis]
    D --> E[Outlier Treatment]
    E --> F[One-Hot Encoding]
    F --> G[Feature Scaling]
    G --> H[PCA]
    H --> I[Optimal Cluster Selection]
    I --> J[K-Means Clustering]
    I --> K[Agglomerative Clustering]
    K --> L[Customer Profiling]
    L --> M[Business Insights]
```

## 🛠️ Technical Implementation

### 1. Data Preprocessing

- Missing value analysis
- Median imputation for missing income values
- Date conversion using Pandas
- Removal of redundant attributes
- Outlier treatment based on age and income

### 2. Feature Engineering

Created meaningful features to improve customer representation:

| Engineered Feature | Description |
|---|---|
| Age | Customer age derived from birth year |
| Customer_Tenure_Days | Duration of customer association relative to the latest joining date |
| Total_Spending | Combined spending across product categories |
| Total_Children | Total number of children in the household |
| Living_With | Customer household relationship category |

Additionally, education categories were consolidated to simplify customer profiling.

### 3. Exploratory Data Analysis

- Pair plots for feature relationship analysis
- Correlation heatmap
- Customer spending analysis
- Income distribution and outlier identification

### 4. Data Transformation

- One-Hot Encoding for categorical variables
- StandardScaler for feature standardisation
- Principal Component Analysis (PCA)
- Dimensionality reduction to three principal components
- Three-dimensional data visualisation

### 5. Optimal Cluster Selection

Implemented two techniques to analyse the appropriate number of clusters:

- Elbow Method using Within-Cluster Sum of Squares (WCSS)
- Automated elbow detection using KneeLocator
- Silhouette Score analysis

### 6. Clustering Algorithms

#### K-Means Clustering

- Centroid-based clustering
- Four customer clusters
- Reproducible clustering using random_state
- 3D cluster visualisation

#### Agglomerative Clustering

- Hierarchical clustering approach
- Ward linkage method
- Four customer clusters
- 3D cluster visualisation

### 7. Customer Profiling

- Cluster-wise statistical analysis
- Customer distribution across clusters
- Income and spending pattern analysis
- Identification of distinct customer behaviour patterns

## 📊 Results & Visualisations

### 1. Correlation Analysis

Explored relationships between numerical features to understand customer behaviour and spending patterns.

![Correlation Heatmap](images/correlation_heatmap.png)

### 2. Principal Component Analysis (PCA)

Applied dimensionality reduction using three principal components, retaining approximately 44.95% of the total variance.

![PCA Projection](images/pca_projection.png)

### 3. Cluster Selection

Evaluated cluster configurations using the Elbow Method (WCSS) and Silhouette Score.

![Cluster Selection](images/cluster_selection.png)

### 4. Clustering Algorithm Comparison

Implemented K-Means and Agglomerative Clustering to identify four customer segments.

| K-Means Clustering | Agglomerative Clustering |
|---|---|
| ![K-Means](images/kmeans_clusters.png) | ![Agglomerative](images/agglomerative_clusters.png) |

### 5. Customer Distribution

Analysed the distribution of customers across four clusters.

![Customer Distribution](images/customer_distribution.png)

### 6. Income and Spending Patterns

Explored customer income and spending behaviour across different segments.

![Income and Spending](images/income_spending.png)

### 🔍 Key Insights

- Identified four distinct customer segments.
- Analysed income and purchasing behaviour.
- Compared two unsupervised learning algorithms.
- Explored opportunities for personalised marketing and customer retention.

---

## 💡 Business Applications

The identified customer segments can support:

- Personalised marketing campaigns
- Customer loyalty programmes
- High-value customer identification
- Targeted discount strategies
- Customer engagement analysis
- Data-driven business decision-making

## 💻 Technical Skills Demonstrated

| Domain | Skills |
|---|---|
| Programming | Python |
| Data Analysis | Pandas, Data Manipulation |
| Data Preprocessing | Missing Values, Outlier Treatment |
| Feature Engineering | Feature Creation, Category Transformation |
| Data Visualisation | Matplotlib, Seaborn, 3D Visualisation |
| Feature Transformation | OneHotEncoder, StandardScaler |
| Dimensionality Reduction | PCA |
| Machine Learning | K-Means, Agglomerative Clustering |
| Model Evaluation | Elbow Method, WCSS, Silhouette Score |
| Business Analytics | Customer Profiling, Segmentation |

## 📁 Repository Structure

```
SmartCart-Customer-Segmentation/
│
├── data/
│   └── README.md
├── smartcart.ipynb
├── requirements.txt
├── .gitignore
└── README.md
```

## 🚀 Getting Started

Clone the repository:

```bash
git clone https://github.com/vr-anda/SmartCart-Customer-Segmentation.git
cd SmartCart-Customer-Segmentation
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Ensure the dataset path in the notebook matches the location of the CSV file.

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open `smartcart.ipynb` and execute the cells sequentially.

## 🔮 Future Improvements

- Experiment with additional PCA components
- Compare clustering algorithms using quantitative evaluation metrics
- Explore DBSCAN and Gaussian Mixture Models
- Develop an interactive customer segmentation dashboard
- Build a reusable preprocessing pipeline

## 🏁 Conclusion

This project demonstrates the application of unsupervised machine learning to a real-world e-commerce business problem, combining data preprocessing, feature engineering, dimensionality reduction, clustering and customer behaviour analysis to generate actionable business insights.
