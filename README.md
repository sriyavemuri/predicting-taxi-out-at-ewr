<div align="center">
  <img src="https://www.newarkairport.com/static/EWR/image/ewr-airlines_2.jpg" />
</div>

# Predicting Taxi-Out Times at EWR Airport
The goal of this project is to predict taxi-out times for Newark Liberty International Airport (EWR). This project uses supervised learning because every flight has a labeled outcome of taxi-out time that I looked to predict.
## Overview of Repository
The following provides a brief overview of the contents of each file in this repository.
- [Jupyter Notebook](https://github.com/sriyavemuri/predicting-taxi-out-at-ewr/blob/c5969a3303c2df82497668a96cd5f45c777d96ed/Summary%20of%20Data%20Predicting%20Taxi-Out%20Times%20at%20EWR.ipynb): The bulk of the project code. Here, data was prepared, modeled, and evaluated.
- [Word Document](https://github.com/sriyavemuri/predicting-taxi-out-at-ewr/blob/c5969a3303c2df82497668a96cd5f45c777d96ed/Predicting%20Taxi-Out%20Times%20at%20EWR%20-%20Document.docx): Paper explaining my project in more detail, including a thorough look at research that has been done in predicting taxi-out time at other airports.
## Data Used
The datasets used were
- Flight Data Airline On-Time Performance Data (1987-Present) from the U.S. Department of Transportation Bureau of Transportation Statistics (BTS) for EWR
- U.S. National Oceanic and Atmospheric Administration’s (NOAA) National Centers for Environmental Information – Integrated Surface Database (ISD) for EWR

Both datasets were cleaned and merged so that each flight had a corresponding weather condition. Data was split for training, validation, and testing based on the corresponding date for each flight recorded as listed below:
- **Training:** 07/01/2024 - 07/24/2024
- **Valiation:** 07/24/2024 - 07/31/2024
- **Testing:** 08/01/2024 - 08/31/2024
## Why EWR?
EWR is not only one of the busiest airports in the country, but many consider it to be one of the worst airports in the US, largely due to the numerous sources of delays. Such predictive tools can be utilized to help reduce delays and enhance the overall passenger experience. Additionally, the airport holds significance for me on a personal level. It was the airport closest to me growing up, so I would often watch planes soar above my school as they took off or landed at the airport.
## Models
The three models used were Linear Regression (baseline), elastic net, and random forest (complex). The models were evaluated on the training, validating, and testing datasets using Mean Absolute Error (MAE), Root Mean Squared Error (RMSE), and a calculation of the percentage of predictions by each model within ±5 minutes of the actual taxi-out time. 
## Results

<div> 
  <img src="https://github.com/sriyavemuri/predicting-taxi-out-at-ewr/raw/main/readme-results/linear_regression.png" alt="Linear Regression Results" />
  <img src="https://github.com/sriyavemuri/predicting-taxi-out-at-ewr/raw/main/readme-results/elastic_net.png" alt="Elastic Net Results" />
  <img src="https://github.com/sriyavemuri/predicting-taxi-out-at-ewr/raw/main/readme-results/random_forest.png" alt="Random Forest Results" />
</div>

<br />
<p> The Linear Regression and Elastic Net models demonstrated strong generalization and overall performance. In contrast, the Random Forest model exhibited overfitting, despite having the highest percent of predictions within ±5 minutes. </p>
<p>My results align with the results I encountered during my research, where the Linear Regression model was generally considered the best model for predicting taxi-out time at most airports, though complex models had a higher percentage of predictions within ±5 minutes.</p>

## Limitations
I was limited by the nature of publicly accessible data, which resulted in the use of only 24 features. The models suggest that the most important of these features were those that had to do with the time of day and the congestion. My results could be more fine-tuned to create more accurate models overall by using of data that takes other secured, private information into account, such as a flight’s starting gate position and specific runway assignment.
