# Infrared Thermography Temperature Prediction

This project was completed in collaboration with Xiyue Liang at the University of California, Berkeley.

The following is a brief description of the contents of this project. A more detailed version is written in [report.pdf](https://github.com/jjwang02/IRT-Fever-Detection/blob/main/report.pdf).

## Introduction

This project explores using facial skin temperature and environmental features to predict core body temperature, providing a non-contact alternative to invasive oral or rectal thermometry. We evaluated several approaches, including Ordinary Least Squares (OLS), Weighted Least Squares (WLS), Ridge regression, Lasso-regularized WLS, and logistic regression for fever classification. The models are designed for the early detection of fever, defined as a temperature of $37.5^{\circ}C$ or higher.


## Data

This project is a regression task aimed at predicting a person's core body temperature using non-contact facial measurements. The dataset used for this prediction consists of features computed from an Infrared Thermography (IRT) system, which captures facial skin temperature, along with environmental data. These features describe various thermal characteristics of the face and the conditions under which they were measured. The dataset is the "[Infrared Thermography Temperature Dataset](https://doi.org/10.13026/3bhc-9065)", which is publicly available from the UCI Machine Learning Repository and PhysioNet.

The dataset contains the following information for each instance:

1. Subject ID: A unique identifier for each sample.
2. Oral Temperature: The target variable, representing the clinically measured oral temperature that serves as the reference core body temperature.
3. Demographic Features: Categorical information including the subject's gender and age range.
4. Ambient Temperature (`Tatm`): The temperature of the surrounding environment.
5. Humidity: The relative humidity in the environment.
6. Distance: The distance between the subject and the IRT device.
7. Canthus Temperature (e.g., `TRC1`): The average temperature of the highest four pixels in a square around the right canthus, a region near the inner corner of the eye.
8. Forehead Temperature (e.g., `TFHCC1`): The average temperature value in the center point of the forehead.
9. Maxilla Temperature (`Max1`): The maximum temperature measured within the whole face region.

## Code

 - [eda.ipynb](https://github.com/jjwang02/IRT-Fever-Detection/blob/main/eda.ipynb): EDA performed to explore data cleaning/transformation and feature selection strategy.
 - [models.ipynb](https://github.com/jjwang02/IRT-Fever-Detection/blob/main/models.ipynb): exploration with OLS, WLS, Ridge regression, Lasso-regularized WLS, and logistic regression for fever classification.

## EDA and feature selection
Among the continuous predictors, environmental and technical covariates included ambient temperature (`T atm`), relative humidity (`Humidity`), subject-to-camera distance (`Distance`), and blackbody temperature offset (`T offset1`). The remaining variables were treated as skin temperature
(`Tskin`) features.

To address redundancy among the Tskin predictors, we computed the Pearson correlation matrix and visualized it with a heatmap. A prominent red block indicated substantial multicollinearity, with many features having pairwise correlations above 0.95. We filtered these by retaining only one feature from each highly correlated group, resulting in a final set of 12 Tskin predictors. This strong multicollinearity later motivated the use of Ridge regression for stable coefficient estimation.
![1](figs/heatmap.png)


## Model Analysis & Results



- Heteroskedasticity: Initial OLS diagnostics showed increasing residual variance with higher predicted values, prompting the shift to Weighted Least Squares (WLS).

![The residuals of OLS revealed clear signs of heteroskedasticity.](figs/homo.png)


- Regularization: Lasso-regularized WLS was chosen as the final model due to its superior accuracy and ability to shrink redundant coefficients to zero.


- Final Selection: Weighted Lasso achieved the lowest validation Mean Squared Error (MSE) of 0.1103.
![2](figs/lasso_test.png)

