# Measure Logic in CQL Q&A from Cooking with CQL Sessions

<details>
  <summary><strong>Ambulatory Numerator</strong>: In the example below, N (line 8) is the alias of Ambulatory Numerator. Does that definition return a list of the dates? 
```
define "Ambulatory Numerator Days":

  "Ambulatory Numerator" N

    return date from start of N.relevantPeriod

define OneEncounterPerDay:


	  "Ambulatory Numerator Days" D

	    return Last(

	      "Ambulatory Numerator" N

	        where N.relevantPeriod starts same day as D

	        sort by end of relevantPeriod

	    )


```
(Session 43 - 4/23/20)</summary>

* Ambulatory Numerator is an alias in the CQL using list of elements, each described by a QDM “Encounter, Performed”. In the first line of the example, the Ambulatory Numerator Days definition is used to range over the days that had an encounter that ended. Since we are dealing with ambulatory, it’s unlikely that the encounter will be more than one day, but it is a possibility. 

</details>





|Category|Question|Session # and Date|
|--------|--------|------------------|
| Measure Logic in CQL | [In the example below, N (line 8) is the alias of Ambulatory Numerator. Does that definition return a list of the dates?](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/blob/master/Source/Cooking%20With%20CQL/Q%26A%20Summaries/Session%2043%202020-04-23%20Cooking%20with%20CQL%20Q%26A.pdf) | 43 - 4/23/20 |
| Measure Logic in CQL | [When using the Quality Data Model (QDM) 5.5 as shown in the example, does this return a date?](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/blob/master/Source/Cooking%20With%20CQL/Q%26A%20Summaries/Session%2043%202020-04-23%20Cooking%20with%20CQL%20Q%26A.pdf) | 43 - 4/23/20 |
| Measure Logic in CQL | [CMS826v0 - Hospital Harm - Pressure Injury – How would you express an encounter with a new harmful pressure injury?](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/blob/master/Source/Cooking%20With%20CQL/Q%26A%20Summaries/Session%2040%202019-12-05%20Cooking%20with%20CQL%20Q%26A.pdf) | 40 - 12/5/19|
| Measure Logic in CQL | [For the measure CMS646, Bladder Cancer (https://oncprojectracking.healthit.gov/support/browse/CQLIT-206), how do you express specific references for bladder cancer and combine several definitions into one?](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/blob/master/Source/Cooking%20With%20CQL/Q%26A%20Summaries/Session%2040%202019-12-05%20Cooking%20with%20CQL%20Q%26A.pdf) | 40 - 12/5/19|
| Measure Logic in CQL | [For measure CMS111, Median Admit Decision Time to ED Departure Time for Admitted Patients (https://oncprojectracking.healthit.gov/support/browse/CQLIT-207), we are having a measure observation calculation issue, where some duration calculation results are based on the ending interval (end time of encounter). If the emergency department (ED) encounter does not include the facility location, it should not calculate a "Visit" encounter for the measure observation time. If the ED facility location departure time is missing, a measure observation time should not be calculated, but in Bonnie this does occur. Is this due to the logic below? Should we add a null clause in the Initial Population to indicate if there is no ED facility location departure time the encounter will not be included?](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/blob/master/Source/Cooking%20With%20CQL/Q%26A%20Summaries/Session%2040%202019-12-05%20Cooking%20with%20CQL%20Q%26A.pdf) | 40 - 12/5/19|
| Measure Logic in CQL | [What is the best way to specify in Clinical Quality Language (CQL) that a medication was present on admission for an inpatient encounter? There have been conversations recently about a "presentOnAdmissionIndicator" for diagnoses in Quality Data Model (QDM) 5.5, but not something equivalent for medications.](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/blob/master/Source/Cooking%20With%20CQL/Q%26A%20Summaries/Session%2037%202019-07-25%20Cooking%20with%20CQL%20Q%26A.pdf) | 37 - 7/25/19|
| Measure Logic in CQL | [How do you represent Structured Query Language (SQL) joins in Clinical Quality Language (CQL)?](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/blob/master/Source/Cooking%20With%20CQL/Q%26A%20Summaries/Session%2037%202019-07-25%20Cooking%20with%20CQL%20Q%26A.pdf) | 37 - 7/25/19|
| Measure Logic in CQL | [In discussing CLONE Hospital Harm – Pressure Injury Draft 0.00, the measure assesses the proportion of inpatient encounters for patients 18 years and older upon admission and the presence of stage 2, 3, or 4 deep tissue pressure injury or unstageable deep tissue pressure injury. This measure documents deep tissue pressure injury upon arrival or 24 hours after admission. (May be a need to create value sets for anatomical sites to support this measure.)](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/blob/master/Source/Cooking%20With%20CQL/Q%26A%20Summaries/Session%2036%202019-06-27%20Cooking%20with%20CQL%20Q%26A.pdf) | 36 - 6/27/19|
| Measure Logic in CQL | [In the example measure on Pressure Injury, how would the code for diagnosis display the information if the diagnosis appears in both the Encounter diagnosis and in the Present on Admission indicator and a diagnosis record? It seems that you would say there is a diagnosis record and it has the same code as the diagnosis code in the encounter diagnosis.](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/blob/master/Source/Cooking%20With%20CQL/Q%26A%20Summaries/Session%2036%202019-06-27%20Cooking%20with%20CQL%20Q%26A.pdf) | 36 - 6/27/19|