# SpendScape: Mapping Credit Card Usage Patterns for Targeted Marketing

A machine learning project that segments credit card customers based on their spending behavior using K-Means clustering. This analysis helps identify distinct customer groups for targeted marketing strategies.

## 📋 Table of Contents

- [Overview](#overview)
- [Dataset](#dataset)
- [Project Workflow](#project-workflow)
- [Technologies Used](#technologies-used)
- [Installation](#installation)
- [Key Findings](#key-findings)
- [Cluster Insights](#cluster-insights)
- [Evaluation Metrics](#evaluation-metrics)
- [Usage](#usage)

## 🎯 Overview

This project applies unsupervised machine learning techniques to segment credit card customers into meaningful groups based on their transaction patterns. By understanding different customer segments, businesses can:

- Design targeted marketing campaigns
- Personalize product offerings
- Improve customer retention strategies
- Optimize credit limit assignments

## 📊 Dataset

The dataset contains credit card usage data with the following features:

| Feature | Description |
|---------|-------------|
| BALANCE | Balance amount left in the account |
| BALANCE_FREQUENCY | How frequently the balance is updated |
| PURCHASES | Total purchases made |
| ONEOFF_PURCHASES | Maximum purchase done in one-go |
| INSTALLMENTS_PURCHASES | Amount of purchase done in installments |
| CASH_ADVANCE | Cash in advance given by the user |
| PURCHASES_FREQUENCY | How frequently purchases are made |
| ONEOFF_PURCHASES_FREQUENCY | Frequency of one-off purchases |
| PURCHASES_INSTALLMENTS_FREQUENCY | Frequency of installment purchases |
| CASH_ADVANCE_FREQUENCY | Frequency of cash advances |
| CASH_ADVANCE_TRX | Number of cash advance transactions |
| PURCHASES_TRX | Number of purchase transactions |
| CREDIT_LIMIT | Credit card limit |
| PAYMENTS | Amount of payments made |
| MINIMUM_PAYMENTS | Minimum amount of payments made |
| PRC_FULL_PAYMENT | Percentage of full payment made |
| TENURE | Tenure of credit card service |

## 🔄 Project Workflow

### 1. Data Preprocessing
- **Missing Value Treatment**: Imputed `MINIMUM_PAYMENTS` with mean and `CREDIT_LIMIT` with median
- **Feature Removal**: Dropped `CUST_ID` as it doesn't contribute to modeling

### 2. Exploratory Data Analysis (EDA)
- Distribution analysis using KDE plots
- Correlation heatmap to identify feature relationships

### 3. Data Transformation
- **Skewness Reduction**: Applied square root transformation to reduce data skewness (K-Means is sensitive to skewed distributions)
- **Feature Scaling**: StandardScaler to normalize features (mean=0, std=1)

### 4. Dimensionality Reduction
- **PCA (Principal Component Analysis)**: Reduced features to 2 principal components for visualization and clustering stability

### 5. Clustering
- **K-Means Algorithm**: Applied with optimal k determined using Elbow Method
- **Yellowbrick**: Used for automated hyperparameter tuning and visualization

### 6. Evaluation & Interpretation
- Silhouette Score and Davies-Bouldin Index for cluster quality assessment
- Mapped clusters back to original features for business interpretation

## 🛠 Technologies Used

- **Python 3.x**
- **pandas** - Data manipulation
- **numpy** - Numerical operations
- **matplotlib** - Data visualization
- **seaborn** - Statistical visualization
- **scikit-learn** - Machine learning algorithms
- **yellowbrick** - ML visualization and model selection

## 📦 Installation

1. Clone the repository:
```bash
git clone https://github.com/yourusername/spendscape-customer-segmentation.git
cd spendscape-customer-segmentation
```

2. Install required packages:
```bash
pip install pandas numpy matplotlib seaborn scikit-learn yellowbrick
```

3. Run the Jupyter notebook:
```bash
jupyter notebook CustomerSegmentation.ipynb
```

## 🔍 Key Findings

### Optimal Number of Clusters
Using the Elbow Method with Yellowbrick's KElbowVisualizer, the optimal number of clusters was determined by analyzing the distortion (WCSS) across k values from 2 to 20.

### Why Yellowbrick?
Yellowbrick automates the process of:
- Running clustering models with different k values
- Computing evaluation metrics
- Generating visual plots (Elbow and Silhouette)
- Highlighting optimal cluster numbers

## 👥 Cluster Insights

| Cluster | Name | Characteristics |
|---------|------|-----------------|
| **0** | Smallest Spenders | Lowest credit limit, minimal purchases, largest customer group |
| **1** | Medium Spenders | Second highest purchases, moderate payment behavior |
| **2** | Big Spenders | High-value purchases, above-average credit limit, small group |
| **3** | Cash Advance Users (Low Payments) | Frequent cash advances, minimal payments |
| **4** | Small Spenders | Low balances and credit limits |
| **5** | Cash Advance Users (High Payments) | Highest credit limits, most cash advances, large payments, frugal on purchases |

## 📈 Evaluation Metrics

| Metric | Description | Interpretation |
|--------|-------------|----------------|
| **Davies-Bouldin Index** | Measures cluster separation | Lower is better |
| **Silhouette Score** | Measures cluster cohesion and separation | Range: -1 to 1, higher is better |

## 🚀 Usage

1. Place your dataset as `Dataset.csv` in the project directory
2. Open and run `CustomerSegmentation.ipynb`
3. The notebook will:
   - Load and preprocess the data
   - Perform EDA and visualizations
   - Apply K-Means clustering
   - Generate cluster assignments and insights

## 📁 Project Structure

```
SpendScape/
├── CustomerSegmentation.ipynb    # Main analysis notebook
├── Dataset.csv                   # Credit card usage data
└── README.md                     # Project documentation
```

## 📝 Business Applications

1. **Targeted Marketing**: Design campaigns specific to each cluster's behavior
2. **Product Recommendations**: Offer relevant credit products based on spending patterns
3. **Risk Assessment**: Identify high-risk customers (e.g., heavy cash advance users with low payments)
4. **Credit Limit Optimization**: Adjust limits based on customer segment behavior
5. **Customer Retention**: Create loyalty programs for high-value customer segments



