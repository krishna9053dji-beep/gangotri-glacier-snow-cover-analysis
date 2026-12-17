# gangotri-glacier-snow-cover-analysis
AI/ML-based analysis of Gangotri Glacier using Sentinel-2 satellite imagery (2020–2025), NDSI, K-Means clustering, Python and GIS for snow/ice-like surface classification and temporal comparison.
# Himalayan Glacier Snow-Cover Analysis
### Gangotri Glacier | 2020–2025

## Overview
This project explores the application of Remote Sensing, GIS and Machine Learning to analyse snow/ice-like surface distribution over Gangotri Glacier using Sentinel-2 satellite imagery for 2020 and 2025.

The project was developed as a practical application of concepts learned through the **AI/ML for HydroInformatics** course offered by the Indian Institute of Remote Sensing (IIRS), ISRO.

## Project Architecture

1. **Data Acquisition:** Sentinel-2 Level-2A imagery accessed through Microsoft Planetary Computer STAC API.
2. **Preprocessing:** Cloud masking using the Scene Classification Layer (SCL) and median compositing.
3. **Feature Engineering:** Spectral band extraction and Normalized Difference Snow Index (NDSI) calculation.
4. **Machine Learning:** StandardScaler and K-Means clustering for unsupervised pixel classification.
5. **Classification:** Identification of snow/ice-like and other surface pixels.
6. **Area Estimation:** Calculation and comparison of classified surface area for 2020 and 2025.
7. **GIS Visualisation:** Integration of GLIMS/RGI glacier inventory boundary data.

## Technologies Used
- Python
- Google Colab
- NumPy and Pandas
- Scikit-learn
- Matplotlib
- GeoPandas
- Sentinel-2 Level-2A
- Microsoft Planetary Computer STAC API

## Initial Results

| Year | Estimated Snow/Ice-like Area |
|---|---:|
| 2020 | 57.454 km² |
| 2025 | 154.233 km² |

Estimated difference: **+96.779 km² (+168.44%)**

**Note:** These values represent classified snow/ice-like pixels within the rectangular study-area bounding box. They are not verified measurements of actual glacier-area change.

## Files
- `ML_PROJECT_ISRO.ipynb` – Complete Google Colab notebook.
- `ML_PROJECT_ISRO.pdf` – Exported project documentation.

## Learning Outcomes
- Understanding multispectral satellite imagery.
- Applying NDSI for snow/ice-like surface identification.
- Implementing unsupervised K-Means clustering.
- Working with cloud-based geospatial datasets.
- Integrating GIS boundaries with satellite imagery.

## Acknowledgement
Developed as an independent practical project inspired by the AI/ML for HydroInformatics online course offered by the Indian Institute of Remote Sensing (IIRS), ISRO.
