# Index By Category
    
* [Date and Time Calculations](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Cooking-with-CQL-Q&A-Index--Date-and-Time-Calculations)

* [eCQM Specifications and CQL](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Cooking-with-CQL-Q&A-Index--eCQM-Specifications-and-CQL-Category)

* [Functions in CQL](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Cooking-with-CQL-Q&A-Index--Functions-in-CQL-Category)

* [General CQL](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Cooking-with-CQL-Q&A-Index--General-CQL-Category)

* [Getting Started](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Cooking-with-CQL-Q&A-Index--Getting-Started-Category)

* [Hospitalization](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Cooking-with-CQL-Q&A-Index-Hospitalization-Category)

* [Measure Logic in CQL](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Cooking-with-CQL-Q&A-Index-Measure-Logic-in-CQL-Category)

* [Measure Representation](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Cooking-with-CQL-Q&A-Index-Measure-Representation-Category)

* [Quality Data Model](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Cooking-with-CQL-Q&A-Index-Quality-Data-Model-Category)

* [Queries in CQL](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Cooking-with-CQL-Q&A-Index-Queries-in-CQL-Category)

* [Time Calculations](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Cooking-with-CQL-Q&A-Index-Time-Calculations-Category)

* [Tooling and Implementation](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Cooking-with-CQL-Q&A-Index-Tooling-and-Implementation-Category)

* [Using Fast Healthcare Interoperability Resources (FHIR)](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Cooking-with-CQL-Q&A-Index-Using-Fast-Healthcare-Interoperability-Resources-(FHIR)-Category)

* [Using Quality Data Model](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Cooking-with-CQL-Q&A-Index-Using-Quality-Data-Model-Category)

* [Value Sets and CQL](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Cooking-with-CQL-Q&A-Index-Value-Sets-and-CQL-Category)

|Category|Question|Session # and Date|
|--------|--------|------------------|
| Date and Time Calculation | CQL logic calculates an interval using both days and months. The specific line of code in question refers to: FirstIndexAssessment.authorDatetime where we can use a combination of months and days. For this line of code, are leap years accounted for if you use 14 months? | <a href="https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Cooking-with-CQL-Examples#cooking-with-cql---session-34---2019-04-25" target="_blank" rel="noopener noreferrer"> Session 34 </a>|
| Date and Time Calculation | In the example of the QDM documentation illustrating the Cumulative Medication Duration calculation, if the second date is prior to the first date, does that always get to negative? Does this uncertainty play into that calculation? | 34 - 4/25/19 |
| Date and Time Calculation | In the example of the QDM documentation illustrating the Cumulative Medication Duration calculation, what if the first date is only at the day level but the second level precision is at the time level, do you still end up with an indecision? | 34 - 4/25/19 |
| Date and Time Calculation | For the interval function of the example of the QDM documentation illustrating the Cumulative Medication Duration calculation, is it required that the first parameter has to be less than or equal to the second parameter? | 34 - 4/25/19 |
| Date and Time Calculation | Using the DifferenceInDays example below: is this the same as calendar days? Would the DurationInDays give you the uncertainty result or would it be different in this situation? | 34 - 4/25/19 |
| Date and Time Calculation | Regarding estimated due date definition – how can we be sure it"s the last physical exam we"re interested in. Mothers can have multiple babies over a period of time so how do we know which baby it is associated with on the mother"s record? For example, if a mother has 3 pregnancies but we want to reference the 2nd pregnancy, how do we link this last due date in the second pregnancy to the mother"s record? | 33 - 3/28/19|
| Date and Time Calculation | In the Coalesce expression, if the patient record has an order performed date of 12/12 but the performed author DateTime is 12/07 what is the result? | 31 - 1/31/19|
| Date and Time Calculation | For Coalesce, each argument is considered in order, and the first one with a value is returned. The use of "first" in this description is referring to the list of arguments to the Coalesce function. So in the example of a performed date of 12/12 and an author date of 12/07, since the performed date (start of relevantPeriod) is first in the list of arguments and has a value, that will be returned as the result. | 31 - 1/31/19|
| Date and Time Calculation | For the glucocorticoid dosage expression, is using Date appropriate in place of DateTime? | 31 - 1/31/19|
| eCQM Specifications and CQL | For the follow-up HIV visit logic, explain why the not equivalent comparison is not needed and when it could be needed. | 32 - 2/28/19|
| eCQM Specifications and CQL | Can the age-based risk factors example be plugged into the Measure Authoring Tool or tested with Bonnie? The way CQL is structured, the "defines" are listed programmatically. | 32 - 2/28/19|
| eCQM Specifications and CQL | Is flattening part of CQL? | 32 - 2/28/19 |
| Functions in CQL | Does Clinical Quality Language (CQL) support a mechanism for randomly picking an item from a list? | 37 - 7/25/19|
| Functions in CQL | Encounters do not end in the Electronic Health Record (EHR) until closed. Completion of documentation could occur 3 days after the patient has left even though they were only there for 20 minutes. Most implementers figure out how to say the encounter has ended. They either say Departure Time and apply that to the ended encounter or they automatically end all encounters for the measure calculation at the end of the day. While Fast Healthcare Interoperability Resource (FHIR) or Quality Data Model (QDM) allows you say the end, that is not really where the EHR sees it as an end. The implementer has to figure that out and it can get a little complicated. Would it be reasonable to say the beginning of the encounter starts on that day, if you are talking ambulatory, because you’re looking for the number that started that day? Is that significantly different? I am asking that question to decrease implementer variability. | 43 - 4/23/20 |
| Functions in CQL | How is hospital arrival time defined? | 32 - 2/28/19 |
| Functions in CQL | There is significant logic involved with looking at dosages and number of doses per day. Is that part of the global library yet? | 32 - 2/28/19 |
| General CQL | How do we actually use CQL against a database to generate results? Is this just another way to express measure functions, or does it run somewhere? | 25 - 5/31/18|
| General CQL | Is there any sample available for CQL to DRL (drools) conversion? | 20 - 11/30/17 |
| General CQL | Where is the encounter defined in the Hospitalization function?| 14 - 5/18/17|
| General CQL | For medication order, is authorDatetime a timestamp or is it a period?| 12 - 3/16/17|
| General CQL | To compare a timestamp and relevant Period, is the comparison based on the start or end of the period?| 12 - 3/16/17|
| General CQL | Will comments be included for reference when Bryn posts updated measure examples to the WIKI?| 9 - 11/17/16|
| General CQL | How does CQL simplify more than other traditional query languages?| 3 - 6/8/16|
| General CQL | How does CQL compare to DROOLS and is there any sample available for CQL to DRL (drools) conversion? | 3 - 6/8/16|
| General CQL | What is a library? Does it import something from another measure?| 3 - 6.8.16|
| General CQL | What is the driving benefit of CQL in eCQMs and does it justify extensive vendor resources to re-write parsing tools? | 3 - 6.8.16|
| General CQL | In the multi-source example shown below, what is the result type? The query in question is: define "Emergency Department Encounters": | 3 - 6.8.16|
| General CQL | What"s the purpose of the library here? Is this something you"re creating for reuse in other measures? | 3 - 6.8.16|
| General CQL | Where can I find more detailed description on the temporal operators used by CQL? | 3 - 6.8.16|
| General CQL | Is the CQL Author"s guide part of the HL7 documentation? Or where can this be accessed? | 3 - 6.8.16|
| General CQL | Was the goal of CQL to encourage modularity for re-usability? | 3 - 6.8.16|
| General CQL | Do you see CQL implementation impacting how vendors write their code to extract the data elements? | 3 - 6.8.16|
| Getting Started | Do you know of any CQL classes made available in person?| 20 - 11.30.17 |
| Getting Started | Will there be any CQL related activities at the HL7 work group meeting - the connectathon? | 20 - 11.30.17 |
| Getting Started | How can I learn about setting up the data access layer? | 7 - 9.15.16 |
| Getting Started | Are there any in-person CQL classes available? | 7 - 9.15.16 |
| Hospitalization | Where can I find the hospitalization library? | 31 - 1.31.19 |
| Measure Logic in CQL | In the example below, N (line 8) is the alias of Ambulatory Numerator. Does that definition return a list of the dates? | 43 - 4/22/20 |
| Measure Logic in CQL | When using the Quality Data Model (QDM) 5.5 as shown in the example, does this return a date? | 43 - 4/22/20 |
| Measure Logic in CQL | CMS826v0 - Hospital Harm - Pressure Injury – How would you express an encounter with a new harmful pressure injury? | 40 - 12.5.19|
| Measure Logic in CQL | For the measure CMS646, Bladder Cancer (https://oncprojectracking.healthit.gov/support/browse/CQLIT-206), how do you express specific references for bladder cancer and combine several definitions into one? | 40 - 12.5.19|
| Measure Logic in CQL | For measure CMS111, Median Admit Decision Time to ED Departure Time for Admitted Patients (https://oncprojectracking.healthit.gov/support/browse/CQLIT-207), we are having a measure observation calculation issue, where some duration calculation results are based on the ending interval (end time of encounter). If the emergency department (ED) encounter does not include the facility location, it should not calculate a "Visit" encounter for the measure observation time. If the ED facility location departure time is missing, a measure observation time should not be calculated, but in Bonnie this does occur. Is this due to the logic below? Should we add a null clause in the Initial Population to indicate if there is no ED facility location departure time the encounter will not be included? | 40 - 12.5.19|
| Measure Logic in CQL | What is the best way to specify in Clinical Quality Language (CQL) that a medication was present on admission for an inpatient encounter? There have been conversations recently about a "presentOnAdmissionIndicator" for diagnoses in Quality Data Model (QDM) 5.5, but not something equivalent for medications. | 37 - 7.25.19|
| Measure Logic in CQL | How do you represent Structured Query Language (SQL) joins in Clinical Quality Language (CQL)? | 37 - 7.25.19|
| Measure Logic in CQL | In discussing CLONE Hospital Harm – Pressure Injury Draft 0.00, the measure assesses the proportion of inpatient encounters for patients 18 years and older upon admission and the presence of stage 2, 3, or 4 deep tissue pressure injury or unstageable deep tissue pressure injury. This measure documents deep tissue pressure injury upon arrival or 24 hours after admission. (May be a need to create value sets for anatomical sites to support this measure.) | 36 - 6.27.19|
| Measure Logic in CQL | In the example measure on Pressure Injury, how would the code for diagnosis display the information if the diagnosis appears in both the Encounter diagnosis and in the Present on Admission indicator and a diagnosis record? It seems that you would say there is a diagnosis record and it has the same code as the diagnosis code in the encounter diagnosis. | 36 - 6.27.19|
| Measure Representation | If you have overlapping depression periods with no end-date in the measurement period, do you get a query with all the diagnoses? | 30 - 12.6.18 |
| Measure Representation | What value is returned in risk adjustment? Is it different between EP measures vs. EH measures? | 30 - 12.6.18 |
| Measure Representation | For the calculate age in years expression, do we have to add the date from patient birth time and the date from start of measurement period? | 29 - 10.5.18 |
| Measure Representation | Which is recommended; use patient directly or patient.birthdatetime? | 29 - 10.5.18 |
| Measure Representation | Is blood pressure identified as an observation or as a component of an observation? | 28 - 9.27.18 |
| Measure Representation | In calculating methods for determining doses per day using the QDM medication elements, can active medications be used instead of ordered, assuming the patient is taking the medication as directed? | 28 - 9.27.18 |
| Measure Representation | In the ED encounter observation expression, can the union be used with both option 1 (use of an Encounter code to model observation) and option 2 (use of an Encounter facility location to model observation)? | 27 - 7.26.18 |
| Measure Representation | Does the logic shown cover a scenario where the patient goes from outpatient status directly to inpatient? | 27 - 7.26.18 |
| Measure Representation | Can the "define function" pattern be used to customize measures where an outpatient visit is not to be considered as an episode of care? | 27 - 7.26.18 |
| Measure Representation | "Most or Moderately Effective Contraception Provided" Contraception<br><br>Return Contraception.code<br><br>This will return different types of contraceptives including counseling. Do they need to be listed independently or can a definition be used in the supplemental element? | 26 - 6.28.18 |
| Measure Representation | I see there is an attribute result. How does this differ from the attribute component? | 25 - 5.31.18 |
| Measure Representation | In the specifications, is it necessary to specify that the boundary is closed or open? | 24 - 4.26.18 |
| Measure Representation | When the "where" clause is used in the example; does it mean that the "let…" statement can only be assigned one line of code? | 24 - 4.26.18 |
| Measure Representation | Is the statement, "The denominator is always a subset of the initial population, so the criteria entered to define "Initial Population" does not have to be duplicated for define "Denominator"" only true for patient-based measures? | 24 - 4.26.18 |
| Measure Representation | Is the Hepatitis B immunizations procedure a value set or definition? | [Session 21](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/blob/master/Source/Cooking%20With%20CQL/Q%26A%20Summaries/Session%2021%202018-02-22%20Cooking%20with%20CQL%20Q%26A.pdf)|
| Measure Representation | Did you have to use Coalesce since you are using two different data types or are the attributes the same? | 23 - 2.22.18 |
| Measure Representation | Is there a preferred pattern to use if not using Coalesce? | 23 - 2.22.18 |
| Measure Representation | Are occurrences still a concept that will be used? | 20 - 11.30.17 |
| Measure Representation | When using within to make the range clearer, does that mean the 60 days can be either side? | 19 - 10.26.17 |
| Measure Representation | What is the difference between using definitions vs. parameters when expressing a measure? | 19 - 10.26.17 |
| Measure Representation | If the Enc1 is in June, the previous one is still in the measurement period. Could you move the age to separate statement instead of a where? | 19 - 10.26.17 |
| Measure Representation | In the Encounter Diagnoses example below, can "or" be changed to "and" and still provide the two diagnoses? | 18 - 9.21.17 |
| Measure Representation | What unit is returned in this example? Define function "Arrival and Departure Time" (Encounter "Encounter, Performed"): | 18 - 9.21.17 |
| Measure Representation | Referring to the example that uses the code of each component within a Diagnostic Study to identify different results, would this mean an additional setup/implementation will be required for healthcare systems to "map" to these additional codes around a newly created component1 or component 2? | 18 - 9.21.17 |
| Measure Representation | What is the recommendation for measure developers regarding the QDM length of stay attribute? Should they use the attribute or should they indicate length of stay using CQL expression without invoking the attribute? | 16 - 7.20.17 |
| Measure Representation | What does the hospitalization function mean? | 16 - 7.20.17 |
| Measure Representation | In the hospitalization function where it says, "if null," does it mean that if there is no ED encounter, it will start counting from the inpatient encounter? | 16 - 7.20.17 |
| Measure Representation | Why are we using diagnosis to represent allergy instead of allergy intolerance? | 16 - 7.20.17 |
| Measure Representation | You used the definition called "Inpatient Encounters" throughout the measure, but I thought it only had the length of stay and end string measurement period? | 15 -6.15.17 |
| Measure Representation | We tried to use "Inpatient Encounters" and intersect it with something else, but it would not work. Why is that? | 15 -6.15.17 |
| Measure Representation | What is the difference in the query order between: Define "Encounter With ED Visit Less Than Two Days" and ED Visit Less Than Two Days"? | 14 - 5.18.17 |
| Measure Representation | In the example below, does using exist have any impact when also using the union to define the numerator? "Encounter With Antithrombotic Therapy" | 14 - 5.18.17 |
| Measure Representation | Explain why, if the timing is less than 30 days, 29 days is used in the CQL expression? | 12 - 3.16.17 |
| Measure Representation | To estimate due date, do you take the return of a record, within physical exam performed estimated due date codes that would have access to all the actual fields and cast it to datetime? | 10 - 1.26.17 |
| Measure Representation | How are time durations calculated in CQL? | 10 - 1.26.17 |
| Measure Representation | When define "gestational age at birth": 280 – (days between "Estimated Due Date" and "Time of Delivery") div 7 is entered into the MAT, is it entered as a function or a definition? | 10 - 1.26.17 |
| Measure Representation | When using "with" in the "such that" expression, do you have to put it before all the such that"s or is there a significance to the order? | 10 - 1.26.17 |
| Measure Representation | Does union return a unique code for both diagnosis of asthma and other illness? | 9 - 11.17.16 |
| Measure Representation | Is measure 72, which defines exceptions for antithrombotic therapy, an example that could be simplified in logic to reference an episode of care? | 9 - 11.17.16 |
| Quality Data Model | In the Quality Data Model (QDM) 5.5, what does the expand operator do? Can it be used to make a list of each day in the measurement period? | 43 - 4/23/20|
| Quality Data Model | With the new changes to the QDM, is the attribute now "Diagnoses" instead of "Diagnosis"? | 17 - 8.17.17 |
| Quality Data Model | Which are the other uses for "id" in QDM v5.3? | 17 - 8.17.17 |
| Queries in CQL | When setting up relationships between multiple sources of data at the same time, what should you expect to see as the return with multi-source queries without specifying a return statement? For example, in CMS144v7: Consecutive Heart Rates less than 50 Inpatients, what would you expect to see as the return if not using a return statement? | 35 - 5.23.19 |
| Queries in CQL | In multi-source queries, if an attribute is not mentioned specifically in the query, like the "method" attribute, will it still be included in the return? | 35 - 5.23.19 |
| Queries in CQL | In multi-source queries, is it feasible to specify the type of attributes we want returned? | 35 - 5.23.19 |
| Queries in CQL | How should we express the criteria that a Substance Use Disorder (SUD) encounter in the "identification period" (6 months before through the first 6 months of the measurement period) is considered new if there are no other SUD encounters in the 60 days prior to the encounter, and that for each new SUD encounter, there is a baseline Quality of Life (QOL) assessment in the 14 days on or before the new SUD encounter, and a corresponding follow up QOL using the same assessment tool within 3 to 6 months of the new SUD encounter, and having a SUD encounter within 60 days of the follow up QOL assessment? | 34 - 4.25.19 |
| Queries in CQL | Looking at the solution for the connection of the mother and baby, is the capability for a cross-context query for a related person new to CQL? | 33 - 3.28.19 |
| Queries in CQL | Is the related person query included in the FHIR Quality Measure Implementation Guide? | 33 - 3.28.19 |
| Queries in CQL | Is "from" required when setting up a relationship between more than two sources and "with" when setting up a relationship with only two sources? | 32 - 2.28.19 |
| Queries in CQL | I am new to CQL, how do we run CQL queries - is it against C-CDA documents? | 31 - 1.31.19 |
| Time Calculations | Referring to CMS52v7, does the laboratory test always have a relevant period? | 35 - 5.23.19 |
| Time Calculations | With regard to authorDatetime, if that"s the time it"s entered into the clinical software then what happens when someone goes back to edit it? Is it the last modified time or the original creation time and do we have a way of handling that? | 35 - 5.23.19 |
| Tooling and Implementation | How is terminology maintained? For Example, List of Values (LOVs). | 20 - 11.30.17 |
| Tooling and Implementation | How do I indicate a change version of the LOVs? | 20 - 11.30.17 |
| Tooling and Implementation | Any source code implementing CQL? What programming language(s) are samples written in? | 20 - 11.30.17 |
| Tooling and Implementation | Is the hospitalization function posted on the Wiki? Is Hospitalization function in a library on MAT 5.3 staging? | 16 - 7.20.17 |
| Tooling and Implementation | Can the Length of Stay function be included in the MAT tool? | 16 - 7.20.17 |
| Tooling and Implementation | Can measures be shared to use as examples? | 12 - 3.16.17 |
| Using Fast Healthcare Interoperability Resources (FHIR) | When using Clinical Quality Language (CQL) with Fast Healthcare Interoperability Resource (FHIR), FHIR has some things called Extensions and Slices. What’s the difference between them? In which scenario should we use them? | 43 - 4/23/20 |
| Using Fast Healthcare Interoperability Resources (FHIR) | For the current Fast Healthcare Interoperability Resource (FHIR) resource version, implementers created an extension due to some missing information that was required for Quality Improvement Core (QI-Core). For the next FHIR version, will this extension be replaced by a formal element? | 43 - 4/23/20 |
| Using Fast Healthcare Interoperability Resources (FHIR) | Regarding Slices in Quality Improvement Core (QI-Core) version 4.0.0, how do you get the blood pressure profile in the example? Is it using the name or the code? Because it is not really defined with the condition we are going to follow. Right? | 43 - 4/23/20 |
| Using Fast Healthcare Interoperability Resources (FHIR) | Where can I find the using statement that references Quality Improvement Core (QI-Core) 4.0.0? | 43 - 4/23/20 |
| Using Fast Healthcare Interoperability Resources (FHIR) | Is the Quality Information and Clinical Knowledge (QUICK) data model Extensible Markup Language (XML) using Fast Healthcare Interoperability Resources (FHIR) Helpers? | 43 - 4/23/20 |
| Using Fast Healthcare Interoperability Resources (FHIR) | Does the Quality Improvement Core (QI-Core) model info 4.0.0 Extensible Markup Language (XML) use Fast Healthcare Interoperability Resources (FHIR) Helpers? | 43 - 4/23/20 |
| Using Fast Healthcare Interoperability Resources (FHIR) | Which model should measure developers use while coding within Fast Healthcare Interoperability Resources (FHIR)? | 43 - 4/23/20 |
| Using Fast Healthcare Interoperability Resources (FHIR) | Over the last year, there have been changes to CQL. Is the version of CQL that was used to build the Expression Logical Model (ELM) available? | 43 - 4/23/20 |
| Using Fast Healthcare Interoperability Resources (FHIR) | Once Quality Improvement Core (QI-Core) becomes stable, will HL7 publish an update to include the new model information and replace the Quality Information and Clinical Knowledge (QUICK) model tab? | 43 - 4/23/20 |
| Using Fast Healthcare Interoperability Resources (FHIR) | In regard to Slices in Quality Improvement Core (QI-Core), where do you find the naming to define a new QI-Core profile more directly? How do you define values that you need to put in? For example, how is the “observation-bp” defined and applied? | 43 - 4/23/20 |
| Using Fast Healthcare Interoperability Resources (FHIR) | Can you provide some resources for using Clinical Quality Language (CQL) in Fast Healthcare Interoperability Resources (FHIR)? | 42 - 2.27.20 |
| Using Fast Healthcare Interoperability Resources (FHIR) | In the example on AllergyIntolerance, why are some Quality Improvement (QI)-Core Patterns, such as "allergy-active" and "allergy-confirmed," represented in the Global Common Library? (the rest of the question is in the answer) | 42 - 2.27.20 |
| Using Fast Healthcare Interoperability Resources (FHIR) | Regarding the measure Device Indicating Frailty, when considering Fast Healthcare Interoperability Resources (FHIR)-based Clinical Quality Language (CQL) Quality Improvement (QI)-Core Patterns within the DeviceRequest.intent comparison, is there a way to ask whether the code is "like "%order"", similar to the what is supported by some database query languages? (the rest of the question is in the answer) | 42 - 2.27.20 |
| Using Fast Healthcare Interoperability Resources (FHIR) | Based on EXM130 – consider the Procedure.performed element - In the Fast Healthcare Interoperability Resources (FHIR) Standard for Trial Use (STU) 3, it is defined as a choice of dateTime|Period and in R4, it is defined as a choice of dateTime|Period|string|Age|Range where the Quality Improvement (QI) Core constrains out the "string" type. It"s a great idea to have a "Normalize Interval" function in the global library, but will you have one function, "Normalize Interval" function, that contains the flexible arguments in the parameter or will you have multiple ones depending on the FHIR resource? How many choice data type elements will the resource have? | 41 - 1.16.20 |
| Using Fast Healthcare Interoperability Resources (FHIR) | Based on the EXM130 expression below, can you explain the "Message" function and each component of it? | 41 - 1.16.20 |
| Using Fast Healthcare Interoperability Resources (FHIR) | Based on the EXM130 expression below, why does the message only happen to the timing, instance, and string? Does it not apply for all resources? | 41 - 1.16.20 |
| Using Fast Healthcare Interoperability Resources (FHIR) | In the EXM130 expression below, would it be better to move the FHIR.Timing and the FHIR.string to the bottom of the list if one were to prioritize the list? | 41 - 1.16.20 |
| Using Fast Healthcare Interoperability Resources (FHIR) | The measure EXM135 is an example of ConditionOnsetAbatementPrevalencePeriod where we determine the Onset/Abatement and Prevalence Period for a condition. This makes sense for Pregnancy, but could you also use the procedure "Delivery" to say that it ended? | 41 - 1.16.20 |
| Using Fast Healthcare Interoperability Resources (FHIR) | For the measure EXM135, is there a reason you exclude the timepoint of the abatement time by using parentheses ")" instead of brackets "]"? | 41 - 1.16.20 |
| Using Fast Healthcare Interoperability Resources (FHIR) | From a performance perspective of a Quality Data Model (QDM) approach vs. a Fast Healthcare Interoperability Resource (FHIR) approach, you might be able to have a pretty efficient database access with QDM. With the FHIR measure doing one patient at time, you"re going to be making a lot of FHIR application programming interface (API) calls. One option might be to use a FHIR bulk export, which would return a large Newline-Delimited JavaScript Object Notation (ND JSON) file (the file format used for bulk data transfer in FHIR), that might be a way to get a lot of information at one time. Is there some thought to using a bulk concept to frontload the data? | 39 - 10.24.19 |
| Using Fast Healthcare Interoperability Resources (FHIR) | Once the Quality Improvement (QI)-Core QUICK model is fully mature and supported, will that be the expected mechanism to write a Fast Healthcare Interoperability Resources (FHIR)-based measure? | 39 - 10.24.19 |
| Using Fast Healthcare Interoperability Resources (FHIR) | In the draft of the Exclusive Breast Milk Feeding Measure - PC-05 (snippet from EXM9\_FHIR4 version 8.1.000), there are some specific changes on how to represent some of the concepts used in this measure within Fast Healthcare Interoperability Resources (FHIR). Specifically, there are some changes around representation of total parenteral nutrition and nutrition intake resource that are planned for R5. When looking at a single newborn with no parenteral nutrition given, generally does status matter if it"s a negation? | 39 - 10.24.19 |
| Using Fast Healthcare Interoperability Resources (FHIR) | With the Exclusive Breast Milk Feeding Measure - PC-05 (snippet from EXM9\_FHIR4 version 8.1.001), currently Breast Milk is a value set with a substance code. In order to use the Procedure resource, can we create a new value set containing all the Procedure codes for Breast Milk? If we have that value set, can we just say procedure breast milk? | 39 - 10.24.19 |
| Using Fast Healthcare Interoperability Resources (FHIR) | How would some of the most commonly used datatypes in Quality Data Model (QDM) be expressed in a Fast Healthcare Interoperability Resource (FHIR)-based measure? | 37 - 7.25.19 |
| Using Quality Data Model (QDM) | In QDM 5.5, we have reduced ability to talk about entity types and these are attributes that are patients, persons, or practitioners. In the examples we"ve used to illustrate these is using the "is" operator in CQL by saying participant is an organization. However, there is an issue with Bonnie that it doesn"t support the "is" operator, but it does support the "as" operator. How do we work around this issue? | 40 - 12.5.19 |
| Using Quality Data Model (QDM) | QDMs are not really used for interoperability like FHIR is, it defines the type of metadata that we call attributes. Is it true that EHRs have been implemented to be able to export the full QDM set of attributes every time you ask for something? That"s the ideal. | 35 - 5.23.19 |
| Using Quality Data Model (QDM) | Does the new Related Person QDM datatype allow an eCQM specification to reference information about a related person that is already present in the patient"s record? As an example, instead of a direct context query, maternal information may be shared in a C-CDA and incorporated into an infant"s record. | 33 - 3.28.19 |
| Using Quality Data Model (QDM) | Is the type of coverage, e.g., commercial, Medicare, Medicaid considered in the QDM participation logic? | 32 - 2.28.19 |
| Using Quality Data Model (QDM) | Is it accurate that if the glucocorticoid dosage expression was used for dispensed to ordered, results would be different because all the attributes are not available? | 31 - 1.31.19 |
| Value Sets and CQL | What is the definition of "mother"? Is this a new value set to represent the mother relationship? I expect the new value set to represent the mother relationship | 33 - 3.28.19 |
