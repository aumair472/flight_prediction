# Flight Price Prediction

A simple End-to-End Machine Learning project to predict flight ticket prices using feature engineering and regression models.



## Project Goal

Predict flight prices based on:

- Airline

- Source & Destination

- Date of Journey

- Departure & Arrival Time

- Duration

- Total Stops

- Additional Info

## Dataset

    Data_Train.xlsx → Training data (with Price)

    Test_set.xlsx → Test data (without Price)

## Steps Performed
### 1️⃣ Data Preprocessing

- Merged train & test datasets

- Checked missing values

- Removed unnecessary columns

### 2️⃣ Feature Engineering

- Extracted Day, Month, Year from journey date

- Extracted Hours & Minutes from arrival and departure times

- Converted Duration into hours & minutes

- Converted Total Stops into numeric values

### 3️⃣ Encoding

- Applied Label Encoding

- (Optional) Used pd.get_dummies() for One-Hot Encoding

## Model Ready

After preprocessing:

- All features converted to numeric

- Dataset cleaned

- Ready for regression models like:

    - Linear Regression

    - Random Forest

    - XGBoost

    - Gradient Boosting

## Outcome

Cleaned and transformed dataset ready for flight price prediction modeling.


## ⭐ If you found this helpful, consider starring the repo!