# Analysis of Nobel Prizes (1901–2019)

An interactive Power BI report that explores Nobel Prize winners from 1901 to 2019 by prize category, gender, age, country of birth and university.

**[View the live report](https://app.powerbi.com/view?r=eyJrIjoiOWExMGExYWMtNDg1MS00YzJlLWJhYjctYmZiZjFhODhjMzE2IiwidCI6IjkxMWFiMzZiLWVjMGUtNGM5Ny04ZjJlLWVlNWY5NTQ3MzRmMiJ9)**

> [!TIP]
> **▶️ Play the video for a quick tour of the report**

https://github.com/user-attachments/assets/6ae0bae8-28c2-4565-b55b-d23ea827c30b

## Project overview
Since 1901, the Nobel Prize has recognised outstanding contributions in physics, chemistry, medicine, literature, peace and economics. This project analyses 923 Nobel Prize awards from 1901 to 2019 to understand who the winners are and where they come from. It answers questions such as:

- Which prize categories have the most winners?
- How does the number of female winners compare with male winners?
- At what age do people usually receive the prize?
- Which countries were the most winners born in?
- Which universities are the winners most often associated with?
- How has the number of prizes awarded each year changed over time?

## Key insights derived
- **Gender gap:** Only 54 of the 923 prizes (5.9%) went to women. Representation is improving, though: 24 of those 54 prizes were awarded since 2000.
- **Age:** The average winner is 59.8 years old when they receive the prize. Ages range from 17 to 97.
- **Categories:** Medicine (219) and physics (213) have the most winners, while economics has the fewest (84).
- **Birth countries:** The United States leads by a wide margin with 274 winners, more than twice the United Kingdom's 103, followed by Germany (82), France (56) and Sweden (29).
- **Universities:** The University of California (32), Harvard (27) and MIT (20) are linked to the most winners.

## Report pages
The report has two pages: a summary of the key insights and a detailed table of the Nobel Prize winners.

**Summary page**

![Summary page](Images/report_screenshot_nobel_prizes_summary.jpg)

**Details page**

![Details page](Images/report_screenshot_nobel_prizes_details.jpg)

## Dataset
Onyx Data – DataDNA Dataset Challenge (April 2022). 923 awards, 1901–2019, one flat CSV. A separate country code lookup (`Country_Code.xlsx`) was added to turn the two-letter country codes into full country names.

## Data model
The flat file was reshaped into a star schema. The fact table has one row per award.

- `fact_nobel_prizes`
- `dim_nobel_prize_recipients`
- `dim_category`
- `dim_university`
- `dim_country`

All relationships are one-to-many with single-direction filtering.

**Semantic model**

![Semantic model](Images/semantic_model_screenshot_nobel_prizes.jpg)

## DAX measures
**Number Of Nobel Prizes:** Counts the awards, based on the current filters. Each row is one award, so a person who won twice is counted twice.
```dax
Number Of Nobel Prizes =
COUNT ( fact_nobel_prizes[nobel_prize_key] )
```

**Distinct Countries:** Counts the distinct birth countries of the recipients, using `born_country_key` from the fact table, based on the current filters.
```dax
Distinct Countries =
DISTINCTCOUNT ( fact_nobel_prizes[born_country_key] )
```

**Avg Age Of Receiving Nobel Prize:** The average age of recipients at the time they received their prize, based on the current filters.
```dax
Avg Age Of Receiving Nobel Prize =
AVERAGE ( fact_nobel_prizes[age_when_receiving_nobel_prize] )
```

## Report features
**Summary page**
- KPIs: number of Nobel Prizes awarded, number of birth countries, average age of recipients at award
- Prizes by category, gender, year (with a zoom slider) and recipient age
- Top 5 birth countries and top 3 universities

**Details page**
- Table of details about the Nobel Prize winners such as name, country of birth, gender, age, prize category and university

**Both pages**
- Slicers for country of birth, gender and year, plus a reset button
- Drill through from the summary page to the details page, with a back button to return

## Tools
Power BI Desktop · Power Query · DAX · Power BI Service

---
Created by Rohan Arabatti
