# 📱 Smartphone Market Pricing & Performance Analysis

## 📌 Project Overview
This project performs an exploratory data analysis (EDA) of smartphone specifications and pricing to understand how hardware features influence market positioning and pricing strategies. The analysis combines data cleaning, feature engineering, and visualization to identify the key drivers of smartphone prices and evaluate pricing efficiency across brands.

The study also introduces a **specification score** to quantify device performance and segment smartphones into quality categories.

---

## 🎯 Objectives

- Analyze how smartphone hardware specifications influence price.
- Identify key technical features that drive pricing.
- Segment smartphones based on overall hardware strength.
- Detect potential **overpriced devices** using price-to-spec ratios.
- Examine **brand positioning strategies** in the smartphone market.

---

## 🗂 Dataset Description

The dataset contains smartphone specifications including:

- Brand and model name
- Price and average rating
- Processor specifications
- RAM capacity
- Internal storage
- Battery capacity
- Display characteristics
- Camera specifications
- Connectivity features

These variables enable detailed analysis of smartphone hardware and pricing patterns.

---

## ⚙️ Feature Engineering

Several derived features were created to capture deeper relationships between specifications and pricing:

- **PPI (Pixels Per Inch)** – measures display sharpness.
- **Price per RAM** – evaluates pricing relative to memory capacity.
- **Price per Storage** – assesses value relative to storage.
- **Specification Score (spec_score)** – aggregated performance indicator.
- **Model Quality Segmentation** – categorizes devices as *Basic*, *Good*, or *Premium*.
- **Price-to-Spec Ratio** – identifies potential overpricing.

These engineered features allow more meaningful analysis than raw specifications alone.

---

## 📊 Key Visual Insights

### Price Distribution
![Price Distribution](images/price_distribution.png)

### Price Variation Across Brands
![Price by Brand](images/price_by_brand.png)

### Specification Strength vs Price
![Spec Score vs Price](images/spec_score_vs_price.png)

### Model Quality Segmentation
![Model Quality](images/model_quality_boxplot.png)

### Correlation of Features with Price
![Feature Correlation](images/correlation_price_features.png)

---

## 🔎 Key Findings

- **RAM capacity, internal storage, and processor speed** are among the strongest drivers of smartphone pricing.
- Higher **specification scores** are generally associated with higher device prices.
- Some luxury devices exhibit **very high price-to-spec ratios**, indicating pricing influenced by brand value or exclusivity.
- The smartphone market shows clear **segmentation between budget, mid-range, and premium devices**.
- Certain brands emphasize **hardware performance**, while others rely on **brand positioning and ecosystem value**.

---

## 🧠 Machine Learning Perspective

The engineered features in this analysis can be used as inputs for machine learning models to predict smartphone prices based on hardware specifications.

Potential algorithms include:

- Linear Regression
- Random Forest Regressor
- Gradient Boosting Models

Such models could quantify feature importance and further analyze pricing strategies in the smartphone market.

---

## 🛠 Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## 📁 Project Structure

```text
smartphone-market-analysis/
├── data/
│   └── smartphone_dataset.csv
├── notebook/
│   └── smartphone_market_analysis.ipynb
├── images/
│   ├── price_distribution.png
│   ├── price_by_brand.png
│   ├── spec_score_vs_price.png
│   ├── model_quality_boxplot.png
│   └── correlation_price_features.png
├── README.md
├── requirements.txt
```


---

## 🚀 Future Work

- Train machine learning models to predict smartphone prices.
- Perform feature importance analysis using tree-based models.
- Develop an interactive dashboard for smartphone market insights.

---

## 👨‍💻 Author

**Darshil Savaliya**  
AI & Machine Learning Enthusiast