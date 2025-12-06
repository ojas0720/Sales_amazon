# Amazon Sales Data Analysis

A comprehensive data analysis project examining Amazon sales trends, customer behavior, and business performance metrics using Python and Power BI.

## 📊 Project Overview

This project performs Extract-Transform-Load (ETL) operations on Amazon sales data to uncover meaningful insights about sales performance, customer patterns, and profitability trends. The analysis spans from 2017 to 2018 and includes over 65,000 transaction records.

## 🎯 Objectives

- Understand sales performance across different time periods (daily, monthly, yearly)
- Identify key metrics and factors driving business success
- Discover meaningful relationships between sales attributes
- Provide actionable insights for sales management and strategy

## 📁 Dataset

**Source:** [Amazon Sales Dataset](https://docs.google.com/spreadsheets/d/1h3EsPf-fTLrzpP7sGeyuRnGBXrdJRcXY/edit?usp=sharing&ouid=105519103382792804653&rtpof=true&sd=true)

**Size:** 65,282 rows × 20 columns

**Key Features:**
- Customer Key
- Invoice Date & Promised Delivery Date
- Item Details (Class, Number, Name)
- Sales Amount & Quantity
- Discount Amount
- Sales Margin & Cost
- Sales Representative
- List Price & Sales Price

## 🔍 Analysis Performed

### 1. Data Cleaning & Preprocessing
- Handled missing values in Item Class, Item Number, Discount Amount, and Sales Price
- Converted date columns to datetime format
- Created derived features (Invoice Year, Month, Day)
- Removed null values from critical columns

### 2. Exploratory Data Analysis (EDA)
- **Temporal Analysis:**
  - Year-wise sales trends (2017-2018)
  - Month-wise sales patterns
  - Daily sales fluctuations
  - Yearly-monthly combined analysis

- **Performance Metrics:**
  - Top 10 days with highest sales
  - Top 10 days with highest profits
  - Top 10 days with highest quantity sold
  - Days with most customer orders

- **Sales Representative Analysis:**
  - Performance comparison across sales reps
  - Distribution of orders by representative

- **Product Analysis:**
  - Sales quantity vs. sales amount relationships
  - Item-wise performance metrics

### 3. Key Visualizations
- Line plots for trend analysis
- Bar charts for comparative analysis
- Pie charts for sales share distribution
- Scatter plots for correlation analysis
- KDE plots for distribution analysis
- Heatmaps for pattern identification

## 📈 Key Insights

1. **Sales Trends:** Sales showed a declining trend initially, then recovered and increased from 2018 to 2019
2. **Seasonal Patterns:** Identified monthly patterns in sales performance
3. **Customer Behavior:** Analyzed peak ordering days and customer engagement
4. **Profitability:** Examined relationship between sales volume and profit margins

## 🛠️ Technology Stack

**Programming Language:** Python 3.x

**Libraries:**
- `pandas` - Data manipulation and analysis
- `numpy` - Numerical computations
- `matplotlib` - Data visualization
- `seaborn` - Statistical data visualization

**Business Intelligence:** Power BI

**Development Environment:** Jupyter Notebook

## 📂 Project Structure

```
Amazon-Sales-Analysis/
│
├── Amazon Sales Analysis.ipynb    # Main analysis notebook
├── Amazon Sales.pbix              # Power BI dashboard
├── SALESDATA.csv                  # Raw dataset (not included)
└── README.md                      # Project documentation
```

## 🚀 Getting Started

### Prerequisites

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

### Running the Analysis

1. Clone the repository:
```bash
git clone <repository-url>
cd Amazon-Sales-Analysis
```

2. Download the dataset from the provided link and place it in the project directory as `SALESDATA.csv`

3. Launch Jupyter Notebook:
```bash
jupyter notebook "Amazon Sales Analysis.ipynb"
```

4. Run all cells to reproduce the analysis

### Viewing the Dashboard

Open `Amazon Sales.pbix` using Microsoft Power BI Desktop to explore the interactive dashboard.

## 📊 Analysis Highlights

### Data Statistics
- **Total Records:** 65,282 transactions
- **Time Period:** April 2017 - March 2018
- **Average Sales Amount:** $2,853.12
- **Average Sales Quantity:** 45.11 units
- **Average Discount:** $1,857.31

### Sales Performance
- Identified peak sales periods and low-performing months
- Analyzed correlation between discounts and sales volume
- Examined profit margins across different product categories

## 🎓 Domain

**E-commerce / Retail Analytics**

## 👤 Author

**Rahul Gupta**

- LinkedIn: [Rahul Gupta](https://www.linkedin.com/posts/rahul-gupta-0b10bb21b_analyzing-amazon-sales-data-activity-6914799832943525888-xm6O?utm_source=linkedin_share&utm_medium=member_desktop_web)
- Video Presentation: [YouTube](https://youtu.be/JcMVNsBByhY)

## 📝 Problem Statement

Sales management has gained critical importance in meeting increasing competition and improving distribution methods to reduce costs and increase profits. This project addresses the need for data-driven insights in sales management by:

- Extracting and transforming Amazon sales data
- Identifying sales trends across multiple time dimensions
- Discovering key metrics and meaningful attribute relationships
- Providing actionable intelligence for business decisions

## 🔮 Future Enhancements

- Predictive modeling for sales forecasting
- Customer segmentation analysis
- Product recommendation system
- Real-time dashboard integration
- Advanced statistical testing
- Machine learning models for demand prediction

## 📄 License

This project is available for educational and analytical purposes.

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the issues page.

---

**Note:** This analysis is part of a business intelligence project focused on understanding e-commerce sales patterns and improving sales management strategies.
