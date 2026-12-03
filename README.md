# Aerosense: Air Pollution Analysis and Prediction in India

## Project Overview

This project explores historical air pollution data in India using Python, data analysis, statistical methods, data visualization, and machine learning.

The primary objective is to identify pollution patterns across geographical locations, time periods, and area classifications, while investigating relationships between different air pollutants. The project also aims to develop a machine learning model capable of predicting Respirable Suspended Particulate Matter (RSPM) concentrations.

This project demonstrates an end-to-end data science workflow, from raw data processing to predictive modeling.

## Project Objectives

- Explore and understand a large real-world dataset.
- Clean and preprocess raw environmental data.
- Handle missing values, duplicate records, and inconsistent categories.
- Perform exploratory data analysis (EDA).
- Identify geographical and seasonal pollution patterns.
- Investigate correlations between different pollutants.
- Create informative data visualizations.
- Develop machine learning models to predict pollution levels.
- Evaluate and compare model performance.

## Technologies and Libraries

| Technology | Purpose |
|---|---|
| Python | Primary programming language |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical computations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Machine learning |

## Dataset

The dataset contains historical air pollution measurements collected across various states, cities, and monitoring stations in India between 1987 and 2015.

### Dataset Overview

| Attribute | Value |
|---|---|
| Original records | 435,742 |
| Original features | 13 |
| Exact duplicate records | 674 |
| Pollutant variables | 5 |
| Country | India |
| Time period | 1987–2015 |

### Dataset Features

| Feature | Description |
|---|---|
| `stn_code` | Monitoring station identification code |
| `sampling_date` | Original sampling date |
| `state` | State where the measurement was collected |
| `location` | City or geographical location |
| `agency` | Monitoring agency |
| `type` | Area classification |
| `so2` | Sulfur dioxide |
| `no2` | Nitrogen dioxide |
| `rspm` | Respirable suspended particulate matter |
| `spm` | Suspended particulate matter |
| `pm2_5` | Fine particulate matter |
| `location_monitoring_station` | Monitoring station location |
| `date` | Formatted observation date |

## Project Workflow

### 1. Data Exploration

The initial dataset was examined using Pandas to understand its structure, characteristics, and potential data quality issues.

Operations include:

- Loading the CSV dataset.
- Inspecting rows and columns.
- Identifying data types.
- Calculating descriptive statistics.
- Filtering and sorting observations.
- Grouping and aggregating data.
- Identifying unique categorical values.

### 2. Data Cleaning and Preprocessing

The dataset contains missing values, duplicate records, inconsistent categorical labels, and columns requiring data type conversion.

Cleaning operations include:

- Creating an independent copy of the original dataset.
- Removing exact duplicate records.
- Identifying missing values.
- Standardizing categorical classifications.
- Converting dates into datetime format.
- Removing unnecessary whitespace.
- Extracting year, month, and day features.
- Detecting potential outliers using the Interquartile Range (IQR) method.
- Validating and exporting the cleaned dataset.

Missing numerical pollution measurements and potential outliers are preserved during exploratory analysis to avoid introducing artificial observations or removing potentially meaningful environmental events.

### 3. Exploratory Data Analysis (EDA)

Exploratory data analysis is performed to identify patterns, relationships, and trends within the dataset.

#### Univariate Analysis

- Descriptive statistics
- Distribution analysis
- Skewness analysis

#### Bivariate Analysis

- Scatter plots
- Correlation matrices
- Comparisons between pollutants

#### Time Series Analysis

- Annual pollution trends
- Monthly pollution trends
- Seasonal variations
- Historical changes in recorded pollution levels

### 4. Data Visualization — In Progress

Matplotlib and Seaborn are used to communicate analytical findings through visual representations.

Visualizations include:

- Histograms
- Box plots
- Scatter plots
- Bar charts
- Line charts
- Correlation heatmaps

Further visualization development will focus on creating a comprehensive air pollution dashboard.

### 5. Feature Engineering 

Feature engineering will prepare the dataset for machine learning.

Techniques include:

- Categorical feature encoding
- Numerical feature scaling
- Missing value imputation
- Feature selection
- Temporal feature extraction
- Training and testing dataset preparation
- Data leakage prevention

### 6. Machine Learning

The proposed machine learning objective is to predict RSPM concentrations using available environmental, geographical, and temporal features.

**Target variable:** `rspm`

Potential input features:

- SO₂ concentration
- NO₂ concentration
- State
- Location
- Area classification
- Year
- Month

Candidate regression models include:

- Linear Regression
- Decision Tree Regressor
- Random Forest Regressor
- Gradient Boosting Regressor

Feature availability at prediction time will be considered before finalizing the model inputs.

### 7. Model Evaluation

Machine learning models will be evaluated using the following regression metrics:

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R-squared (R²)

Model performance will be compared against a baseline to determine whether the trained models provide meaningful improvements.

## Key Findings

### Missing Data

Several pollutant variables contain significant amounts of missing information.

| Pollutant | Missing Values |
|---|---:|
| PM2.5 | 97.86% |
| SPM | 54.48% |
| RSPM | 9.23% |
| SO₂ | 7.95% |
| NO₂ | 3.73% |

These missing values present challenges for both statistical analysis and predictive modeling.

### Pollutant Relationships

RSPM and SPM exhibit a strong positive Pearson correlation of approximately 0.80, indicating a substantial linear relationship between their recorded concentrations.

Correlation does not establish causation.

### Geographical Pollution Patterns

The states and territories with the highest average recorded RSPM in the original dataset include:

| State or Territory | Average RSPM |
|---|---:|
| Delhi | 196.64 |
| Uttar Pradesh | 176.95 |
| Punjab | 173.49 |

These results describe the available historical measurements rather than current air quality or representative statewide pollution levels.

### Pollution Distributions

Exploratory analysis investigates positively skewed pollutant distributions and unusually high pollution measurements. Potential outliers are retained for further investigation rather than automatically removed.

## Project Structure

Suggested repository organization:

```text
aerosense/
│
├── data/
│   ├── data.csv
│
├── notebooks/
│   ├── initial_observations.ipynb
│   ├── machine_learning.ipynb
│
├── requirements.txt
├── .gitignore
└── README.md
```

## Installation and Setup

### Prerequisites

- Python 3
- IDE (VS Code)

### Setup Virtual Environment

```bash
python3 -m venv .venv
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

Adjust the file path depending on the location of the notebook and dataset.


## Limitations

- Significant missing values in certain pollutant columns.
- Unequal numbers of observations across states and monitoring stations.
- Potential inconsistencies in historical measurement practices.
- Limited availability of weather and meteorological variables.
- Unconfirmed pollutant measurement units.
- Historical observations may not represent current pollution conditions.
- Correlations do not establish causal relationships.

## Future Improvements

- Incorporate temperature, humidity, rainfall, and wind speed data.
- Investigate additional air pollution datasets.
- Develop time series forecasting models.
- Perform hyperparameter tuning.
- Apply cross-validation and feature importance analysis.
- Build an interactive dashboard using Streamlit or Plotly.
- Deploy a trained pollution prediction model.

## Conclusion

This project demonstrates the practical application of data science techniques to environmental data. Through data preprocessing, statistical analysis, visualization, and planned predictive modeling, the project aims to provide meaningful insights into historical air pollution patterns in India.

The project is currently under development, with future work focused on feature engineering, machine learning, and model evaluation.
