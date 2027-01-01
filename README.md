# India Air Quality: Intervention Priorities (Case Study)

*Independent case study using public data. The client and scenario are hypothetical.*

## Summary






## Problem and stakeholder
- **Context:** According to a recent World Bank report, India suffers from rising air pollution, which may leads to severe health impacts and economic costs. The government wants to make policies to reduce adverse health effects of air pollution. To find areas that need to be prioritized, they have hired a data analyst.
- **Problem:** The state pollution control board has a limited budget and can focus on only a limited area at a time, so they need the analyst to determine which cities should be prioritized in which months. The analyst will need to coordinate with state boards to prioritize areas effectively.
- **Stakeholder:** State pollution control board advised by an environmental consultancy.


## Scope of Work
- **Deliverables**
    - KPIs
    - City risk tiers
    - Intervention window by months
    - Training for Dashboard
    - Data Dictionary
    - Recommendations

- **This project does not include**
    - Methods to tackle the issue of high AQI
    - Does not answer how to reduce health risks or how to intervene
    - Since there is no data for population the results are not based on population at all.

- **Milestones and Estimated date of Completion**
    - Cleaned the data (3Jan)
    - Exploration (5Jan)
    - Analysis (9Jan)
    - Dashboard (17Jan)
    - Recommendations (19Jan)
    - Final report (20Jan)

- **Estimated date for completion is 20-Jan 2027**


## Questions for stakeholders


## KPIs and Metrics 
- Monthly average AQI

## Approach
-After getting the data and making the structure for project folder I wrote what the problem is and who the stakeholder is after this I wrote the scope of work.

## Findings

## Recommendations



## Decision log
- **Removing rows with Missing AQI Data?:** Since AQI Levels and Bucket are necessary for creating Metric for deciding which city to priortize 
rows missing these data will be removed.Buth when i checked the number of valid datapoints the range is too wide (eg.-1618 for Hyderabad and simultaneously 119 for Gurugram), now i am thinking how can i use this data without creating bias or skewered results.

## Data Notes and Limitations
- **Missing AQI Data:** 
    - Significant percentage of rows are missing AQI data, Percentage is given below.
        - Missing percentage in city_day: 15.85%
        - Missing percentage in city_hour: 18.23%
        - Missing percentage in station_day: 19.45%
        - Missing percentage in station_hour: 22.02%
    - The missing data will create biased output since the number of datapoints for AQI vary a lot in all of the files. Number of datapoints for city_day are listed below the rest are in the audit_and_cleaning notebook. 
            - City        Datapoints
        - Hyderabad        1618
        - Delhi            1224
        - Visakhapatnam    1131
        - Amaravati         646
        - Amritsar          636
        - Kolkata           394
        - Chandigarh        277
        - Patna             191
        - Gurugram          119


## Training 


                    

## Repository guide and how to reproduce
Data source: [CPCB via Kaggle (Rohan Rao)](https://www.kaggle.com/datasets/rohanrao/air-quality-data-in-india).