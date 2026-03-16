

 RealEstate Price Prediction
    Dataset from https://www.kaggle.com/amitabhajoy/bengaluru-house-price-data
This project implements a machine learning model to predict home prices  based on features like location, square footage, number of bathrooms, and BHK (Bedrooms, Hall, Kitchen). The project utilizes a dataset from Kaggle and demonstrates data cleaning, outlier removal, and model optimization techniques.

## Project Overview

The primary goal is to build a reliable regression model that can estimate house prices in a highly volatile market. The project follows these steps:

1. **Data Loading & Initial Analysis**: Importing the raw dataset and identifying initial features.
2. **Data Cleaning**: Handling missing values and removing unnecessary features (e.g., `area_type`, `society`, `balcony`, `availability`).
3. **Feature Engineering**:
* Standardizing the `total_sqft` column by converting range values (e.g., "2100 - 2850") into numerical averages.
* Extracting the number of bedrooms (BHK) from the `size` string.
* Reducing high-cardinality in `location` by grouping infrequent locations into an "other" category.


4. **Outlier Removal**:
* Removing entries where the square footage per bedroom is suspiciously low (less than 300 sqft/BHK).
* Removing price-per-square-foot outliers using standard deviation per location.
* Removing BHK outliers where a smaller apartment is significantly more expensive than a larger one in the same neighborhood.


5. **Model Building**: Implementing a Linear Regression model.
6. **Persistence**: Saving the trained model using `pickle` and column metadata using `json`.

## Dataset

The dataset used is `bengaluru_house_prices.csv`, which contains approximately 13,320 entries. Key features used include:

* `location`: The specific area in Bengaluru.
* `total_sqft`: Total area of the property.
* `bath`: Number of bathrooms.
* `bhk`: Number of bedrooms.
* `price`: The target variable (in Lakh Indian Rupees).

## Technical Requirements

To run this notebook, you will need the following Python libraries:

* `pandas`
* `numpy`
* `matplotlib`
* `scikit-learn`

## Key Findings

* **Data Consistency**: Significant effort was required to clean the `total_sqft` column, which contained mixed strings and ranges.
* **Outlier Detection**: Visualization using scatter plots revealed that price anomalies (e.g., 2 BHKs costing more than 3 BHKs in the same area) were prevalent and had to be filtered to improve model accuracy.
* **Model Storage**: The final artifacts generated are:
* `banglore_home_prices_model.pickle`: The serialized Linear Regression model.
* `columns.json`: Mapping of data columns for feature consistency during prediction.



## How to Use

1. Ensure `bengaluru_house_prices.csv` is in the same directory as the notebook.
2. Run the cells sequentially to perform data processing.
3. The final cells demonstrate how to load the saved model and perform a test prediction.

```python
import pickle
with open('banglore_home_prices_model.pickle', 'rb') as f:
    model = pickle.load(f)
# Predictions can then be made using the model.predict() method

```