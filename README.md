## Air Quality Data Management Project: PM10 in Lombardy (2024-2025)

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
* RQ1 --> To what extent do prolonged drought periods (zero hours of rainfall for more than three days) influence the exceedance of the critical PM10 threshold (50 𝜇g/m^3) in Milan?
* RQ2 --> Is there a significant difference in the rate of air quality “recovery” (PM10 decrease) between Sondrio and Milan following an intense rainfall event?
* RQ3 --> What is the combined impact of sub-zero minimum temperatures and windless conditions on the formation of extreme pollution peaks (>100 𝜇g/m^3)?
* RQ4 --> How does vertical spatial granularity (altitude) influence PM10 concentration patterns compared to horizontal geographic distribution?

## Authors
* Margni Dolores, ID: 946883
* Rubini Asia, ID: 882663
* Villa Valeria, ID: 895029




Slide 1: Title & Introduction "Good morning, Professors. We are pleased to present our data management project titled: 'Air Quality and Weather: How do PM10 levels differ in Milan and Sondrio?'. This study was conducted by myself, Asia, along with my colleagues Dolores Margni and Valeria Villa. Our objective is to analyze the complex interplay between meteorological variables and PM10 concentrations in two distinct geographical contexts within the Lombardy region."

Slide 2-3: Research Context & Objectives "The motivation for this research stems from the geographical diversity of Lombardy. We focused on comparing Milan, a densely populated urban area, with Sondrio, an alpine environment, to evaluate how local weather patterns affect pollutant dispersion. Our analysis is guided by four primary Research Questions:
RQ1 evaluates the impact of prolonged dry periods on exceeding the legal PM10 threshold of 50 µg/m³ in Milan.
RQ2 investigates the 'recovery' rates of air quality following intense rainfall events.
RQ3 examines the combined impact of sub-zero temperatures and low wind conditions on extreme pollution peaks exceeding 100 µg/m³.
RQ4 explores vertical granularity, or how altitude influences concentration patterns."

Slide 4-6: Data Acquisition & Workflow "We adopted a structured data management workflow to ensure quality from acquisition to final analysis. Our temporal domain covers the first quarters of 2024 and 2025.
Air Quality Data: PM10 readings were obtained from ARPA Lombardia, monitoring eight specific stations.
Meteorological Data: We utilized the Open-Meteo API to retrieve historical metrics such as temperature, precipitation, and wind speed based on the exact geospatial coordinates of the monitoring stations."

Slide 7-10: Data Cleaning, Storage, and Integration "Data cleaning was performed to standardize formats and manage discrepancies. A critical step was the systematic management of outliers. For instance, a peak of 250 µg/m³ recorded in Pioltello on January 1st, 2025, was preserved after being contextually validated as an effect of anthropogenic activities related to New Year's celebrations . Regarding Data Storage, we adopted MongoDB, a NoSQL document-oriented database. This choice was strategic: its flexible schema allowed us to nest meteorological objects directly within air quality records, ensuring high retrieval efficiency . The integration was executed via MongoDB’s aggregation framework using a composite key of date and geospatial coordinates. Our final dataset achieved a completeness rate of 98.9%."

Slide 11: Comparative Analysis (2024 vs 2025) "Our analysis reveals clear geographical differences. While Milan maintains a high but relatively stable baseline of approximately 40 µg/m³, Sondrio exhibited a 20% deterioration in air quality in 2025. This shift is attributed to the transition toward a colder and drier climate in 2025, which favored pollutant accumulation over dispersion."

Slide 12-14: The Atmospheric 'Wash-out' Effect (RQ1 & RQ2) "Our findings confirm a clear inverse relationship between rainfall and PM10 levels. Notably, according to our Pearson Correlation Matrix, Precipitation Hours (-0.24) show a stronger correlation than total volume (-0.22). This suggests that the duration of rain is more decisive for atmospheric scrubbing than its intensity. In Milan, PM10 levels drop by roughly 50% during these events, whereas Sondrio maintains 'baseline stability' due to its structural geographic advantages."

Slide 15: Thermal Stagnation & Inversion (RQ3) "To address RQ3, we isolated periods of atmospheric stagnation. Extreme peaks (>100 µg/m³) occur almost exclusively when sub-zero temperatures are coupled with low wind speeds under 10 km/h. While Milan suffers from pollution intensity during these phases, Sondrio is defined by persistence, as the alpine valley traps cold air for longer periods."

Slide 16: Vertical Granularity (RQ4) "Lastly, we analyzed topography's influence. There is a moderate negative correlation of -0.29 between altitude and PM10. Moving from the plains to mountain areas (above 500m), average concentrations decrease by 58.6%, confirming elevation as a primary factor in pollution distribution."

Slide 17-19: Conclusions & Future Developments "In conclusion, while anthropogenic sources set the baseline, meteorological factors act as the primary regulators of air quality in the short term. For Future Developments, we propose:
Expanding the chemical variables to include pollutants like Ammonia (NH3), which is crucial for secondary inorganic aerosol formation.
Implementing predictive modeling using Machine Learning, such as LSTM or Random Forest, to forecast pollution peaks based on weather forecasts.