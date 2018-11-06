Welcome to the CG-Challenge wiki!

**Problem Statement**:
To Predict Resource demand based on past Data.

**Solution Provided**: 
As this is time series problem I have used FB prophet to predict future demand.

**Steps taken**:
1) performed Data pre-processing to get demand of each technology on monthly basis
2) Log Transformation is used to make data more stationary
3) Performed Augmented Dickey-Fuller test to test stationary of data
4) Used RNN but it does not perform good with sparse Data.
5) Prophet works on Auto-ARIMA model

**Advantage of using Prophet**:
* Prophet is tool released by Facebook research team
* It produced good result with at least few months (preferably a year) of history
* Can handle a reasonable number of missing observations or large outliers
* Performs better when trends that are non-linear growth curves, where a trend hits a natural limit or saturates
* Can identify historical trend changes.
* Strong multiple “human-scale” seasonality : day of week and time of year
* If the forecast is not satisfactory — an analyst with no training in time series methods can improve or tweak forecasts using a variety of easily-interpretable parameters


**Final Result**:
I stand Third at India Level.
