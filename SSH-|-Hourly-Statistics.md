Required Model Data: Hourly SSH output, variable naming adhering to COAsT

Required Observation Data: Tidegauge data in netCDF format. Dimensions: 'port' and 'time'. Coordinates: 'longitude', 'latitude', 'time'. Data should be hourly -- possibly obtained via preprocessing/interpolation.

## Description

This script will extract model SSH time series at the nearest wet point to observation locations. Extracted time series will be output to a netcdf file along estimates of non-tidal residuals. These non-tidal residuals are calculated by performing an *equivalent harmonic analysis* on both the model and observation data. This means using the same time period, frequency, constituent set and missing data in each of the two datasets. In addition, the following diagnostics will be saved to the file:

1. Non-tidal residual correlations between model and obs.
2. Non-tidal residual MAE.
3. SSH standard deviations in model and obs. Error in model SSH standard deviation.
4. Errors in harmonic amplitudes and phases.
5. Threshold statistics. The number of peaks and total amount of time spent over thresholds by non-tidal residuals. Comparisons between model and observed counts.
6. Monthly climatology for non-tidal residuals in obs and model.
7. Monthly means and variability in non-tidal residuals for obs and model.

## Useage

```

```