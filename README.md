# Predictive Maintenance System with Sensor Drift Detection

## Overview

Modern predictive maintenance systems rely heavily on sensor data to monitor equipment health and anticipate failures. However, real-world industrial environments often experience **sensor drift** caused by aging hardware, calibration degradation, environmental changes, or measurement noise. When left unaddressed, sensor drift can significantly reduce the reliability of predictive maintenance models, leading to false alarms, missed failures, and costly operational decisions.

This project introduces a **drift-aware predictive maintenance framework** that explicitly distinguishes between **sensor health** and **machine health**. The system first detects and mitigates sensor drift before performing failure prediction, resulting in more robust and trustworthy maintenance decisions.

### Key Capabilities

* Detects sensor drift using unsupervised machine learning
* Identifies unreliable sensor readings before failure analysis
* Applies drift-aware preprocessing and correction techniques
* Predicts impending equipment failures using validated sensor data
* Provides interpretable insights into model behavior and decision-making

---

## Problem Statement

Traditional predictive maintenance models assume that all sensor measurements accurately reflect the condition of the machine. In practice, this assumption is often violated due to sensor degradation, calibration issues, and environmental influences.

As a result, conventional models may:

* Misinterpret sensor drift as machine degradation
* Generate excessive false maintenance alerts
* Miss genuine failure signals hidden by sensor anomalies
* Produce unreliable predictions in long-term deployments

This project addresses these limitations by introducing a dedicated sensor health monitoring stage before machine failure prediction.

---

## Project Objective

Develop a two-stage predictive maintenance system that:

1. Detects sensor drift using unsupervised learning techniques.
2. Corrects or mitigates unreliable sensor readings.
3. Performs failure prediction using drift-corrected sensor data.
4. Improves maintenance reliability while reducing false alarms.

---

## Dataset

### NASA C-MAPSS Turbofan Engine Degradation Dataset

The project utilizes the widely adopted **NASA C-MAPSS FD001 dataset**, a benchmark dataset for Remaining Useful Life (RUL) prediction and predictive maintenance research.

#### Dataset Characteristics

* 100 engine trajectories
* Complete run-to-failure lifecycle data
* Multivariate time-series sensor measurements
* 21 sensor readings and 3 operational settings per cycle
* Single operating condition and single fault mode (FD001)

This dataset simulates realistic engine degradation patterns and provides an ideal environment for evaluating drift-aware maintenance strategies.

---

## Methodology

### 1. Exploratory Data Analysis (EDA)

Performed extensive analysis of sensor behavior throughout engine lifecycles to identify:

* Degradation-sensitive sensors
* Low-information sensors
* Noisy measurements
* Long-term sensor trends

Statistical and visual analyses were used to understand sensor reliability and degradation characteristics.

---

### 2. Sensor Drift Simulation

To emulate real-world sensor degradation, gradual drift was artificially introduced into selected sensors.

Characteristics of the simulated drift:

* Applied only to a subset of engines
* Begins during mid-life operation
* Increases progressively over time
* Mimics realistic calibration loss and sensor aging effects

---

### 3. Sensor Drift Detection

An **Isolation Forest** model was employed to identify abnormal sensor behavior without requiring labeled drift examples.

#### Input Features

* Raw sensor values
* Temporal rate of change (delta features)

#### Outputs

* Drift anomaly score
* Binary drift classification (Healthy / Drifted)

This approach enables robust detection of previously unseen drift patterns.

---

### 4. Drift-Aware Data Cleaning

Once drift is detected, affected measurements are treated as unreliable.

To preserve temporal consistency while minimizing distortion:

* Drifted observations are replaced using forward-fill imputation
* Last known healthy values are propagated
* Time-series continuity is maintained

This prevents corrupted sensor readings from influencing downstream models.

---

### 5. Feature Engineering

To capture degradation behavior over time, rolling-window statistics were generated for key sensors.

#### Engineered Features

* Rolling Mean
* Rolling Standard Deviation
* Rolling Trend
* Temporal Change Indicators

These features provide richer representations of machine condition and degradation progression.

---

### 6. Failure Prediction Model

A predictive maintenance classifier was trained using only drift-corrected sensor features.

#### Prediction Task

**Will the engine fail within the next 30 operational cycles?**

#### Model

* Random Forest Classifier

The model learns degradation patterns while remaining robust to sensor quality issues.

---

### 7. Performance Evaluation

The drift-aware framework was evaluated against a baseline predictive maintenance model that does not account for sensor drift.

#### Evaluation Focus

* Failure detection capability
* False alarm reduction
* Model robustness under drift conditions

#### Observed Improvements

* Higher failure recall
* Reduced false maintenance alerts
* Improved reliability in drift-contaminated environments

---

### 8. Explainability and Insights

To support practical deployment and stakeholder trust, model predictions were analyzed using feature importance techniques.

#### Insights Generated

* Most influential degradation indicators
* Importance of temporal trends
* Sensor contribution analysis
* Failure-driving patterns over time

This improves transparency and supports maintenance decision-making.

---

## System Architecture

![System Architecture](reports/architecture/system_architecture.png)

The architecture follows a two-stage machine learning pipeline:

**Sensor Monitoring Layer**
→ Drift Detection
→ Drift Correction

**Machine Monitoring Layer**
→ Feature Engineering
→ Failure Prediction
→ Explainability

By decoupling sensor reliability assessment from equipment health assessment, the system more closely reflects real-world industrial monitoring workflows.

---

## Results

* Successfully detected gradual sensor drift patterns
* Maintained low false-positive rates on healthy engines
* Improved failure prediction performance through drift-aware preprocessing
* Reduced sensitivity to unreliable sensor measurements
* Demonstrated measurable benefits over conventional predictive maintenance approaches

---

## Why This Project Stands Out

Unlike conventional predictive maintenance projects that focus solely on failure prediction, this system addresses a critical real-world challenge: **sensor reliability**.

### Distinguishing Features

* Drift-aware predictive maintenance framework
* Explicit separation of sensor health and machine health
* Unsupervised anomaly detection for sensor monitoring
* Two-stage machine learning architecture
* Explainable and interpretable predictions
* Closer alignment with industrial deployment scenarios

By incorporating sensor validation into the maintenance pipeline, the project delivers a more realistic, reliable, and production-oriented approach to predictive maintenance.
