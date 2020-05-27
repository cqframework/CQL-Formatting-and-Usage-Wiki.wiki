# Functions in CQL Q&A from Cooking with CQL Sessions

<details>
  <summary><strong>Random</strong>: Does Clinical Quality Language (CQL) support a mechanism for randomly picking an item from a list? (Session 37 - 7/25/19)</summary>

* The short answer is no. Clinical Quality Language (CQL) is purposely a deterministic language, so we don't have functions like Random(). This was a design decision in the very earliest phases of language development to ensure that systems could reliably cache intermediate results. Even functions like Today() and Now() are defined deterministically so that they return the same value within any given evaluation session. However, CQL 1.3 introduced the ability to define external libraries. From the perspective of the translator, external definitions are just function signatures; it's up to the engine to resolve external definitions and provide the run-time implementation for them. For engines, this would be fairly straightforward to support, but

* It would tie the CQL that uses the external definitions to engines that understood those externals (reducing portability)
* The Java-based open source engine does support external libraries, but it's not a feature that has been well-tested.

</details>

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
