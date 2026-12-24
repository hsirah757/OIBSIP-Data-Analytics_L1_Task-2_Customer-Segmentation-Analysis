# OIBSIP-Data-Analytics_L1_Task-2_Customer-Segmentation-Analysis
Customer Segmentation Analysis Using RFM and K-Means Clustering

## Project Overview

This project focuses on analyzing e-commerce customer purchasing behavior and segmenting customers into meaningful groups using RFM Analysis and K-Means Clustering.

The objective is to identify valuable customers, understand purchasing patterns, and help businesses develop targeted marketing strategies.

## Project Objectives

- Analyze customer purchasing behavior.
- Clean and preprocess the customer transaction dataset.
- Calculate Recency, Frequency, and Monetary (RFM) values.
- Standardize customer data using Standard Scaler.
- Apply K-Means Clustering.
- Identify different customer segments.
- Visualize customer groups and provide marketing recommendations.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab / Jupyter Notebook

## Project Workflow

1. Import Python libraries.
2. Load the dataset.
3. Inspect the dataset structure.
4. Handle missing values and duplicates.
5. Standardize data fields.
6. Calculate customer descriptive statistics.
7. Perform RFM Analysis.
8. Normalize data using Standard Scaler.
9. Apply K-Means Clustering.
10. Determine the optimal cluster count using the Elbow Method.
11. Visualize customer segments.
12. Analyze cluster profiles.
13. Provide marketing recommendations.

## Customer Segments Identified

### Cluster 0 – Occasional / At-Risk Shoppers

- Represents approximately 83.8% of the customer base.
- Higher recency.
- Lower purchase frequency.
- Lower monetary value.

**Business Recommendation:** Use win-back campaigns, promotional discounts, customer feedback surveys, and personalized offers.

### Cluster 1 – High-Value / Loyal VIP Customers

- Represents approximately 16.2% of the customer base.
- Lower recency.
- Higher purchase frequency.
- Higher monetary value.

**Business Recommendation:** Offer loyalty rewards, exclusive benefits, personalized promotions, and VIP customer programs.

## Repository Structure

```text
OIBSIP_Customer_Segmentation_Analysis/
│
├── OIBSIP_LEVEL_1_Task_2_Customer_Segmentation_Analysis.ipynb
├── Ecommerce_Customer_Segmentation_RFM_Dataset.xlsx
├── README.md
├── requirements.txt
├── .gitignore
│
└── images/
    ├── elbow_method.png
    ├── customer_clusters.png
    └── cluster_distribution.png
```

## How to Run the Project

1. Clone or download this repository.
2. Install the required libraries:

```bash
pip install -r requirements.txt
```

3. Open the Jupyter Notebook or upload it to Google Colab.
4. Make sure the Excel dataset is available at the file path used in the notebook.
5. Run all notebook cells.

## Conclusion

This project demonstrates how RFM Analysis and K-Means Clustering can be used to understand customer behavior and identify valuable customer segments.

The findings can help businesses improve customer retention, increase customer loyalty, and develop effective marketing strategies.

## Author

Harish

## Internship

Oasis Infobyte – Data Analytics Internship

