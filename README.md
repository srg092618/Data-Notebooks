# Data Science Notebooks

Applied machine learning projects completed during my MIT IDSS data science coursework:
customer segmentation, lead-conversion prediction and a product recommendation system.
Each notebook walks from data checks and exploratory analysis to a model, its evaluation
and business recommendations.

## Projects

| Notebook | Problem | Approach | Result |
|---|---|---|---|
| [Customer Personality Segmentation](Customer_Personality_Segmentation.ipynb) | Group 2,240 retail customers by demographics and spending so marketing can target each group | Mean imputation, scaling, K-means with the number of clusters chosen by elbow plot and silhouette score, cluster profiling | Two clusters (silhouette 0.25), separating higher-income households without children from families who buy more through deals and visit the website more |
| [Potential Customers Prediction](Potential%20Customers%20Prediction.ipynb) ([HTML](Potential%20Customers%20Prediction.html)) | Predict which of 4,612 leads for an online education company will become paying customers | One-hot encoding, train/test split, decision tree and random forest classifiers, feature importance | Random forest: 0.85 test accuracy and 0.78 precision on converting leads; the decision tree overfit (1.00 train, 0.81 test). Time spent on the website is the strongest driver |
| [Recommendation Systems](Recommendation_Systems.ipynb) | Recommend electronics to Amazon users from past ratings | Rank-based popularity model, user-user and item-item KNN collaborative filtering, SVD matrix factorization, tuning with GridSearchCV, precision@k and recall@k | Tuned SVD gave the lowest error (RMSE 0.903 vs 1.039 for the user-user baseline) on 65,290 ratings from 1,540 users and 5,689 products |

## Tech stack

Python, pandas, NumPy, matplotlib, seaborn, scikit-learn, Surprise, Jupyter and Google Colab.

## Running the notebooks

The datasets were provided with the coursework and are not included in this repository.
The notebooks were run in Google Colab and read their CSV files from Google Drive:

1. Open a notebook in Google Colab (or Jupyter).
2. Upload the matching CSV file and change the `pd.read_csv(...)` path in the data-loading cell.
3. Run all cells. The recommendation notebook installs the `surprise` library in its first cells.

## Author

Steven Goncalves, data scientist. Portfolio: [srgportfol.io](https://srgportfol.io).
