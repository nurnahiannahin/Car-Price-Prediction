# Ford Car Price Prediction 🚗💰

This project uses Machine Learning to predict the price of used Ford cars based on various features such as model, year, mileage, and engine size.

## 📊 Dataset Overview

The dataset contains **17,966 entries** with the following features:

* **Model**: Focus, Fiesta, Puma, Kuga, etc.
* **Year**: Year of registration.
* **Transmission**: Manual, Automatic, or Semi-Auto.
* **Mileage**: Total miles driven.
* **FuelType**: Petrol, Diesel, Hybrid, etc.
* **EngineSize**: Capacity of the engine.
* **Price**: Target variable (GBP).

## 🛠️ Project Workflow

1. **Exploratory Data Analysis (EDA)**: Visualizing price distributions and feature correlations using `Seaborn` and `Matplotlib`.
2. **Data Preprocessing**: Handling categorical variables and splitting the data for training.
3. **Model Building**: Implementing a regression model to predict prices.
4. **Evaluation**: Assessing performance using the **R² Score** (the model achieved a high accuracy score of ~0.90+ in the final cells).

## 🚀 Technologies Used

* **Python**
* **Pandas** & **NumPy** (Data Manipulation)
* **Matplotlib** & **Seaborn** (Visualization)
* **Scikit-learn** (Machine Learning)

## 📈 Results

The model successfully predicts car prices with high precision, making it a useful tool for estimating market value based on historical data.
