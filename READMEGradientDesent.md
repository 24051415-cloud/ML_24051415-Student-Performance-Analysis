
# Linear Regression Using Gradient Descent

## Project Overview
This project implements Simple Linear Regression using the Gradient Descent optimization algorithm in Python.

The objective is to find the optimal values of **W0 (Intercept)** and **W1 (Slope)** by minimizing the Mean Squared Error (MSE).

## Dataset

The dataset contains the following values:

| X | Y |
|---|---|
| 1 | 3 |
| 2 | 5 |
| 3 | 7 |

## Mathematical Model

The Simple Linear Regression equation is:

**Y = W0 + W1X**

Where:
- W0 = Intercept
- W1 = Slope
- X = Input variable
- Y = Predicted output

The ideal values for this dataset are:

- W0 = 1
- W1 = 2

Therefore:

**Y = 1 + 2X**

## Gradient Descent

Gradient Descent is an optimization algorithm used to minimize the error by iteratively updating the weights.

### Mean Squared Error (MSE)

MSE = (1/m) × Σ(Y_predicted - Y_actual)²

### Weight Update Rules

W0 = W0 - Learning Rate × dW0

W1 = W1 - Learning Rate × dW1

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Google Colab

## Implementation Steps

1. Import the required Python libraries.
2. Define the dataset.
3. Initialize W0 and W1 with zero.
4. Set the learning rate and number of iterations.
5. Calculate predicted values.
6. Calculate Mean Squared Error.
7. Calculate gradients for W0 and W1.
8. Update weights iteratively.
9. Visualize error reduction and the gradient descent path.
10. Plot the final regression line.

## Graphs

The project generates the following visualizations:

1. Error vs Iterations.
2. Error with respect to W0 and W1 (Contour Plot).
3. Actual Data vs Predicted Regression Line.

## Final Result

The Gradient Descent algorithm approaches the optimal values:

- W0 ≈ 1
- W1 ≈ 2
- Minimum MSE ≈ 0

Final Regression Equation:

**Y = 1 + 2X**

## Conclusion

This project demonstrates how Gradient Descent optimizes the weights of a Simple Linear Regression model by minimizing Mean Squared Error through iterative updates.
