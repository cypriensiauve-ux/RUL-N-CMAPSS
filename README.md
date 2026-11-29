# Remaining Useful Life of Turbofan Engines

ML project: How many flights does a turbofan engine have left under real flight conditions?

Team of 4: Cyprien Siauve, Grégory Anamoutou, Julien Martrenchard and Émile Salomé (ESILV A4, Mechanics and Numerical Modelling).

My role: I did all the work: problem definition, data, per-flight features, baselines, models, feature selection, final test, report and presentation. My teammates reviewed my work and suggested improvements, which we discussed and made together.

Status: finished (4-week course project, November 2026).

## Goal

Predict the number of flights left before failure (the remaining useful life, RUL) of a turbofan engine from its on-board sensors, and find out how many sensors we really need.

Our objectives were:

- an RMSE at least 20% lower than a ridge baseline,
- show that removing the effect of flight conditions helps,
- keep 5 sensors or fewer, with an RMSE within 10% of the full model.

## Problem

- Data: NASA N-CMAPSS, subset DS02 (simulated turbofan, real flight profiles).
- 9 engines run until failure: 6 for development (2, 5, 10, 16, 18, 20) and 3 for test (11, 14, 15).
- 6,517,190 rows at 1 Hz, 648 flights, no missing values.
- Inputs: 4 flight conditions (altitude, Mach, throttle, T2) and 14 measured sensors.
- Target: RUL in flights, from 88 down to 0. Regression task.
- Metrics: RMSE (main), MAE and the NASA score (penalises late predictions more).
- Difficulty: the sensors change a lot with altitude, speed and throttle, and this hides the wear.

## Method

1. **One row per flight.** Mean, std and max of each signal, plus the flight duration: 648 rows, 55 features.
2. **Removing the flight conditions.** For each sensor, a gradient boosting model predicts the healthy value from the 4 flight conditions. It is trained on the first 10 flights of each development engine only. We keep the residual (measured minus expected).
3. **Baselines.** A constant model (mean RUL) and a ridge regression.
4. **Models.** Random forest and gradient boosting, with grid search inside each training fold.
5. **Validation.** Split by engine, never by row. Leave-one-engine-out cross-validation on the 6 development engines. Scaling, selection and tuning are done inside each training fold. The 3 test engines are used once, at the end.
6. **Feature selection.** Mutual information (filter), RFE with a random forest (wrapper) and Lasso (embedded). We then train the random forest with the k best sensors.

## Results

Cross-validation on the 6 development engines:

| Model | Sensors | RMSE (flights) | MAE | NASA score |
|---|---|---|---|---|
| Constant (mean RUL) | raw | 22.1 ± 2.6 | 19.0 | 3789 |
| Ridge (baseline) | raw | 12.2 ± 2.0 | 10.2 | 910 |
| Random forest | raw | 11.8 ± 1.6 | 8.6 | 916 |
| Gradient boosting | raw | 10.9 ± 1.6 | 8.0 | 792 |
| Gradient boosting (tuned) | normalised | 7.7 ± 2.1 | 5.9 | 432 |
| Random forest | normalised | 7.4 ± 2.1 | 5.6 | 397 |

Final test on engines 11, 14 and 15:

| Model | Test RMSE | MAE | NASA score |
|---|---|---|---|
| Constant (mean RUL) | 20.4 | 17.4 | 1469 |
| Ridge baseline, raw | 11.5 | 10.0 | 388 |
| Gradient boosting, normalised | 7.5 | 5.5 | 178 |
| Random forest, T48 + T50 only | 7.3 | 5.2 | 160 |
| Random forest, normalised | 7.0 | 5.0 | 155 |

- Removing the effect of flight conditions is the key step. The correlation of T48 with RUL goes from −0.36 to −0.85. The random forest goes from 11.8 to 7.4 flights, 39% better than the ridge baseline. It does not help the ridge, because the wear is non-linear.
- The 3 selection methods agree on the 2 best sensors: **T50 and T48** (right after the low- and high-pressure turbines). With only these 2 sensors the RMSE stays within 10% of the full model.
- The model works on flight types it never saw: short flights (engine 14) and medium flights (engine 15).
- Limits: simulated data, only 6 development engines, and late predictions on engine 11.

## Repository

| File | Content |
|---|---|
| `notebooks/` | The 5 notebooks, one per step (see below), and the two CSV tables |
| `report/Final_Report.pdf` | Our report (also as `.docx`) |
| `report/Final_Presentation.pptx` | Our slides |
| `report/ML_Project_Specification.pdf` | The project specification (week 1) |

Notebooks, in order:

| File | What it does |
|---|---|
| `Week1_data_collection_and_EDA.ipynb` | Downloads DS02 and makes a first exploration |
| `Week2_data_preparation.ipynb` | Builds the per-flight table and removes the effect of flight conditions |
| `Week2_baseline.ipynb` | Constant and ridge baselines, cross-validation, metrics |
| `Week3_models.ipynb` | Random forest, gradient boosting, tuning, feature selection |
| `Week4_final_evaluation.ipynb` | Final test on engines 11, 14 and 15 |
| `ds02_per_flight.csv` | Per-flight features, raw sensors |
| `ds02_per_flight_norm.csv` | Per-flight features, flight conditions removed |

## How to run

Install the libraries:

```
pip install numpy pandas scipy matplotlib scikit-learn h5py remotezip jupyter
```

The notebooks of weeks 2 (baseline), 3 and 4 only need the two CSV files, which are already in `notebooks/`. Open them with Jupyter and run the cells.

Week 1 and the data preparation notebook need the raw file `N-CMAPSS_DS02-006.h5` (2.45 GB). It is not included in this repository. Week 1 downloads it from NASA (entry 17 of the Prognostics Data Repository):
https://phm-datasets.s3.amazonaws.com/NASA/17.+Turbofan+Engine+Degradation+Simulation+Data+Set+2.zip

Put the `.h5` file in the same folder as the notebook.

## Reference

Arias Chao, M., Kulkarni, C., Goebel, K., Fink, O. (2021). Aircraft Engine Run-to-Failure Dataset under Real Flight Conditions for Prognostics and Diagnostics. Data, 6(1), 5. https://mdpi.com/2306-5729/6/1/5
