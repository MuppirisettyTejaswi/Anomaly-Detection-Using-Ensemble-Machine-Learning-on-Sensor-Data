

## 🚀 AnaVerse 2.0 – Sensor Anomaly Detection Pipeline

## 📌 Project Overview

This project presents a **complete end-to-end Machine Learning pipeline** built to detect anomalies from high-dimensional sensor data.

The workflow covers everything from **data loading and exploratory analysis to advanced feature engineering, model training, evaluation, comparison, and final submission generation** — making it competition-ready and production-structured.

The primary objective is to build a **robust and high-performing classification model** capable of accurately predicting anomalies in unseen test data.



## 🧠 Key Highlights

✅ Structured & modular ML pipeline
✅ Advanced statistical feature engineering
✅ Imbalance-aware model training
✅ Cross-validation based evaluation
✅ Multi-model comparison framework
✅ Automated best model selection
✅ Final Kaggle-ready submission generation



## 📊 Workflow Architecture

### 1️⃣ Data Processing

* Loaded high-performance `.parquet` datasets
* Handled date-time feature extraction (day, month, dayofweek)
* Checked missing values & class imbalance

### 2️⃣ Exploratory Data Analysis

* Statistical summaries
* Distribution visualizations
* Correlation heatmap
* Class-wise feature comparison

### 3️⃣ Advanced Feature Engineering

Created powerful statistical features from sensor signals:

* `sensor_mean`
* `sensor_std`
* `sensor_min`
* `sensor_max`
* `sensor_range`
* `high_z_count` (outlier intensity indicator using Z-score > 3)

These features significantly improve anomaly separability.



## 🤖 Models Implemented

The project compares multiple classification algorithms:

* Logistic Regression
* Linear SVM
* Decision Tree
* Random Forest
* HistGradientBoosting
* CatBoost

Each model is evaluated using:

* Accuracy
* Precision (Macro)
* Recall (Macro)
* F1 Score (Macro)
* Confusion Matrix
* 5-Fold Stratified Cross Validation


## 🏆 Model Selection Strategy

A structured comparison table ranks models based on **F1 Score**, ensuring:

✔️ Balanced performance on imbalanced data
✔️ Reduced overfitting
✔️ Reliable generalization

The best-performing model is automatically selected and used for final test prediction.



## 📦 Final Output

* Test data processed identically to training data
* Scaling applied conditionally
* Predictions generated using best model
* Final submission saved as:
sample_submission.parquet
Ready for direct competition submission 🚀

## 🛠 Tech Stack

* Python
* Pandas & NumPy
* Matplotlib & Seaborn
* Scikit-learn
* CatBoost
  
## 📈 What Makes This Project Strong?

✔ Clean modular structure
✔ Real-world ML workflow
✔ Strong feature engineering
✔ Proper evaluation methodology
✔ Competition-ready output
✔ Reproducible and scalable


## 🎯 Conclusion

This project demonstrates a **production-style anomaly detection pipeline** combining statistical feature extraction and ensemble learning techniques to build a highly robust classifier.

It reflects strong capabilities in:

* Data preprocessing
* Feature engineering
* Model optimization
* Performance evaluation
* End-to-end ML deployment workflow


