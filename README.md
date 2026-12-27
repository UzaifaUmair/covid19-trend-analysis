# COVID-19 Trend Analysis with Python

Analysis of COVID-19 infection and recovery trends for the world and India (January to July 2020), with a one-week forecast.

## Tools
- pandas: loading and preparing data
- Plotly: interactive charts
- Prophet: time series forecasting

## What the notebook does
1. Loads and cleans the data
2. Charts cases, recoveries, deaths and their rates
3. Shows the top 10 countries and a world map
4. Forecasts confirmed, recovered and death counts 7 days ahead

## Results
The models were tested on the last 7 days of data (MAPE, lower is better).

| Region | Series | Prophet | Baseline |
|---|---|---|---|
| World | Confirmed | 0.83% | 0.75% |
| World | Recovered | 1.98% | 1.73% |
| World | Deaths | 0.79% | 0.85% |
| India | Confirmed | 4.42% | 2.83% |
| India | Recovered | 5.45% | 4.38% |
| India | Deaths | 2.62% | 2.15% |

The baseline, which repeats the last week's average daily increase, beat Prophet in 5 of 6 tests.

## How to run
Open `COVID_19_Analysis.ipynb` in Google Colab, upload `covid_19_clean_complete.csv` in the Files panel, then choose **Run all**.


Author: Uzaifa Umair 
