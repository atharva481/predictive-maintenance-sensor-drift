# System Architecture

Raw Sensor Data
↓
Sensor Drift Detection
↓
Drift-Aware Cleaning
↓
Feature Engineering
↓
Predictive Maintenance Model
↓
Maintenance Alert + Explanation



## Decision Logic

- If sensor is drifted:
  - Do NOT trust raw reading
  - Apply drift-aware correction

- Else:
  - Use sensor normally

- If failure probability > threshold:
  - Trigger maintenance alert
  - Explain decision using feature trends

- - -