CUSTOMER SEGMENTATION USING K-MEANS CLUSTERING

Project Overview

This project focuses on grouping customers into different segments based on their annual income and spending score.

The main purpose of customer segmentation is to understand different types of customers and their purchasing behavior. K-Means Clustering is used because this is an unsupervised machine learning problem where the customer groups are not already defined.

The project uses the Mall Customers dataset and performs data cleaning, exploratory analysis, feature selection, cluster selection, K-Means clustering, visualization, and cluster analysis.


Project Objective

The main objectives of this project are:

1. Load and understand the customer dataset.
2. Check and clean the data.
3. Analyze the distribution of customer features.
4. Select suitable features for clustering.
5. Find the suitable number of clusters using the Elbow Method.
6. Compare cluster quality using Silhouette Score.
7. Apply K-Means Clustering.
8. Visualize the customer segments.
9. Create a summary of each customer cluster.
10. Identify useful business insights from the clusters.


Dataset

Dataset Name: Mall Customers Dataset

The dataset contains information about customers and their purchasing behavior.

Main columns used in this project:

CustomerID
Customer identification number.

Gender
Gender of the customer.

Age
Age of the customer.

Annual Income (k$)
Annual income of the customer in thousands of dollars.

Spending Score (1-100)
Spending score assigned to the customer based on their purchasing behavior.

Dataset Source:

Kaggle Customer Segmentation Tutorial in Python


Technologies Used

Programming Language:
Python 3.x

Libraries:

Pandas
Used for loading, cleaning, and analyzing the dataset.

NumPy
Used for numerical operations.

Matplotlib
Used for creating visualizations.

Seaborn
Used for statistical visualizations.

Scikit-learn
Used for feature scaling, K-Means clustering, and Silhouette Score calculation.


Project Workflow

The project follows these main steps:

Data Loading

The Mall Customers dataset is loaded using Pandas.

Data Exploration

The dataset structure, data types, statistical summary, missing values, duplicate rows, and feature distributions are checked.

Data Cleaning

Missing values and duplicate records are checked before performing clustering.

Feature Selection

Annual Income and Spending Score are selected as the main features because they provide useful information about customer purchasing behavior.

Feature Scaling

The selected numerical features are standardized using StandardScaler so that both features contribute fairly to the clustering process.

Finding the Optimal Number of Clusters

The Elbow Method is used to examine the Within-Cluster Sum of Squares for different values of K.

Silhouette Score is also calculated for multiple cluster values. A higher Silhouette Score generally indicates better separation between clusters.

K-Means Clustering

K-Means clustering is trained using the selected number of clusters.

Each customer receives a cluster label based on their income and spending behavior.

Cluster Visualization

The clusters are displayed using a scatter plot.

Annual Income is shown on the X-axis and Spending Score is shown on the Y-axis.

Different colors are used to represent different customer groups.

Cluster Analysis

A summary table is created containing:

Average Annual Income
Average Spending Score
Number of Customers in each cluster

This information is then used to understand the behavior of each customer segment.


Customer Segments

The clusters can generally be interpreted using income and spending behavior.

High Income - High Spending

These customers have relatively high income and also spend heavily.

They can be considered valuable customers and may be suitable for premium products, loyalty programs, and exclusive offers.

High Income - Low Spending

These customers have relatively high income but a lower spending score.

They may have strong purchasing capacity but are not spending much. Special offers, personalized recommendations, or targeted marketing may help increase their spending.

Low Income - High Spending

These customers have relatively lower income but a high spending score.

They are active spenders and may respond well to affordable products, discounts, and promotional campaigns.

Low Income - Low Spending

These customers have relatively lower income and also have a lower spending score.

They may be more price-sensitive and may respond better to budget products and discounts.

Medium Income - Medium Spending

These customers show moderate income and spending behavior.

They represent a relatively balanced customer group and can be targeted with general promotional campaigns.


Model Used

Algorithm:

K-Means Clustering

K-Means is an unsupervised machine learning algorithm that divides data into a specified number of groups called clusters.

Each customer is assigned to the cluster whose center is closest to the customer's feature values.

The algorithm is useful for discovering customer groups when predefined labels are not available.


Model Selection

Two methods were used to determine a suitable number of clusters:

Elbow Method

The Elbow Method compares the clustering error for different numbers of clusters.

The point where adding more clusters provides significantly less improvement can be considered a suitable value of K.

Silhouette Score

Silhouette Score measures how well-separated the clusters are.

A higher score generally indicates that customers are more clearly separated into their respective groups.


Visualizations

The project includes the following visualizations:

1. Feature distribution plots

2. Boxplots for detecting unusual values

3. Elbow Method graph

4. Silhouette Score comparison

5. Customer cluster scatter plot

6. Cluster distribution visualization


Final Results

The K-Means model successfully divided the customers into meaningful groups based on Annual Income and Spending Score.

The clustering results show that customers have different spending behaviors even when their income levels may be similar.

The final cluster summary provides information about the average income, average spending score, and number of customers in each segment.

These segments can be used by businesses to create more targeted marketing strategies.


Business Insights

Customer segmentation can help a business understand its customers instead of treating every customer in the same way.

High-income and high-spending customers can be given premium services and loyalty benefits.

High-income but low-spending customers can be targeted with personalized marketing campaigns.

Low-income but high-spending customers can be targeted with affordable products and promotional offers.

Low-income and low-spending customers can be targeted with budget-friendly products and discounts.

This type of segmentation can help businesses improve customer engagement, marketing efficiency, and customer retention.


Project Structure

customer_segmentation/

    segmentation.ipynb

    Mall_Customers.csv

    README.md


How to Run the Project

Step 1: Install Python

Make sure Python 3.x is installed on your system.

Step 2: Install Required Libraries

Run the following command:

pip install pandas numpy matplotlib seaborn scikit-learn

Step 3: Open the Project

Open the project folder using Jupyter Notebook, JupyterLab, Google Colab, VS Code, or another Python-compatible environment.

Step 4: Add the Dataset

Place Mall_Customers.csv in the project folder.

Step 5: Run the Notebook

Open:

segmentation.ipynb

Run the cells from beginning to end.

The notebook will perform data loading, cleaning, exploratory analysis, feature scaling, cluster selection, K-Means training, visualization, and cluster analysis.


Final Deliverables

The project contains:

1. Complete K-Means clustering pipeline.

2. Cleaned and analyzed customer dataset.

3. Elbow Method visualization.

4. Silhouette Score analysis.

5. Customer cluster visualization.

6. Cluster summary table.

7. Business insights.

8. Jupyter Notebook containing the complete implementation.

9. README file explaining the project.


Conclusion

This project demonstrates how unsupervised machine learning can be used to identify meaningful customer groups.

Using K-Means Clustering with Annual Income and Spending Score, customers can be divided into different behavioral segments.

The resulting segments provide a simple way for businesses to understand customer behavior and design more targeted marketing strategies.

This project also demonstrates the complete machine learning workflow, starting from data exploration and preprocessing and ending with model training, evaluation, visualization, and business interpretation.