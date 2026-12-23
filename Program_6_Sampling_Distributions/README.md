# Program 6: Sampling Distributions, Z-Test & Confidence Intervals

## Aim
To study sampling distributions, compute standard error, construct confidence intervals, and apply large-sample Z-tests for means and proportions to perform statistical inference and make decisions based on sample data.

## Objectives
- To understand the concept of sampling distributions.
- To calculate the standard error of sample statistics.
- To construct confidence intervals for population parameters.
- To understand and apply the Z-test for large samples.
- To perform hypothesis testing for population means and proportions.
- To interpret p-values and determine the statistical significance of results.
- To draw conclusions about population parameters using sample data.

## Theory

### 1. Sampling Distribution
A sampling distribution is the probability distribution of a statistic obtained from different samples drawn from the same population. It helps understand how sample statistics vary and how they can be used to estimate population parameters.

### 2. Standard Error
Standard error measures the variability of a sample statistic across different samples. It indicates how accurately a sample statistic estimates the corresponding population parameter.

For the sample mean:

**SE = σ / √n**

Where:
- σ = Population standard deviation
- n = Sample size

### 3. Central Limit Theorem (CLT)
The Central Limit Theorem states that when sufficiently large random samples are drawn from a population, the sampling distribution of the sample mean approaches a normal distribution, regardless of the original population distribution, under suitable conditions.

### 4. Confidence Intervals
A confidence interval is a range of values used to estimate an unknown population parameter with a specified confidence level.

For a population mean with known standard deviation:

**Confidence Interval = x̄ ± Z × (σ / √n)**

Where:
- x̄ = Sample mean
- Z = Critical Z-value
- σ = Population standard deviation
- n = Sample size

Common confidence levels:
- 90% – Z = 1.645
- 95% – Z = 1.96
- 99% – Z = 2.576

### 5. Z-Test for Population Mean
A Z-test is a statistical hypothesis-testing method used to determine whether a sample mean differs significantly from a specified population mean, particularly when the population standard deviation is known and the sample is sufficiently large.

**Z = (x̄ − μ) / (σ / √n)**

Where:
- x̄ = Sample mean
- μ = Hypothesized population mean
- σ = Population standard deviation
- n = Sample size

### 6. Z-Test for Population Proportion
A Z-test for proportions is used to determine whether the observed sample proportion differs significantly from a hypothesized population proportion.

**Z = (p̂ − p₀) / √[p₀(1 − p₀) / n]**

Where:
- p̂ = Sample proportion
- p₀ = Hypothesized population proportion
- n = Sample size

### 7. Hypothesis Testing
Hypothesis testing is a statistical procedure used to make decisions about population parameters based on sample data.

- **Null Hypothesis (H₀):** Assumes that there is no significant difference or effect.
- **Alternative Hypothesis (H₁):** Represents the presence of a significant difference or effect.
- **Significance Level (α):** The probability of rejecting a true null hypothesis.
- **P-value:** Helps determine whether the observed result is statistically significant.

## Libraries Used
- **NumPy:** For numerical operations and statistical calculations.
- **Matplotlib:** For visualizing sampling distributions and statistical results.
- **SciPy:** For statistical functions, probability calculations and Z-test-related computations.
- **Statsmodels:** For hypothesis testing and statistical inference.

## Methodology
1. Import the required Python libraries.
2. Define the population or sample dataset.
3. Calculate the sample mean and standard deviation.
4. Generate sampling distributions using repeated sampling.
5. Calculate the standard error of the sample mean.
6. Apply the Central Limit Theorem through simulation.
7. Construct confidence intervals for population parameters.
8. Formulate null and alternative hypotheses.
9. Perform large-sample Z-tests for means and proportions.
10. Calculate Z-statistics and p-values.
11. Compare the p-value with the significance level.
12. Interpret the results and draw conclusions.

## Expected Outputs
- Sample mean and standard deviation.
- Sampling distribution visualization.
- Standard error calculation.
- Demonstration of the Central Limit Theorem.
- Confidence intervals at different confidence levels.
- Z-statistic and p-value for hypothesis testing.
- Hypothesis testing decisions.
- Statistical interpretation and final conclusions.

## Applications
- **Pharmaceutical Quality Control:** Checking whether the average quantity of medicine filled in bottles meets the required standard.
- **Healthcare:** Estimating population health parameters using sample data.
- **Manufacturing:** Monitoring product quality and identifying deviations from standards.
- **Education:** Analyzing student performance using sample data.
- **Business:** Estimating customer preferences and population proportions.
- **Machine Learning:** Understanding sampling variability and statistical inference.

## Conclusion
Sampling distributions and statistical inference are important tools for analyzing sample data and drawing conclusions about populations. Standard error helps measure sampling variability, while confidence intervals provide estimates of population parameters. Z-tests help determine whether observed differences in sample means or proportions are statistically significant. These techniques support reliable, data-driven decision-making in real-world applications.

## Course Outcome
**CO4:** Evaluate sampling techniques and sampling distributions to estimate population parameters and quantify uncertainty in statistical inference.
