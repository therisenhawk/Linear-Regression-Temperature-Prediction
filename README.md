# Next Day Temperature Prediction for Nikšić, Montenegro

## Overview

This project explores the use of historical weather data and machine learning to predict the next day's mean air temperature in Nikšić, Montenegro.

The objective was to investigate whether historical weather observations could be used to build a predictive model and evaluate how well it generalizes to a later period.

The project uses Python, Meteostat, Pandas and Scikit learn, with Linear Regression as the initial predictive model.

## Project Objectives

1. Collect historical weather data for Nikšić.
2. Explore relationships between weather variables and temperature.
3. Build a Linear Regression model to predict next day mean temperature.
4. Experiment with different combinations of input variables.
5. Evaluate model performance using MAE, MSE, RMSE and R².
6. Compare predictions against a simple baseline model.

## Data Collection

Historical daily weather data was obtained using the [Meteostat Python library](https://dev.meteostat.net/python/).

**Location:** Nikšić, Montenegro  
**Coordinates:** 42.7731° N, 18.944° E  
**Period:** January 1, 2018 to December 20, 2026

The data was retrieved from nearby weather stations and interpolated to the specified coordinates using Meteostat.

The original dataset included:

1. Mean air temperature
2. Minimum air temperature
3. Maximum air temperature
4. Relative humidity
5. Total precipitation
6. Snow depth
7. Average wind speed
8. Peak wind gust
9. Average air pressure
10. Sunshine duration
11. Average cloud cover

## Data Preprocessing and Exploration

The initial dataset was inspected using descriptive statistics and missing value analysis.

The following preprocessing decisions were made:

1. Average cloud cover and sunshine duration were removed because of substantial missing data.
2. Missing snow depth observations were assumed to represent zero snow depth.
3. Rows missing essential measurements were removed.
4. Peak wind gust and other unused variables were excluded from the final modelling dataset.
5. Observations were sorted chronologically.

Exploratory Data Analysis included:

1. Grouping observations into numerical intervals to examine temperature patterns.
2. Scatterplots with regression lines to investigate relationships between weather variables and temperature.
3. Pearson correlation matrices to examine linear relationships between variables.
4. Polynomial regression plots to investigate potential nonlinear relationships.

## Model Development

### Prediction Target

The target variable is the following day's mean air temperature.

Rather than estimating the mean temperature of the same day, the model uses today's weather measurements to predict tomorrow's mean temperature.

Conceptually:

**Today's weather measurements → Tomorrow's mean temperature**

The model uses the following candidate predictors:

1. Minimum air temperature
2. Maximum air temperature
3. Relative humidity
4. Total precipitation
5. Average wind speed
6. Average air pressure

### Training and Testing

The dataset was divided chronologically:

1. 80% training data
2. 20% testing data

The training set contains earlier observations, while the test set contains the most recent observations.

`shuffle=False` was used to preserve chronological order and evaluate the model on a later period rather than randomly selected historical observations.

### Algorithm

The initial algorithm was Multiple Linear Regression from Scikit learn.

Different combinations of predictors were tested to investigate their contribution to predictive performance.

## Experiments and Results

Four experiments were conducted, each using a different combination of input variables.

### Experiment 1: Initial Model

**Predictors:**

1. Total precipitation
2. Average wind speed
3. Average air pressure

| Metric | Model |
| ------ | ------ |
| MAE | 6.8785°C |
| MSE | 70.6060 |
| RMSE | 8.4027°C |
| R² | -0.1281 |

**Baseline:**

| Metric | Baseline |
| ------ | -------- |
| MAE | 6.7685°C |
| RMSE | 8.0986°C |

The initial model performed worse than the baseline on both MAE and RMSE.

This suggested that the selected atmospheric variables alone were insufficient to produce useful predictions.

### Experiment 2: Adding Temperature Extremes

**Predictors:**

1. Minimum air temperature
2. Maximum air temperature
3. Relative humidity
4. Total precipitation
5. Average wind speed
6. Average air pressure

| Metric | Result |
| ------ | ------ |
| MAE | 1.8016°C |
| MSE | 5.3589 |
| RMSE | 2.3149°C |
| R² | 0.9144 |

Adding minimum and maximum air temperature substantially improved predictive performance.

### Experiment 3: Removing Precipitation

**Predictors:**

1. Minimum air temperature
2. Maximum air temperature
3. Relative humidity
4. Average wind speed
5. Average air pressure

| Metric | Result |
| ------ | ------ |
| MAE | 1.7971°C |
| MSE | 5.3469 |
| RMSE | 2.3123°C |
| R² | 0.9146 |

Removing precipitation produced a very small improvement across all four metrics.

This suggests that precipitation contributed relatively little additional predictive information in this particular model.

### Experiment 4: Testing a Smaller Feature Set

**Predictors:**

1. Minimum air temperature
2. Maximum air temperature
3. Total precipitation
4. Average air pressure

| Metric | Result |
| ------ | ------ |
| MAE | 1.8030°C |
| MSE | 5.3345 |
| RMSE | 2.3097°C |
| R² | 0.9148 |

This experiment produced the lowest RMSE and highest R² among the four experiments, although the differences were very small.

### Results Comparison

| Experiment | MAE (°C) | RMSE (°C) | R² |
| ---------- | ---------- | ---------- | ---------- |
| 1 | 6.8785 | 8.4027 | -0.1281 |
| 2 | 1.8016 | 2.3149 | 0.9144 |
| 3 | **1.7971** | 2.3123 | 0.9146 |
| 4 | 1.8030 | **2.3097** | **0.9148** |

## Evaluation and Findings

The experiments demonstrated a substantial improvement after introducing minimum and maximum air temperature as predictors.

The initial model performed worse than the baseline, while the subsequent models achieved an R² of approximately 0.91 and an MAE of approximately 1.8°C.

The results also showed that removing certain variables had relatively little effect on overall performance.

Experiment 4 achieved the lowest RMSE, while Experiment 3 achieved the lowest MAE.

These results suggest that minimum and maximum temperatures are particularly informative when predicting the following day's mean temperature.

However, the differences between Experiments 2, 3 and 4 are small. Further testing is necessary before determining which feature combination is genuinely superior.

## Limitations

Several limitations should be considered:

1. The project uses historical weather observations from a single geographical area.
2. Linear Regression may not capture all nonlinear relationships between atmospheric variables.
3. The model has been evaluated on one chronological holdout period.
4. Historical performance does not guarantee equivalent performance on future observations.
5. The model requires completed daily weather measurements, meaning predictions are made after the current day's measurements become available.
6. The baseline comparison was recorded for the initial experiment but not for every subsequent experiment.

An additional consideration is that the target variable is created using `shift(-1)`. This represents the next available observation. To guarantee that every prediction corresponds to exactly the following calendar day, consecutive dates should be verified after preprocessing.

## Future Improvements

Potential directions for further development include:

1. **Additional features:** Investigate whether calendar information, seasonal patterns and other atmospheric variables improve predictions.
2. **Alternative algorithms:** Compare Linear Regression with Random Forest and Gradient Boosting.
3. **Hyperparameter tuning:** Explore model configurations where applicable.
4. **Continuous evaluation:** Record daily predictions and compare them against actual observations.
5. **Model retraining:** Incorporate newer observations when justified by changes in predictive performance.
6. **Deployment:** Develop an automated workflow that retrieves weather measurements, generates predictions and records results.

## Technologies Used

1. Python
2. Pandas
3. NumPy
4. Meteostat
5. Matplotlib
6. Seaborn
7. Scikit learn
8. Jupyter Notebook

## Conclusion

This project started as an exploration of historical weather data and developed into an experiment in next day temperature forecasting.

Through successive feature selection experiments, the initial Linear Regression model was improved considerably.

The current results are promising, but the model has not yet been deployed or evaluated through continuous real world forecasting. Further testing and monitoring will be necessary to determine its reliability over time.
