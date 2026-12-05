---
title: Woody Si | Data Science Portfolio
---

# Woody Si

I’m a CISC7204 student interested in using data to explain changes in tourism and hospitality. This portfolio showcases my semester project with Team 05.

## Technical skills

Python · Jupyter Notebook · Data sourcing and validation · Data visualization · Research communication

## Macao Tourism and Hotel Accommodation Recovery

**Status:** Completed · Team 05 semester project

### RQ1 · How far did tourism recover?

Macao recorded **40.07 million visitor trips in 2025**, up **1.68%** from 2019. Same-day trips increased by **2.75 million**, while overnight trips fell by **2.09 million**. Official annual hotel occupancy reached **89.4%**, 1.4 percentage points below 2019.

![Waterfall chart showing a gain of 2.75 million same-day trips and a loss of 2.09 million overnight trips.](visitor-composition.png)

### RQ2 · Did the seasonal pattern change?

August had the largest share of annual visitor trips in both periods. Its share was **1.64 percentage points higher** in 2023–2025 than in 2017–2019. Each monthly share is calculated within a year before averaging across years.

![Monthly share profiles comparing total arrivals, same-day trips, overnight trips, and hotel guest registrations before the pandemic and during recovery.](monthly-share-profiles.png)

### RQ3 · How closely did arrivals and hotel occupancy move together?

The monthly Pearson correlation rose from **0.71** before the pandemic to **0.91** during recovery. These correlations describe how the two measures moved together. Aggregate monthly data cannot establish whether visitor arrivals caused changes in hotel occupancy.

![Three scatterplots showing monthly visitor arrivals and hotel occupancy before the pandemic, during the disruption, and during recovery.](arrivals-and-occupancy.png)

*Source for all three charts: Macao Statistics and Census Service (DSEC), analyzed by CISC7204 Class D Team 05.*

### My contribution

I served as Team 05’s scribe and progress tracker. I documented meetings, recorded decisions and follow-up actions, and monitored progress against deadlines. I also supported the team’s data validation, notebook development, and dashboard testing.

- **Data validation.** I helped check the cleaned dataset against the original DSEC workbooks, including verifying that same-day and overnight visitor counts added up to the reported visitor totals.
- **Notebook and visualisations.** Some charts appeared in the saved notebook but disappeared when it was rerun. I helped adjust the workflow so that it both saved and displayed the figures on each run.
- **Interactive dashboard.** I helped develop the dashboard, tested its filters, and compared its outputs with the notebook results. Switching between the pre-pandemic and recovery periods made it easier to see how the relationship between visitor arrivals and hotel occupancy changed.

This project taught me to check the path from source data to published results and to make that path clear enough for someone else to follow.

[Explore the project repository](https://github.com/WoodySi/cisc7204-semester-project)
