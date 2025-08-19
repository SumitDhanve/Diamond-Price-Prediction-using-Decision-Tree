# Diamond-Price-Prediction-using-Decision-Tree
## Project Overview
This project aims to predict diamond prices using a Decision Tree Regressor. By analyzing features such as carat, cut, color, clarity, and dimensions (x, y, z), the model learns decision rules to estimate the diamond price.

## Dataset
Rows: 53,940

Columns: 10

## Features

Numerical:

carat → Weight of the diamond

depth, table → Physical proportions

x, y, z → Length, width, and depth (in mm)

Categorical:

cut → Quality of cut (Fair, Good, Very Good, Premium, Ideal)

color → Diamond color grading (D–J)

clarity → Clarity grading (IF, VVS1, VVS2, VS1, VS2, SI1, SI2, I1)

Target Variable:

price → Diamond price in USD

## Project Workflow
1. Data Understanding

Dataset contains 53,940 rows × 10 columns.

Mixture of categorical and numerical features.

2. Data Cleaning

No missing values in dataset.

Checked distributions and outliers.

3. Feature Engineering

Converted categorical variables (cut, color, clarity) into numeric using Label Encoding.

4. EDA (Exploratory Data Analysis)

Univariate Analysis: Histograms, boxplots of price and other features.

Bivariate Analysis: Scatterplots (carat vs price), boxplots (cut vs price).

Found carat, cut, color, and clarity as major influencers of price.

5. Model Preparation

Feature Matrix X: All features except price.

Target y: price.

Train-Test Split: 80% training, 20% testing.

6. Model Building

Applied Decision Tree Regressor.

Tuned hyperparameters (max_depth, min_samples_split) for better generalization.

7. Model Evaluation

## Metrics Used:
R² Score

Mean Absolute Error (MAE)

Mean Squared Error (MSE)

## Results
The model can successfully predict diamond prices.

Key Predictors of Price:

carat → Strongest positive influence.

cut, color, clarity → Quality-based factors.

x, y, z → Dimensions also impact price.

## Technologies Used
Python 🐍

Pandas, NumPy → Data manipulation

Matplotlib, Seaborn → Visualization & EDA

Scikit-learn → Decision Tree Regressor & Evaluation

Matplotlib, Seaborn → Visualization & EDA

Scikit-learn → Decision Tree Regressor & Evaluation
