# Appliance Energy Forecasting

Forecasts household appliance energy use 1, 2 and 3 hours ahead, comparing SARIMA, LSTM and GRU with two simple baselines.

## Dataset
[Appliances Energy Prediction](https://www.kaggle.com/datasets/loveall/appliances-energy-prediction): readings every 10 minutes from January to May 2016.

## Method
- Resampled to hourly data and removed the random columns `rv1` and `rv2`
- Added cyclical hour and weekday features and a weekend flag
- Split by time: 70% training, 15% validation, 15% test, with a 3-row gap
- SARIMA uses past energy use only; LSTM and GRU use 24-hour windows of energy, lights and time features

## Results (test set, Wh, lower is better)

| Model | MAE 1h | RMSE 1h | MAE 2h | RMSE 2h | MAE 3h | RMSE 3h |
|---|---|---|---|---|---|---|
| Last value | 187.1 | 357.7 | 238.6 | 434.1 | 287.7 | 485.4 |
| Same hour yesterday | 263.8 | 474.4 | 268.2 | 484.3 | 271.1 | 489.4 |
| SARIMA | 174.2 | 302.9 | 195.3 | 335.0 | 208.3 | 352.2 |
| LSTM | 195.3 | 307.2 | 209.9 | 334.0 | 225.9 | 349.9 |
| GRU | 192.4 | 305.4 | 210.7 | 336.8 | 227.5 | 353.8 |

### Error comparison
![MAE and RMSE by horizon](error_comparison.png)

### Actual vs predicted (first 7 test days)
![Actual vs predicted](actual_vs_predicted.png)

The models capture much of the daily pattern but underpredict sudden spikes, especially on 13 May.

## Conclusion
SARIMA had the lowest MAE at all three horizons and the lowest RMSE at 1 hour. LSTM had slightly lower RMSE at 2 and 3 hours.

## Limitations
- Sudden spikes in energy use are hard to predict
- One home, about 4.5 months of data and one test period
- LSTM and GRU had little tuning and were run with one random seed

## How to run
1. Download `KAG_energydata_complete.csv` from the dataset page into the project folder.
2. Install the libraries: `pip install numpy pandas scikit-learn statsmodels torch matplotlib`
3. Run: `python energy_forecast.py`
