# Stats Lecture Notes 

Welcome to the stats lecture notes wiki! This site contains notes from various stats lectures. Each lecture is broken down into sections for easier navigation.


## Lecture 1: Introduction to Stats

### Key definitions

- **Data** - any observation that has been collected. 

- **Population** - the complete set of all individuals, objects, or measurements of interest.

- **Sample** - a subset of the population selected for study.

- **Descriptive statistics** - methods used to summarize and describe features of a data set, such as measures of central tendency (e.g., mean, median, mode) and measures of variability (e.g., range, variance, standard deviation).

- **Inferential statistics** - methods used to draw conclusions or make predictions about a population based on a sample.

- **Parameter** - a numerical summary of a population, such as a population mean or proportion.

- **Statistic** - a numerical summary of a sample, such as a sample mean or proportion.

- **Sampling distribution** - the distribution of a statistic over all possible samples of the same size from the same population.

- **Hypothesis testing** - a method used to test a hypothesis or claim about a population using sample data.

- **p-value** - the probability of obtaining a sample statistic as extreme or more extreme than the one observed, assuming the null hypothesis is true.

- **Confidence interval** - a range of values calculated from a sample that is likely to contain the true population parameter with a specified level of confidence.

- **Bias** - systematic error or deviation from the truth in the data collection process or in the analysis and interpretation of data.

### Types of Data


In statistics, data can be classified into different types based on their nature and properties. The common types of data are:

1. **Nominal data** - categorical data that cannot be ranked or ordered. Examples include gender, race, and color.

2. **Ordinal data** - categorical data that can be ranked or ordered. Examples include education level (e.g., high school, college, graduate), income level (e.g., low, medium, high), and customer satisfaction level (e.g., very dissatisfied, somewhat dissatisfied, neutral, somewhat satisfied, very satisfied).

3. **Interval data** - numerical data where the difference between values is meaningful, but there is no true zero point. Examples include temperature measured in Celsius or Fahrenheit.

4. **Ratio data** - numerical data where the difference between values is meaningful, and there is a true zero point. Examples include weight, height, and time.

It is important to understand the type of data being analyzed as it influences the choice of statistical methods and tests that can be used. 

## Lecture 2: Descriptive stats

Descriptive statistics is the branch of statistics that deals with the collection, analysis, and presentation of data in a meaningful way. It involves summarizing and describing the important features of a dataset, such as the central tendency, variability, and distribution of the data.

The purpose of descriptive statistics is to provide a clear and concise summary of the data, which can help researchers and analysts make informed decisions and draw valid conclusions. This is done by using various measures and graphical tools that can provide insights into the data and highlight important patterns and trends.

Some common measures used in descriptive statistics include measures of central tendency (e.g., mean, median, mode), measures of variability (e.g., range, variance, standard deviation), and measures of shape (e.g., skewness, kurtosis). Graphical tools such as histograms, box plots, and scatter plots can also be used to visualize the data and identify important features.

This notes briefly covers descriptive stats as the rest of the content will be dedicated to inference stats.


**Mean**: 

$$ \bar{x} = \frac{\sum_{i=1}^{n} x_i}{n} $$

Where:

- $n$ is the total number of values in the dataset
- $x_i$ is the value of the i-th observation in the dataset
- $\sum_{i=1}^{n} x_i$ is the sum of all values in the dataset

**Median**

**Mode**

**Variance**

**Standard Deviation**

SD measures the average distance of data values from the mean.

$$ s = \sqrt{\frac{\sum_{i=1}^{n}(x_i - \bar{x})^2}{n-1}} $$

Where:

- $n$ is the number of observations in the sample
- $x_i$ is the value of the i-th observation in the sample
- $\bar{x}$ is the sample mean
- $\sum_{i=1}^{n}(x_i - \bar{x})^2$ is the sum of squared differences between each observation and the sample mean


**Relative Position of data** 

Z-score is a stat measure that indicates how many std.div an observed data / value is from the mean of a population. 

In other words, the z-score tells you how far a given data point is from the average of all the data points, in terms of the standard deviation of the population.

A positive z-score means that the data point is above the mean, while a negative z-score means that it is below the mean. The further a data point is from the mean in terms of standard deviation, the higher its absolute z-score will be.

$$ z = \frac{x - \mu}{\sigma} $$


## Lecture 3: Basics of Prob / Intro into RV




