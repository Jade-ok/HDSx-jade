# Grounding Audit

| Claim in report | Evidence type | Evidence location | Verified |
|---|---|---|---|
| Mean BMI was 30.4 in the low income group, 30.3 in the middle income group, and 29.2 in the high income group. | Code output | Table 2 (`tbl-bmi-income` chunk) and Figure 1 | Yes. The numbers in the Results text come from inline R code and match Table 2 and the bar labels in Figure 1. |
| 792 adults (13.1%) had no income group and were excluded. | Code output | Table 1 (`tbl-missing` chunk) | Yes. A separate `count()` in the R console gave the same 792 missing and 5272 non-missing (6064 total). |
| Low and middle income stay close and high income stays lower when all 11 cycles are pooled. | Code output | Table 3 (`tbl-sensitivity` chunk) | Yes. Pooled means were 29.4, 29.3, and 28.6. |
| BMI does not tell fat apart from muscle or bone. | Citation | Limitations section, [@cdc-bmi] | Yes. I checked the CDC document, which says BMI does not distinguish between excess fat, muscle, or bone mass. |
| The results do not show that income causes a higher BMI. | Limitation | Methods section and Limitations section | Yes. The report only compares group averages in one unweighted cycle and states that the groups may differ in other ways, such as age. |

## Notes

- I wrote "about 1 point lower" instead of an exact difference. The rounded table values give 30.4 minus 29.2 = 1.2, but the unrounded means give 1.3, so an exact number could look inconsistent to readers.
- I changed the High Income description in the Data Source section to "3.5 or above" because Table 4 showed that the group includes people with a ratio of exactly 3.5, even though the label says ">3.5".
- I avoided the word "significant" because the report does not run a statistical test.