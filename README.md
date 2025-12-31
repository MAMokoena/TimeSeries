# TimeSeries
Lithium-Ion Battery Cycle Life Time-Series 
# Battery Degradation Time-Series Forecasting

This repository implements multiple **time-series and machine-learning models** for predicting **battery cycle life and degradation behavior** using lithium-ion charge–discharge data.

The dataset consists of **cycle-level electrochemical and thermal features** collected across the full lifespan of multiple battery cells.

---

## 📊 Dataset Description

Each row represents **one battery cycle**.

### Columns
- **IR** – Internal resistance  
- **QC** – Charge capacity  
- **QD** – Discharge capacity  
- **Tavg** – Average temperature  
- **Tmin** – Minimum temperature  
- **Tmax** – Maximum temperature  
- **chargetime** – Charge duration  
- **cycle** – Cycle index  
- **battery_id** – Unique battery identifier  
- **cycle_life** – End-of-life cycle count (target)  
- **C1, Q1, C2** – Engineered early-cycle features  

---

## 🧠 Models Implemented

### Machine Learning
- Support Vector Regression (**SVR**)
- Random Forest Regressor
- XGBoost Regressor

### Statistical Time Series
- **ARIMA**

### Deep Learning
- **LSTM (Keras / TensorFlow)**

---

## ⚙️ Installation

```bash
pip install -r requirements.txt
