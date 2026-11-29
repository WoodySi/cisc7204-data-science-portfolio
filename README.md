# CISC7204 Data Science Portfolio

Woody Si’s portfolio showcases Team 05’s completed project on tourism and hotel accommodation recovery in Macao.

- [Live portfolio website](https://woodysi.github.io/cisc7204-data-science-portfolio/)
- [Project notebook, analysis code, and figures](https://github.com/WoodySi/cisc7204-semester-project)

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
