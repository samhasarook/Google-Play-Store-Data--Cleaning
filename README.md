# Google Play Store Dataset – Data Cleaning

## Project Overview
This project focuses on identifying and cleaning data quality issues in the Google Play Store dataset using Microsoft Excel.

## Dataset
- Source: Kaggle – Google Play Store Apps
- Original file: `googleplaystore.csv`
- Cleaned file: `googleplaystore_cleaned.csv`

## Cleaning Activities
- Checked missing values.
- Identified and removed duplicate records.
- Converted install counts into numeric values by removing commas and plus signs.
- Converted app sizes (MB and KB) into numeric MB values.
- Removed the dollar symbol from prices and converted prices into numeric values.
- Converted Last Updated values into Excel dates.
- Replaced missing text fields with `Not provided` where applicable.
- Left unavailable numeric values blank.
- Identified an invalid date (`1.0.19`) and an invalid install value (`FREE`), leaving their cleaned values blank.
- Kept `Varies with device` as a valid Size category.

## Tools Used
- Microsoft Excel

## Output
The cleaned dataset is available in the `Cleaned_Data` folder.

## Note
The original dataset was preserved separately. Cleaning was performed on a copy of the data.
