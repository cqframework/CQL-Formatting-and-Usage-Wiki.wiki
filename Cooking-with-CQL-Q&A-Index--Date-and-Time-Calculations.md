# Date and Time Calculations Q&A from Cooking with CQL Sessions


<details>
  <summary>CQL logic calculates an interval using both days and months. The specific line of code in question refers to: FirstIndexAssessment.authorDatetime where we can use a combination of months and days. For this line of code, are leap years accounted for if you use 14 months? (Session 34 - 4/24/2019)</summary>

* No, because months are still by calendar year too. If you had gone through February in 2012, you would have gotten 29 days. In order to avoid the issue with leap years, you should not combine moths and days and only use days to avoid this variability.

</details>


<details>
  <summary>In the example of the QDM documentation illustrating the Cumulative Medication Duration calculation, if the second date is prior to the first date, does that always get to negative? Does this uncertainty play into that calculation? (Session 34 - 4/24/2019)</summary>

* Yes, if the second date is before the first date then you will get a negative number out of it. You will still get the same number, it would just be in the other direction.

</details>

<details>
  <summary>In the example of the QDM documentation illustrating the Cumulative Medication Duration calculation, what if the first date is only at the day level but the second level precision is at the time level, do you still end up with an indecision? (Session 34 - 4/24/2019)</summary>

* The engines do all the calculations so the lowest value of the less precise to the highest possible value of the less precise and they do the duration calculation between those and that gives them the result as an interval. In the example below, it would calculate from the earliest possible time, midnight, and the latest possible time, 11:59 PM, on the first date, giving you the same result. In general, it is okay for the format to be different between the 2 days. The actual result will be an uncertainty.

</details>


|Category|Question|Session # and Date|
|--------|--------|------------------|
| Date and Time Calculation | [CQL logic calculates an interval using both days and months. The specific line of code in question refers to: FirstIndexAssessment.authorDatetime where we can use a combination of months and days. For this line of code, are leap years accounted for if you use 14 months?](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/blob/master/Source/Cooking%20With%20CQL/Q%26A%20Summaries/Session%2034%202019-04-25%20Cooking%20with%20CQL%20Q%26A.pdf) | 34 - 4/25/19 |
| Date and Time Calculation | [In the example of the QDM documentation illustrating the Cumulative Medication Duration calculation, if the second date is prior to the first date, does that always get to negative? Does this uncertainty play into that calculation?](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/blob/master/Source/Cooking%20With%20CQL/Q%26A%20Summaries/Session%2034%202019-04-25%20Cooking%20with%20CQL%20Q%26A.pdf) | 34 - 4/25/19 |
| Date and Time Calculation | [In the example of the QDM documentation illustrating the Cumulative Medication Duration calculation, what if the first date is only at the day level but the second level precision is at the time level, do you still end up with an indecision?](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/blob/master/Source/Cooking%20With%20CQL/Q%26A%20Summaries/Session%2034%202019-04-25%20Cooking%20with%20CQL%20Q%26A.pdf)| 34 - 4/25/19 |
| Date and Time Calculation | [For the interval function of the example of the QDM documentation illustrating the Cumulative Medication Duration calculation, is it required that the first parameter has to be less than or equal to the second parameter?](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/blob/master/Source/Cooking%20With%20CQL/Q%26A%20Summaries/Session%2034%202019-04-25%20Cooking%20with%20CQL%20Q%26A.pdf)| 34 - 4/25/19 |
| Date and Time Calculation | [Using the DifferenceInDays example below: is this the same as calendar days? Would the DurationInDays give you the uncertainty result or would it be different in this situation?](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/blob/master/Source/Cooking%20With%20CQL/Q%26A%20Summaries/Session%2034%202019-04-25%20Cooking%20with%20CQL%20Q%26A.pdf)| 34 - 4/25/19 |
| Date and Time Calculation | [Regarding estimated due date definition – how can we be sure it"s the last physical exam we"re interested in. Mothers can have multiple babies over a period of time so how do we know which baby it is associated with on the mother"s record? For example, if a mother has 3 pregnancies but we want to reference the 2nd pregnancy, how do we link this last due date in the second pregnancy to the mother"s record?](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/blob/master/Source/Cooking%20With%20CQL/Q%26A%20Summaries/Session%2033%202019-03-28%20Cooking%20with%20CQL%20Q%26A.pdf) | 33 - 3/28/19|
| Date and Time Calculation | [In the Coalesce expression, if the patient record has an order performed date of 12/12 but the performed author DateTime is 12/07 what is the result?](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/blob/master/Source/Cooking%20With%20CQL/Q%26A%20Summaries/Session%2031%202019-01-31%20Cooking%20with%20CQL%20Q%26A.pdf) | 31 - 1/31/19|
| Date and Time Calculation | [For Coalesce, each argument is considered in order, and the first one with a value is returned. The use of "first" in this description is referring to the list of arguments to the Coalesce function. So in the example of a performed date of 12/12 and an author date of 12/07, since the performed date (start of relevantPeriod) is first in the list of arguments and has a value, that will be returned as the result.](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/blob/master/Source/Cooking%20With%20CQL/Q%26A%20Summaries/Session%2031%202019-01-31%20Cooking%20with%20CQL%20Q%26A.pdf) | 31 - 1/31/19|
| Date and Time Calculation | [For the glucocorticoid dosage expression, is using Date appropriate in place of DateTime?](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/blob/master/Source/Cooking%20With%20CQL/Q%26A%20Summaries/Session%2031%202019-01-31%20Cooking%20with%20CQL%20Q%26A.pdf) | 31 - 1/31/19|