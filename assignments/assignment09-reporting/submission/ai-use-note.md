# AI Use Note

I used Claude for this assignment.

## Audit trail

```text
# AI prompt: keep only adults aged 20-80 in all cycles, and count how many people are missing BMI or income group
# Verified: a separate count() of missing IncomeGroup in the R console gave the same 5395 (and 51742 non-missing, 57137 total) as the text below

# AI prompt: summarize mean BMI by income group and cycle, then show the first and last cycle side by side with the change, ordered from low to high income
# Verified: the first and last cycle means (28.8 to 30.4, 29.0 to 30.3, 27.9 to 29.2) matched a separate calculation in Python from the same file, and the low income values match my Assignment 7 dashboard

# AI prompt: draw one line per income group across all cycles, with colors that are easy to tell apart and the legend below the chart
# Verified: the figure uses the same cycle_summary object as the table, and I checked in the rendered figure that the high income line is the lowest in every cycle
```

## What AI Helped With

Claude wrote the R code in `report.qmd` (the age filter, the missing value counts, the first and last cycle table, the line chart, and the inline R code for the numbers in the text) and the first version of the report text. It also suggested the CDC source for the BMI limitation. For `publishing-checklist.md`, I described each check I ran, and Claude organized it into checklist sentences. For `grounding-audit.md`, Claude organized the report's main claims and their evidence into a table, and I checked each row against the rendered report. Claude also helped word `m3-update-note.md`.

## What I Changed

- Claude suggested four tables, but I cut the report to one table and one figure so the main finding stays clear.
- I read the draft line by line against the table and figure and revised the wording so it reads naturally. For example, I changed "in every cycle" to "in most cycles", because the low and middle income groups were not close in 2001-2002. I also kept "unweighted" in the Methods, Limitations, and figure caption. Following the lecture, I checked that no sentence uses words with a technical statistical meaning, such as "significant", or claims that income causes changes in BMI.
- The table shows a slightly larger rise in the low income group (1.6 compared with 1.3), which readers could take as the main finding. Before writing that, I checked whether the order holds when 2001-2002 is used as the starting cycle. It did not, so I reported the three changes without ranking them.

## How I Verified the Result

- I ran a separate `count()` in the R console, and it gave the same missing value counts as the report (5395 of 57137 adults).
- The table values matched a separate calculation in Python from the same file, and the low income values (28.8 and 30.4) match my Assignment 7 dashboard.
- In the rendered report, I checked that the high income line is the lowest in every cycle, the table and figure references link correctly, both citations resolve, and the CDC document supports the BMI limitation.
- I searched the submission files for absolute paths and found none.