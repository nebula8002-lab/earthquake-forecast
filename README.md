# Earthquake Risk Forecast

A machine learning project that estimates the risk of M5.5+ earthquakes around the world and shows it on a spinning 3D globe.

## How it works
- Data: USGS earthquake records (M5.5+, 1990 onwards)
- The world is split into 2° x 2° cells, with quakes counted per cell per year
- Features use only earlier years, including nearby cells
- Model: HistGradientBoostingClassifier (scikit-learn)
- Visualisation: Globe.gl heatmap

## Tools
Python, pandas, scikit-learn, Globe.gl

## Note
This is a risk forecast, not a prediction. It cannot tell when or exactly where an earthquake will happen.
