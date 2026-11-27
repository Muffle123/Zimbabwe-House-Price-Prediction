Data Dictionary

Zimbabwe House Price Prediction Dataset

Variable	       Data Type	        Description
listing_id	       String	       Unique identifier assigned to each property listing
price	           Numeric	       Asking price of the property in USD
currency	       String	       Currency associated with the listed price
bedrooms	       Numeric	       Number of bedrooms in the property
suburb	           String	       Suburb where the property is located
city	           String	       City or area where the property is located
agency	           String	       Real-estate agency responsible for the listing
description	       Text	           Detailed textual description of the property
listing_url	       String	       URL to the original online listing
date_posted	       Date            Date when the property was listed
collection_date	   Date	           Date the listing was collected during scraping
image_count	       Numeric	       Number of images associated with the listing
property_type	   Categorical	   Residential property type (House, Townhouse, Apartment)
has_borehole	   Binary (0/1)	   Indicates whether the description mentions a borehole
has_pool	       Binary (0/1)	   Indicates whether the description mentions a swimming pool
has_solar	       Binary (0/1)	   Indicates whether the description mentions solar power
has_garage	    Binary (0/1) Indicates whether the description mentions a garage or carport
log_price Numeric Natural logarithm of property price using log(1 + price) transformation



Notes
Engineered Features
The following variables were derived from the property descriptions using keyword matching:

has_borehole
has_pool
has_solar
has_garage

Target Variable
The target variable used during modelling was:
log_price

This transformation was applied to reduce positive skewness in house prices and improve model stability.

Dataset Size
Final cleaned dataset size:
2,539 observations
18 variables