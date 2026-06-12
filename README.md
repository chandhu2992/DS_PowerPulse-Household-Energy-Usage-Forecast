# DS_PowerPulse-Household-Energy-Usage-Forecast
# Household Power Consumption Prediction

## Overview
For this project, I built a predictive model to forecast household power consumption using a dataset from the UCI Machine Learning Repository. The data contains electric power consumption measurements from a single household, sampled at a one-minute rate over a period of almost 4 years. 

My primary objective was to develop and train a machine learning model capable of accurately predicting **Global Active Power (kW)** based on various input features.

---

## Table of Contents
1. [Data Source]
2. [ETL Process]
3. [Exploratory Data Analysis (EDA)]
4. [Feature Engineering]
5. [Modeling]
6. [Model Evaluation]

---

## Data Source
I sourced the dataset from the UCI Machine Learning Repository:
* **Dataset:** Individual household electric power consumption Dataset
* **Ingestion:** I fetched the dataset programmatically using the `ucimlrepo` library, which is documented in my `Power_Consumption_ETL.ipynb` notebook.

### Variables Table
| Variable Name | Role | Type | Description | Units | Missing Values |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Date** | Feature | Date | Date in format dd/mm/yyyy | - | No |
| **Time** | Feature | Categorical | Time in format hh:mm:ss | - | No |
| **Global_active_power** | **Target** | Continuous | Household global minute-averaged active power | kW | Yes (handled) |
| **Global_reactive_power**| Feature | Continuous | Household global minute-averaged reactive power | kW | Yes (handled) |
| **Voltage** | Feature | Continuous | Minute-averaged voltage | V | Yes (handled) |
| **Global_intensity** | Feature | Continuous | Household global minute-averaged current intensity | A | Yes (handled) |
| **Sub_metering_1** | Feature | Continuous | Kitchen energy (dishwasher, microwave, oven) | Wh | Yes (handled) |
| **Sub_metering_2** | Feature | Continuous | Laundry room energy (washing machine, dryer, light) | Wh | Yes (handled) |
| **Sub_metering_3** | Feature | Continuous | Climate control energy (water-heater, air-conditioner)| Wh | Yes (handled) |

> *Note: Raw missing values were originally marked as `?` in the text file, which I handled during the transformation step.*

### Dataset Files
* `household_power_consumption.txt` (~126.8 MB)

---

## ETL Process
I implemented a robust Extract, Transform, Load (ETL) pipeline to clean and prepare the data:

* **Extract:** Automatically downloads and reads the raw data directly from the UCI repository.
* **Transform:**
  * Replaced all missing values (`?`) with `NaN` and dropped those rows to keep the data clean.
  * Converted electrical features from string data types over to `float`.
  * Parsed and converted the `Date` and `Time` columns into unified datetime objects.
* **Load:** Combined the cleaned features and target variable into a finalized pandas DataFrame for modeling.

All of these steps are executed cleanly within my `Power_Consumption_ETL.ipynb` notebook.

---

## Exploratory Data Analysis (EDA)
I conducted an in-depth EDA to uncover trends, check data distributions, and look at feature correlations:
* **Descriptive Statistics:** Ran `df.describe()` to understand the range, mean, and variances of my variables.
* **Distributions:** Used `sns.histplot` to view feature distributions. Since several features showed heavy skewness, I applied **log transformations** to normalize them.
* **Correlation:** Generated a heatmap using `sns.heatmap` to check for multicollinearity, noting a strong correlation between `Global_active_power` and `Global_intensity`.
* **Time-Series Trends:** Used `sns.lineplot` to track and visualize long-term power consumption patterns across months and years.

---

## Feature Engineering
To help the models capture temporal trends and short-term habits, I engineered several new features:
* **DateTime Index:** Combined the `Date` and `Time` columns into a single continuous datetime index.
* **Temporal Features:** Extracted specific granularities like `hour`, `day`, `weekday`, `month`, and `year`.
* **Total Sub-Metering:** Summed up `Sub_metering_1`, `Sub_metering_2`, and `Sub_metering_3` into a single `Total_sub_metering` feature to capture total localized usage.
* **Rolling Windows:** Created `rolling_1h` and `rolling_3h` moving averages to capture short-term historical consumption momentum.
* **Daily Base Profiles:** Calculated `daily_avg_power` to serve as a macro baseline anchor.

---

## Modeling
I split the dataset into training and testing sets using `train_test_split` from `sklearn`. To avoid overfitting and reduce complexity, I selected a strategic subset of features for training: `hour`, `weekday`, `Voltage`, `Total_sub_metering`, and `daily_avg_power`.

I trained and compared three different models:
1. Linear Regression (Baseline)
2. Gradient Boosting Regressor
3. Random Forest Regressor

---

## Model Evaluation
I evaluated the models using three primary performance metrics: **Root Mean Squared Error (RMSE)**, **Mean Absolute Error (MAE)**, and **R-squared ($R^2$)**. 

After comparing the results in my notebook, the **Random Forest Regressor** outperformed the other models, demonstrating the best capability for handling the non-linear shifts and complex seasonal patterns present in the consumption data.


### Key Features:
* **Real-Time Prediction:** Users can adjust inputs (like Voltage, sub-metering values, and temporal settings) using intuitive sliders and dropdown menus to get an instant prediction of **Global Active Power (kW)**.
* **Interactive Dashboard:** Features dynamic visual aids that compare user inputs against baseline historical trends.
* **Model Deployment:** Loads the serialized, pre-trained Random Forest model directly in the backend for rapid inferences.
