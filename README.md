# Assignment 11.1: What Drives the Price of a Car?

## Project Overview

This project analyzes a dataset of 426,000 used cars to identify the key factors that influence car prices. The analysis follows the CRISP-DM (Cross-Industry Standard Process for Data Mining) methodology and provides actionable insights for used car dealerships to optimize their inventory and pricing strategies.

## Business Problem

A used car dealership wants to understand what factors drive the price of used cars to:
- Optimize inventory management
- Improve pricing strategies
- Better understand customer preferences
- Increase profitability

## Dataset

The dataset contains information on 426,000 used cars with the following features:
- **Make & Model**: Car manufacturer and model
- **Year**: Manufacturing year
- **Mileage**: Total miles driven
- **Price**: Selling price (target variable)
- **Condition**: Car condition (Excellent, Good, Fair, Poor)
- **Transmission**: Type of transmission (Automatic, Manual, CVT)
- **Fuel Type**: Fuel type (Gasoline, Diesel, Hybrid, Electric)
- **Drive Type**: Drive system (FWD, RWD, AWD, 4WD)
- **Body Type**: Vehicle body style (Sedan, SUV, Truck, etc.)
- **Color**: Vehicle color

## Methodology

The analysis follows the CRISP-DM framework:

1. **Business Understanding** - Defined objectives and success criteria
2. **Data Understanding** - Explored dataset structure and characteristics
3. **Data Preparation** - Cleaned data and created new features (car age, mileage per year)
4. **Modeling** - Built multiple regression models (Linear, Ridge, Lasso, Random Forest)
5. **Evaluation** - Assessed model performance using cross-validation and test set evaluation
6. **Deployment** - Provided actionable recommendations

## Key Findings

### Model Performance
- **Best Model**: Random Forest achieved the highest R² score
- **Evaluation Metric**: R² (coefficient of determination) was used as the primary metric
- **Cross-Validation**: 5-fold cross-validation ensured robust performance estimates

### Most Important Price Drivers
1. **Car Age** - The most significant factor
2. **Mileage** - Directly impacts price
3. **Year** - Manufacturing year strongly correlates with price
4. **Condition** - Excellent condition cars sell for significantly more
5. **Make/Brand** - Luxury brands command premium prices
6. **Drive Type** - AWD and 4WD vehicles typically sell for more
7. **Transmission** - Automatic transmissions are generally preferred
8. **Fuel Type** - Hybrid and electric vehicles command premium prices
9. **Body Type** - SUVs and trucks tend to have higher resale values
10. **Mileage per Year** - Usage intensity affects depreciation rates

## Recommendations

### For Inventory Management
- Focus on younger, lower-mileage vehicles (3-5 years old, <50,000 miles)
- Invest in reconditioning to achieve "Excellent" or "Good" condition
- Maintain a balanced inventory of reliable and luxury brands


### Models Used
- **Linear Regression**: Baseline model
- **Ridge Regression**: Regularized linear model with L2 penalty
- **Lasso Regression**: Regularized linear model with L1 penalty

### Preprocessing
- Standard scaling for numerical features
- One-hot encoding for categorical features
- Feature engineering (car age, mileage per year)
- Using `make_column_transformer` for preprocessing pipeline



## Results Summary

The analysis successfully identified the key factors driving used car prices and provided actionable recommendations for dealerships. The best performing model achieved good performance, explaining a significant portion of the variance in car prices. The findings can be immediately applied to improve inventory management and pricing strategies.
