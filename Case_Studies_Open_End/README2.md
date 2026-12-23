# Open-Ended Program 2: Quality Control Using Probability Distributions & Hypothesis Testing

## Aim
To apply probability distributions and hypothesis testing techniques in quality control to analyze product quality, identify variations in manufacturing processes, and determine whether products meet predefined quality standards.

## Objectives
- To understand the application of probability distributions in quality control.
- To study random variations in manufacturing processes.
- To apply normal and other suitable probability distributions to quality-related data.
- To calculate probabilities associated with product measurements.
- To formulate null and alternative hypotheses for quality testing.
- To perform hypothesis testing to evaluate manufacturing quality.
- To calculate test statistics and p-values.
- To interpret statistical results and determine whether a manufacturing process meets quality requirements.

## Theory

### 1. Probability Distributions
A probability distribution describes how the values of a random variable are distributed. In quality control, probability distributions help analyze variations in product measurements, defects and manufacturing outcomes.

Common distributions include:

- **Normal Distribution:** Used to model continuous measurements such as product weight, length and diameter.
- **Binomial Distribution:** Used to model the number of defective products in a fixed number of items.
- **Poisson Distribution:** Used to model the number of defects occurring within a specified interval.

### 2. Normal Distribution
The normal distribution is a continuous probability distribution with a symmetric, bell-shaped curve.

It is commonly used in manufacturing quality control to analyze product measurements and determine whether they fall within acceptable limits.

**Z-Score Formula:**

Z = (X − μ) / σ

Where:
- X = Observed measurement.
- μ = Population mean.
- σ = Population standard deviation.
- Z = Standard score.

### 3. Quality Control
Quality control is the process of monitoring and evaluating products to ensure they meet predefined quality standards.

It involves:
- Measuring product characteristics.
- Identifying variations in manufacturing.
- Detecting defective products.
- Comparing measurements with acceptable limits.
- Evaluating whether the manufacturing process meets quality requirements.

### 4. Hypothesis Testing
Hypothesis testing is a statistical technique used to make decisions about population parameters using sample data.

It helps determine whether observed variations in product quality are statistically significant.

- **Null Hypothesis (H₀):** The manufacturing process meets the specified quality standard.
- **Alternative Hypothesis (H₁):** The manufacturing process does not meet the specified quality standard.

### 5. Z-Test
A Z-test is used to determine whether a sample mean differs significantly from a specified population mean when the required assumptions are satisfied.

**Formula:**

Z = (x̄ − μ) / (σ / √n)

Where:
- x̄ = Sample mean.
- μ = Specified population mean.
- σ = Population standard deviation.
- n = Sample size.

### 6. P-Value and Significance Level
- **P-Value:** Measures the evidence against the null hypothesis.
- **Significance Level (α):** The threshold used to determine statistical significance.

Decision:
- If p-value is less than α, reject the null hypothesis.
- If p-value is greater than or equal to α, fail to reject the null hypothesis.

## Libraries Used
- **NumPy:** For numerical operations and statistical calculations.
- **Pandas:** For handling and analyzing quality control datasets.
- **Matplotlib:** For visualizing probability distributions and quality measurements.
- **SciPy:** For probability calculations and statistical hypothesis testing.
- **Statsmodels:** For statistical analysis and hypothesis testing.

## Methodology
1. Import the required Python libraries.
2. Create or load a manufacturing quality dataset.
3. Identify the quality parameters such as product weight, length or diameter.
4. Calculate the mean and standard deviation of the measurements.
5. Fit a suitable probability distribution to the data.
6. Visualize the distribution using histograms and probability curves.
7. Calculate the probability of measurements falling outside acceptable quality limits.
8. Formulate the null and alternative hypotheses.
9. Select an appropriate statistical hypothesis test.
10. Calculate the test statistic and p-value.
11. Compare the p-value with the significance level.
12. Determine whether the observed quality measurements satisfy the specified standard.
13. Interpret the results and draw conclusions.

## Expected Outputs
- Manufacturing quality dataset analysis.
- Mean and standard deviation of product measurements.
- Probability distribution visualization.
- Histogram and normal distribution curve.
- Probability of defective products.
- Hypothesis testing results.
- Test statistic and p-value.
- Decision regarding the null hypothesis.
- Statistical interpretation and final conclusion.

## Applications
- **Pharmaceutical Industry:** Checking whether medicine bottles contain the required quantity.
- **Manufacturing:** Monitoring product dimensions and identifying defective items.
- **Food Industry:** Maintaining consistency in product weight and quality.
- **Automobile Industry:** Checking the quality and dimensions of manufactured components.
- **Electronics:** Monitoring variations in component specifications.
- **Machine Learning:** Applying probability distributions and statistical inference to real-world datasets.

## Conclusion
Quality control using probability distributions and hypothesis testing helps evaluate manufacturing processes and maintain product standards. Probability distributions are used to understand variations in product measurements, while hypothesis testing determines whether observed differences are statistically significant. These techniques support quality assessment, defect identification and reliable decision-making in manufacturing industries.

## Course Outcomes
- **CO2:** Analyze and model random phenomena using discrete and continuous probability distributions, and compute expectations, moments, and variance for decision-making.
- **CO4:** Evaluate sampling techniques and sampling distributions to estimate population parameters and quantify uncertainty in statistical inference.
