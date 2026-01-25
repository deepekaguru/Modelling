**Automobile Price Prediction Service**
End-to-End Machine Learning Pipeline on Azure ML Studio

<img width="1904" height="881" alt="image" src="https://github.com/user-attachments/assets/0389e759-37d0-4b21-9226-c9461ba91d3e" />


**Project Overview**

This project demonstrates a production-ready machine learning pipeline developed within Azure Machine Learning Studio. The goal is to predict vehicle market prices based on technical specifications, providing a scalable solution for inventory valuation in the automotive retail sector.

**Tech Stack & Infrastructure**
Platform: Azure Machine Learning Studio (SDK v2)
Deployment: Managed Online Endpoint (Real-time Inference)

**Pipeline Architecture**
The model follows a modular "Designer" workflow to ensure reproducibility and clean data handling:

1. Data Ingestion: Automobile Price Data (Raw).

2. Data Preprocessing: Handled missing values and used Normalize Data to scale numeric features (e.g., horsepower, peak-rpm).

3. Feature Transformation: Custom Python Script to rename and isolate predicted_price from scored labels for business readability.

4. Training: Linear Regression model trained on 70% of the dataset.

5. Evaluation: Validated model accuracy using Mean Absolute Error (MAE) and R-squared metrics.

**Deployment **
The final model is deployed as a REST Endpoint in the eastus2 region. This allows external retail applications to send vehicle data via JSON and receive an instant price prediction.
