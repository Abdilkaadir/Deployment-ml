# 📱 Mobile Price Prediction using Machine Learning

## 🧠 Project Overview
This project aims to **predict the price of mobile phones** based on their hardware specifications using advanced **Machine Learning algorithms**.  
It helps users and manufacturers understand how features such as RAM, storage, battery, and camera affect pricing trends.

---

## 📊 Dataset Details
- **Source:** Generated AI dataset named *Mobile Price Prediction*
- **Rows:** 1,000  
- **Columns:** 10  
- **Key Features:**
  - `ram_gb`
  - `storage_gb`
  - `battery_mah`
  - `camera_mp`
  - `display_inch`
- **Target Variable:** `price` (USD)

The dataset was cleaned, preprocessed, and split into training and testing sets for model evaluation.

---

## ⚙️ Algorithms Used
Three regression models were implemented and compared:
1. **Linear Regression**
2. **Random Forest Regressor**
3. **XGBoost Regressor**

---

## 🏆 Model Performance Summary

| Model | R² | MAE | MSE | RMSE |
|--------|----|-----|------|------|
| **Linear Regression** | 0.994 | 51 | 3,471 | 59 |
| **Random Forest** | 0.984 | 76 | 9,488 | 97 |
| **XGBoost** | 0.987 | 71 | 7,587 | 87 |

✅ **Best Performing Model:** *Linear Regression*  
It achieved an impressive **R² of 0.994**, indicating excellent predictive accuracy.

---

## 🔍 Sample Predictions

| Sample | Actual Price | LR Pred | RF Pred | XGB Pred |
|--------|---------------|----------|----------|----------|
| #91 | $2,671 | $2,729 | $2,864 | $2,873 |
| #78 | $1,556 | $1,632 | $1,652 | $1,663 |
| #89 | $1,497 | $1,456 | $1,566 | $1,434 |
| #181 | $3,447 | $3,424 | $3,384 | $3,411 |
| #132 | $1,675 | $1,686 | $1,733 | $1,706 |

💡 The predictions closely match the actual prices, showing the model’s strong generalization ability.

---

ds-ml-bootcamp-final-project/
├─ client/                          # Next.js Frontend
│   ├─ app/                         # App Router (Next.js 13+)
│   │   ├─ page.jsx                 # Home page
│   │   ├─ layout.jsx               # Root layout
│   │   └─ api/                     # Optional (client-side API routes if needed)
│   │
│   ├─ components/                  # Reusable React components
│   │   ├─ Header.jsx
│   │   ├─ PredictionForm.jsx
│   │   └─ ResultTable.jsx
│   │
│   ├─ public/                      # Static assets (icons, images)
│   │   ├─ favicon.ico
│   │   └─ logo.png
│   │
│   ├─ styles/                      # Styling files
│   │   ├─ globals.css
│   │   └─ form.css
│   │
│   ├─ utils/                       # Frontend utilities (API helpers, constants)
│   │   └─ api.js
│   │
│   ├─ package.json                 # Frontend dependencies
│   └─ next.config.js               # Next.js configuration
│
├─ dataset/                         # Data files
│   ├─ mobile_price_prediction.csv          # Raw dataset
│   └─ cleaned_mobile_price_prediction.csv  # Cleaned dataset
│
├─ models/                          # Trained models and artifacts
│   ├─ lr_model.joblib              # Linear Regression model
│   ├─ rf_model.joblib              # Random Forest model
│   ├─ mobile_scaler.pkl            # Data scaler
│   └─ trained_columns.json         # Encoded column structure
│
├─ utils.py                         # Helper functions (e.g., preprocessing, feature extraction)
├─ model.py                         # Model training script
├─ server.py                        # Flask backend (API)
├─ requirements.txt                 # Python dependencies
└─ README.md                        # Project documentation

📈 Results Summary

Best Model: Linear Regression

R² Score: 0.994

Average MAE: 51

Observation: Linear Regression provided smooth and consistent predictions, outperforming ensemble methods slightly due to the linear relationship between features and price.

💡 Key Learnings

Proper feature selection and preprocessing significantly improve performance.

Even simple models like Linear Regression can outperform complex ones when data is well-structured.

Exposing models as APIs makes machine learning results easily accessible to applications and users.

🧾 Author

👤 Abdulkadir Mohamed Nor
Machine Learning Enthusiast | DS & ML Bootcamp Participant
📧 abdukaadirmohamed25@gmail.com

