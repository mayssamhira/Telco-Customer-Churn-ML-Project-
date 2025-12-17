# Telco Customer Churn Prediction

## Project Overview
The goal of this project is to predict whether a customer will churn (leave) a telecom company. Predicting churn helps companies retain customers and reduce revenue loss.

---

## Dataset
- **Source:** Kaggle – [Telco Customer Churn](https://www.kaggle.com/blastchar/telco-customer-churn)  
- **Number of records:** 7,043  
- **Target variable:** `Churn` (Yes / No)  
- **Features:** Customer information such as gender, tenure, contract type, payment method, monthly charges, etc.

---

## Project Steps

### 1. Data Preprocessing
- Dropped `customerID` since it is not useful for prediction.  
- Converted `TotalCharges` to numeric and filled missing values with the median.  
- Encoded categorical variables using Label Encoding.  
- Mapped target `Churn` to 0 (No) and 1 (Yes).  
- Split data into training (80%) and test (20%) sets.  
- Scaled features for model stability.

### 2. Feature Engineering
- Used existing features as numeric or encoded categorical features.  
- Optional: created interaction features like `tenure * MonthlyCharges` to capture customer value.

### 3. Model Selection
- Chose **Random Forest Classifier** because:  
  - Handles mixed data types well  
  - Works with imbalanced classes using `class_weight='balanced'`  
  - Provides feature importance for insight  

### 4. Model Training
- Random Forest trained on the training set with 300 trees and maximum depth of 10.  

### 5. Model Evaluation
- **Metrics used:** Accuracy, Precision, Recall, F1-score, ROC AUC  
- **Results example:**  
  - Confusion Matrix:  
    ```
    [[2261  614]
     [ 162  386]]
    ```
  - Accuracy: 0.77  
  - ROC AUC: 0.83  

---

## Key Insights
- Customers with higher monthly charges or short tenure are more likely to churn.  
- Contract type and payment method are important predictors.  
- Class imbalance is significant (more non-churn than churn), addressed with `class_weight='balanced'`.

---

## Challenges
- Missing values in `TotalCharges` required cleaning.  
- Encoding categorical variables needed careful handling.  
- Model evaluation highlighted class imbalance, affecting precision and recall.

---
## Conclusion
The Random Forest model performs reasonably well for churn prediction. Insights from feature importance can help the telecom company design retention strategies.


Mayssa Mhira 

