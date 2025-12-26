# Instacart Market Basket Analysis using Apriori

This repository contains a complete implementation of **Market Basket Analysis** on the **Instacart Online Grocery Shopping Dataset** using the **Apriori algorithm**.  
The project focuses on discovering frequent itemsets and association rules to analyze customer purchasing behavior and extract actionable insights for online retail.

---

## 📌 Project Overview

Market Basket Analysis is a fundamental data mining technique used to identify products that are frequently purchased together. In this project, the Apriori algorithm is applied to real-world e-commerce transaction data to:

- Identify frequently purchased products
- Discover common product combinations
- Generate association rules
- Analyze rules using **support**, **confidence**, and **lift**
- Provide business-oriented and theoretical interpretations

The project follows a complete and reproducible data mining pipeline, from raw data preprocessing to visualization and documentation.

---

## 📂 Dataset

The project uses the **Instacart Online Grocery Shopping Dataset**, which contains millions of real customer orders. The following files are used:

- `orders.csv`
- `order_products__prior.csv`
- `order_products__train.csv`
- `products.csv`
- `aisles.csv`
- `departments.csv`

To ensure computational feasibility while preserving realistic purchasing patterns, a random sample of **20,000 users** was selected.

### Dataset Summary (After Sampling & Cleaning)

- **Sampled users:** 20,000  
- **Total orders:** 335,251  
- **Valid multi-item transactions:** 124,364  
- **Products retained after filtering:** 720  

---

## ⚙️ Methodology

The project is implemented in Python and follows these steps:

### 1️⃣ Data Preprocessing
- Removal of missing values
- Cleaning order–product records
- Filtering invalid cart positions and reordered values
- Removing duplicate products per order
- Eliminating single-item orders (not useful for basket analysis)

### 2️⃣ Transaction Construction
- Group products by `order_id` to form shopping baskets
- Map product IDs to product names
- Filter rare products to reduce memory usage

### 3️⃣ One-Hot Encoding
- Convert transaction baskets into a boolean transaction matrix suitable for Apriori

### 4️⃣ Frequent Itemset Mining
- Apply the Apriori algorithm with multiple support thresholds
- Compare results for `min_support = 0.01` and `min_support = 0.05`
- Select an optimal support value based on pattern richness

### 5️⃣ Association Rule Mining
- Generate rules using:
  - **Support**
  - **Confidence**
  - **Lift**
- Identify top rules by lift
- Filter strong rules for practical use

### 6️⃣ Visualization & Analysis
- Plot most frequent products
- Summarize frequent itemsets in tables
- Analyze association rules quantitatively and qualitatively

---

## 📊 Key Results

- **Frequent itemsets (min_support = 0.01):** 149
- **Association rules generated:** 46
- **Maximum itemset size:** 2
- **Top associations (by lift):**
  - Limes ↔ Large Lemon (Lift ≈ 3.73)
  - Organic Raspberries ↔ Organic Strawberries (Lift ≈ 3.18)

Fresh fruits and organic products dominate customer purchases.  
Lift proved essential in identifying true associations beyond simple item popularity.

---

## 📈 Visualizations

The project includes:
- Bar chart of the most frequent products
- Tables of frequent itemsets
- Tables of association rules ranked by lift and confidence

All figures and tables are included in the accompanying LaTeX report.

---

## 📄 Report

A complete **LaTeX report** is provided in this repository, covering:

- Dataset description
- Preprocessing steps
- Transaction construction
- Apriori algorithm results
- Association rule analysis
- Business interpretation
- Theoretical discussion
- Conclusion

---

## 🛠️ Technologies Used

- **Python**
- **Pandas**
- **mlxtend**
- **Matplotlib**
- **Jupyter Notebook**
- **LaTeX**

---

## 🚀 How to Run the Project

1. Clone the repository:
   ```bash
   git clone https://github.com/Mahyar-mhn/instacart-market-basket-analysis.git
2. Install required packages:

pip install pandas mlxtend matplotlib

3. Open and run the Jupyter Notebook to reproduce the analysis.


---

### ✅ This README is:
- ✔ Complete and professional  
- ✔ Aligned with your actual implementation  
- ✔ Suitable for **course submission** and **portfolio**  
- ✔ Cleanly structured and easy to read  

If you want, I can also:
- Review your **final repo structure**
- Add **GitHub topics/tags**
- Optimize it for **portfolio presentation**

You’re officially done 🚀
