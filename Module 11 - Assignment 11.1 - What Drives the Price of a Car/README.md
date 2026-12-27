# What Drives the Price of a Car?

## Overview

This project analyzes a dataset of approximately 400k+ used-car listings to identify the vehicle characteristics associated with higher or lower listed prices. The analysis is designed for a used-car dealership seeking evidence-based insight into what consumers appear to value and how those patterns can support inventory and pricing decisions.

The project follows the **CRISP-DM (Cross-Industry Standard Process for Data Mining)** framework: Business Understanding, Data Understanding, Data Preparation, Modeling, Evaluation, and Deployment.

## Business Objective

The primary objective is to understand the factors that make a used vehicle more or less expensive and translate the analytical results into practical recommendations for dealership inventory decisions.

The problem is treated as a supervised regression task in which **price** is the target variable and available vehicle characteristics are evaluated as predictors.

## Data

The supplied dataset contains approximately **426K used-car records**. The analysis examines information such as model year, manufacturer, mileage, condition, cylinders, fuel type, transmission, drivetrain, vehicle type, title status, and other available characteristics.

Data preparation includes reviewing missing values, duplicate records, target-price extremes, mileage extremes, categorical variables, and high-cardinality fields before modeling.

## Exploratory Analysis

Exploratory data analysis evaluates both continuous and categorical variables. Visualizations examine the distribution of used-car prices and relationships involving characteristics such as vehicle age, mileage, manufacturer, and vehicle type.

These exploratory relationships are treated as associations rather than evidence of causation.

## Modeling Approach

Three regression approaches were compared:

1. **Linear Regression**
2. **Ridge Regression**
3. **Lasso Regression**

The modeling process includes:

- Train/test splitting
- 5-fold cross-validation
- Grid-search hyperparameter tuning for Ridge and Lasso
- One-hot encoding of categorical variables
- Scaling of numerical predictors
- Missing-value imputation within the modeling pipeline

### Primary Evaluation Metric

**Root Mean Squared Error (RMSE)** is used as the primary evaluation metric because it expresses prediction error in dollars and gives greater weight to larger pricing errors. Mean Absolute Error (MAE) and R-squared are reported as complementary metrics.

## Model Performance

| Model | Test RMSE | Test MAE | Test R² |
|---|---:|---:|---:|
| **Tuned Ridge** | **$8,606.44** | $6,069.39 | 0.59 |
| Linear Regression | $8,606.57 | $6,069.44 | 0.59 |
| Tuned Lasso | $8,607.90 | **$6,067.45** | 0.59 |

The three models performed very similarly. **Tuned Ridge Regression** produced the lowest test RMSE and was selected as the primary model for interpreting price associations. An R² of approximately **0.59** indicates that the included vehicle characteristics explain about 59% of the variation in listed prices within the prepared dataset.


## Repository Files

- `README.md` - Project overview, results, and dealership recommendations
- `prompt_II.ipynb` - Complete Jupyter notebook analysis
- `data/vehicles.csv` - Used-car dataset used for the analysis
