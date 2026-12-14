# Multiple Linear Regression using Python

## Aim
To implement Multiple Linear Regression using Python and analyze the relationship between one dependent variable (Y) and three independent variables (X1, X2, X3).

## Dataset
The dataset contains 20 observations with the following attributes:

- **Y:** Dependent variable
- **X1:** Independent variable 1
- **X2:** Independent variable 2
- **X3:** Independent variable 3

## Technologies Used
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Algorithm / Methodology
1. Import the required Python libraries.
2. Create a DataFrame using the given dataset.
3. Separate independent variables (X1, X2, X3) and dependent variable (Y).
4. Create a Multiple Linear Regression model.
5. Train the model using `LinearRegression()`.
6. Predict the output values.
7. Calculate model evaluation metrics.
8. Visualize the results using graphs.

## Regression Equation

Y = b0 + b1X1 + b2X2 + b3X3

Where:
- b0 = Intercept
- b1, b2, b3 = Regression coefficients

## Graphs Generated
1. Actual Y vs Predicted Y
2. Residual Plot
3. Correlation Heatmap
4. Y vs X1, X2 and X3 scatter plots

## Model Evaluation
The model is evaluated using:

- Mean Squared Error (MSE)
- Mean Absolute Error (MAE)
- R² Score

## Result
Successfully implemented Multiple Linear Regression using Python. The model predicts the dependent variable using three independent variables and visualizes the relationship through different graphs.

## How to Run
1. Open Google Colab.
2. Upload or open the notebook.
3. Run all code cells sequentially.
4. Observe the regression equation, evaluation metrics and generated graphs.

## Conclusion
Multiple Linear Regression helps understand the relationship between multiple independent variables and a dependent variable. The implementation demonstrates model training, prediction, evaluation and data visualization using Python.
