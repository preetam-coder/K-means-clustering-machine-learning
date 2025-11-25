K-Means Clustering – Unsupervised Machine Learning Project

This project demonstrates how to perform K-Means Clustering, one of the most widely used unsupervised machine-learning algorithms.
Using the Mall Customers Dataset, the project groups customers based on features like spending score and annual income.

📌 Objective

Apply K-Means Clustering to identify meaningful groups in the dataset.

Perform Dimensionality Reduction using PCA for better visualization.

Use the Elbow Method to determine the optimal number of clusters.

Evaluate clustering performance using the Silhouette Score.

Visualize clusters clearly with Matplotlib.

🛠️ Tools & Libraries

Python

Pandas

NumPy

Matplotlib

Scikit-learn

📂 Dataset

The dataset used:
Mall_Customers.csv
(Uploaded in this repo)

🔧 Steps Implemented
1. Load & Explore Dataset

Read the data using Pandas.

Handle missing values (if any).

Basic statistics & feature selection.

2. Visualization & PCA (Optional)

Initial scatter plots

Reduce dimensions to 2D using PCA for visual interpretation

3. Apply K-Means Clustering

Select features (e.g., Annual Income, Spending Score)

Fit K-Means and generate cluster labels

Add labels back to the DataFrame

4. Determine Optimal K – Elbow Method

Plot WCSS vs K

Find the “bend” point to select ideal cluster count

5. Evaluate – Silhouette Score

Measure cluster quality

Higher score = better clustering structure

6. Visualize Final Clusters

Scatter plot using cluster color coding

Centroid visualization

📈 Results

Identified meaningful customer segments using K-Means

Used PCA to represent multi-dimensional data in a 2D plot

Achieved a strong Silhouette Score indicating good cluster separation
