🧠 Spinal Disorder Classification using XGBoost
This project focuses on developing a machine learning model to classify spinal disorders into three categories: Disk Herniation, Spondylolisthesis, and Normal using biomechanical and anatomical features.

📊 Dataset
The dataset contains 450 patient records with features such as pelvic tilt, sacral slope, lumbar lordosis angle, and other spinal measurements. Each record is labeled as one of the three classes:

0: Normal

1: Disk Herniation

2: Spondylolisthesis

🧠 Objective
To build an accurate and generalizable multi-class classification model for spinal disorder diagnosis using supervised learning.

✅ Methods Used
Data Preprocessing: Handled missing values and performed feature scaling.

Class Balancing: Applied SMOTE (Synthetic Minority Oversampling Technique) to balance the dataset.

Model Training: Used XGBoost for multi-class classification.

Evaluation: Used confusion matrix, classification report, and cross-validation to assess performance.

📈 Results
Achieved 93.5% accuracy with XGBoost.

Performed 10-fold cross-validation to ensure model generalizability.

Compared XGBoost’s performance with:

Decision Tree

Random Forest

LightGBM

CatBoost

Multi-Layer Perceptron (MLP)

TabNet

🚀 Tools & Technologies
Python

Pandas, NumPy

Scikit-learn

XGBoost, LightGBM, CatBoost

imbalanced-learn (SMOTE)

Matplotlib / Seaborn for visualization
