# Power Consumption Forecasting & Theft Detection

Forecasts 10-minute electricity consumption for three zones using a Multilayer Perceptron (MLP) and flags suspicious consumption drops (possible theft) with a residual-based anomaly detector. Includes an interactive dashboard. Built as a team internship project (2026).

## Dataset
Public Tetouan City power consumption dataset (UCI / Kaggle): 52,416 readings at 10-minute intervals across 3 zones (2017), with weather features (temperature, humidity, wind speed, diffuse flows).
Note: this is a public dataset, not real utility data.

## Method
1. Preprocessing: sorted timestamps, checked missing values (none), standardised features and targets.
2. Feature engineering: 21 time-based features (hour, day of week, month, season, weekend, peak hour, minute of day/week and more).
3. Forecasting: MLP regressor (ReLU, Adam) predicting consumption for Zone 1, 2 and 3.
4. Theft detection: residual = actual minus predicted. Readings with z-score below -3 are flagged as suspected theft, above +3 as high anomaly.

## Results
| Zone | R² | RMSE | MAE |
|------|-----|------|-----|
| Zone 1 | 0.9535 | 1537.6 | 1137.1 |
| Zone 2 | 0.9540 | 1116.0 | 835.9 |
| Zone 3 | 0.9723 | 1102.7 | 820.6 |

Flagged suspected theft readings: Zone 1 = 368, Zone 2 = 259, Zone 3 = 231.
Sanity test: 30 synthetic theft points (consumption cut by 40-60%) were injected into Zone 1, and the detector caught all 30.

## Dashboard
Interactive dashboard (HTML + Chart.js) with zone overview, forecast vs actual, and anomaly views.
Demo login: any username and password works (demo screen only).
Live demo: https://shiefa.github.io/power-forecasting-theft-detection/

## Files
- Notebook: `eb(power_consumption_project).ipynb`
- Dashboard: `index.html`

## Tech Stack
Python, TensorFlow/Keras, scikit-learn, Pandas, NumPy, Matplotlib, Seaborn, Power BI, HTML, Chart.js

## Limitations
- No real theft labels exist, so detection was validated only on simulated theft.
- Metrics in the table were computed over the full dataset with a random split. A chronological train/test split would be a stricter test.
- Z-score thresholding is a simple baseline, not a trained classifier.

## Team
Dharshini R, Iswarya T R, Al Ameera Shiefa S
