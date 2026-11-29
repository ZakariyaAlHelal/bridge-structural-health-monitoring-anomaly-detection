# Data-Driven Unsupervised Anomaly Detection for Bridge Structural Health Monitoring

This repository contains a course-project implementation for event-level anomaly detection using structural-health-monitoring data from the Vänersborg Bridge in Sweden. The analysis examines sensor responses from bridge events to identify unusual structural behaviour and support inspection planning and engineering assessment.

The deployed dashboard is available here:

[Open the Bridge Structural Health Monitoring Dashboard](https://bridge-shm-anomaly-detection.streamlit.app)

## Project deliverables

1. [Final analytical notebook](A4_G1_Final_Course_Project.ipynb) — complete analysis, modeling, evaluation, and interpretation
2. [Scientific manuscript](Scientific_Manuscript.pdf) — formal written presentation of the project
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

## Running the dashboard locally

Install the required packages and launch the dashboard:

```bash
pip install -r requirements.txt
streamlit run Bridge_Monitoring_Dashboard.py
