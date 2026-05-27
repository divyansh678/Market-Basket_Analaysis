# Market Basket Analysis Project

## Overview
This project performs **Market Basket Analysis (MBA)** using the **Apriori Algorithm** and **Association Rule Mining** techniques to discover relationships between products frequently purchased together. The project helps businesses understand customer purchasing behavior and improve product recommendations, cross-selling strategies, and store layouts.

Market Basket Analysis is widely used in:
- Retail stores
- E-commerce platforms
- Recommendation systems
- Inventory optimization
- Marketing analytics

The project is implemented using Python and focuses on extracting meaningful association rules from transactional datasets.

---

# Features
- Data Cleaning and Preprocessing
- Frequent Itemset Generation
- Association Rule Mining
- Apriori Algorithm Implementation
- Support, Confidence, and Lift Calculation
- Visualization of Product Relationships
- Business Insights from Transaction Data

---

# Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Mlxtend
- Jupyter Notebook

---

# Project Structure
```bash
Market-Basket_Analaysis/
│
├── data/                         # Dataset files
├── notebooks/                    # Jupyter notebooks
├── images/                       # Generated visualizations
├── market_basket_analysis.ipynb  # Main notebook
├── requirements.txt              # Required libraries
└── README.md                     # Project documentation
```

---

# What is Market Basket Analysis?
Market Basket Analysis is a data mining technique used to identify products that are frequently bought together. It works using association rules such as:

```text
{Bread} → {Butter}
```

This means customers who buy bread are also likely to buy butter.

---

# Important Metrics

| Metric | Description |
|---|---|
| Support | Frequency of item combinations in transactions |
| Confidence | Probability that one item is purchased when another item is purchased |
| Lift | Strength of association between items |

---

# Dataset Information
The dataset contains transactional records of customer purchases.

Example format:

| Transaction ID | Items Purchased |
|---|---|
| 1 | Milk, Bread, Butter |
| 2 | Bread, Eggs |
| 3 | Milk, Bread |

---

# Installation

Clone the repository:

```bash
git clone https://github.com/divyansh678/Market-Basket_Analaysis.git
```

Move into the project folder:

```bash
cd Market-Basket_Analaysis
```

Install required libraries:

```bash
pip install -r requirements.txt
```

---

# Usage

Run Jupyter Notebook:

```bash
jupyter notebook
```

Open the notebook file and execute all cells step by step.

---

# Workflow

1. Load transactional dataset
2. Preprocess data
3. Convert transactions into one-hot encoded format
4. Apply Apriori algorithm
5. Generate frequent itemsets
6. Create association rules
7. Analyze support, confidence, and lift
8. Visualize insights

---

# Visualizations Included
- Heatmaps
- Support vs Confidence plots
- Item frequency charts
- Association rule graphs
- Product relationship analysis

---

# Business Applications
Market Basket Analysis can help businesses:
- Improve product recommendations
- Increase cross-selling opportunities
- Optimize product placement
- Enhance marketing campaigns
- Improve customer experience

---

# Sample Association Rule

```text
{Milk, Bread} → {Butter}
Support = 0.03
Confidence = 0.72
Lift = 2.1
```

This indicates customers buying milk and bread are highly likely to buy butter as well.

---

# Learning Outcomes
By completing this project, you will learn:
- Association Rule Mining
- Apriori Algorithm
- Transaction Data Analysis
- Recommendation System Basics
- Data Visualization Techniques
- Retail Analytics Concepts

---

# Future Improvements
- Interactive dashboard using Streamlit
- Real-time recommendation engine
- FP-Growth Algorithm implementation
- Advanced visualization dashboards
- Deployment on cloud platforms

---

# Requirements

Example dependencies:

```txt
pandas
numpy
matplotlib
seaborn
mlxtend
jupyter
```

---

# Author
Created by **Divyansh**

GitHub: https://github.com/divyansh678

---

# License
This project is open-source and available under the MIT License.
