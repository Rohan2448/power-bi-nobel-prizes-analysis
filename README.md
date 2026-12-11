# Analysis of Nobel Prizes (1901–2019)

Interactive Power BI report on 119 years of Nobel Prizes: categories, gender, age, birth countries and universities.

**[View the live report](https://app.powerbi.com/view?r=eyJrIjoiNDg3NDNmYmMtYTdkNy00M2EyLThmMjctYWNjZmY5ZjU4OTQ1IiwidCI6IjkxMWFiMzZiLWVjMGUtNGM5Ny04ZjJlLWVlNWY5NTQ3MzRmMiJ9)**

![Report](images/Report_Screenshot_-_Nobel_prizes.png)

## Dataset
Onyx Data – DataDNA Dataset Challenge (April 2022). 923 awards, 1901–2019, one flat CSV.

## Data model
The flat file was reshaped into a star schema: one fact table (one row per award) and four dimensions (recipient, category, university, country).

- `fact_nobel_prizes`
- `dim_nobel_prize_recipients`
- `dim_category`
- `dim_university`
- `dim_country`

All relationships are one-to-many with single-direction filtering.

![Data model](images/Semantic_Model_Screenshot_-_Nobel_prizes.png)

## DAX measures
```dax
Number Of Nobel Prizes =
COUNT ( fact_nobel_prizes[nobel_prize_key] )

Distinct Countries =
DISTINCTCOUNT ( fact_nobel_prizes[born_country_key] )

Avg Age Of Receiving Nobel Prize =
AVERAGE ( fact_nobel_prizes[age_when_receiving_nobel_prize] )
```

## Report features
- KPIs: number of Nobel Prizes awarded, number of birth countries, average age of recipients at award
- Prizes by category, gender, year, age, university and birth country
- Slicers for year, gender and country, plus a reset button

## Tools
Power BI Desktop · Power Query · DAX · Power BI Service

---
Created by Rohan Arabatti
