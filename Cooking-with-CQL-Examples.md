This page provides an index to the examples developed as part of the Cooking with CQL Series of Webinars in reverse chronological order. Cooking with CQL examples are collected from various sources including participant submissions. Please feel free to submit examples to cql-esac@esacinc.com.

## Cooking with CQL - Session 44 - TBD

Tentative topics:

1. CQL Basics
2. Query Return Types
3. Using Collapse and Expand
4. Quality Reporting in FHIR w/ Measure and MeasureReport

* [Examples](http://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/blob/master/Source/Cooking%20With%20CQL/44)

## Cooking with CQL - Session 43 - 2020-04-23

In this session we reviewed:

1. EncountersPerDay - Returning a single encounter per day during a given time period
2. FHIR, CQL, and QICore

* [Examples](http://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/blob/master/Source/Cooking%20With%20CQL/43)
* [Cooking with CQL Q&A](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/raw/master/Source/Cooking%20With%20CQL/Q%26A%20Summaries/Session%2043%202020-04-23%20Cooking%20with%20CQL%20Q%26A.docx)
     * In the Quality Data Model (QDM) 5.5, what does the expand operator do? Can it be used to make a list of each day in the measurement period?
     * In the example on "Ambulatory Numerator Days", N (line 8) is the alias of Ambulatory Numerator. Does that definition return a list of the dates?
     * When using the Quality Data Model (QDM) 5.5 as shown in the example on Ambulatory Numerator, does this return a date?
     * Would it be reasonable to say the beginning of the encounter starts on that day, if you are talking ambulatory, because you’re looking for the number that started that day? Is that significantly different? I am asking that question to decrease implementer variability
     * When using Clinical Quality Language (CQL) with Fast Healthcare Interoperability Resource (FHIR), FHIR has some things called Extensions and Slices. What’s the difference between them? In which scenario should we use them?
     * For the current Fast Healthcare Interoperability Resource (FHIR) resource version, implementers created an extension due to some missing information that was required for Quality Improvement Core (QI-Core). For the next FHIR version, will this extension be replaced by a formal element?
     * Regarding Slices in Quality Improvement Core (QI-Core) version 4.0.0, how do you get the blood pressure profile in the example? Is it using the name or the code? Because it is not really defined with the condition we are going to follow. Right?
     * Where can I find the using statement that references Quality Improvement Core (QI-Core) 4.0.0?
     * Is the Quality Information and Clinical Knowledge (QUICK) data model Extensible Markup Language (XML) using Fast Healthcare Interoperability Resources (FHIR) Helpers?
     * Does the Quality Improvement Core (QI-Core) model info 4.0.0 Extensible Markup Language (XML) use Fast Healthcare Interoperability Resources (FHIR) Helpers?
     * Which model should measure developers use while coding within Fast Healthcare Interoperability Resources (FHIR)?
     * Over the last year, there have been changes to CQL. Is the version of CQL that was used to build the Expression Logical Model (ELM) available?
     * Once Quality Improvement Core (QI-Core) becomes stable, will HL7 publish an update to include the new model information and replace the Quality Information and Clinical Knowledge (QUICK) model tab?
     * In regard to Slices in Quality Improvement Core (QI-Core), where do you find the naming to define a new QI-Core profile more directly? How do you define values that you need to put in? For example, how is the “observation-bp” defined and applied?  

## Cooking with CQL - Session 42 - 2020-02-27

In this session we reviewed:

1. QI Core Usage Patterns

* [Examples](http://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/blob/master/Source/Cooking%20With%20CQL/42)
* [Cooking with CQL Q&A](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/raw/master/Source/Cooking%20With%20CQL/Q%26A%20Summaries/Session%2042%202020-02-27%20Cooking%20with%20CQL%20Q%26A.docx)
   * Resources for CQL in FHIR
   * Allergy Intolerance
   * Use of DeviceRequest
   * QI-Core Patterns

## Cooking with CQL - Session 41 - 2020-01-16

In this session we reviewed:

1. Before and after assessments
2. Continued discussion of EXM105
3. A pattern for Medications Not Documented in FHIR3/4
4. A pattern for Timing with Choice Elements (dateTime|Period)
5. Expanding the pattern for Observation timing (dateTime|Period|Timing|instant)
6. Expanding the pattern for Procedure performance timing (dateTime|Period|string|Age|Range)
7. A pattern for Condition onset/abatement/prevalence period
8. Blood pressure components

* [Examples](http://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/blob/master/Source/Cooking%20With%20CQL/41)
* [Cooking with CQL Q&A](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/raw/master/Source/Cooking%20With%20CQL/Q%26A%20Summaries/Session%2041%202020-01-16%20Cooking%20with%20CQL%20Q%26A.docx)
   * Normalize Interval function in EXM 130
   * Timing, instance, and string in EXM 130
   * Condition Onset Abatement Prevalence Period in EXM 135
 

## Cooking with CQL - Session 40 - 2019-12-06

In this session we covered:

1. CMS826 - Pressure Injury Redux
1. CQLIT-206 - Bladder Cancer Measure
1. CQLIT-207 - Measure Observation Calculation Issue
1. Is vs As for Entity Examples

* [Examples](http://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/blob/master/Source/Cooking%20With%20CQL/40)
* [Cooking with CQL Q&A](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/raw/master/Source/Cooking%20With%20CQL/Q%26A%20Summaries/Session%2040%202019-12-05%20Cooking%20with%20CQL%20Q%26A.docx)
   * CMS 826v0 Pressure Injury Redux
   * CQLIT-206 Bladder Cancer Measure (CMS646)
   * CQLIT-207 Measure Observation Calculation Issue - Median Admit Decision Time to ED Departure Time for Admitted Patients in CMS 111
   *  Is vs As for Entity Examples  

## Cooking with CQL - Session 39 - 2019-10-24

In this session we covered:

1. CMS130 - Colorectal Cancer Screening, QDM and FHIR Walkthrough
2. EXM9 - FHIR Draft of Exclusive Breast Milk Feeding

* [Examples](http://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/blob/master/Source/Cooking%20With%20CQL/39)
* [Cooking with CQL Q&A](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/raw/master/Source/Cooking%20With%20CQL/Q%26A%20Summaries/Session%2039%202019-10-24%20Cooking%20with%20CQL%20Q%26A.docx)
   * CMS 130 Measure walkthrough – QDM and FHIR 
   * EXM9 – Exclusive Breast Milk Feeding

## Cooking with CQL - Session 38 - 2019-09-26

In this session, we reviewed the use of FHIR to specify eCQMs.

## Cooking with CQL - Session 37 - 2019-07-25

In this session we reviewed:

1. Medications present on admission
2. Representing SQL joins in CQL
3. JIRA Issue Tracker Questions
4. QDM-to-FHIR Side-by-Side

* [Examples](http://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/blob/master/Source/Cooking%20With%20CQL/37)
* [Cooking with CQL Q&A](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/raw/master/Source/Cooking%20With%20CQL/Q%26A%20Summaries/Session%2037%202019-07-25%20Cooking%20with%20CQL%20Q%26A.docx)
   * Medications Present on Admission 
   * SQL Joins in CQL 
   * CQLIT-171 Randomly pick an element from a list 
   * QDM to FHIR side by side: 
      * Diagnosis in CMS72v8 
      * Encounter, Performed using the example from MATGlobalCommonFunctions 
      * Medication, Order using the example from VTE-1 
      * Procedure, Performed using the example from VTE-1

## Cooking with CQL - Session 36 - 2019-06-27

In this session we reviewed:

1. Criteria with nested definitions
2. Hospitalization with observation function
3. QDM versus CQL timing phrases and interpretation
4. Pressure Injury Measure

* [Examples](http://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/blob/master/Source/Cooking%20With%20CQL/36)
* [Cooking with CQL Q&A](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/raw/master/Source/Cooking%20With%20CQL/Q%26A%20Summaries/Session%2036%202019-06-27%20Cooking%20with%20CQL%20Q%26A.docx)
   * Pressure Injury Measure

## Cooking with CQL - Session 35 - 2019-05-23

In this session we reviewed:

1. Multi-source Query Examples
2. Timing Considerations given new QDM 5.5 timing attributes

* [Examples](http://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/blob/master/Source/Cooking%20With%20CQL/35)
* [Cooking with CQL Q&A](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/raw/master/Source/Cooking%20With%20CQL/Q%26A%20Summaries/Session%2035%202019-05-23%20Cooking%20with%20CQL%20Q%26A.docx)
   * Multi-source Query Examples 
   * Timing Examples – Considerations for the new QDM 5.5 timing options

## Cooking with CQL - Session 34 - 2019-04-25

In this session we reviewed examples from questions and issues that have been submitted through the CQL Issues tracker:

* [Examples](http://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/blob/master/Source/Cooking%20With%20CQL/34)
* [Cooking with CQL Q&A](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/raw/master/Source/Cooking%20With%20CQL/Q%26A%20Summaries/Session%2034%202019-04-25%20Cooking%20with%20CQL%20Q%26A.docx)
   * Multi-source Queries (CQLIT-158) 
   * Equal vs Equivalent (CQLIT-157) 
   * Duration in Days (CQM-3552) 
   * Duration with Partials (QDM-229) 
   * Multiple Encounters (CQLIT-165)

## Cooking with CQL - Session 33 - 2019-03-28

In this session we reviewed the following:

* QDM 5.5 Change Review
* CQL 1.4 Ballot Review
* Negation Rationale Examples
* Related Context Retrieves

* [Examples](http://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/blob/master/Source/Cooking%20With%20CQL/33)
* [Cooking with CQL Q&A](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/raw/master/Source/Cooking%20With%20CQL/Q%26A%20Summaries/Session%2033%202019-03-28%20Cooking%20with%20CQL%20Q%26A.docx)
   * Related Persons QDM datatype 
   * Mother-Baby related context queries 
   * Pregnancy due date definition

## Cooking with CQL - Session 32 - 2019-02-28

In this session we will review common patterns from across all the measures:

1. Age Calculation
2. Most Recent Lab Result
3. Comparing Pairs of Events
4. Sequential Events
5. Age Based Risk Factors
6. Followup Timeframe
7. Intermediate Results
8. Maximum Value
9. Determining Coverage

* [Examples](http://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/blob/master/Source/Cooking%20With%20CQL/32)
* [Cooking with CQL Q&A](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/raw/master/Source/Cooking%20With%20CQL/Q%26A%20Summaries/Session%2032%202019-02-28%20Cooking%20with%20CQL%20Q%26A.docx)
   * Multi-source Query vs Single-source Query – use of from vs with 
   * Hospital Arrival Time definition 
   * Dosages and number of dosages per day 
   * Use of not equivalent comparison 
   * Age Based Risk Factors 
   * Determining Coverage

## Cooking with CQL - Session 31 - 2019-01-31

In this session, we reviewed and discussed:

1. Singleton Results
2. Lowest Most Recent Blood Pressure
3. Same Or After Semantics
4. Default Temporal Precision
5. Blood Pressure Exam Without Inpatient Stay
6. Coalesce Semantics
7. Glucocorticoid Dosage

* [Examples](http://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/blob/master/Source/Cooking%20With%20CQL/31)
* [Cooking with CQL Q&A](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/raw/master/Source/Cooking%20With%20CQL/Q%26A%20Summaries/Session%2031%202019-01-31%20Cooking%20with%20CQL%20Q%26A.docx)
   * Coalesce Semantics 
   * Glucocorticoid Dosage – Date vs DateTime 
   * Using QDM - Dispensed to Ordered

## Cooking with CQL - Session 30 - 2018-12-06

In this session, we reviewed and discussed:

1. Characterization of Hypoglycemia Risk
2. Appropriate use of anti-MRSA Antibiotics
3. Positive Depression Screening
4. ACO38 - "Risk Standardized Readmission Rates" - Part I (Diagnosis Counts)
5. ACO38 - "Risk Standardized Readmission Rates" - Part II (Risk Adjustment Variables)

* [Examples](http://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/blob/master/Source/Cooking%20With%20CQL/30)
* [Cooking with CQL Q&A](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/raw/master/Source/Cooking%20With%20CQL/Q%26A%20Summaries/Session%2030%202018-12-06%20Cooking%20with%20CQL%20Q%26A.docx)
   * Positive Depression Screening 
   * "Risk Standardized Readmission Rates" - Part II (Risk Adjustment Variables)

## Cooking with CQL - Session 29 - 2018-10-25

In this session we reviewed:

1. Measure Terminology Usage and the Value Set Authority Center
2. Hospitalization Admission Source [CQLIT-136](https://oncprojectracking.healthit.gov/support/browse/CQLIT-136)
3. Calculate Age Discussion
4. Calendar Age for Immunization Question
5. Naming conventions for Boolean-valued expressions

* [Examples](http://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/blob/master/Source/Cooking%20With%20CQL/29)
* [Cooking with CQL Q&A](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/raw/master/Source/Cooking%20With%20CQL/Q%26A%20Summaries/Session%2029%202018-10-25%20Cooking%20with%20CQL%20Q%26A.docx)
   * Calculate Age Discussion 
   * MATGlobalCommunFunctions - patient.birthdatetime

## Cooking with CQL - Session 28 - 2018-09-27

In this session we reviewed:

1. A Continuous Variable Ratio Measure (Hypoglycemia)
2. First occurrence of a blood transfusion
3. Blood pressure readings as an average
4. Calculating conception date using gestational age assessments
5. Reviewed user-defined functions in CQL
6. Indicators of adverse events following a blood transfusion
7. Calculation methods for determining doses per day using QDM medication elements

* [Examples](http://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/blob/master/Source/Cooking%20With%20CQL/28)
* [Cooking with CQL Q&A](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/raw/master/Source/Cooking%20With%20CQL/Q%26A%20Summaries/Session%2028%202018-09-27%20Cooking%20with%20CQL%20Q%26A.docx)
   * Blood pressure readings as an average instead of most recent 
   * Calculation methods for determining doses per day using QDM medication elements

## Cooking with CQL - Session 27 - 2018-07-26

In this session we reviewed the concept of "Observation Status" and its impact on the definition of an Episode-of-Care. We then looked at how that would impact the existing `Hospitalization` functions and proposed new `Hospitalization with Observation` and `Hospitalization with Outpatient` functions to allow observation to be considered as part of an episode-of-care within a measure.

* [Examples](http://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/blob/master/Source/Cooking%20With%20CQL/27)
* [Cooking with CQL Q&A](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/raw/master/Source/Cooking%20With%20CQL/Q%26A%20Summaries/Session%2027%202018-07-26%20Cooking%20with%20CQL%20Q%26A.docx)
   * Impact of incorporating Observation status into the Hospitalization functions  
      * ED encounter observation expression 
      * outpatient to inpatient logic expression 
      * ‘define function’ pattern

## Cooking with CQL - Session 26 - 2018-06-28

In this session we reviewed:

* Stratification
* Supplemental Data
* Risk Adjustment Variables
* Common Error Messages

For Stratifiers, Supplemental Data Elements, and Risk Adjustment Variables, we used a draft contraceptive measure to illustrate building these components. The draft measure is included in the examples for this session [here](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/tree/master/Source/Cooking%20With%20CQL/26/ExampleContraceptiveMeasureW_v5_5_Artifacts).

For CQL Validation Messages, we've developed a new topic on the CQL Formatting and Usage wiki that provides CQL authors with an overview of how validation is performed on CQL, the kinds of messages that it will produce, and a catalog of validation messages that may be encountered when authoring CQL in tools like the Measure Authoring tool.

The new page is available in the [CQL Error Messages](CQL-Error-Messages) topic.

* [Examples](http://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/blob/master/Source/Cooking%20With%20CQL/26)
* [Cooking with CQL Q&A](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/raw/master/Source/Cooking%20With%20CQL/Q%26A%20Summaries/Session%2026%202018-06-28%20Cooking%20with%20CQL%20Q%26A.docx)
   * Contraceptive Measure - Stratifiers, Supplemental Data Elements, and Risk Adjustment Variables
## Cooking with CQL - Session 25 - 2018-05-31

In this session we reviewed the following:

1. Calculation Differences between QDM Logic and CQL
1. Negation Redux
1. QDM 5.4 Upcoming Changes Review

* [Examples](http://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/blob/master/Source/Cooking%20With%20CQL/25)
* [Cooking with CQL Q&A](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/raw/master/Source/Cooking%20With%20CQL/Q%26A%20Summaries/Session%2025%202018-05-31%20Cooking%20with%20CQL%20Q%26A.docx)
   * Using CQL against a database to generate results? 
   * Attribute result vs component (see session 18 for another example)

## Cooking with CQL - Session 24 - 2018-04-26

In this session we reviewed the following:

1. Detailed Review of the Overlaps operator
1. A Claim query in FHIR
1. Regional Anesthesia Measure Question
1. Review of Contraceptive Provision Measure
1. Radiology Report Measure Discussion

* [Examples](http://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/blob/master/Source/Cooking%20With%20CQL/24)
* [Cooking with CQL Q&A](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/raw/master/Source/Cooking%20With%20CQL/Q%26A%20Summaries/Session%2024%202018-04-26%20Cooking%20with%20CQL%20Q%26A.docx)
   * Boundary – open vs closed  
   * RegionalAnesthesia - “where” clause in let procedure statement 
   * Denominator statement clarification

## Cooking with CQL - Session 23 - 2018-03-29

In this session we reviewed the following:

1. Representation of QDM specific occurrences in CQL
1. Walkthrough of CQL representation of CMS 105

* [Examples](http://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/blob/master/Source/Cooking%20With%20CQL/23)
* [Cooking with CQL Q&A](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/raw/e02c483f0692d53c543e6326bbb88703b51dec19/Source/Cooking%20With%20CQL/Q%26A%20Summaries/Session%2023%202018-03-29%20Cooking%20with%20CQL%20Q%26A.docx)
   * Computation of measures 
   * Using specific codes from an existing value set 
   * Creating a new value set

## Cooking with CQL - Session 22 - 2018-02-22

In this session we reviewed the following:

1. Encounter diagnoses
1. ED Encounters
1. Consecutive Heart Rates
1. Allergy to Eggs
1. Smoking Cessation

* [Examples](http://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/blob/master/Source/Cooking%20With%20CQL/22)
* [Cooking with CQL Q&A](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/raw/e02c483f0692d53c543e6326bbb88703b51dec19/Source/Cooking%20With%20CQL/Q%26A%20Summaries/Session%2022%202018-02-22%20Cooking%20with%20CQL%20Q%26A.docx)
   * Hepatitis B immunizations procedure - value set or definition 
   * authorDatetime and relevantPeriod; 

## Cooking with CQL - Session 21 - 2018-01-18

In this session we reviewed the following:

1. 2nd Tylenol Administration During an Encounter
1. Vaccination Example from NCQA
1. Opioid Overuse Potential Quality Measure Utilizing Decision Support Logic for MME Calculation

* [Examples](http://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/blob/master/Source/Cooking%20With%20CQL/21)

## Cooking with CQL - Session 20 - 2017-11-30

In this session we provided an introduction to and overview of CQL using a measure tour of the Public Comment review draft version of CMS 117 - Infant Vaccination.

* [Examples](http://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/blob/master/Source/Cooking%20With%20CQL/20)

## Cooking with CQL - Session 19 - 2017-10-26

This session covered the following topics:

1. Hepatitis B Vaccination in an adolescent vaccine measure
1. Turning a specific age during the measurement period
1. Review of portions of CMS program measure drafts of 128, 159, 160, 161, and 169

* [Examples](http://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/blob/master/Source/Cooking%20With%20CQL/19)

## Cooking with CQL - Session 18 - 2017-09-21

This session covered the following topics:

1. Matching Multiple Encounter Diagnoses
1. Determining Arrival and Departure Time from Multiple Facility Locations
1. Addressing Multiple Components of a Diagnostic Study

* [Examples](http://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/blob/master/Source/Cooking%20With%20CQL/18)

## Cooking with CQL - Session 17 - 2017-08-17

This session covered the following topics:

1. Use of terminology operations and references in measures
1. Use of multi-source queries
1. QDM-CQL side-by-side review of CMS 68 and CMS 22
1. Review of the common library functions available in the MAT
1. Use of plural attributes in the upcoming QDM 5.3 release
1. Use of the relatedTo attribute to implement `fulfills` in the upcoming QDM 5.3 release
1. Preliminary review of calculations with quantities

* [Examples](http://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/blob/master/Source/Cooking%20With%20CQL/17)

## Cooking with CQL - Session 16 - 2017-07-20

This session covered the following topics:

1. Review of test measure 68: Medications documented
1. Using exists with a singleton
1. Using "choice" unions
1. Review of test measure 111: continuous variable measures
1. Combining "and" and "not"
1. QDM vs CQL timing calculations
1. Length Of Stay calculations

* [Examples](http://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/blob/master/Source/Cooking%20With%20CQL/16)

## Cooking with CQL - Session 15 - 2017-06-15

In this session we reviewed QDM 5.3, then discussed how result types are used and determined by expressions within CQL. We then reviewed issues with an expression of AMI8 and CMS31.

* [Examples](http://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/blob/master/Source/Cooking%20With%20CQL/15)

## Cooking with CQL - Session 14 - 2017-05-18

In this session we reviewed creation of libraries in the MAT, and then focused on the use of specific occurrences in a complex stroke measure, CMS72v5. We then used the Hospitalization function to demonstrate how to significantly simplify the logic of CMS72v5, avoiding the need to express the difference between inpatient encounters with and without prior emergency department visits in each criterion.

* [Examples](http://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/blob/master/Source/Cooking%20With%20CQL/14)

## Cooking with CQL - Session 13 - 2017-04-20

In this session, we focused on continuous variable measures, as well as demonstrated the use of common functions between measures that could potentially be added to a common library. Specifically, we worked CMS32, CMS55, and CMS111.

* [Examples](http://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/blob/master/Source/Cooking%20With%20CQL/13)

## Cooking with CQL - Session 12 - 2017-03-16

In this session, we expressed a complete measure (CMS146) in CQL and the MAT and produced the HQMF artifacts. The measure example was chosen for its use of specific occurrences. The "working" version of the example measure contains walkthrough text describing how the measure development proceeded. The final version of the example measure library is CMS146.cql.

* [Examples](http://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/blob/master/Source/Cooking%20With%20CQL/12)

## Cooking with CQL - Session 11 - 2017-02-16

In this session, we focused on valuesets expressed in measure CMS53. We also identified valuesets MultipleWithClauses. The "working" version of the example measure contains walkthrough text describing how the measure development proceeded.

* [Examples](http://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/blob/master/Source/Cooking%20With%20CQL/11)

## Cooking with CQL - Session 10 - 2017-01-26

In this session, we focused on valuesets expressed in measure CMS22. We also identified valuesets RelatedToGestationalAge. The "working" version of the example measure contains walkthrough text describing how the measure development proceeded.
* [Examples](http://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/blob/master/Source/Cooking%20With%20CQL/10)

## Cooking with CQL - Session 09 - 2016-11-17

In this session, we focused on valuesets expressed in the following measures:
* CMS129 - Variable definition with Most Recent and attributes;
* CMS104 -Denominator Exclusion with multiple discharge statuses;
* CMS154 - Denominator Exclusion with timing relative to a Diagnosis;
* CMS72 - Denominator Exception;
* CMS105 – Discharged on Statin medication.
The "working" version of the example measure contains walkthrough text describing how the measure development proceeded.

* [Examples](http://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/blob/master/Source/Cooking%20With%20CQL/09)

## Cooking with CQL - Session 08 - 2016-10-20

In this session, we discussed JIRA ticket CQM-1608 about VTE prophylaxis DuringObservation. We also focused on valuesets expressed 3 different measures – CMS117, CMS9, and CMS104. The "working" version of the example measure contains walkthrough text describing how the measure development proceeded.
* [Examples](http://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/blob/master/Source/Cooking%20With%20CQL/08)

## Cooking with CQL - Session 07 - 2016-09-15

In this session, we focused on valuesets expressed in 7 different measures – CMS143, CMS149, CMS165, CMS102, CMS 124, CMS65, and CMS 159. The "working" version of the example measure contains walkthrough text describing how the measure development proceeded.
* [Examples](http://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/blob/master/Source/Cooking%20With%20CQL/07)

## Cooking with CQL - Session 06 - 2016-08-18

In this session, we reviewed QDM version 4.3 and draft of QDM 5.0 for Clinical Quality Language Measure Developers. There are no examples associated with this session.
* This session covered changes to QDM 5.0, there are no examples associated

## Cooking with CQL - Session 05 - 2016-07-21

In this session, we focused on the use of CQL with FHIR and the differences between QDM version 4.2 and QDM version 5.0 for Negation Rationale and Timing Periods. We also discussed the definitions of Assessment Result Types, Care Goal, Transfer From, Transfer To, Cumulative Medication Duration, and Allergy and AdverseEvent.

* [Examples](http://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/blob/master/Source/Cooking%20With%20CQL/05)

## Cooking with CQL - Session 04 - 2016-06-30

In this session, we focused on the feedback received from Session 3. We looked at various criteria in the measure, CMS159, as presented in the clean version. The criteria discussed were Initial Population, $DepressionEncounter,  $DepressionEncounterBH, $DepressionF2Fnomed, and $DepressionIndex.  The "working" version of the example measure contains walkthrough text describing how the measure development proceeded.

The next part looked at a different measure, CMS9v5 (Exclusive Breastmilk Feeding), and described this episode-based measure in QDM and looked at how it is expressed in CQL.  We looked at Population Criteria, Data Criteria, Supplemental Data Elements, and Risk Adjustment Variables as presented in the clean version. The "working" version of the example measure contains walkthrough text describing how the measure development proceeded.

* [Examples](http://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/blob/master/Source/Cooking%20With%20CQL/04)

## Cooking with CQL - Session 03 - 2016-06-09

In this session, we shared a new resource that will help explain all things CQL and will host the examples presented in the Cooking with CQL sessions. The link to the resource is https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Cooking-with-CQL-Examples and is titled CQL Formatting and Usage Wiki. 

We also focused on describing initial populations as seen in the “Clean Version” using examples from the following measures:
Patient-based Proportion Measure
* CMS117 – Age and encounter;
* CMS125- Age, sex, and encounter;
* CMS129 – Diagnosis overlaps MP and sex;
* CMS138 – Count of encounters;
* CMS135 - Count of encounters with diagnosis;
* CMS136 – Cumulative medication;
* CMS140 – First occurrence;
* CMS154 – Satisfies any with satisfies all;
* CMS159 – Timing, diagnosis, satisfies;
Episode of Care Proportion Measure;
* CMS53 – Diagnosis overlaps encounter;
* CMS113 – Procedure during encounter;
Episode of Care Continuous Variable Measure;
* CMS55 – Encounter relative to another encounter;
* CMS111 – Encounter relative to another encounter
Procedure-based Proportion Measure;
* CMS133 – Procedure relative to MP end.

The "working" version of the example measure contains walkthrough text describing how the measure development proceeded.

* [Examples - Clean](http://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/blob/master/Source/Cooking%20With%20CQL/03/Examples_Clean.cql)
* [Examples - Working](http://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/blob/master/Source/Cooking%20With%20CQL/03/Examples_Working.cql)

## Cooking with CQL - Session 02 - 2016-05-19

The Cooking with CQL sessions provides guidance on how to use CQL to express measures. In this session, we focused on how to calculate age in CQL by describing various criteria using examples from the following measures:

* CMS132 – Initial Population;
* CMS104 - Initial Population, $EncounterInpatientNonElective;
* CMS122 - Initial Population;
* CMS113 - Initial Population, $EncounterInpatient;
* CMS2 - Initial Population;
* CMS124 - Initial Population;
* CMS153 - Initial Population, Stratification 1, Stratification 2;
* CMS82 - Initial Population, Numerator.

* [Examples](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/blob/master/Source/Cooking%20With%20CQL/02/Working.cql)

## Cooking With CQL - Session 01 - 2016-04-28

In this session, we demonstrated how to build an eCQM using CQL. The measure focused in this session is the PHQ-9 Scoring examples, as there are difficult criteria of this measure to express in CQL. Specifically, we focused on understanding “Measurement Period” using QDM version 4.2.  In example 1, we discussed the measure “utilization of the PHQ-9 to monitor Depression Symptoms for Adolescents and Adults,” we explored the Measurement Period as defined in “In Initial Population”, “Depression Encounter”, “Depression Diagnosis”, “Assessment Period 1”. “Assessment Period 2”, and “Assessment Period 3.” We also looked at different numerator and stratification examples. 

Example 2 looked at the measure “Depression Remission or Response for Adolescents and Adults” using the “Measurement Period” and evaluated “Initial Population”, Depression Followup, Depression Remission, Depression Response, Depression Encounter, and Depression Index. 

* [Example 01](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/blob/master/Source/Cooking%20With%20CQL/01/Example01.cql)
* [Example 02](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/blob/master/Source/Cooking%20With%20CQL/01/Example02.cql)