# Airline Passenger Satisfaction Analysis

This project aims to analyze airline passenger satisfaction based on a variety of factors, including flight distance, delays, customer age, and the quality of services provided. Using the dataset, we aim to uncover insights about what influences passenger satisfaction, identify key trends, and visualize the relationships between different variables.

## Table of Contents

1. [Overview](#overview)
2. [Project Structure](#project-structure)
3. [Dependencies](#dependencies)
4. [Usage](#usage)
5. [Data Description](#data-description)
6. [Results and Visualizations](#results-and-visualizations)
7. [License](#license)

## Overview

This project performs exploratory data analysis (EDA) on a dataset of airline passenger information. The dataset contains various columns such as `Flight Distance`, `Age`, `Satisfaction`, `Customer Type`, and more, providing a comprehensive view of passenger experiences and satisfaction levels. The goal of this analysis is to:

- Analyze patterns in passenger satisfaction based on various factors.
- Identify correlations between flight delays, customer age, flight distance, and service quality.
- Generate visualizations that help to understand key insights from the data.

## Project Structure

The project consists of the following components:

- **`Airline Passenger Satisfaction.ipynb`**: Jupyter notebook that contains the code for data loading, preprocessing, analysis, and visualization.
- **`train.csv` and `test.csv`**: The datasets used for training and testing purposes, containing passenger satisfaction information.
- **`requirements.txt`**: A list of Python libraries required to run the analysis.

## Dependencies

Before running the analysis, make sure you have the following Python libraries installed:

- `pandas`
- `numpy`
- `matplotlib`
- `seaborn`
- `scipy` (if applicable for statistical tests)

You can install the required dependencies by running:
```bash
pip install -r requirements.txt

Alternatively, you can install each library individually using `pip`:

bash
pip install pandas numpy matplotlib seaborn scipy

## Usage

1. Clone this repository or download the notebook file.
2. Open **`Airline Passenger Satisfaction.ipynb`** in Jupyter Notebook or JupyterLab.
3. Run the cells sequentially to load the data, perform exploratory data analysis (EDA), and generate visualizations.
4. Review the analysis results such as satisfaction distribution, correlation analysis, and impact of flight delays on satisfaction.

bash
jupyter notebook Airline\ Passenger\ Satisfaction.ipynb

## Data Description

The dataset includes the following key columns:

- **`Flight Distance`**: The distance (in kilometers) of the flight.
- **`Age`**: Age of the passenger.
- **`Satisfaction`**: Satisfaction level of the passenger (could be binary or a scale from 1-5).
- **`Type of Travel`**: Whether the passenger is traveling for business or leisure.
- **`Class`**: The class in which the passenger is flying (e.g., economy or business).
- **`Departure Delay in Minutes`**: Delay time before departure (in minutes).
- **`Arrival Delay in Minutes`**: Delay time after arrival (in minutes).
- **`Inflight Services`**: Different columns that measure the quality of services such as wifi, seat comfort, food, entertainment, etc.
- **`Customer Type`**: Whether the customer is loyal or not (loyalty status).

The dataset is used to understand how these factors impact passenger satisfaction and to visualize any potential patterns or trends.

## Results and Visualizations

The analysis generates various visualizations, including:

- **Boxplots** comparing satisfaction against flight distance and delay times.
- **Bar charts** showing satisfaction distribution by travel type, class, and customer type.
- **Scatterplots** to analyze the relationship between age and flight distance.
- **Correlation matrix** to visualize the relationship between numerical variables.
- **Average service ratings** by satisfaction level, including services like wifi, seat comfort, and food.

### Example Outputs

- **Satisfaction vs Flight Distance**: A boxplot showing the distribution of flight distances for different satisfaction levels.
- **Satisfaction Distribution by Customer Type**: A stacked bar chart comparing satisfaction across different customer types (loyal vs disloyal).
- **Delay Impact on Satisfaction**: Visualizations showing how departure and arrival delays affect passenger satisfaction.




