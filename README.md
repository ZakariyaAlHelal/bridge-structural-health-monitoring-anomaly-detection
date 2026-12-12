# Data-Driven Unsupervised Anomaly Detection for Structural Health Monitoring

## Vänersborg Bridge Case Study

[![Open in Google Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ZakariyaAlHelal/bridge-structural-health-monitoring-anomaly-detection/blob/main/Vanersborg_Bridge_SHM_Anomaly_Detection.ipynb)

This notebook presents the complete analysis, including feature engineering, PCA–Mahalanobis anomaly detection, comparative methods, sensitivity analysis, evaluation, and engineering interpretation.

**To reproduce the analysis:** Select **Open in Google Colab**, then choose **Runtime → Run all**.

**Repository:** [Bridge Structural Health Monitoring and Anomaly Detection](https://github.com/ZakariyaAlHelal/bridge-structural-health-monitoring-anomaly-detection)

The deployed dashboard is available here:

[Open the Bridge Structural Health Monitoring Dashboard](https://bridge-shm-anomaly-detection.streamlit.app)

## Project deliverables

1. [Notebook](Vanersborg_Bridge_SHM_Anomaly_Detection.ipynb) — complete analysis, modeling, evaluation, and interpretation
2. [Scientific manuscript](Scientific_Manuscript.pdf) — formal scientific paper describing the project
3. [Live Streamlit dashboard](https://bridge-shm-anomaly-detection.streamlit.app) — interactive monitoring and simulation interface

## Supporting files

- [`Bridge_Monitoring_Dashboard.py`](Bridge_Monitoring_Dashboard.py) — dashboard source code
- [`dashboard_input.csv`](dashboard_input.csv) — validated dashboard data and fixed thresholds
- [`requirements.txt`](requirements.txt) — Python dependencies

## Analytical approach

The project compares:

- PCA–Mahalanobis multivariate anomaly detection
- A univariate baseline indicator
- Threshold-based warning decisions
- Historical warning agreement and sensitivity analysis

The dashboard also includes an adjustable simulation scenario for exploring hypothetical anomaly conditions. The simulation is separate from the validated historical results.
