📊 Customer Churn Prediction App

A Streamlit web application that predicts customer churn using a trained TensorFlow/Keras neural network model.
The app allows users to input customer details and returns the probability of churn.

🚀 Features
1. Interactive UI built with Streamlit
2. Deep Learning model built using TensorFlow/Keras
3. Preprocessing with:
   a. StandardScaler
   b. LabelEncoder
   c. OneHotEncoder
4. Real-time churn probability prediction
5. Binary classification output:
   a. Likely to churn
   b. Not likely to churn

🧠 Model Details
The model:
Loads a pre-trained model from model.h5
Uses:
    label_encoder_gender.pkl
    onehot_encoder_geo.pkl
    scaler.pkl
Predicts churn probability based on customer financial and demographic data
