# Weather Temperature Prediction using Orange Data Mining

## Project Overview
This project explores weather data and uses Machine Learning in Orange Data Mining to build a temperature prediction workflow.

## Objectives
- Explore and understand weather data.
- Analyze relationships between weather variables.
- Build a Linear Regression model.
- Evaluate model performance using Test & Score.
- Generate predictions using the Orange Predictions widget.

## Tools & Technologies
- Orange Data Mining
- Machine Learning
- Linear Regression
- Data Preprocessing
- Data Visualization

## Project Files
| File | Description |
|---|---|
| `weatherHistory.csv` | Training dataset |
| `weather_forecast_data.csv` | New case dataset |
| `.ows` workflow | Orange workflow |
| `01_Orange_Workflow.png` | Workflow screenshot |
| `02_Temperature_Predictions.png` | Prediction results screenshot |

## Model Evaluation
The model was evaluated using Orange's Test & Score widget with cross-validation.

## Workflow
Data Import → Preprocessing → Data Exploration → Linear Regression → Model Evaluation → Predictions

## Project Status
The Orange workflow and supporting files are uploaded for review.

## Model Performance

The Linear Regression model was evaluated using 10-fold cross-validation in Orange Data Mining.

| Evaluation Metric | Result |
|---|---:|
| RMSE | 0.949 |
| MAE | 0.741 |
| R² | 0.990 |

The evaluation indicates a strong fit on the original weather dataset.

*Note: These metrics describe cross-validation performance on the original dataset. They do not independently establish accuracy on the separate forecast dataset.*
