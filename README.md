# Hotel Booking Cancellation Prediction

## 🧠 Business Problem
High booking cancellation rates (~33%) lead to lost revenue and inefficient resource planning.  
This project aims to identify key drivers of cancellations and build a predictive model to support proactive decision-making.

---

## 📊 Dataset
- 36,285 bookings
- 17 features (customer type, lead time, price, etc.)

---

## 🔍 Key Insights
- Longer lead times significantly increase cancellation risk
- Online bookings have the highest cancellation rates
- Repeat customers and special requests reduce cancellation likelihood
- Peak season (Aug–Oct) shows higher cancellations

---

## 🤖 Modelling
Models used:
- Logistic Regression
- Random Forest
- XGBoost

Best model:
- Random Forest
  - Accuracy: 90%
  - ROC-AUC: 0.96

---

## 💼 Business Recommendations
- Introduce deposits for high-risk bookings
- Encourage early confirmation for long-lead bookings
- Offer loyalty incentives to repeat customers
- Use predictive model in booking systems to flag high-risk reservations

---

## 🚀 Business Impact
This solution can:
- Reduce cancellation rates
- Improve revenue stability
- Enable proactive customer management

---

## 🛠️ Tools Used
- Python (Pandas, NumPy, scikit-learn)
- Data visualisation (Matplotlib/Seaborn)
