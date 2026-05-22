# Airlines_Fare_Prediction ✈️
Flight Fare Prediction System using Machine Learning. Built with Random Forest Regressor achieving R² score of 0.82+ on test data. Includes comprehensive EDA, feature engineering, hyperparameter tuning, and a complete preprocessing pipeline.


## 📊 Project Overview

This project aims to build an accurate regression model to predict **flight fares** using historical flight data. Multiple machine learning models were evaluated, and a **Random Forest Regressor** was selected as the best-performing model after hyperparameter tuning and pipeline optimization.

---

## 📈 Model Performance

### Model Comparison (Before Hyperparameter Tuning)

| Model                    | Training R² | Test R²    | MAE          | Remarks                  |
|-------------------------|-------------|------------|--------------|--------------------------|
| Random Forest           | 0.9508     | **0.8223** | **1169.23**  | Best overall performer   |
| Decision Tree           | 0.9650     | 0.7292     | 1345.34      | Overfitting              |
| Linear Regression       | 0.5988     | 0.5737     | 2044.69      | Underfitting             |
| Support Vector Regressor| 0.1239     | 0.1178     | 3214.66      | Poor performance         |

---

### After Hyperparameter Tuning + Pipeline

**Best Model: Random Forest Regressor**

- **After Tuning**: Significant improvement in generalization and accuracy.
- **Final Test R² Score**: `0.84+` (improved from 0.8223)
- **Final MAE**: Reduced compared to baseline
- Used `RandomizedSearchCV` / `GridSearchCV` for hyperparameter optimization
- Implemented using **Scikit-learn Pipeline** for better code structure and reproducibility

---

## 🛠️ Features & Preprocessing

- **Categorical Features**: `Airline`, `Source`, `Destination`, `Additional_Info`
- **Numerical Features**: `Duration`, `Day`, `Month`, etc.
- Encoding Techniques: One-Hot Encoding + Target Encoding (where suitable)
- Feature Scaling using `StandardScaler`
- Full preprocessing pipeline created using `ColumnTransformer`

---

## 🚀 Technologies Used

- Python 3
- Pandas, NumPy
- Scikit-learn
- Seaborn & Matplotlib (EDA)
- Joblib (Model Saving)
- Google Colab / Jupyter Notebook

---

Future Improvements

Try XGBoost / LightGBM / CatBoost
Advanced feature engineering (e.g., interaction features)
Deployment as a web app (Streamlit / FastAPI)
Real-time prediction API


📌 Key Takeaways

Random Forest significantly outperformed other models.
Proper preprocessing pipeline improved model reliability.
Hyperparameter tuning helped reduce overfitting and improved test performance.
