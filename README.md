# customer-transaction-prediction-ml
# 📊 Customer Transaction Prediction

## 🧠 Project Overview
This project aims to predict whether a customer will make a transaction in the future using machine learning techniques. The dataset contains anonymized features representing customer behavior.

The goal is to build a classification model that helps financial institutions identify potential customers and improve decision-making.

---

## 🎯 Objectives
- Analyze customer transaction data
- Build predictive machine learning models
- Compare model performance
- Identify the best model for production use

---

## 📁 Dataset Information
- 200 anonymized features (`var_0` to `var_199`)
- `ID_code` → unique identifier (removed during preprocessing)
- `target` → output variable  
  - `0` → No transaction  
  - `1` → Transaction  

---

## 🧹 Data Preprocessing
- Removed non-numeric column (`ID_code`)
- Checked for missing values and duplicates
- Feature scaling using StandardScaler
- Train-test split (80/20)

---

## 📊 Exploratory Data Analysis
- Target variable distribution analysis
- Correlation heatmap for feature relationships
- Feature distribution visualization

---

## 🤖 Models Used
- Logistic Regression
- Random Forest Classifier
- LightGBM Classifier ⭐

---

## ⚙️ Model Evaluation Metrics
- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC Score
- Precision-Recall Curve

---

## 🏆 Results
- LightGBM achieved the best performance among all models
- Random Forest also showed strong results
- Logistic Regression provided a good baseline

---

## 📈 Key Insights
- Dataset contains high-dimensional anonymized features
- Most features show low correlation, reducing multicollinearity
- Ensemble models perform better for this dataset

---

## ⚠️ Challenges Faced
- High dimensionality (200 features)
- Anonymized data (no feature meaning)
- Class imbalance
- Computational time during model tuning

---

## 🚀 Future Improvements
- Apply advanced feature selection techniques
- Use hyperparameter optimization (RandomizedSearchCV)
- Deploy model using Flask or Streamlit
- Try deep learning approaches

---

## 💼 Business Impact
This model can help banks:
- Identify high-potential customers
- Improve targeted marketing strategies
- Increase transaction rates
- Enhance customer engagement

---

## 🛠️ Technologies Used
- Python
- Pandas, NumPy
- Scikit-learn
- LightGBM
- Matplotlib, Seaborn

---

## 👩‍💻 Author
Induja Pushpanathan

---

⭐ If you found this project useful, consider giving it a star!
