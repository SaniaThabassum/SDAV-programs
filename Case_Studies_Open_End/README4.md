# Open-Ended Program 4: Student Performance Analysis Using Hypothesis Testing & Regression

## Aim
To analyze student academic performance using statistical methods such as hypothesis testing and regression analysis to identify factors influencing academic outcomes and understand relationships between different academic variables.

## Objectives
- To understand the application of hypothesis testing in student performance analysis.
- To collect, load and analyze student academic data.
- To identify factors influencing student performance, such as study hours, attendance and previous examination scores.
- To formulate null and alternative hypotheses for statistical analysis.
- To apply suitable hypothesis tests to compare student performance.
- To perform regression analysis to study relationships between academic variables.
- To predict student performance using regression models.
- To visualize and interpret statistical results.
- To draw meaningful conclusions based on the analysis.

## Theory

### 1. Student Performance Analysis
Student performance analysis involves studying academic data to understand the factors that influence students' academic outcomes.

Variables that can be considered include:
- Study hours.
- Class attendance.
- Previous examination marks.
- Assignment scores.
- Final examination marks.

Statistical techniques help identify patterns and relationships among these variables.

### 2. Hypothesis Testing
Hypothesis testing is a statistical method used to evaluate assumptions about a population based on sample data.

It helps determine whether differences in student performance are statistically significant.

- **Null Hypothesis (H₀):** Assumes that there is no significant difference or relationship between the variables being studied.
- **Alternative Hypothesis (H₁):** Assumes that a significant difference or relationship exists.

### 3. Student's t-Test
A t-test can be used to compare the academic performance of two groups of students.

Common types include:

- **One-Sample t-Test:** Compares the mean marks of a group with a specified benchmark.
- **Independent Two-Sample t-Test:** Compares the average marks of two independent student groups.
- **Paired t-Test:** Compares students' performance before and after a particular learning activity.

### 4. Correlation Analysis
Correlation analysis measures the strength and direction of the relationship between two variables.

For example, it can be used to analyze the relationship between study hours and examination marks.

The Pearson correlation coefficient ranges from -1 to +1.

- Positive correlation: Both variables tend to increase together.
- Negative correlation: One variable tends to decrease as the other increases.
- Zero correlation: No linear relationship is observed.

### 5. Linear Regression
Linear regression is used to model the relationship between an independent variable and a dependent variable.

For student performance analysis:

**Y = a + bX**

Where:
- Y = Predicted examination marks.
- X = Study hours or another academic factor.
- a = Intercept.
- b = Regression coefficient.

Multiple linear regression can also be used to analyze several factors simultaneously.

### 6. Model Evaluation
Regression models can be evaluated using:

- **MAE:** Measures the average absolute prediction error.
- **MSE:** Measures the average squared prediction error.
- **RMSE:** Measures the square root of the mean squared error.
- **R² Score:** Indicates how much variation in student performance is explained by the model.

### 7. Data Visualization
Visualization helps understand student performance patterns and statistical relationships.

Common visualizations include:
- Histograms of examination marks.
- Scatter plots of study hours and marks.
- Correlation heatmaps.
- Regression lines.
- Actual vs Predicted performance plots.

## Libraries Used
- **NumPy:** For numerical calculations and array operations.
- **Pandas:** For loading, processing and analyzing student datasets.
- **Matplotlib:** For graphical representation of student performance.
- **Seaborn:** For statistical visualization and correlation analysis.
- **SciPy:** For performing statistical tests and calculating p-values.
- **Statsmodels:** For regression analysis and statistical summaries.
- **Scikit-learn:** For building and evaluating predictive models.

## Methodology
1. Import the required Python libraries.
2. Load the student performance dataset.
3. Explore the dataset and identify relevant academic variables.
4. Handle missing values and preprocess the data.
5. Calculate descriptive statistics such as mean, median and standard deviation.
6. Formulate null and alternative hypotheses.
7. Apply suitable hypothesis tests to compare student performance.
8. Calculate test statistics and p-values.
9. Perform correlation analysis to identify relationships between academic variables.
10. Build a linear or multiple linear regression model.
11. Split the dataset into training and testing sets, where applicable.
12. Predict student performance using the trained model.
13. Evaluate the model using suitable performance metrics.
14. Generate visualizations and interpret the results.
15. Draw conclusions based on statistical findings.

## Expected Outputs
- Student performance dataset analysis.
- Descriptive statistical measures.
- Hypothesis testing results.
- t-Test statistics and p-values.
- Correlation coefficients.
- Regression equations and coefficients.
- Regression visualizations.
- Actual vs Predicted student performance plots.
- Model evaluation metrics.
- Statistical interpretation and final conclusion.

## Applications
- **Education:** Understanding factors affecting academic performance.
- **Academic Institutions:** Identifying students who may benefit from additional academic support.
- **Performance Evaluation:** Comparing academic outcomes between different student groups.
- **Educational Research:** Studying the relationship between attendance, study habits and examination results.
- **Machine Learning:** Developing predictive models for academic performance.
- **Data Science:** Applying statistical techniques to educational datasets.

## Conclusion
Student performance analysis using hypothesis testing and regression provides valuable insights into academic outcomes. Hypothesis testing helps identify statistically significant differences between student groups, while regression analysis helps understand relationships between academic factors and examination performance. These techniques support data-driven educational analysis and help identify factors associated with better academic outcomes.

## Course Outcomes
- **CO3:** Develop and interpret linear statistical models using correlation, regression, and curve fitting techniques for data analysis.
- **CO4:** Evaluate sampling techniques and sampling distributions to estimate population parameters and quantify uncertainty in statistical inference.
