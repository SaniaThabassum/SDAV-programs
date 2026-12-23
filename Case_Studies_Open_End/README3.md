# Open-Ended Program 3: Regression Analysis for House Price Prediction

## Aim
To develop a regression-based predictive model for estimating house prices using relevant property features such as area, number of bedrooms, location and other factors, and analyze the relationship between these variables using statistical techniques.

## Objectives
- To understand the fundamentals of regression analysis.
- To study the relationship between house prices and property-related variables.
- To collect, load and preprocess a housing dataset.
- To identify important features that influence house prices.
- To apply linear regression for predicting house prices.
- To estimate regression coefficients and interpret their significance.
- To visualize relationships between house features and prices.
- To evaluate the performance of the regression model.
- To make predictions for new houses using the trained model.

## Theory

### 1. Regression Analysis
Regression analysis is a statistical technique used to understand the relationship between a dependent variable and one or more independent variables.

In house price prediction:
- **Dependent Variable:** House price.
- **Independent Variables:** Area, number of bedrooms, bathrooms, location and other property features.

Regression helps identify how changes in property features are associated with changes in house prices.

### 2. Simple Linear Regression
Simple linear regression models the relationship between one independent variable and one dependent variable.

**Equation:**

Y = a + bX

Where:
- Y = Predicted house price.
- X = Independent variable.
- a = Intercept.
- b = Regression coefficient (slope).

### 3. Multiple Linear Regression
Multiple linear regression uses two or more independent variables to predict a dependent variable.

**Equation:**

Y = β₀ + β₁X₁ + β₂X₂ + ... + βₙXₙ

Where:
- Y = Predicted house price.
- β₀ = Intercept.
- β₁, β₂, ..., βₙ = Regression coefficients.
- X₁, X₂, ..., Xₙ = Independent variables.

### 4. Data Preprocessing
Data preprocessing involves preparing the housing dataset before applying regression techniques.

It includes:
- Handling missing values.
- Removing duplicate records.
- Identifying and handling outliers.
- Encoding categorical variables such as location.
- Selecting relevant features.
- Splitting data into training and testing sets.

### 5. Model Training
Model training involves using historical housing data to identify the relationship between property features and house prices.

The regression model learns coefficients that minimize the difference between actual and predicted prices.

### 6. Model Evaluation
The performance of the regression model can be evaluated using the following metrics:

- **Mean Absolute Error (MAE):** Measures the average absolute difference between actual and predicted prices.
- **Mean Squared Error (MSE):** Measures the average squared prediction error.
- **Root Mean Squared Error (RMSE):** Represents the square root of MSE.
- **R-Squared (R²):** Measures how much variation in house prices is explained by the regression model.

### 7. Data Visualization
Visualization helps understand the relationships between housing features and prices.

Common visualizations include:
- Scatter plots.
- Regression lines.
- Correlation heatmaps.
- Actual vs Predicted price plots.
- Residual plots.

## Libraries Used
- **NumPy:** For numerical computations and mathematical operations.
- **Pandas:** For loading, cleaning and analyzing housing datasets.
- **Matplotlib:** For creating graphs and visualizing relationships.
- **Seaborn:** For statistical visualization and correlation heatmaps.
- **Scikit-learn:** For building, training and evaluating regression models.
- **Statsmodels:** For statistical regression analysis and model summaries.

## Methodology
1. Import the required Python libraries.
2. Load the housing dataset.
3. Explore the dataset and identify relevant features.
4. Perform data preprocessing and handle missing values.
5. Analyze correlations between house prices and property features.
6. Select independent and dependent variables.
7. Split the dataset into training and testing sets.
8. Build a simple or multiple linear regression model.
9. Train the model using the training dataset.
10. Predict house prices using the testing dataset.
11. Evaluate model performance using MAE, MSE, RMSE and R².
12. Visualize actual and predicted house prices.
13. Analyze residuals and interpret the regression results.
14. Draw conclusions based on the model performance.

## Expected Outputs
- Housing dataset analysis.
- Cleaned and preprocessed dataset.
- Correlation analysis of housing features.
- Regression coefficients and equations.
- Actual vs Predicted house price visualization.
- Regression plots.
- Residual analysis.
- MAE, MSE, RMSE and R² values.
- Predicted house prices.
- Statistical interpretation and final conclusion.

## Applications
- **Real Estate:** Estimating property prices based on market and property features.
- **Property Investment:** Understanding factors influencing property values.
- **Urban Planning:** Analyzing property price variations across locations.
- **Banking:** Supporting property valuation for home loans.
- **Machine Learning:** Developing predictive models using regression techniques.
- **Data Science:** Applying statistical analysis to real-world datasets.

## Conclusion
Regression analysis for house price prediction demonstrates the practical application of statistical modelling and machine learning in predicting real-world values. By analyzing property features and their relationship with house prices, regression models can estimate property values and identify important influencing factors. Model evaluation metrics and visualizations help assess prediction accuracy and understand the effectiveness of the developed model.

## Course Outcome
**CO3:** Develop and interpret linear statistical models using correlation, regression, and curve fitting techniques for data analysis.
