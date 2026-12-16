An interactive breast cancer classification application built with Python, Streamlit, and Machine Learning. Using Logistic Regression and the Wisconsin Diagnostic Breast Cancer dataset, the system analyzes cell nuclei measurements to classify breast tumours as benign or malignant, with probability-based predictions and interactive data visualization.



# Breast Cancer Predictor | Machine Learning Web Application

An interactive machine learning application designed to classify breast tumours as **Benign or Malignant** based on cell nuclei characteristics. Developed using Python and Streamlit, the application combines a Logistic Regression classification model with interactive visualizations to make machine learning predictions more accessible and understandable.

## Project Overview

Breast cancer classification is an important application of machine learning in medical research. This project explores how supervised machine learning techniques can be applied to cell nuclei measurement data to distinguish between benign and malignant breast tumours.

The application uses the **Wisconsin Diagnostic Breast Cancer (WDBC) dataset** to train a Logistic Regression model. Users can interact with different measurement parameters through adjustable sliders and instantly receive a predicted classification along with the corresponding probability scores.

## Key Features

- **Machine Learning Classification:** Implements a Logistic Regression model to distinguish between benign and malignant breast tumours.
- **Data Preprocessing:** Cleans the dataset, handles diagnosis labels, and prepares numerical features for model training.
- **Feature Standardization:** Applies StandardScaler to normalize input features before model prediction.
- **Interactive Input Interface:** Provides adjustable sliders for 30 cell nuclei measurements, including radius, texture, perimeter, area, smoothness, compactness, concavity, and symmetry.
- **Interactive Data Visualization:** Uses Plotly radar charts to visualize mean, standard error, and worst-value measurements across selected cellular characteristics.
- **Prediction Probabilities:** Displays the predicted tumour classification alongside the estimated probabilities for benign and malignant outcomes.
- **User-Friendly Dashboard:** Developed with Streamlit to provide an accessible and interactive interface.

## Technologies & Tools

- Python
- Scikit-learn
- Pandas
- NumPy
- Streamlit
- Plotly
- Logistic Regression
- StandardScaler
- Pickle

## Model Development Workflow

1. **Dataset Preparation:** Load and clean the breast cancer dataset by removing unnecessary columns and encoding diagnosis labels.
2. **Feature Processing:** Separate independent features and target labels, followed by feature standardization.
3. **Model Training:** Train a Logistic Regression classifier using the prepared dataset.
4. **Model Evaluation:** Evaluate classification performance using accuracy and a classification report.
5. **Model Serialization:** Save the trained model and scaler using Pickle for subsequent predictions.
6. **Web Application Development:** Integrate the trained model into a Streamlit dashboard for interactive classification and visualization.

## Application Preview

The dashboard allows users to explore cellular measurements, visualize feature distributions through radar charts, and observe the model's predicted classification and probability scores.

## Project Objective

The primary objective of this project is to demonstrate the practical application of machine learning in medical data analysis through an interactive classification system. It also provides hands-on experience in data preprocessing, supervised learning, model evaluation, and the development of interactive machine learning applications.

## Disclaimer

This application is developed for educational and research purposes only. Its predictions are not intended to replace professional medical assessment, clinical testing, or diagnosis.











<img width="1907" height="875" alt="image" src="https://github.com/user-attachments/assets/1015524c-3b86-498b-a80a-47595c71c297" />
















link to get the app : https://app-breast-cancer-predict-93cbd8vatesluxgqeyot29.streamlit.app/
