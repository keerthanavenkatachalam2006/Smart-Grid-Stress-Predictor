# Exploratory Data Analysis Summary

## Dataset Overview

- Source file: `data/smart_grid_master_dataset.csv`
- Rows: 50,401 hourly observations
- Columns: 18
- Time range: 2014-12-31 23:00:00 to 2020-09-30 23:00:00
- Missing values: 0
- Duplicate rows: 0

The dataset represents hourly smart-grid operating conditions. It combines electricity demand, renewable generation, EV charging load, lagged demand features, rolling demand statistics, calendar features, and a target variable called `grid_stress`.

## Columns

- `timestamp`: hourly timestamp
- `grid_demand`: total electricity demand
- `solar`: solar generation
- `wind`: wind generation
- `EV_load`: EV charging load
- `renewable_share`: share of demand supplied by solar and wind
- `demand_lag_1h`: grid demand one hour earlier
- `demand_lag_24h`: grid demand 24 hours earlier
- `hour`: hour of day
- `day_of_week`: day index from 0 to 6
- `month`: calendar month
- `is_weekend`: weekend indicator
- `demand_rolling_mean_24h`: 24-hour rolling mean of demand
- `demand_rolling_std_24h`: 24-hour rolling standard deviation of demand
- `is_peak_hour`: peak-hour indicator
- `solar_change`: absolute or directional solar change feature
- `wind_change`: absolute or directional wind change feature
- `grid_stress`: target variable

## Target Variable

`grid_stress` is defined exactly as:

```text
grid_stress = grid_demand + EV_load - solar - wind
```

This formula was verified across the full dataset with a maximum absolute error of `0`.

Summary of `grid_stress`:

- Mean: 39,414.22
- Standard deviation: 12,104.43
- Minimum: 668
- Median: 39,780
- Maximum: 73,410
- Skewness: -0.1821
- Excess kurtosis: -0.1598

The target distribution is fairly balanced around the center, with only mild left skew and no severe heavy-tail behavior.

For classification, the project defines `is_bad_stress` as the top 20% of `grid_stress` values:

- 80th percentile threshold: 49,873
- Bad-stress rows: 10,081
- Bad-stress rate: 20.0%

## Key Feature Statistics

| Feature | Mean | Std | Min | Median | Max |
|---|---:|---:|---:|---:|---:|
| `grid_demand` | 55,492.18 | 10,015.54 | 31,307 | 55,092 | 77,549 |
| `solar` | 4,556.63 | 6,936.19 | 0 | 164 | 32,947 |
| `wind` | 11,553.83 | 9,073.25 | 135 | 9,018 | 46,064 |
| `EV_load` | 32.50 | 21.16 | 0 | 30 | 75 |
| `renewable_share` | 0.2895 | 0.1820 | 0.0050 | 0.2590 | 0.9871 |
| `demand_lag_1h` | 55,492.10 | 10,015.64 | 31,307 | 55,092 | 77,549 |
| `demand_lag_24h` | 55,484.27 | 10,018.85 | 31,307 | 55,082 | 77,549 |
| `demand_rolling_mean_24h` | 55,488.32 | 6,385.72 | 38,107.46 | 56,582.92 | 68,365.08 |
| `demand_rolling_std_24h` | 7,708.16 | 1,656.09 | 0 | 8,165.97 | 12,960.62 |

## Correlation With Grid Stress

Strongest relationships:

| Feature | Correlation with `grid_stress` |
|---|---:|
| `renewable_share` | -0.7949 |
| `grid_demand` | 0.5703 |
| `wind` | -0.5635 |
| `demand_lag_1h` | 0.5407 |
| `demand_rolling_mean_24h` | 0.4361 |
| `is_weekend` | -0.4177 |
| `demand_lag_24h` | 0.3867 |
| `day_of_week` | -0.3326 |
| `demand_rolling_std_24h` | 0.3038 |
| `is_peak_hour` | 0.2051 |
| `solar` | -0.1846 |

Interpretation:

- Higher renewable share is strongly associated with lower grid stress.
- Higher demand and recent lagged demand are associated with higher stress.
- Wind has a stronger negative relationship with stress than solar in this dataset.
- Weekend periods tend to have lower stress.
- EV load has almost no direct linear correlation with stress because its scale is tiny compared with grid demand and renewable generation.

## Linearity Assessment

There are two important views:

1. If `grid_demand`, `solar`, `wind`, and `EV_load` are included, `grid_stress` is perfectly linear because it is exactly engineered from those columns:

```text
grid_stress = grid_demand + EV_load - solar - wind
```

Using those core features in a time-ordered linear regression gives:

- R2: 1.0000
- MAE: 0
- RMSE: 0

2. If current `grid_demand` is excluded, as in the model training script, the task becomes forecasting/classifying stress from lagged demand, renewable share, weather-like renewable generation, and calendar features. In that setting, the relationship is still highly predictable but no longer purely direct.

Using the project feature set without current `grid_demand`, a time-ordered linear regression gives:

- R2: 0.9859
- MAE: 1,140.70
- RMSE: 1,479.94

The existing Random Forest classifier results are even stronger for the bad-stress classification problem:

- Accuracy: 0.9944
- F1-score for bad stress: 0.9735

## Conclusion

The underlying continuous target `grid_stress` is linear by construction. However, the practical prediction problem used by the project is not purely linear because it excludes current `grid_demand` and relies on lagged, rolling, ratio-based, and calendar features. Those features introduce threshold effects and interactions, especially through `renewable_share`, peak-hour behavior, lagged demand, and weekend patterns.

So the best conclusion is:

- For explaining how `grid_stress` is calculated: linear.
- For predicting bad stress from the selected ML features: mostly predictable with strong nonlinear/interaction effects, so tree-based models such as Random Forest are appropriate.
