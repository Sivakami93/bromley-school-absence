# Are fewer pupils missing half the school year in Bromley?

I live in Bromley, so I wanted to see how attendance in local secondary schools compares with London and England. I started with persistent absence. Then I checked whether the same pattern held for pupils missing at least half their sessions.

**The short answer is no.** Bromley recorded 496 enrolments missing at least half their sessions in 2022/23 and again in 2024/25. What surprised me was that the broader count of persistently absent enrolments fell by 646 over the same period. The data cannot tell us whether these were the same pupils.

[School leader brief](School-leader-brief.pdf) · [Excel workbook](Bromley-absence.xlsx) · [27 source rows](secondary.csv)

The Excel workbook has two sheets. **Counts** shows the source figures, formulas and checks. **Brief** compares the three areas using percentage point changes and small trend charts.

### State-funded secondary schools in Bromley

| Academic year | Enrolments | Missing at least 10% | Missing at least 50% |
|---|---:|---:|---:|
| 2022/23 | 19,581 | 4,461 (22.78%) | 496 (2.53%) |
| 2023/24 | 19,672 | 4,252 (21.61%) | 502 (2.55%) |
| 2024/25 | 19,439 | 3,815 (19.63%) | 496 (2.55%) |

The two groups overlap. A pupil missing half their sessions also meets the 10% threshold, so adding the columns would double count them.

### What the London comparison revealed

In 2024/25 Bromley's persistent absence rate was **1.17 percentage points below London** (19.63% versus 20.80%). For severe absence the comparison reversed: Bromley was **0.25 points above London** (2.55% versus 2.30%). Both Bromley rates were below England's (23.37% and 3.88%).

I'd keep both measures on a school attendance report and compare each term with the same term last year. One question I'd take to attendance leads is: *What helped pupils come back after a long absence, and where did they still struggle?* I would ask for anonymised examples, group the answers by theme and check whether the same barriers came up across schools. That's a proposed follow-up. This analysis uses public figures only.

### How to check the figures in Excel

1. Open the [DfE release for 2024/25](https://explore-education-statistics.service.gov.uk/find-statistics/pupil-absence-in-schools-in-england/2024-25). The source table is **Absence for persistent and severe absentees**, [API version 1.0 metadata](https://api.education.gov.uk/statistics/v1/data-sets/019d209c-08dc-74b6-9edb-52d521406fcf) · [full CSV download](https://api.education.gov.uk/statistics/v1/data-sets/019d209c-08dc-74b6-9edb-52d521406fcf/csv).
2. Filter `time_period` to 202223, 202324 and 202425, and `phase_type_grouping` to State-funded secondary. Keep Bromley at local authority level, London at regional level and England at national level. Filtering on London alone would also include its boroughs.
3. For each year and area, take the three `enrolment_count` values: Total pupils, Persistent absence and Severe absence. These form one row on **Counts**. The `z` in the total percentage field means not applicable.
4. Divide each absence count by total enrolments. For example, `3815 / 19439 = 19.63%`. Check against the published `enrolment_percent` before rounding. All 18 rates matched to the published precision.
5. On **Brief**, subtract the first year's rate from the last and multiply by 100 for the percentage point change. The written commentary refers to the original figures.

These are enrolments, so a pupil who changes school can appear more than once. Borough averages cannot show the performance of any particular academy or explain the reasons for absence.

Source: Department for Education, England. Contains public sector information licensed under the [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/).
