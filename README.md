Mall Customer Segmentation Project
Project Overview
This project aims to analyze and segment customers of a mall based on their demographic and spending data. By applying Unsupervised Machine Learning techniques, specifically K-Means Clustering, we identify distinct groups of customers to help the mall develop better-targeted marketing strategies.

Dataset
The project uses the mall.csv dataset, which contains 200 records with the following features:

CustomerID: Unique ID assigned to the customer.

Gender: Gender of the customer.

Age: Age of the customer.

Annual Income (k$): Annual income of the customer in thousands of dollars.

Spending Score (1-100): Score assigned by the mall based on customer behavior and spending nature.

Key Analysis Steps
The project follows a comprehensive data science workflow:

1. Exploratory Data Analysis (EDA)
Univariate Analysis: Analyzing distributions of individual variables like Age and Annual Income.

Bivariate Analysis: Examining relationships between pairs of variables (e.g., Annual Income vs. Spending Score).

Multivariate Analysis: Using heatmaps and pair plots to see correlations across all features.

2. K-Means Clustering
We implemented three levels of clustering:

Univariate Clustering: Grouping based on single features (e.g., Annual Income).

Bivariate Clustering: Grouping based on two features, such as Annual Income and Spending Score.

Multivariate Clustering: Grouping based on all available numerical features after scaling.

3. Finding Optimal Clusters
The Elbow Method was used to determine the optimal number of clusters by plotting the Inertia (WCSS) against the number of clusters.

Technologies Used
Python: Core programming language.

Pandas: Data manipulation and analysis.

Seaborn & Matplotlib: Data visualization.

Scikit-Learn: Machine learning library for K-Means and StandardScaler.

How to Run
Ensure you have the mall.csv file in your directory.

Install required libraries:

Bash
pip install pandas seaborn matplotlib scikit-learn
Open project.ipynb in Jupyter Notebook or VS Code and run all cells.

Results
The project successfully identifies clear customer segments, such as:

Target Group: High Income, High Spending Score.

Sensible Group: High Income, Low Spending Score.

Careless Group: Low Income, High Spending Score.

These segments allow the mall to tailor promotions and loyalty programs to the right audience.