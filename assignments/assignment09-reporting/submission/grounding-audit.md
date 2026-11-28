# Grounding Audit

| Claim in report | Evidence type | Evidence location | Verified |
|---|---|---|---|
| From 1999-2000 to 2021-2023, mean BMI rose by 1.6 points in the low income group, 1.3 in the middle income group, and 1.3 in the high income group. | Code output | Table 1 (`tbl-bmi-change` chunk) and inline R code in the Results text | Yes. The means matched a separate calculation in Python from the same file, and the low income values (28.8 and 30.4) match my Assignment 7 dashboard. |
| In every cycle, the high income group had the lowest mean BMI. | Code output | Figure 1 (`fig-bmi-trend` chunk) | Yes. I checked the rendered figure, and the high income line is below the other two lines in all 11 cycles. |
| 5395 adults (9.4%) had no income group and were excluded. | Code output | Methods section (`missingness` chunk and inline R code) | Yes. A separate `count()` in the R console gave the same 5395 missing and 51742 non-missing (57137 total). |
| The high income group includes people with an income-to-poverty ratio of exactly 3.5. | Data inspection | Technical Appendix, checked against the classroom CSV | Yes. A separate check in Python showed that the lowest ratio in the high income group is 3.5. |
| BMI does not tell fat apart from muscle or bone. | Citation | Limitations section, [@cdc-bmi] | Yes. I checked the CDC document, which says BMI does not distinguish between excess fat, muscle, or bone mass. |
| The results do not show that income causes weight gain. | Limitation | Methods section and Limitations section | Yes. The report compares unweighted group averages, each cycle surveyed different people, and the groups may differ in other ways, such as age. |

## Notes

- I first wrote that the low and middle income groups were close "in every cycle". After checking the figure, I changed it to "in most cycles", because in 2001-2002 the middle income group (28.3) was closer to the high income group (28.1) than to the low income group (28.7).
- I did not describe the low income group as having the largest increase. The difference between the rounded change values is only 0.3 points, and a separate check in Python showed that the order changes when 2001-2002 is used as the starting cycle.
- I avoided the word "significant" because the report does not run a statistical test.