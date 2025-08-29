# Cyclistic Bike-Share Case Study

## Overview
This project analyzes how casual riders and annual members use Cyclistic bikes differently, with the goal of converting casual riders into annual members.

## Tools Used 
- R (via Jupyter Notebook)
- ggplot2, dplyr, lubridate
- Jupyter Notebook 
- Data from Divvy (2019 Q1 & 2020 Q1)

## Folder Structure
- `data/`: Raw datasets
- `notebook/`: Main analysis notebook 
- `output/`: Cleaned data, visualizations, and summary files

## Step 1: Ask - Define the Business Task

### Business Objective 
Cyclistic, a bike share company in Chicago, aims to increase the number of annual memberships. The marketing team belives that converting casual riders into annual members is key to long-term growth.

As a data analyst, my task is to analyze historical trip data to answer the following opportunities.

> **How do annual members and casual riders use Cyclistic bikes differently?**

### Stakeholders
- Director of Marketing 
- Cyclistic Marketing Analytics Team 
- Cyclistic Executive Team 

### Guiding Questions 
- What are the behavioural differences between casual riders and annual members?
- When and how do each group use the bikes (duration, time of day, day of wekk)?
- What trends can be leveraged to influence casual riders to become members?

### Deliverable 
A clear statement of the business task and identification of key stakeholders, documented in the project notebook and used to guide all subsequent steps. 

## Step 2: Prepare - Understand and Organize the Data 

### Data Sources 
- Divvy 2019 Q1 Dataset 
- Divvy 2020 Q1 Dataset 

These datsets contain trip-level data including start and end times, station names, ride types, and user types. 

### Data Considerations 
- **Credibility**: Data is publicly available and provided by Motivate International Inc. 
- **Privacy**: No personallly identifiable information is included. 
- **Bias**: Data may not represent all user behaviors equally (e.g., seasonal effects, location-based usage).
- **Integrity**: Verified by chcking for missing values, consistent foemats, and logical timestamps.

### Tasks Completed 
- Downloaded and stored datasets in the `data/` folder. 
- Inspected structure and column consistency.
- Prepared for cleaning and transformation in R. 

### Deliverable 
A documented understanding of the data sources and their relevance to the business question.

## Step 3: Process - Clean and Prepare the Data

### Data Cleaning Tasks
- Converted date columns (`start_time`, `end_time`) to datetime format. 
- Created new columns:
    - `ride_length`: Duration of each ride in minutes.
    - `day_of_week`: Day of the week the ride started. 
- Removed rows with missing or invalid data (e.g., negative ride lengths). 
- Ensured consistent column names and formats across datasets. 

### Tools Used
- R (via Jupyter Notebook)
- Libraries: `dplyr`, `lubridate`, `tidyverse`

### Deliverable
A cleaned and merged dataset exported as `exported_data.csv` for use in Tableau.

## Step 4: Analyze - Explore and Summarize the Data 

### Analysis Objectives 
- Calculate descriptive statistics (mean and max ride length). 
- Compare ride counts between casual riders and annual members. 
- Analyze average ride length by user type. 
- Examine ride counts by day of the week and user type. 

### Key Insights to Extract 
- Which user type has longer average ride durations?
- What days are most popular for each user type?
- Are there seasonal or behavioral pattern?

### Deliverable
A summary of key trends and relationships that will inform the marketing strategy.

## STep 5: Share - Communicate your Findings

### Objective 
Presenting the results of the analysis in a clear, compelling, and accessible way using Tableau to help stakeholders understand how casual riders and annual members use Cyclistic bikes differently.

### Visualizations created 
- Average ride length by user type. 
- Ride counts by day of week and user type 
- Distribution of ride lengths
- Seasonal trends.

### Deliverable 
A polished Tableau dashboard and visual assets that clearly communicate the key findings. 

## Step 6: Act - Making Recommendations 

### Final Insights
Based on the analysis, we identifed key behavioral differences between casual riders and annual members. These insights can guide targeted marketing strategies. 

### Recommendations
1. **Promote weekend membership benefits**: Casual riders are more active on weekends-highlight perks for leisure riders. 
2. **Offer trial memberships**: Encourage casual riders to try annual plans with limited-time discounts or free trials. 
3. **Use targeted digital campaigns**: Focus on social media and email campaigns tailored to casual riders usage patterns.

