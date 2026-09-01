## Air Quality Data Management Project: PM10 in Lombardy (2024-2025)
Data Management 2025/26 - MsC in Data Science (Unimib)

GRADE: 30

This Data Management project focuses on the correlation between meteorological variables and PM10 concentrations in the provinces of Milan and Sondrio, in the first quarters of the years 2024 and 2025.

---

## Requirements

To correctly run this project, you must install the following:
* Python 3.9+
* MongoDB (Local instance or MongoDB Atlas)
* Python Libraries: `pandas`, `pymongo`, `openmeteo-requests`, `requests_cache`, `retry_requests`.

To install all dependencies at once, run:
pip install pandas pymongo openmeteo-requests requests_cache retry_requests

## Reproducibility Guide
Follow these steps to replicate the analysis:
* Data Setup: Download the datasets jan_mar24.csv and jan_mar25.csv and place them in the /data folder.
* Pre-processing: Run the initial cells of New_CODE.ipynb to clean the data and integrate meteorological data via the Open-Meteo API.
* Database Ingestion & Joining:
  * Upload the four CSV files as separate collections in MongoDB (Recommended DB Name: AirQuality).
  * Data Integration: To perform the analysis, you must execute a Join operation (using the MongoDB $lookup & $unwind stages).
  * Join quality_24.csv with weather_24_pm10.csv based on the date and latitudes/longitudes.
  * Repeat the process for the 2025 datasets.
  * The resulting merged collection will be your primary source for the PM10 analysis (Collection Name: pm10).
* Queries: The notebook includes MongoDB queries (Aggregation Framework) to address the following Research Questions.

## Research questions
* 1: To what extent do prolonged drought periods (zero hours of rainfall for more than three days) influence the exceedance of the critical PM10 threshold (50 𝜇g/m^3) in Milan?
* 2: Is there a significant difference in the rate of air quality “recovery” (PM10 decrease) between Sondrio and Milan following an intense rainfall event?
* 3: What is the combined impact of sub-zero minimum temperatures and windless conditions on the formation of extreme pollution peaks (>100 𝜇g/m^3)?
* 4: How does vertical spatial granularity (altitude) influence PM10 concentration patterns compared to horizontal geographic distribution?

## Authors
* Margni Dolores
* Rubini Asia
* Villa Valeria



