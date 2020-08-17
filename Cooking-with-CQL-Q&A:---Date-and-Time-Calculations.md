_Each Q&A has the Cooking with CQL session number and date. For the most current and accurate information, please check the CQL Qs&As for a more recent answer to your question._

<details>
  <summary><strong>authorDatetime</strong>: With regard to authorDatetime, if that’s the time it’s entered into the clinical software then what happens when someone goes back to edit it? Is it the last modified time or the original creation time and do we have a way of handling that? (Session 35 - 5/23/19)</summary>

* We’re not sure as that has not come up before. There’s an amended time, which would still be the recorded time, so it may depend on your use case. The relevantDatetime would still be the dispense time. QDM doesn’t say how to handle it, but we may want to specify if it was the original time or amended time – we’d likely have to define it.

</details>

<details>
  <summary><strong>Coalesce</strong>: In the Coalesce expression, if the patient record has an order performed date of 12/12 but the performed author DateTime is 12/07 what is the result? 

`Coalesce(start of ComfortMeasures.relevantPeriod, ComfortMeasures.authorDatetime)` 

(Session 31 - 1/31/2019)</summary>

* For Coalesce, each argument is considered in order, and the first one with a value is returned. The use of “first” in this description is referring to the list of arguments to the Coalesce function. So in the example of a performed date of 12/12 and an author date of 12/07, since the performed date (start of relevantPeriod) is first in the list of arguments and has a value, that will be returned as the result.

</details>


<details>
  <summary><strong>Cumulative Medication Duration</strong>: In the example of the QDM documentation illustrating the Cumulative Medication Duration calculation, if the second date is prior to the first date, does that always get to negative? Does this uncertainty play into that calculation? (Session 34 - 4/24/2019)</summary>

* Yes, if the second date is before the first date then you will get a negative number out of it. You will still get the same number, it would just be in the other direction.

</details>

<details>
  <summary><strong>Cumulative Medication Duration</strong>: In the example of the QDM documentation illustrating the Cumulative Medication Duration calculation, what if the first date is only at the day level but the second level precision is at the time level, do you still end up with an indecision? (Session 34 - 4/24/2019)</summary>

* The engines do all the calculations so the lowest value of the less precise to the highest possible value of the less precise and they do the duration calculation between those and that gives them the result as an interval. In the example below, it would calculate from the earliest possible time, midnight, and the latest possible time, 11:59 PM, on the first date, giving you the same result. In general, it is okay for the format to be different between the 2 days. The actual result will be an uncertainty.

</details>

<details>
  <summary><strong>Cumulative Medication Duration</strong>: For the interval function of the example of the QDM documentation illustrating the Cumulative Medication Duration calculation, is it required that the first parameter has to be less than or equal to the second parameter? (Session 34 - 4/24/2019)</summary>

* Yes, that is true of intervals. In the example below, that would be an error because it’s not a valid interval.
`Interval [@2018-02-01, @2018-01-01]`

</details>

<details>
  <summary><strong>Date vs DateTime</strong>: For the glucocorticoid dosage expression, is using Date appropriate in place of DateTime? (Session 31 - 1/31/2019)

```
define function "Glucocorticoids Dosage Per Day"(glucocorticoids List<Tuple {
  code Code,
  daysInPeriod List<DateTime>,
  dailyDosage Quantity
}>):

``` 
</summary>

* Yes, in version 1.3 of CQL, the Date type can be used for the daysInPeriod argument (i.e. List<Date> instead of List<DateTime>).

</details>


<details>
  <summary><strong>DifferenceInDays vs DurationInDays</strong>: Using the DifferenceInDays example below: is this the same as calendar days? Would the DurationInDays give you the uncertainty result or would it be different in this situation? 

`define DifferenceInDays: difference in days between @2017-01-01T22:00:00 and @2017-01-02T02:00:00 // 1`

`define DifferenceInDays: duration in days between @2017-01-01T22:00:00 and @2017-01-02T02:00:00 // 0`

(Session 34 - 4/24/2019)</summary>

* The distinction between Difference and Duration is that Difference is counting the boundaries. You can still get uncertainty in Difference calculations but note that Difference is counting the number of boundaries crossed. In this example, DifferenceInDays is 1 because midnight was crossed once but DurationInDays is 0 because 24 hours have not passed. Note that both Difference and Duration calculations can give you uncertainty but Difference is less sensitive to the time than Duration.

</details>

<details>
  <summary><strong>Estimated Due Date</strong>: Regarding estimated due date definition – how can we be sure it's the last physical exam we're interested in. Mothers can have multiple babies over a period of time so how do we know which baby it is associated with on the mother"s record? For example, if a mother has 3 pregnancies but we want to reference the 2nd pregnancy, how do we link this last due date in the second pregnancy to the mother's record? (Session 33 - 3/28/2019)</summary>

* This is a case of retrospective data. It might be possible to indicate a one-year time period prior to the delivery date of the referenced pregnancy. One might need to seek guidance from the American College of Obstetrics and Gynecology (ACOG) to get a definition of due date. Regardless, if the expectation is to perform a context-based query, the patient record and the related person might have to exist at the same time.

</details>

<details>
 <summary><strong>Interpreting time phrases</strong>: When interpreting time phrases in Clinical Quality Language (CQL), for example, an encounter started at midnight on 1/1/2020 and the diagnosis also started at midnight on 1/1/2020. In this case, did the diagnosis start during the encounter? (Session 46 - 07/30/2020)</summary>

* Using the example provided, this expression returns true because it defines during inclusively. The diagnosis is during that interval because during hits the boundaries of this expression. Whether the diagnosis started at midnight or 10:30 am, both of those would count if we are just looking at starts during because it is an inclusive comparison.

@2020-01-01T00:00:00.0 during Interval[@2020-01-01T00:00:00.0, @2020-01-01T10:30:00:00]

</details>

<details>
  <summary><strong>Leap Year</strong>: CQL logic calculates an interval using both days and months. The specific line of code in question refers to: FirstIndexAssessment.authorDatetime where we can use a combination of months and days. For this line of code, are leap years accounted for if you use 14 months? (Session 34 - 4/24/2019)</summary>

* No, because months are still by calendar year too. If you had gone through February in 2012, you would have gotten 29 days. In order to avoid the issue with leap years, you should not combine moths and days and only use days to avoid this variability.

</details>


<details>
  <summary><strong>Relevant Period</strong>: Referring to CMS52v7, does the laboratory test always have a relevant period? (Session 35 - 5/23/19)</summary>

* It does. It also has a resultDatetime, the time the result was actually reported. The authorDatetime is used to provide the negation time when representing a laboratory test not performed, but resultDatetime is used to indicate when it became available or posted and the relevantDatetime is used for the physiologic time, when it was drawn. There are some specimens that are obtained over a period of time. 

</details>

<details>
<summary><strong>Subtraction of one hour when there is a leap second</strong>: When interpreting time phrases in Clinical Quality Language (CQL), what is the subtraction of one hour when there is a leap second? (Session 46 - 7/30/20)</summary>

* The definition of a calendar hour is the same time in the next hour so that effectively allows you to treat hours like calendar durations in the same way that we do for leap days. We say that the month is the same date in the next month if that date exists, otherwise it is the previous day. Because leap seconds are so foreign to human experience and our goal is natural language expression for humans, we do not call out leap seconds specifically, but leap seconds are the reason that Unified Code for Units of Measure (UCUM) units and calendar durations units are only equal up to the second. A UCUM unit is not comparable to the calendar duration unit for anything above a second. 
</details>