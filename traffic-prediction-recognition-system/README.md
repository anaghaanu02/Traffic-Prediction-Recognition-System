# Traffic Prediction & Recognition System

A beginner machine-learning demonstration that uses a Random Forest Regressor to estimate traffic volume from hour and temperature, then labels the predicted volume as low, medium, or high.

## Project overview

This repository contains the original Google Colab notebook and supporting documentation for the project.

## Key features

- Creates a small example dataset using hour, temperature, and traffic volume.
- Splits the data into training and testing sets.
- Trains a Random Forest Regression model.
- Calculates Mean Absolute Error and R² score.
- Predicts traffic volume for a sample input.
- Maps the predicted volume to low, medium, or high traffic levels.
- Plots an example traffic-flow pattern.

## Technologies used

Python, pandas, NumPy, scikit-learn, Matplotlib

## Dataset

The current notebook creates a 15-row illustrative dataset directly in code. It does not load a real traffic dataset or live traffic feed.

## How to run

1. Open the notebook in Google Colab or Jupyter Notebook.
2. Run the cells in order.
3. Review the model metrics, sample prediction, traffic-level label, and plot.

## Project workflow

1. Prepare the input data.
2. Preprocess the data and prepare model inputs.
3. Train the machine-learning model.
4. Evaluate or inspect the model output.
5. Run the prediction/interface cells.

## Important notes and limitations

This is a small demonstration dataset, so its metrics and predictions should not be interpreted as real-world traffic performance. A larger, representative traffic dataset and additional input features are needed for a meaningful model.

## Repository contents

- `Traffic_Prediction_Recognition_System.ipynb` — original Google Colab notebook.
- `requirements.txt` — main Python dependencies.
- `.gitignore` — common files and local artifacts excluded from Git.

## Future improvements

- Add a separate test set and report appropriate evaluation metrics.
- Improve input validation and error handling.
- Add clear screenshots of successful runs and sample outputs.
- Refactor notebook code into reusable Python modules if the project is extended.

## License

This project is shared under the MIT License. Check dataset and third-party library licenses before redistributing any data or model files.
