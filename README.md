![Plane taxiing at EWR](https://img.lemde.fr/2025/05/11/333/0/4000/2000/1342/671/60/0/46e22af_ftp-import-images-1-gmjdwpc2hhn5-2025-05-11t184352z-682520411-rc2ufeabkdah-rtrmadp-3-usa-airlines-new-jersey.JPG)
# Predicting Taxi-Out Times at EWR Airport
The goal of this project is to predict taxi-out times for Newark Liberty International Airport (EWR). This project uses supervised learning because every flight has a labeled outcome of taxi-out time that I looked to predict.
## Overview of Repository
The following provides a brief overview of the contents of each file in this repository.
- **Jupyter Notebook:** The bulk of the project code. Here, data was prepared, modeled, and evaluated.
- **Word Document:** Paper explaining my project in more detail, including a thorough look at research that has been done in predicting taxi-out time at other airports.
- **Video:** A small video walking through the entirety of my project, including the results and evaluation of my models.
## Data Used
- Flight Data Airline On-Time Performance Data (1987-Present) from the U.S. Department of Transportation Bureau of Transportation Statistics (BTS) for EWR
- U.S. National Oceanic and Atmospheric Administration’s (NOAA) National Centers for Environmental Information – Integrated Surface Database (ISD) for EWR

Both datasets were cleaned and merged so that each flight had a corresponding weather condition. Data was split for training, validation, and testing based on the corresponding date for each flight recorded as listed below:
- **Training:** 07/01/2024 - 07/24/2024
- **Valiation:** 07/24/2024 - 07/31/2024
- **Testing:** 08/01/2024 - 08/31/2024
## Why EWR?
EWR is not only one of the busiest airports in the country, but many consider it to be one of the worst airports in the US, largely due to the numerous sources of delays. Such predictive tools can be utilized to help reduce delays and enhance the overall passenger experience. Additionally, the airport holds significance for me on a personal level. It was the airport closest to me growing up, so I would often watch planes soar above my school as they took off or landed at the airport.
