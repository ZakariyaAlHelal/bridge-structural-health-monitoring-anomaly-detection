# Data-Driven Unsupervised Anomaly Detection for Structural Health Monitoring: A Vänersborg Bridge Case Study

This repository contains a course-project implementation for event-level anomaly detection using structural-health-monitoring data from the Vänersborg Bridge in Sweden. The analysis examines sensor responses from bridge events to identify unusual structural behaviour and support inspection planning and engineering assessment.

## Run the Notebook

[![Open in Google Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ZakariyaAlHelal/bridge-structural-health-monitoring-anomaly-detection/blob/main/Vanersborg_Bridge_SHM_Anomaly_Detection.ipynb)

To reproduce the analysis, click **Open in Colab**, then select **Runtime → Run all**.

## Scientific Manuscript

[Read the Scientific Manuscript](Scientific_Manuscript.pdf)

The manuscript formally describes the problem, methodology, results, evaluation, and engineering interpretation.

## Live Streamlit Dashboard

[Open the Live Streamlit Dashboard](https://bridge-shm-anomaly-detection.streamlit.app/)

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
