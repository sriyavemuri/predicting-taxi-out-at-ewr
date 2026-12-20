# Predicting Taxi-Out Times at EWR

**Can public flight and weather data predict how long a plane will taxi before takeoff at Newark Liberty International Airport (EWR)?**

This project uses supervised learning to predict taxi-out time (minutes from gate to takeoff) for 20,500+ domestic departures from July to August 2024. It compares a simple baseline against two more complex models.

## Key results

The simpler models held up best on new data. Random Forest scored best on the training data, but most of that edge disappeared on the test set.

| Model (test set, August 2024) | MAE (min) | RMSE (min) | Predictions within ±5 min |
| --- | --- | --- | --- |
| Linear Regression (baseline) | 9.10 | 13.67 | 38.7% |
| Elastic Net | 8.89 | **13.44** | 39.4% |
| Random Forest | **8.84** | 13.97 | **44.6%** |

Before testing, I set criteria Random Forest had to meet to justify its extra complexity over the baseline.

| Criterion | Target | Result |
| --- | --- | --- |
| MAE improvement | at least 0.5 min | 0.27 min (not met) |
| RMSE reduction | at least 10% | -2.2% (not met) |
| ±5-minute accuracy | at least +5 points | +5.9 points (met) |

Random Forest met only one of the three criteria and overfit the training data (training MAE 5.0 vs. test MAE 8.8). **Elastic Net is the best overall choice.** This matches published research, where linear models usually perform best for predicting taxi-out time.

<div>
  <img src="readme-results/linear_regression.png" alt="Linear Regression results" />
  <img src="readme-results/elastic_net.png" alt="Elastic Net results" />
  <img src="readme-results/random_forest.png" alt="Random Forest results" />
</div>

## Data

- **Flights:** Airline On-Time Performance Data, U.S. Department of Transportation, Bureau of Transportation Statistics (BTS)
- **Weather:** Integrated Surface Database, NOAA National Centers for Environmental Information (ISD)

I cleaned and merged the two datasets so that each flight has its weather conditions. I also engineered 24 features, including rolling congestion measures. Congestion baselines were computed from the training data only, to avoid leaking test data into the model.

The data is split by date, so the models are always tested on later flights than they were trained on.

- **Training:** July 1 to 24, 2024
- **Validation:** July 25 to 31, 2024
- **Testing:** August 1 to 31, 2024

## Models and evaluation

- **Linear Regression** (baseline), **Elastic Net**, and **Random Forest**, built with scikit-learn
- Each model is evaluated on MAE, RMSE, and the share of predictions within ±5 minutes of the actual taxi-out time

## Why EWR?

EWR is one of the busiest airports in the country and is known for delays, so better taxi-out predictions could help airlines and the airport plan ground operations. It's also personal. EWR was the closest airport to me growing up, and I watched planes take off over my school.

## Limitations

Public data limited the model to 24 features. The most important were time of day and congestion. Private data, such as gate positions and runway assignments, would likely make the models more accurate.

## Files

- [`Summary of Data Predicting Taxi-Out Times at EWR.ipynb`](Summary%20of%20Data%20Predicting%20Taxi-Out%20Times%20at%20EWR.ipynb) covers data preparation, modeling, and evaluation
- [`Predicting Taxi-Out Times at EWR - Document.docx`](Predicting%20Taxi-Out%20Times%20at%20EWR%20-%20Document.docx) is the full write-up, including a review of research on taxi-out prediction at other airports

**Tools:** Python, pandas, NumPy, scikit-learn, matplotlib, Jupyter Notebook
