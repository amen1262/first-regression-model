# Weight and Height Prediction

This is my first simple machine-learning project. It uses scikit-learn to train
a linear regression model that predicts height from weight.

## Project files

- `data.csv` — example data with `Weight` and `Height` columns.
- `regression.ipynb` — loads and visualizes the data, trains and evaluates the
  model, then predicts a height for a new weight.
- `requirements.txt` — Python package dependencies.

## Run the notebook

1. Open this folder in Visual Studio Code.
2. Install the dependencies in a terminal:

   ```powershell
   python -m pip install -r requirements.txt
   ```

3. Open `regression.ipynb`, select a Python kernel, and run all cells.

In the final code cell, change `new_weight` to the weight you want to try. Use
the same units as the values in `data.csv`.

## Model evaluation

The notebook holds out part of the dataset for testing, then reports mean
absolute error (MAE), root mean squared error (RMSE), and R-squared. It refits
the model on all available rows before predicting the new weight.

This dataset contains only 18 examples, so evaluation scores can vary depending
on which examples land in the test split. Treat the scores as an initial
learning exercise, not as evidence that predictions will generalize reliably.
