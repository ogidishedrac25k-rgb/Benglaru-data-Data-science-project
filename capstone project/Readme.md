# Bengaluru Real Estate Price Prediction

## Project Overview
Accurate real estate price prediction is crucial for homeowners, buyers, investors, and policymakers. In this project, we predict house prices in Bengaluru, India, using the **Bengaluru Home Prices dataset** from Kaggle.  

The project demonstrates a complete data science workflow—from raw data to actionable insights—combining data cleaning, exploration, feature engineering, modeling, and evaluation.

---

## Business Scenario
You are hired as a Data Scientist by a real estate analytics company that provides price estimation tools for home buyers and agents in Bengaluru.

**Objectives:**
- Analyze historical housing data  
- Identify key drivers of house prices  
- Build a reliable predictive model  
- Communicate insights to technical and non-technical stakeholders  

---

## Dataset
**Source:** [Bengaluru Home Prices Dataset on Kaggle](https://www.kaggle.com/datasets)  
**Target Variable:** `price` (in lakhs)

**Key Features:**
- `location` – Neighborhood or area of the property  
- `total_sqft` – Total square feet area  
- `bhk` – Number of bedrooms  
- `bath` – Number of bathrooms  
- `area_type` – e.g., Super built-up Area, Plot Area  
- `availability` – Property availability  

---

## Project Workflow
The project follows a structured data science process:

### 1. Data Understanding & Exploration
- Inspect dataset structure and data types  
- Identify missing values and inconsistencies  
- Explore distribution of `price`  
- Analyze relationships between features and price  

### 2. Data Cleaning & Preprocessing
- Handle missing values appropriately  
- Convert non-numeric values in `total_sqft` to numeric  
- Reduce high cardinality in `location`  
- Remove extreme outliers logically  
- Encode categorical variables for modeling  

### 3. Model Building
- Build a **Linear Regression model** to predict house prices  

### 4. Model Evaluation
- Use train-test split or cross-validation  
- Evaluate performance using **RMSE (Root Mean Squared Error)**  

---

## Key Insights
*(Add your own results here after running your notebook)*  
- Location significantly impacts property prices  
- Price per square foot varies widely across neighborhoods  
- Larger homes generally have higher prices, but outliers exist  

---

## How to Run
1. Clone the repository:
```bash
git clone https://github.com/yourusername/bengaluru-price-prediction.git






