# SIMPLIFYING STATISTICAL DECISION MAKING: A Research Scholar's Guide to Parametric and Non-Parametric Methods

## Table of Contents
1. [Introduction](#introduction)
2. [Parametric vs Non-Parametric Tests](#comparison)
3. [Parametric Tests](#parametric-tests)
4. [Non-Parametric Tests](#non-parametric-tests)
5. [Conclusion](#conclusion)

---

## Introduction

### What is This Guide About?

This guide helps researchers understand when and how to use different statistical tests. Many researchers struggle with choosing the right statistical technique, which can lead to invalid results. This document simplifies these complex concepts into easy-to-understand content.

### Key Terms Defined

**Parametric Test**: A statistical test that makes assumptions about the population characteristics (like mean and variance). These tests assume data follows a normal distribution and has known or estimated parameters.

**Non-Parametric Test**: A statistical test that does NOT assume a particular distribution for the data. These tests are used when data doesn't meet the requirements for parametric tests, such as when sample sizes are small or data is ordinal.

---

## Parametric vs Non-Parametric Tests {#comparison}

### Quick Comparison Table

| **Aspect** | **Parametric** | **Non-Parametric** |
|------------|----------------|-------------------|
| **Generalization** | Results can be generalized to the entire population | Results are limited to the sample only |
| **Data Distribution** | Requires normally distributed data (test with Kolmogorov-Smirnov, Shapiro-Wilcoxon, or Skewness/Kurtosis) | Works with any distribution (including skewed data) |
| **Variance** | Requires homogeneity of variances (test with Levene's Test or F-Test) | No variance requirements |
| **Sampling Method** | Random sampling preferred | Any probability or non-probability method |
| **Variable Type** | Needs interval or ratio scale variables | Works with nominal and ordinal data |
| **Sample Size** | Requires large samples (n ≥ 30) | Works with small samples (n < 30) |
| **Outliers** | Must have no outliers | Outliers are acceptable |
| **Independence** | Observations must be independent | No independence requirement |

### When to Use Each Type

**Use Parametric Tests When:**
- Data is normally distributed
- Large sample size (n ≥ 30)
- Variances are equal across groups
- No outliers present
- Variables are interval or ratio scale
- You need to generalize to a population

**Use Non-Parametric Tests When:**
- Data is skewed or not normally distributed
- Small sample size (n < 30)
- Data is ordinal or nominal
- Outliers are present
- Parametric assumptions are violated
- Results are for the sample only

---

## Parametric Tests {#parametric-tests}

### 1. Z-Test vs T-Test

#### Z-Test
**Purpose**: Compare means between two groups

**Can Test:**
- Sample mean vs population mean
- Two sample means
- Sample proportion vs population proportion
- Two sample proportions

**Requirements:**
- **Population**: Finite
- **Parameters**: Population mean and variance are KNOWN
- **Sample Size**: Large (n ≥ 30)
- Variance same as population variance

#### T-Test
**Purpose**: Compare means between 2 groups

**Can Test:**
- Sample mean vs population mean
- Two sample means
- Repeated sample means
- Paired sample means

**Requirements:**
- **Population**: Infinite
- **Parameters**: Population mean and variance are UNKNOWN
- **Sample Size**: Small compared to population

**Important Note**: In practice, since population parameters are usually unknown, T-tests are more commonly used than Z-tests.

---

### 2. Types of T-Tests

#### One Sample t-Test
**Purpose**: Test if a sample mean differs from a known population mean

**Formula**: 
$$t = \frac{|\bar{X} - \mu|}{\frac{S}{\sqrt{n}}}$$

**Where**:
- X̄ = sample mean
- μ = population mean
- S = standard deviation
- n = sample size

**Example**: Testing if the average height of students in your class differs from the national average.

---

#### Independent Sample t-Test
**Purpose**: Compare means of two separate, unrelated groups

**Formula**: 
$$t = \frac{|\bar{X_1} - \bar{X_2}|}{\frac{S}{\sqrt{\frac{1}{n_1} + \frac{1}{n_2}}}}$$

**Where**:
- X̄₁, X̄₂ = means of two groups
- S = pooled standard deviation
- n₁, n₂ = sample sizes

**Example**: Comparing test scores between students who studied with Method A vs Method B.

---

#### Paired/Repeated Sample t-Test
**Purpose**: Compare means from the same group measured twice (before and after)

**Formula**: 
$$t = \frac{\bar{d}}{\frac{S}{\sqrt{n}}}$$

**Where**:
- d̄ = mean of differences
- S = standard deviation of differences
- n = number of pairs

**Example**: Comparing patient blood pressure before and after taking medication.

---

### 3. ANOVA (Analysis of Variance)

**Definition**: ANOVA compares means of three or more groups to identify significant differences.

**Basic Concept**: 
$$F = \frac{\text{Mean sum of squares between groups}}{\text{Mean sum of squares within groups}}$$

**Assumptions**:
- Normal distribution of data
- Homogeneity of variances across groups

---

#### Types of ANOVA

**One-Way ANOVA**
- **Dependent Variable**: 1 scale variable
- **Independent Variable**: 1 nominal variable
- **Example**: Effect of Education Level (High School, Bachelor's, Master's) on Income

**Two-Way ANOVA**
- **Dependent Variable**: 1 scale variable
- **Independent Variables**: 2 nominal variables
- **Example**: Effect of Education Level AND Work Experience on Income

**One-Way ANCOVA** (Analysis of Covariance)
- **Dependent Variable**: 1 scale variable
- **Independent Variables**: 1 nominal + 1 scale variable (covariate)
- **Example**: Effect of Education Level on Income, controlling for Age

**One-Way MANOVA** (Multivariate ANOVA)
- **Dependent Variables**: 2 or more scale variables
- **Independent Variable**: 1 nominal variable
- **Example**: Effect of Education Level on both Performance Score AND Income

**Two-Way MANOVA**
- **Dependent Variables**: 2 or more scale variables
- **Independent Variables**: 2 nominal variables
- **Example**: Effect of Education Level AND Experience on Performance Score AND Income

**One-Way MANCOVA** (Multivariate ANCOVA)
- **Dependent Variables**: 2 or more scale variables
- **Independent Variables**: 1 nominal + 1 scale variable
- **Example**: Effect of Education Level on Performance and Income, controlling for Age

---

### 4. Pearson Correlation

**Purpose**: Measure the strength and direction of LINEAR relationship between two continuous variables.

**Formula**:
$$r = \frac{n \sum xy - \sum x \sum y}{\sqrt{n \sum x^2 - (\sum x)^2} \times \sqrt{n \sum y^2 - (\sum y)^2}}$$

**Interpretation**:
- **r = +1**: Perfect positive correlation (as one increases, the other increases)
- **r = -1**: Perfect negative correlation (as one increases, the other decreases)
- **r = 0**: No linear correlation

**Requirements**:
- Both variables must be continuous
- Data should be normally distributed
- Relationship should be linear

**Example**: Correlation between hours studied and exam scores.

---

### 5. Regression Analysis

**Purpose**: Model and predict the relationship between dependent and independent variables.

**Types**:
- **Simple Linear Regression**: 1 independent variable
- **Multiple Regression**: 2 or more independent variables

**Formula**:
$$y = \beta_0 + \beta_1x_1 + \beta_2x_2 + \beta_3x_3 + e$$

**Where**:
- y = dependent variable (what you're predicting)
- β₀ = intercept (starting point)
- β₁, β₂, β₃ = regression coefficients (effect of each variable)
- x₁, x₂, x₃ = independent variables (predictors)
- e = error term (unexplained variation)

**Example**: Predicting salary based on years of experience, education level, and age.

---

## Non-Parametric Tests {#non-parametric-tests}

### 1. Chi-Square Tests

**General Formula**:
$$\chi^2 = \frac{\sum(O - E)^2}{E}$$

Where:
- O = Observed frequency
- E = Expected frequency

---

#### Types of Chi-Square Tests

**Chi-Square Test of Independence**
- **Purpose**: Test association between two categorical variables
- **Example**: Is there a relationship between gender and voting preference?

**Chi-Square Goodness of Fit**
- **Purpose**: Test if observed distribution matches expected distribution
- **Example**: Do dice rolls follow a fair distribution?

**Chi-Square Test of Homogeneity**
- **Purpose**: Test if proportions are the same across populations
- **Example**: Do different cities have similar proportions of car brands?

**Chi-Square Test of Variance** (Note: This is actually parametric)
- **Purpose**: Compare sample variance with population variance
- **Formula**: 
$$\chi^2 = \frac{(n-1) \times S^2}{\sigma^2}$$
- **Assumption**: Population follows normal distribution

---

### 2. Kruskal-Wallis Test (H Test)

**Purpose**: Non-parametric alternative to one-way ANOVA. Compares medians of three or more independent groups.

**Formula**:
$$H = \frac{12}{N(N+1)} \times \left(\frac{R_1^2}{n_1} + \frac{R_2^2}{n_2} + \frac{R_3^2}{n_3}\right) - 3(N+1)$$

**Where**:
- H = test statistic
- N = total observations
- n₁, n₂, n₃ = sample sizes
- R₁, R₂, R₃ = sum of ranks for each group

**How It Works**:
1. Combine all data and rank them
2. Calculate sum of ranks for each group
3. If tied scores, use average of the ranks
4. Compare the H statistic

**Example**: Comparing median income across three different education levels.

---

### 3. Wilcoxon Signed-Rank Test

**Purpose**: Non-parametric alternative to paired t-test. Tests differences in paired observations.

**Formulas**:

Test Statistic:
$$z = \frac{|R - mean|}{Standard\ Deviation}$$

Mean:
$$mean = \frac{n(n+1)}{4}$$

Standard Deviation:
$$SD = \sqrt{\frac{n(n+1)(2n+1)}{24}}$$

**Where**:
- R = sum of positive or negative ranks
- n = number of non-zero differences

**How It Works**:
1. Calculate differences between paired observations
2. Rank the absolute differences
3. Sum ranks of positive and negative differences
4. Compare to expected distribution

**Example**: Comparing patient pain levels before and after treatment when data is not normally distributed.

---

### 4. Mann-Whitney U Test (Wilcoxon Rank-Sum Test)

**Purpose**: Non-parametric alternative to independent samples t-test. Compares two independent groups.

**Formulas**:

U Statistics:

For smaller sample (n₁ < n₂):
$$U_1 = n_1n_2 + \frac{n_1(n_1 + 1)}{2} - R_1$$

For larger sample (n₁ > n₂):
$$U_2 = n_1n_2 + \frac{n_2(n_2 + 1)}{2} - R_2$$

Test Statistic:
$$z = \frac{|U - mean|}{Standard\ Deviation}$$

Mean:
$$mean = \frac{n_1 + n_2}{2}$$

Standard Deviation:
$$SD = \sqrt{\frac{n_1 \cdot n_2 \times (n_1 + n_2 + 1)}{12}}$$

**How It Works**:
1. Rank all observations from both groups together
2. Sum ranks for each group
3. Calculate U statistic
4. Use smaller U value for the test

**Example**: Comparing customer satisfaction ratings between two different stores.

---

### 5. Spearman Rank Correlation

**Purpose**: Non-parametric measure of monotonic relationship between two ranked variables.

**Formula**:
$$r_s = 1 - \frac{6\sum d^2}{n(n^2 - 1)}$$

**Where**:
- rₛ = Spearman's rank correlation coefficient
- d = difference between ranks of paired observations
- n = number of observations

**Interpretation**:
- **rₛ = +1**: Perfect positive monotonic relationship
- **rₛ = -1**: Perfect negative monotonic relationship
- **rₛ = 0**: No monotonic relationship

**Key Advantages Over Pearson**:
- Does NOT require linear relationship
- Does NOT require normal distribution
- Works with ordinal data
- More resistant to outliers
- Measures monotonic relationships (variables move together, but not necessarily at constant rate)

**Example**: Correlation between class rank and income (ordinal data).

---

## Decision Tree: Choosing the Right Test

```
START
│
├─ How many groups are you comparing?
│  │
│  ├─ ONE GROUP
│  │  │
│  │  ├─ Is data normally distributed?
│  │  │  ├─ YES → One Sample t-Test
│  │  │  └─ NO → Wilcoxon Signed-Rank Test
│  │
│  ├─ TWO GROUPS
│  │  │
│  │  ├─ Are groups independent or paired?
│  │  │  │
│  │  │  ├─ INDEPENDENT
│  │  │  │  ├─ Is data normally distributed?
│  │  │  │  │  ├─ YES → Independent t-Test
│  │  │  │  │  └─ NO → Mann-Whitney U Test
│  │  │  │
│  │  │  └─ PAIRED
│  │  │     ├─ Is data normally distributed?
│  │  │     │  ├─ YES → Paired t-Test
│  │  │     │  └─ NO → Wilcoxon Signed-Rank Test
│  │
│  └─ THREE OR MORE GROUPS
│     │
│     ├─ Is data normally distributed?
│     │  ├─ YES → ANOVA
│     │  └─ NO → Kruskal-Wallis Test
│
├─ Are you measuring ASSOCIATION/RELATIONSHIP?
│  │
│  ├─ What type of variables?
│  │  │
│  │  ├─ Both Continuous & Normally Distributed
│  │  │  → Pearson Correlation
│  │  │
│  │  ├─ Both Ordinal or Not Normal
│  │  │  → Spearman Correlation
│  │  │
│  │  └─ Both Categorical
│  │     → Chi-Square Test
│
└─ Are you PREDICTING one variable from others?
   └─ Regression Analysis
```

---

## Conclusion {#conclusion}

This guide provides a comprehensive overview of parametric and non-parametric statistical methods. By understanding:

1. **The differences** between parametric and non-parametric tests
2. **The assumptions** each test requires
3. **When to apply** each test appropriately

Researchers can make better statistical decisions, leading to:
- More accurate results
- More reliable findings
- Higher quality research
- Better solutions to real-world problems

### Key Takeaway

**Always check your data first:**
1. What type of variables do you have?
2. Is your data normally distributed?
3. What is your sample size?
4. Are there outliers?
5. What are you trying to prove?

Answer these questions, and you'll know which test to use!

---

## Quick Reference Tables

### Parametric Tests Quick Reference

| Test | Purpose | Requirements |
|------|---------|--------------|
| One Sample t-Test | Compare sample mean to population | Normal distribution, known μ |
| Independent t-Test | Compare two group means | Normal distribution, independent groups |
| Paired t-Test | Compare before/after | Normal distribution, paired data |
| One-Way ANOVA | Compare 3+ group means | Normal distribution, homogeneous variance |
| Pearson Correlation | Linear relationship | Both variables continuous & normal |
| Regression | Predict outcomes | Normal distribution of residuals |

### Non-Parametric Tests Quick Reference

| Test | Purpose | Parametric Alternative |
|------|---------|----------------------|
| Wilcoxon Signed-Rank | Compare paired data | Paired t-Test |
| Mann-Whitney U | Compare two groups | Independent t-Test |
| Kruskal-Wallis | Compare 3+ groups | One-Way ANOVA |
| Spearman Correlation | Monotonic relationship | Pearson Correlation |
| Chi-Square | Association between categories | N/A |

---

## References

1. Gibbons, J.D., & Chakraborti, S. (2014). Nonparametric Statistical Inference. CRC Press.
2. Hauke, J., & Kossowski, T. (2011). Comparison of Pearson's and Spearman's correlation coefficients. Quaestiones Geographicae, 30(2), 87-93.
3. Kutner, M.H., Nachtsheim, C.J., & Neter, J. (2004). Applied Linear Regression Models (4th ed.). McGraw-Hill.
4. Lindman, H.R. (1992). Analysis of Variance in Complex Experimental Designs. Springer.
5. McCrum-Gardner, E. (2008). Which is the correct statistical test to use? British Journal of Oral and Maxillofacial Surgery, 46(1), 38-41.
6. Nahm, F.S. (2016). Nonparametric statistical tests for continuous data. Korean Journal of Anesthesiology, 69(1), 8-14.

---

*This guide is designed to help researchers make informed statistical decisions. Always consult with a statistician for complex analyses.*