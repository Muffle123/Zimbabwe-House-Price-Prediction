Zimbabwe House Price Prediction

Research Question
Which features explain the asking prices of houses for sale in Zimbabwe, and how accurately can machine learning and deep learning models predict them?

Dataset
Source: https://www.property.co.zw/

Collection Date: November 2026

Number of Properties: 2,565 residential property listings

Property Types:

Houses
Townhouses
Apartments

Variables Collected:

listing_id
price
city
suburb
bedrooms
agency
description
property_type
image_count
listing_url


Data Cleaning
The following preprocessing steps were performed:

Duplicate listings removed
Missing values handled
Invalid bedroom counts removed
Feature engineering completed
Price transformed using log(price)


Engineered Features:

has_borehole
has_pool
has_solar
has_garage
log_price


Exploratory Data Analysis
Key analyses included:

House price distribution
Average price by city
Average price by bedrooms
Feature prevalence
Property type comparisons
Correlation analysis

Generated figures:

housing_market_dashboard.png
housing_analysis_dashboard.png
housing_pie_charts.png


Models
Linear Regression (Baseline)
Features:

bedrooms
city
property_type
image_count
has_borehole
has_pool
has_solar
has_garage


Results:

RMSE: 0.668
MAE: 0.449
R²: 0.520


Deep Learning Model
Architecture:

Structured Features + SentenceTransformer (all-MiniLM-L6-v2) + Fully Connected Neural Network

Results:

RMSE: 0.721
MAE: 0.556
R²: 0.394


Key Findings

Location strongly influences property value.
Bedroom count positively influences house prices.
Premium suburbs such as Borrowdale Brooke and Colne Valley command the highest asking prices.
Linear Regression outperformed the transformer-based neural network.
Most advertised properties are 3–4 bedroom homes.


Running the Project

Open house_price_scraper.ipynb
Run scraping and data collection cells
Open house_price_modelling.ipynb
Run data cleaning
Run EDA
Run Linear Regression
Run Deep Learning model


Files

house_price_scraper.ipynb
Data collection notebook
house_price_modelling.ipynb
Cleaning, EDA and modelling notebook
houses_final_2565.csv
Final dataset
housing_market_dashboard.png
EDA dashboard
housing_analysis_dashboard.png
EDA dashboard
housing_pie_charts.png
EDA dashboard


Dataset Size Note

The assignment specification requested approximately 6,000 properties. At the time of collection, Property.co.zw contained approximately:

2,632 house listings
309 townhouse listings
486 apartment listings
143 garden-flat listings
After removing duplicates and invalid records, the final dataset contained 2,565 unique residential properties.


Deep Learning Architecture

Input 1:
Structured property features
Input 2:
Property descriptions
Text Embeddings:
SentenceTransformer (all-MiniLM-L6-v2)
Prediction Network:
Fully Connected Neural Network
Target:
Log-transformed property price


Model Comparison
Model	                                                    RMSE	MAE  	R²
Linear Regression	                                        0.668	0.449	0.520
Deep Learning (SentenceTransformer + Structured Features)	0.721	0.556	0.394

Author

Name: MUFFLE NEMARERE

Student Number: R234731V

Course: HDSC405 Deep Learning

Institution: University of Zimbabwe

Academic Year: 2026