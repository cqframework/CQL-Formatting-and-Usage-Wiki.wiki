## Functions in CQL

<details>
  <summary><strong>Hospital Arrival Time</strong>: How is hospital arrival time defined? (Session 32 - 2/28/19)</summary>

* The definition is included in the MAT Global Common Functions, it’s the start of the first location period for the locations in the encounter, or the immediately prior emergency department encounter if one exists.

</details>

<details>
  <summary><strong>Dosages and Number of Doses Per Day</strong>: There is significant logic involved with looking at dosages and number of doses per day. Is that part of the global library yet? (Session 32 - 2/28/19)</summary>

* Not yet. The global library is based on what measure developers identify as being used in enough measures to warrant including in the library.

</details>


* Functions in CQL Questions from Cooking with CQL Sessions

|Category|Question|Session # and Date|
|--------|--------|------------------|
| Functions in CQL | [Does Clinical Quality Language (CQL) support a mechanism for randomly picking an item from a list?](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/blob/master/Source/Cooking%20With%20CQL/Q%26A%20Summaries/Session%2037%202019-07-25%20Cooking%20with%20CQL%20Q%26A.pdf) | 37 - 7/25/19|
| Functions in CQL | [Encounters do not end in the Electronic Health Record (EHR) until closed. Completion of documentation could occur 3 days after the patient has left even though they were only there for 20 minutes. Most implementers figure out how to say the encounter has ended. They either say Departure Time and apply that to the ended encounter or they automatically end all encounters for the measure calculation at the end of the day. While Fast Healthcare Interoperability Resource (FHIR) or Quality Data Model (QDM) allows you say the end, that is not really where the EHR sees it as an end. The implementer has to figure that out and it can get a little complicated. Would it be reasonable to say the beginning of the encounter starts on that day, if you are talking ambulatory, because you’re looking for the number that started that day? Is that significantly different? I am asking that question to decrease implementer variability.](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/blob/master/Source/Cooking%20With%20CQL/Q%26A%20Summaries/Session%2043%202020-04-23%20Cooking%20with%20CQL%20Q%26A.pdf) | 43 - 4/23/20 |
| Functions in CQL | [How is hospital arrival time defined?](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/blob/master/Source/Cooking%20With%20CQL/Q%26A%20Summaries/Session%2032%202019-02-28%20Cooking%20with%20CQL%20Q%26A.pdf) | 32 - 2/28/19 |
| Functions in CQL | [There is significant logic involved with looking at dosages and number of doses per day. Is that part of the global library yet?](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/blob/master/Source/Cooking%20With%20CQL/Q%26A%20Summaries/Session%2032%202019-02-28%20Cooking%20with%20CQL%20Q%26A.pdf) | 32 - 2/28/19 |