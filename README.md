# NAKA-AQI Data & Web UI Assets

This repository contains the curated Air Quality Index (AQI) dataset and Web User Interface assets of **NAKA-AQI** (Nakhon Phanom's Air Quality Monitoring Station Network System and PM2.5 Alarms).

---

## 📂 Repository Structure

### 1. `data_export/`
Contains the environmental monitoring dataset from station **ST001** collected during **March 2026**. Data is exported in both `.csv` and `.json` formats with three granularity levels:
* **Raw data (`ST001_2026-03_raw`)**: High-frequency sensor outputs.
* **Hourly data (`ST001_2026-03_hourly`)**: Hourly averaged records of air quality.
* **Daily data (`ST001_2026-03_daily`)**: Daily averaged summaries of key pollutants.

Key metrics include Temperature, Humidity, PM2.5, PM10, and AQI status.

### 2. `web_ui/`
Contains 17 curated screenshots (`0.png` through `16.png`) illustrating the responsive dashboard designs, PM2.5 status lists, spatial map representations, and user interfaces of the NAKA-AQI network system.

---

## 🛠️ Usage
These datasets can be utilized for machine learning predictions, air quality trends analysis, or visualizing the NAKA-AQI network's web interfaces.
