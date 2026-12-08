# Customer Churn Segmentation

Customer segmentation and churn prediction on the UCI Online Retail dataset, using RFM features, K-Means clustering and a Random Forest classifier.

## Overview

This project analyses the purchase behaviour of customers of a UK based online gift retailer. Raw transaction records are cleaned and converted into a customer level table, customers are grouped into behavioural segments, and a machine learning model is trained to predict which customers have churned. The notebook ends with a feature importance analysis and a discussion of the limitations of the approach.

## Dataset

The data comes from the UCI Machine Learning Repository (Online Retail, ID 352) and is loaded directly in the notebook with the `ucimlrepo` package, so no manual download is needed.

| Item | Detail |
| --- | --- |
| Raw size | 541,909 transaction lines, 8 columns |
| After cleaning | 397,884 rows |
| Customers | 4,338 |
| Columns | InvoiceNo, StockCode, Description, Quantity, InvoiceDate, UnitPrice, CustomerID, Country |

Each row in the raw data is one product on one invoice, so the data has to be aggregated before customer level modelling.

## Methodology

**1. Data cleaning.** Rows with no CustomerID were removed because they cannot be linked to a customer. Cancelled invoices (those starting with "C") and rows with zero or negative quantity or price were also removed. A TotalPrice column was created as quantity multiplied by unit price.

**2. Feature engineering.** Transactions were grouped by customer to create the following features:

1. Recency: days since the customer's last purchase, measured from one day after the last date in the data.
2. Frequency: number of distinct invoices.
3. Monetary: total amount spent.
4. n_products: number of distinct products bought.
5. n_days: number of distinct days on which the customer shopped.
6. AverageOrderValue: Monetary divided by Frequency.

**3. Churn definition.** A customer is labelled as churned if they have not made a purchase in the last 90 days (Recency above 90). This gives 1,449 churned and 2,889 active customers, a churn rate of 33.40%. The dataset has no explicit record of customers leaving, so this is a rule based label and the 90 day threshold is an assumption.

**4. Customer segmentation.** Recency, Frequency and Monetary were standardised with StandardScaler and clustered with K-Means. The elbow method and silhouette scores were computed for k from 2 to 8, and k=4 was selected, giving a silhouette score of 0.616.

**5. Churn classification.** A Random Forest classifier (100 trees) was trained on an 80/20 stratified train and test split, using seven features: Recency, Frequency, Monetary, AverageOrderValue, n_products, n_days and the cluster label.

**6. Evaluation and interpretation.** The model was evaluated with a classification report, confusion matrix, ROC curve and ROC-AUC score, followed by a feature importance analysis.

## Results

### Customer segments

| Cluster | Suggested label | Avg. Recency (days) | Avg. Frequency | Avg. Monetary |
| --- | --- | --- | --- | --- |
| 0 | Regular | 43.7 | 3.7 | 1,359 |
| 1 | Lost or At Risk | 248.1 | 1.6 | 481 |
| 2 | VIP | 7.4 | 82.5 | 127,338 |
| 3 | Loyal High Value | 15.5 | 22.3 | 12,709 |

Clusters 2 and 3 are very small groups of extreme spenders, which can inflate the silhouette score.

### Model performance

| Metric | Score |
| --- | --- |
| Accuracy | 1.00 |
| Precision, Recall, F1 (both classes) | 1.00 |
| ROC-AUC | 1.0000 |

### Feature importance

| Feature | Importance |
| --- | --- |
| Recency | 0.674 |
| Cluster | 0.220 |
| Frequency | 0.034 |
| n_days | 0.027 |
| Monetary | 0.024 |
| n_products | 0.016 |
| AverageOrderValue | 0.005 |

## Limitations

The perfect scores should not be read as real predictive performance. Churn is defined directly from Recency, and Recency is also used as a model input, so the model is recovering the rule that created the label. The cluster label adds to the problem because the clusters were built partly from Recency. This is why Recency and Cluster dominate the feature importance results.

Other limitations:

1. The 90 day churn threshold is an assumption and has not been tested for sensitivity.
2. The segments are driven by a small number of extreme customers.
3. The data covers a single retailer over a limited period, so results may not generalise.

## Suggested improvements

1. Use a time based split. Build features from an earlier observation window and define churn from whether the customer purchased in a later window, so the model has to predict future behaviour.
2. Build the clusters only from observation window data to avoid leaking information into the model.
3. Test other churn thresholds, such as 60 and 120 days.
4. Handle outliers, for example with a log transformation of Monetary, before clustering.
5. Use cross validation and class weighting for a more robust evaluation.

## Getting started

### Requirements

Python 3 with the following packages:

```
ucimlrepo
openpyxl
pandas
numpy
matplotlib
seaborn
scikit-learn
```

### Installation and usage

```bash
git clone https://github.com/<your-username>/customer-churn-segmentation.git
cd customer-churn-segmentation
pip install ucimlrepo openpyxl pandas numpy matplotlib seaborn scikit-learn
jupyter notebook customer_intelligence.ipynb
```

Run the cells in order. The dataset is downloaded automatically the first time the notebook is run, so an internet connection is required.

## Tools used

Python, pandas, NumPy, scikit-learn, matplotlib, seaborn, Jupyter Notebook

## Data source

Chen, D. (2015). Online Retail [Dataset]. UCI Machine Learning Repository.
