# Program 7: Student's t-Test & Chi-Square Test (Goodness of Fit)

## Aim
To apply Student's t-distribution for small-sample hypothesis testing, including one-sample, two-sample and paired t-tests, and perform Chi-Square tests for goodness of fit and test of independence.

## Objectives
- To understand the Student's t-distribution and its applications.
- To perform one-sample t-tests for comparing sample means with population means.
- To perform two-sample t-tests to compare the means of two independent groups.
- To perform paired t-tests to analyze differences between related observations.
- To apply the Chi-Square goodness-of-fit test to determine whether observed data follows an expected distribution.
- To perform Chi-Square tests of independence to identify relationships between categorical variables.
- To interpret test statistics, p-values and statistical significance.
- To draw conclusions based on hypothesis testing.

## Theory

### 1. Student's t-Distribution
Student's t-distribution is a probability distribution used for statistical inference, especially when dealing with small sample sizes and when the population standard deviation is unknown.

It is similar to the normal distribution but has heavier tails. Its shape depends on the degrees of freedom.

### 2. One-Sample t-Test
A one-sample t-test is used to determine whether the mean of a sample differs significantly from a specified population mean.

**Formula:**

t = (x̄ − μ) / (s / √n)

Where:
- x̄ = Sample mean
- μ = Hypothesized population mean
- s = Sample standard deviation
- n = Sample size

### 3. Two-Sample t-Test
A two-sample t-test is used to determine whether there is a significant difference between the means of two independent groups.

It is commonly used to compare two different sets of observations.

### 4. Paired t-Test
A paired t-test is used to compare two related sets of observations, such as measurements taken before and after a particular treatment or activity.

It analyzes the mean difference between paired observations.

### 5. Chi-Square Goodness-of-Fit Test
The Chi-Square goodness-of-fit test determines whether the observed frequency distribution significantly differs from an expected frequency distribution.

**Formula:**

χ² = Σ [(O − E)² / E]

Where:
- O = Observed frequency
- E = Expected frequency
- Σ = Sum over all categories

### 6. Chi-Square Test of Independence
The Chi-Square test of independence determines whether two categorical variables are statistically associated or independent.

It is commonly used to analyze contingency tables.

### 7. Hypothesis Testing
Hypothesis testing is a statistical method used to evaluate assumptions about a population using sample data.

- **Null Hypothesis (H₀):** Assumes there is no significant difference or association.
- **Alternative Hypothesis (H₁):** Assumes there is a significant difference or association.
- **Significance Level (α):** The threshold used to determine statistical significance.
- **P-value:** Indicates the strength of evidence against the null hypothesis.

## Libraries Used
- **NumPy:** For numerical operations and array calculations.
- **Matplotlib:** For visualizing statistical distributions and results.
- **SciPy:** For performing t-tests and Chi-Square statistical tests.
- **Statsmodels:** For statistical analysis and hypothesis testing.

## Methodology
1. Import the required Python libraries.
2. Create or load the sample dataset.
3. Calculate the sample mean and standard deviation.
4. Perform a one-sample t-test.
5. Perform a two-sample t-test for independent groups.
6. Perform a paired t-test for related observations.
7. Calculate observed and expected frequencies.
8. Perform the Chi-Square goodness-of-fit test.
9. Construct a contingency table and perform the Chi-Square test of independence.
10. Calculate test statistics and p-values.
11. Compare p-values with the significance level.
12. Interpret the results and draw conclusions.

## Expected Outputs
- Student's t-distribution visualization.
- One-sample t-test statistic and p-value.
- Two-sample t-test results.
- Paired t-test results.
- Observed and expected frequency distributions.
- Chi-Square goodness-of-fit statistic and p-value.
- Chi-Square test of independence results.
- Statistical interpretations and final conclusions.

## Applications
- **Education:** Comparing student performance between two groups or before and after training.
- **Healthcare:** Comparing medical measurements before and after treatment.
- **Pharmaceutical Industry:** Evaluating differences in drug effectiveness.
- **Manufacturing:** Checking whether product defect frequencies follow expected distributions.
- **Business:** Analyzing relationships between customer preferences and purchasing categories.
- **Machine Learning:** Performing statistical tests for data analysis and feature evaluation.

## Conclusion
Student's t-tests and Chi-Square tests are important statistical tools used for hypothesis testing. One-sample, two-sample and paired t-tests help compare means, while Chi-Square tests help evaluate goodness of fit and relationships between categorical variables. These methods support statistical decision-making and help draw meaningful conclusions from sample data.

## Course Outcome
**CO4:** Evaluate sampling techniques and sampling distributions to estimate population parameters and quantify uncertainty in statistical inference.
