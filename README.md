# SmartCart - Customer Segmentation

This is a project I built to segment e-commerce customers into different groups based on how they shop, using unsupervised machine learning.

## About the project

Businesses often want to know which customers are worth targeting with special offers, which ones are loyal, and which ones might churn. Instead of guessing, I used clustering algorithms to let the data group customers on its own based on their purchasing patterns.

## Dataset

I worked with an e-commerce dataset of around 2,200 customer records, containing details like purchase frequency, spending amount, and other behavioral features.

## What I did

- Cleaned and preprocessed the data (handled missing values, scaled features)
- Used PCA to reduce the number of dimensions so the data could be visualized and clustering could work better
- Used the Elbow Method and Silhouette Score to figure out the right number of clusters instead of just guessing a number
- Applied two clustering algorithms - K-Means and Agglomerative (Hierarchical) Clustering - and compared their results
- Analyzed each cluster to understand what kind of customer it represents

## Tech used

Python, Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn, Jupyter Notebook

## What I learned

Comparing K-Means and Agglomerative Clustering side by side helped me understand how different algorithms can arrive at similar customer groupings, which gave me more confidence that the segments were actually meaningful and not just an artifact of one particular method.

## How to run this

```bash
git clone https://github.com/Rohit841221/SmartCart-Customer-Segmentation.git
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
```

Then open `smartcart.ipynb` in Jupyter Notebook and run the cells.

## About me

I'm Rohit, a final-year B.Tech student specializing in AI/ML. You can check out more of my work on [GitHub](https://github.com/Rohit841221).
