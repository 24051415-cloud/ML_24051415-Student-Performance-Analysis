# Linear Regression and Time Series Trend Analysis

## Overview
This repository contains two Python practicals implemented using **Google Colab**. Both practicals demonstrate the application of linear regression and trend analysis to solve mathematical and statistical problems.

## Technologies Used
- Python
- Google Colab
- NumPy
- Pandas
- Matplotlib

---

## Question 1: Simple Linear Regression

### Problem Statement
Given the following values of X and Y, fit a simple linear regression equation:

- X = [1, 2, 3, 4, 5]
- Y = [2, 4, 5, 4, 5]

Find the regression equation and visualize the data using a graph.

### Methodology
1. Import the required Python libraries.
2. Calculate the regression coefficients.
3. Determine the intercept (a) and slope (b).
4. Fit the regression line.
5. Plot the actual data points and regression line.

### Result
The calculated regression equation is:

**Y = 2.2 + 0.6X**

The graph represents the actual data points and the fitted regression line.

---

## Question 2: Linear Trend Analysis and Forecasting

### Problem Statement
The sales (in crores) from 2019 to 2023 are given below:

| Year | Sales (Crores) |
|---|---:|
| 2019 | 10 |
| 2020 | 12 |
| 2021 | 15 |
| 2022 | 14 |
| 2023 | 19 |

Fit a linear trend and forecast the sales for 2024.

### Methodology
1. Import NumPy, Pandas and Matplotlib.
2. Assign coded values of X using 2021 as the central year.
3. Calculate the trend equation using the least squares method.
4. Calculate the trend values for 2019–2023.
5. Forecast sales for 2024.
6. Visualize the fitted trend using a graph.

### Trend Equation
**Y = 14 + 2X**

Where:
- Y = Trend sales
- X = Coded time variable

### Result
The forecasted sales for 2024 are:

**2024 Forecast = 20 Crores**

The graph illustrates the linear trend and the forecasted sales for 2024.

---

## Conclusion
Both practicals demonstrate how linear regression and the least squares method can be used to analyze data and identify trends.

The first practical fits a regression line for given X and Y values, while the second practical uses historical sales data to estimate future sales.


