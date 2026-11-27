# Olist E-commerce Data Mining, Modelling and Analytics Project

## Project Overview

This project analyses the Brazilian E-commerce Public Dataset provided by Olist. It applies data mining, machine learning and statistical techniques to examine customer purchasing behaviour, seller performance, unusual orders and delivery outcomes.

The analysis addresses five business tasks:

1. **Data Exploration and Preparation** – examining the structure, quality and relationships within the Olist datasets and preparing the data for analysis.
2. **Product Category Associations** – applying the Apriori algorithm to identify product categories that customers tend to purchase together.
3. **Seller Segmentation** – using RFM-based measures and K-Means clustering to group sellers according to sales activity, revenue and service performance.
4. **Unusual Order Identification** – identifying orders and sellers that require operational review based on delivery delays, payment values and seller performance.
5. **Delivery Prediction** – developing classification and regression models to predict late deliveries and estimate delivery duration.

## Dataset

The project uses the **Brazilian E-Commerce Public Dataset by Olist**, available on Kaggle.

The dataset contains approximately 100,000 orders placed between 2016 and 2018. It consists of relational tables covering orders, order items, products, customers, sellers, payments, reviews, geolocation, and product category translations.

**Dataset source:** [Brazilian E-Commerce Public Dataset by Olist – Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

The dataset is not included in this repository. Download it from Kaggle and place the CSV files in the `data/` directory before running the notebook.

## Tools and Technologies

The project was developed using Python in Jupyter Notebook. The main libraries used include:

- **Pandas and NumPy** – data manipulation and numerical analysis.
- **Matplotlib and Seaborn** – data visualisation.
- **SciPy** – statistical analysis.
- **Scikit-learn** – preprocessing, clustering and machine learning.
- **MLxtend** – Apriori algorithm and association rule mining.
- **XGBoost** – gradient boosting classification and regression.

## Repository Structure

The repository is organised as follows:

```text
Olist_Ecommerce_Project/
│
├── data/                  
│   ├── olist_orders_dataset.csv
│   ├── olist_order_items_dataset.csv
│   ├── olist_products_dataset.csv
│   ├── olist_customers_dataset.csv
│   ├── olist_sellers_dataset.csv
│   ├── olist_order_payments_dataset.csv
│   ├── olist_order_reviews_dataset.csv
│   ├── olist_geolocation_dataset.csv
│   └── product_category_name_translation.csv
│
├── Olist_Ecommerce_Analysis.ipynb
├── Olist_E-Commerce Analytics Project Report.pdf
├── requirements.txt
├── .gitignore
└── README.md

Note: The data/ directory is expected to contain the original CSV files downloaded from Kaggle. The dataset files are not uploaded to this repository.

Installation and Setup

1. Clone the repository

git clone https://github.com/teddypatricia/Data-Mining-Modelling-and-Analytics-Exam-B35752

Move into the project directory:

cd Olist_Ecommerce_Project

2. Create a virtual environment

python -m venv venv

Activate it on Windows PowerShell:

.\venv\Scripts\Activate

3. Install the required libraries

pip install -r requirements.txt

4. Download the dataset
Download the Brazilian E-Commerce Public Dataset from Kaggle and extract the CSV files into the data/ directory. Ensure that the filenames match those expected by the notebook.

5. Run the notebook
Start Jupyter Notebook:

bash
jupyter notebook
Open Olist_Ecommerce_Analysis.ipynb and run the cells from top to bottom. The notebook checks for the required dataset files before beginning the analysis.

Note: Model training takes approximately 10–15 minutes. A RANDOM_STATE = 42 is used throughout, so results are fully reproducible.

Key Findings
The analysis produced several findings:

**Market Basket:** 97.6% of Olist customers buy from only one category. Order-level Apriori returned no rules; customer-level analysis found 14 rules, with the strongest being Home Confort → Bed Bath Table (lift 3.10).

**Seller Segmentation:** K-Means clustering identified four segments. The top 34% of sellers (Revenue Engines) generate 82% of total revenue, indicating that retention effort should be concentrated on a small group.

**Unusual Orders:** 1,597 severely late orders, 253 high-value delivery failures, and 4 high-volume sellers account for 647 problematic orders. These require targeted operational review.

**Predictive Modelling:** Late-delivery classification reached ROC-AUC 0.632. Delivery-duration regression reached a mean absolute error of 4.82 days, a 29% improvement over the mean baseline.

The findings suggest opportunities for targeted cross-selling, differentiated seller management, and early operational intervention. However, the predictive models are better suited to internal risk prioritisation than precise customer-facing delivery promises.

Reproducibility
To reproduce the analysis:

Clone or download this repository.

Download the original Olist dataset from Kaggle.

Place the CSV files in the data/ directory.

Install the dependencies listed in requirements.txt.

Run the notebook from the first cell to the last cell.

The analysis uses the original dataset and documents the preparation, analytical methods, modelling and interpretation steps in the notebook.

Student:Nabyonga Theresa
Student Number: B35752