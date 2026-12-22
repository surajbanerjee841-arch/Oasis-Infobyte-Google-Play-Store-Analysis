# Google Play Store Data Analysis

## 1. Project Overview
This project focuses on analyzing Google Play Store applications to understand app ratings, reviews, installations, pricing, and category-wise performance.

## 2. Dataset Information
- Dataset: Google Play Store Apps
- Original Records: 10,841
- Original Columns: 13
- Dataset Format: CSV

## 3. Data Cleaning
The following operations were performed:
- Removed duplicate records.
- Removed rows with missing App names.
- Identified and removed invalid app ratings.
- Cleaned Reviews, Installs, and Price columns.
- Converted numerical columns into appropriate data types.
- Handled missing Rating values using the median.
- Handled missing version information using Unknown.
- Removed invalid App Type records.

## 4. Exploratory Data Analysis
The analysis covered:
- Average App Rating
- Top 10 App Categories
- Most Installed Apps
- Highest Rated Apps
- Free vs Paid Apps
- Category-wise Average Rating
- Category-wise Total Installs
- Most Reviewed Apps
- Average Paid App Price
- Content Rating Distribution

## 5. Data Visualization
The following visualizations were created:
- Top 10 App Categories
- App Rating Distribution
- Free vs Paid Apps
- Top 10 Categories by Installs
- Top 10 Most Installed Apps
- Content Rating Distribution
- Paid App Price Distribution

## 6. Tools and Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## 7. Conclusion
This project demonstrates how Google Play Store data can be analyzed to understand application performance, user ratings, installation patterns, and pricing trends.

The analysis can help developers and businesses understand app market trends and make data-driven decisions.

## 8. Output Files
- googleplay_cleaned.csv
- Google_Play_Store_EDA_Summary.csv
- Visualization charts
