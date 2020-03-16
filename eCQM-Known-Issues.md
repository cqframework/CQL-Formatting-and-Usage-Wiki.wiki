# eCQM Known Issues

This document provides a listing of known issues relative to CQL-Based eCQM
support.
* [Measure Authoring Issues](#measure-authoring-issues)
  - [Terminology Versioning](#terminology-versioning)
  - [Composite Measures](#composite-measures)
  - [All or Nothing Scoring](#all-or-nothing-scoring)
  - [Opportunity Scoring](#opportunity-scoring)
  - [Patient-Level Linear Combination Scoring](#patient-level-linear-combination-scoring)
  - [Additional Composite Measure Support](#additional-composite-measure-support)
  - [Risk Adjustment Models](#risk-adjustment-models)
* [Tooling Issues](#tooling-issues)
  - [UCUM Validation](#ucum-validation)
  - [Tooling Improvements and Optimizations](#tooling-improvements-and-optimizations)
* [Standards Issues](#standards-issues)
  - [CQL Clarifications and Enhancements](#cql-clarifications-and-enhancements)
* [QDM Known Issues](#QDM-known-issues)
  - [QDM Immunization, Administered timing attribute advisory (QDM 5.4)](#qdm-immunization-administered-timing-attribute-advisory-(QDM-5.4))
  - [QDM Procedure, Performed completion time](#qdm-procedure-performed-completion-time)
  - [Differentiating Elective Vs Emergent or Urgent Encounters or Procedures](#differentiating-elective-vs-emergent-or-urgent-encounters-or-procedures)
  - [QDM Negation Rationale Timing](#Negation-Rationale-Timing)
  - [QDM Encounter, Performed diagnosis attribute timing](#QDM-Encounter-performed-diagnosis-attribute-timing)
  - [QDM Assessment, Performed Timing QDM 5.3 and 5.4](#qdm-assessment-performed-timing-qdm-53-and-54)
  - [QDM QDM Medication Active Timing QDM 5.4 and 5.5](#qdm-medication-active-timing-qdm-54-and-55)
  - [QDM Laboratory Test Performed Timing QDM 5.4 and 5.5](#qdm-laboratory-test-performed-timing-qdm-54-and-55)
## Measure Authoring Issues

### Terminology Versioning

As part of the transition to support CQL, measures can now bind to
terminology versions more flexibly than in the past. In particular,
measures can specify the desired version of each code system to use in the
expansion of a value set, or they can specify only a value set identifier,
leaving version information to be determined in another way.

The ideal future state is to allow measures to be written without reference
to a specific version of a value set, and allow the versioning information
to be determined by program policy as a post-authoring step. However, there
are more factors at play in enabling that functionality than just the
specifications and authoring of the measures. As such, terminology version
binding for measures authored in 2019 should be done using the same
mechanisms used now for the QDM-Based measures.

### Composite Measures

The STU3 release of the CQL-Based HQMF IG supports the definition of _individual-based_ composite measures. These composite measures are supported by referencing the libraries of each component measure, and then provided population criteria that reference the component measures to create a combined population criteria. The implementation guide provides example formulas that illustrate how each of "All-or-nothing", "Opportunity", and "Patient-level Linear" scoring works. However, the formulas as published in STU3 do not account for denominator exception criteria of component measures correctly. These sections provide the corrected formulas.

#### All-or-nothing Scoring

The implementation guide describes All-or-nothing scoring as "includes an individual in the numerator of the composite measure if they are in the numerators of all of the component measures in which they are in the denominator." However, because the formulas provided are expressed only in terms of the individual population criteria for each component, they do not take into account the last part of that description (namely, _in which they are in the denominator_). To correct this, the formulas need to take denominator exclusions and denominator exceptions into account in the expression of the denominator. The following snippet provides an updated Numerator formula that addresses the issue:

````
define "ComponentMeasure1 Numerator Membership":
  ComponentMeasure1."Initial Population"
    and ComponentMeasure1."Denominator"
    and not ComponentMeasure1."Denominator Exclusion"
    and ComponentMeasure1."Numerator"

...

define "Numerator":
  "ComponentMeasure1 Numerator Membership"
    and "ComponentMeasure2 Numerator Membership"
    and "ComponentMeasure3 Numerator Membership"
````

#### Opportunity Scoring
For opportunity scoring, although the formulas are correct, they incorrectly use a reserved word in their description, `case`. To correct this issue, measure developers should choose an identifier that is not a reserved word, such as `service`. For example:

````
define "Initial Population":
("Patient Record" P
    where ComponentMeasure1."Initial Population"
        return { service: 'Service 1' }
)
    union ("Patient Record" P
        where ComponentMeasure2."Initial Population"
            return { service: 'Service 2' }
    )
    union ("Patient Record" P
        where ComponentMeasure3."Initial Population"
            return { service: 'Service 3' }
````

#### Patient-level Linear Combination Scoring

Patient-level Linear Combination Scoring is modeled as a continuous variable measure that gives numerator credit for the proportion of patients in the numerators of composite measures. The formulas given in the currently published implementation guide follow the established pattern for proportion measures, but do not correctly account for denominator exceptions. The corrected formula for component denominator and numerator membership is:

````
define "Is In Component 1 Denominator":
  ComponentMeasure1."Initial Population"
    and ComponentMeasure1."Denominator"
    and not ComponentMeasure1."Denominator Exclusion"
    and not (ComponentMeasure1."Denominator Exception" and not ComponentMeasure1."Numerator")

define "Is In Component 1 Numerator":
  ComponentMeasure1."Initial Population"
    and ComponentMeasure1."Denominator"
    and not ComponentMeasure1."Denominator Exclusion"
    and ComponentMeasure1."Numerator"
    and not ComponentMeasure1."Numerator Exclusion"
````

#### Additional Composite Measure Support

Additional composite measure features, such as support for tooling creation of the composite measure logic, and supporting component-level composite measures will be addressed in support of additional composite measures following the 2019 AU cycle.

### Risk Adjustment Models

The base specifications provide support for identifying risk adjustment
variables within measure specifications. However, no support is provided
for communicating how those risk adjustment variables impact measure
scoring (i.e. the risk adjustment model). More work is needed to identify
requirements for risk adjustment models and to define a specification to
support description and distribution of those models either as part of or
in addition to measure definitions.

## Tooling Issues

### UCUM Validation

Measure authors expressed a need for validation of UCUM units used within
measures. UCUM Validation has been incorporated into the CQL-to-ELM translator as of the CQL 1.3 release. However, the validation allows any unit that is a valid UCUM unit, which includes any annotations (such as `{drinks}/day`). The MAT environment supports configuring units that can be entered via selection, but users may still manually enter any valid UCUM unit and these annotated units are not allowed by the translator. Support for defining a list of allowed UCUM annotations is slated to be added to the CQL-to-ELM translator as part of a post-production release.

### `ConvertsTo()` Operators

The 1.3.10 release of the CQL-to-ELM translator has an issue that results in incorrect translation errors when attempting to use any of the `ConvertsTo()` operators. Since the issue is minor, does not impact any of the annual update measures, and was identified late in the UAT cycle, there was not time to incorporate a release with this fix into the production tool chain. The issue will be addressed in a followup release of the CQL-to-ELM translator, but has not yet been scheduled for inclusion in the production tool chain.

### Tooling Improvements and Optimizations

Many tooling issues identified during the 2018 AU cycle were addressed (including all critical issues), but there are still some non-critical issues outstanding. These items continue to be logged as issues in the CQL tooling repository and they are being addressed as part of the tooling maintenance process.

## Standards Issues

### CQL Clarifications and Enhancements

All critical items found during the 2018 AU cycle, as well as other comments that were submitted as part of the CQL STU were incorporated in an updated CQL specification that was balloted in May 2018. This ballot resulted in an updated CQL specification, version 1.3 (Release 1 STU 3) that is now published. Additional comments will be logged as STU comments during the STU period, which is currently through August 2019. These items will be discussed and resolved as part of the normal process of comment resolution for an HL7 standard within the stewarding work group (Clinical Decision Support). The current plan is to incorporate these changes into another STU ballot of CQL in May of 2019, with a Normative ballot the following year.

## QDM Known Issues
 - [QDM Immunization, Administered timing attribute advisory](#qdm-immunization-administered-timing-attribute-advisory)
  - [QDM Procedure, Performed completion time](#qdm-procedure-performed-completion-time)
  - [Differentiating Elective Vs Emergent or Urgent Encounters or Procedures](#differentiating-elective-vs-emergent-or-urgent-encounters-or-procedures)
  - [QDM Negation Rationale Timing](#Negation-Rationale-Timing)
  - [QDM Encounter, Performed diagnosis attribute timing](#QDM-Encounter-performed-diagnosis-attribute-timing)
  - [QDM Assessment, Performed Timing QDM 5.3 and 5.4](#qdm-assessment-performed-timing-qdm-53-and-54)
  - [QDM QDM Medication Active Timing QDM 5.4 and 5.5](#qdm-medication-active-timing-qdm-54-and-55)
  - [QDM Laboratory Test Performed Timing QDM 5.4 and 5.5](#qdm-laboratory-test-performed-timing-qdm-54-and-55)

### QDM Immunization, Administered timing attribute advisory (QDM 5.4)
Reference: QDM Issue Tracker [QDM-211](https://oncprojectracking.healthit.gov/support/browse/QDM-211)

eCQM implementers should interpret the author dateTime for Immunization, Administered as administered dateTime. The meaning of author dateTime for all other QDM datatypes remains unchanged. The next version of QDM will include this change (anticipated May or June 2019).

Description of the Issue:
Quality measure developers use the Quality Data Model (QDM) Immunization, Administered datatype to request retrieval of a vaccine indicated by the corresponding value set or direct reference code was administered to the patient. As determined by the QDM User Group, the QDM datatype Immunization, Administered is supported by the following attributes. The general description of each is included below as defined in the QDM 5.4 document:
* Dosage:
Details of how medication is taken or is to be taken, i.e., the quantity (mg, cc, tablets) to be taken at a single administration.
* Negation rationale:
The reason that an action was not performed. Only QDM datatypes that represent actions (e.g., performed, recommended, communication, order, dispensed) allow the “negation rationale” attribute. The intent is to indicate a justification that such action did not happen as expected. This attribute specifically does not address the presence or absence of information in a clinical record (e.g., documented absence of allergies Vs lack of documentation about allergies).  The syntax in the human readable HQMF is address in CQL examples and in the MAT User Guide. Prior versions of QDM used the syntax, “Procedure, Performed not done.” QDM 5.4 uses the syntax, “Procedure, not Performed.”
* Reason:
The thought process or justification for the datatype. In some measures, specific treatments are acceptable inclusion criteria only if a justified reason is present. Each of these measures uses a value set (often, but not exclusively, using SNOMED-CT®) to express acceptable justification reasons. Other measures specify reasons as justification for exclusions. 
* Route:
The path by which the medication or substance should be taken into the body systems, such as intradermally, intrathecally, intramuscularly, intranasally, intravenously, orally, rectally, subcutaneously, sublingually, topically, or vaginally.
* Author dateTime: 
The time the data element was entered into the clinical software.
* Code:
The single code or a member of the value set used to represent the quality data element. The code attribute explicitly specifies the value set (or direct reference code) filter such that the query will retrieve only values defined by the QDM data element value or value set. 
* Id:
The identifier of a specific instance of any QDM data element. CQL logic uses the .id reference to specify that a query expects a specific instance of an element to be retrieved. 

Specifically for Immunization, Administered, author dateTime is defined as “time of administration or time authored.” This ambiguity causes duplicate and confusing mapping for vendors implementing the related eCQMs. Vendors have to write special code to overwrite a true author dateTime with administered dateTime for one QDM datatype.

Considerations:
Reviewing the options, the QDM User Group evaluated existing representations of time administered using the HL7 Fast Healthcare Interoperabilty Resources (FHIR) Standard for Trial Use (STU) 3.0 and FHIR R4:
* The HL7 FHIR Immunization resource includes only one time element, date. [http://hl7.org/fhir/stu3/immunization.html](http://hl7.org/fhir/stu3/immunization.html)
* HL7 FHIR R4 allows Immunization.occurrence [https://hl7.org/fhir/R4/immunization-definitions.html#Immunization.occurrence_x_] and Immunization.recorded [https://hl7.org/fhir/R4/immunization-definitions.html#Immunization.recorded]
* The HL7 FHIR MedicationAdministration resource includes both an effectiveDateTime or an effectivePeriod, the former for use with administration at a single point in time, the latter for administration occurring over a period of time (e.g., an intravenous infusion). [http://hl7.org/fhir/stu3/medicationadministration.html](http://hl7.org/fhir/stu3/medicationadministration.html) 
There is only one current immunization that might be administered over a period of time, the oral typhoid (Ty21a) vaccine, self-administered orally by patients as three capsules, each taken 48 hours apart. Review with the HL7 Public Health Workgroup in January 2018 indicates that this vaccine is documented once and no workflow exists for patients to document each dose as a separate administration.

Feedback regarding current documentation suggests that for Immunization Administration always references a single point in time. Therefore, the QDM User Group agreed to reference a single Immunization administered dateTime.

Summary:
QDM 5.5 added Relevant dateTime to allow reference to the time the immunization was administered. For version 5.5, author dateTime should be used only to address negation rationale (i.e., immunizations intentionally not administered for a reason). 
In QDM version 5.4, author dateTime should address the actual dateTime the immunization was administered or the author time of the negation rationale. The meaning of author dateTime for all other QDM datatypes remains unchanged.
This Known Issue is also addressed in the QDM Issues Tracker [QDM-211](https://oncprojectracking.healthit.gov/support/browse/QDM-211).

### QDM Procedure, Performed completion time
Reference: QDM Issue Tracker [QDM-210](https://oncprojectracking.healthit.gov/support/browse/QDM-210)

QDM does not provide a method to determine a procedure was adequately performed and not terminated without meeting its objective.
Description of the Issue:
Procedure, Performed template QRDA reporting template fixes the statusCode as “completed.” Thus all procedures are reported as completed with an end time (i.e., the end of the relevant period as defined in the Quality Data Model). However, although ended with a “completed” status, the procedure may not have been adequate to meet its objective. For example, a colonoscopy procedure may be terminated early due to patient, preparation or anesthetic factors but the procedure has an end time. A claim for such a procedure may include a CPT modifier to indicate the reason it was terminated, but the CPT modifiers are not included in the eCQM value sets.
Using the current QDM 5.4, a measure developer can choose to specify that an incomplete procedure should be excluded. Using the existing QDM conceptual model, the eCQM expression would need to specifically exclude respective procedures with a QDM status attribute of “incomplete.” Without such exclusion, the measure report includes any procedure that is completed, whether successful or not. As such, completed but unsuccessful procedures include patients in numerators. 
Examples of existing CPT modifiers used to indicate terminated procedures in claims submitted [https://www.cms.gov/Regulations-and-Guidance/Guidance/Manuals/downloads/clm104c14.pdf](https://www.cms.gov/Regulations-and-Guidance/Guidance/Manuals/downloads/clm104c14.pdf), e.g.,:
* Modifier 73: "surgical procedure is terminated due to the onset of medical complications after the patient has been prepared for surgery and taken to the operating room but before anesthesia has been induced or the procedure initiated"
* Modifier 74: "a medical complication arises which causes the procedure to be terminated after anesthesia has been induced or the procedure initiated"
* Modifier 52: "discontinued radiology procedures and other procedures that do not require anesthesia"
By default, patients for whom claims include CPT modifiers are included as meeting numerator criteria in eCQM reports. 
Considerations:
Feedback from vendors indicates that there is no clear, consistent manner in which EHRs or EHR implementers handle procedures that are inadequate to reach a conclusion regarding the reason for the procedure. Measure developers have not been able to find consistent ways to determine successful / adequate procedures.
The HL7 Fast Healthcare Interoperability Resources (FHIR) Standard for Trial Use (STU) 3.0 Procedure resource includes two elements for consideration [http://hl7.org/fhir/stu3/procedure.html](http://hl7.org/fhir/stu3/procedure.html):
* Status - completed/not completed 
* Outcome - successful/unsuccessful/partially successful
The status attribute is workflow related, i.e., the event has ended or it is still in progress. The outcome, however, is ambiguous; the definition of success depends on the instance of the procedure.
The QDM User Group agreed that the issue significantly impacts routine clinical care and clinical decision support. Addressing procedure adequacy in an eCQM requires careful review of data capture feasibility, reliability and validity based on actual clinical documentation. 
Consideration regarding Procedure attributes is under review in the HL7 Patient Care Workgroup which manages the procedure resource. 
A new metadata element, “objective,” might more clearly allow the “outcome” to reference the objective to more explicitly determine if the outcome is successful, unsuccessful, or partially successful.  
This issue is also more pervasive than affecting procedures; it affects any activity including, but not limited to laboratory tests, diagnostic studies, physical exams, assessments. A corollary issue includes how to identify that an immunization administered from a manufacturer's lot that is subsequently recalled is identified so that the patient is recalled and receives a new dose of that vaccine.
Please provide comments in the QDM Issue Tracker [QDM-210](https://oncprojectracking.healthit.gov/support/browse/QDM-210) to help determine a potential resolution to this issue.

### Differentiating Elective Vs Emergent or Urgent Encounters or Procedures
Reference: QDM Issue Tracker [QDM-212](https://oncprojectracking.healthit.gov/support/browse/QDM-212)
QDM datatypes Procedure, Performed and Encounter, Performed allow specification of a procedure or an encounter that has occurred, but neither allows differentiation of elective procedures or encounters from emergent or urgent ones As QDM is currently structured a measure developer must use a workaround by either excluding procedures with ICD-10 or CPT codes indicating emergent procedures or encounters, or by creating expressions to help define the intent. However, these workarounds are challenging with respect to capturing all the appropriate data. Current attributes for the Procedure, Performed and Encounter Performed QDM datatypes do not include any ability to reference urgency or priority.
The Joint Commission (TJC) Technical Advisory Panel provided hospital feedback regarding availability of elective designation in existing systems. EHRs use “priority” to categorize surgeries or encounters. The challenge is that within the EHRs this concept is not a required element and it is rarely codified. The priority menu selection often includes elective, emergent, urgent, and emergent salvage. Some organizations are looking to code some of these concepts. SNOMED CT includes a qualifier concept for elective (SNOMED code: 103390000).  
HL7 FHIR includes a resource for priority.
* Resource: Encounter
** Encounter.priority
*** Code system: ActPriority (16 concepts, including elective, emergency, pre-op)
* Resource: Procedure
** ProcedureRequest
*** Status of Procedure.Request.priority identities level of importance
The QDM User Group met on October 17, 2018 and was generally supportive of adding the priority attribute to:
* Encounter, Performed
* Encounter, Order
* Procedure, Performed
* Procedure, Order
The QDM User Group further suggested adding guidance language for measure developers:
1. Caution should be used to constrain priority to surgical procedures or encounters (i.e., not to education or telephone calls), and 
2. Feasibility testing will be needed particularly when looking for documentation of a procedure or an encounter as elective versus non-elective. 
#### Update November 21, 2019
The issue received further review as documented in QDM Issue Tracker  [QDM-212](https://oncprojectracking.healthit.gov/support/browse/QDM-212). Based on discussions with the HL7 Patient Care Workgroup and others, the FHIR (and QI-Core) Procedure resource will not contain a priority element (attribute). Rather, the FHIR (and QI-Core) reference will allow expression of Procedure.basedOn and reference the ServiceRequest that led to that procedure with ServiceRequest.priority = elective.
Since QDM 5.5 does not include a option to express Procedure, Performed relatedTo (an attribute available in other QDM datatypes), until a future version of QDM, measure developers will need to consider how to address elective procedures. Note that Procedure, Order does include a priority attribute (consistent with the FHIR ServiceRequest.priority element), and that Encounter, Performed also include a priority attribute (consistent with the FHIR Encounter.priority element).

### Negation Rationale Timing
JIRA Ticket [QDM-219](https://oncprojectracking.healthit.gov/support/browse/QDM-219) indicated confusion about the language regarding timing of Negation Rationale. 
Answer: Relevant Period is the time interval between a start and stop time of an activity.  Negation Rationale indicates a one-time documentation of a reason an activity is not performed. Hence, only author dateTime applies to Negation Rationale.
Hence, Negation of QDM datatype-related actions for a reason always use the author dateTime attribute to reference timing. RelevantPeriod does not apply to negated QDM datatype-related actions.

QDM (5.5) provides the following clarifying language regarding negation rationale:
In some cases CQL supports identifying when something has not occurred. In this case the condition, order, situation of interest would not be found in the patient record, because it has not occurred! Even so, the “thing not done or that has not occurred” will be represented in CQL by a direct reference code (DRC), or by a value set. The QDM attribute, negation rationale indicates the reason that an action was not performed. Only QDM datatypes that represent actions (e.g., performed, recommended, communication, order, dispensed) allow the “negation rationale” attribute. The intent is to indicate a justification that such action did not happen as expected. This attribute specifically does not address the presence or absence of information in a clinical record (e.g., documented absence of allergies versus lack of documentation about allergies). 

QDM assumes that any information expected will be in a clinical record. The situation is different when something that normally would be expected to be done is specifically not done because of a valid clinical reason (such as the patient is allergic, they are suffering from a complication, or some other rationale. In this case, the “thing not done” is rarely documented, especially as a code, in the patient record. To express such lack of evidence, an eCQM author should use a CQL “not exists” expression noted in the examples, and they must also capture the Negation rationale to capture a reason for the absence, i.e., the reason must be included to qualify as a negation rationale type expression. The syntax in the human readable HQMF is described in CQL examples and in the MAT User Guide. Prior versions of QDM used the syntax, “Procedure, Performed not done.” QDM 5.5 uses the syntax, “Procedure, not Performed” and this is then associated with either a DRC or a value set used to identify “the expected thing,” that in this case was not done. Negation Rationale attribute value indicates a one-time documentation of a reason an activity is not performed. Negation of QDM datatype-related actions for a reason must always use the author dateTime attribute to reference timing. 
### QDM Encounter, performed "diagnosis" attribute timing
The Encounter, Performed diagnosis attribute is intended to capture ALL diagnoses, including the principal diagnosis, i.e., all diagnoses addressed during the encounter regardless of onset time and represented by the diagnosis (code) used in the expression. There is no dependency on the timing of the diagnosis in relation to the encounter.

Note that QDM 5.5 (intended for 2021 eCQM reporting) redefines the Encounter, Performed "diagnosis" attribute such that it now includes three components
* Diagnosis (code)
* PresentOnAdmissionIndicator (code)
* Rank (positive integer) [to indicate a principal diagnosis by a Rank = 1]

In QDM 5.5, to reference an encounter diagnosis, the expression must include the diagnosis code component. The PresentOnAdmissionIndicator and Rank are optional components. The other components are optional. The expression should only include the presentOnAdmissionIndicator code and, or the rank if it is necessary to reference present on admission or principal diagnosis. 

### QDM Assessment, Performed Timing QDM 5.3 and 5.4
The QDM 5.5 version updates timing attribute options for Assessment, Performed to include Relevant dateTime, Relevant Period and author dateTime. The change allows eCQM expressions to reference the actual performance time (effective time) for an observation using the QDM Assessment, Performed datatype. QDM version 5.3 (used for eCQMs to be reported in calendar year 2019) and QDM version 5.4 (use for eCQMs to be reported in calendar year 2020) reference only author dateTime. The QDM User Group agreed in the April 2019 and May 2019 meetings that implementers can reference the actual performance time when retrieving data to meet measure expression criteria for Assessment, Performed. That capability may improve performance for eCQMs referencing observations (assessments) recorded after the end of an encounter but that actually occurred during the required time period. For those implementing measures using QDM 5.3 or 5.4 (2019 or 2020 reporting periods), the actual dateTime the assessment was performed may be substituted for the author dateTime.         

### QDM Medication Active Timing QDM 5.4 and 5.5
The QDM datatype Medication, Active includes several time-related attributes:
* Relevant dateTime – the time the medication is active on the medication record if it was given or taken at a single point in time.
* Relevant Period – the start and stop time for an active medication on the medication record that is given or taken over a time interval
- startTime – when the medication is first known to be used (generally the time of entry on the medication list)
- stopTime – when the medication is discontinued (generally, the time discontinuation is recorded on the medication list)
QDM Jira Ticket [QDM-242](https://oncprojectracking.healthit.gov/support/browse/QDM-242) noted that the Relevant Period definition seems to require that a provider specifically discontinue a medication from the medication list, or that the EHR might automatically discontinue a medication when the time or number of doses allowed by the prescription should be completed.

The QDM User Group discussed this concern on October 16, 2019 noting several scenarios that suggest modification of the current Relevant Period end time definition should be considered:
* The medication may have lapsed based on medication dispensing events but the patient may be taking it at a reduced frequency; thus, the patient remains on the medication even though it has lapsed.
* Some EHRs automatically remove medications from a medication list based on a locally determined time after it has lapsed.
* Without clearly matching orders from dispensing events, the actual number of remaining doses cannot be determined.
* Physicians do not necessarily discontinue medications; they remove them from the active medication list during medication reconciliation.
Based on these considerations the User Group concluded that only way to address the end of the Medication, Active Relevant Period is to indicate “When the medication is no longer active.” 
#### Resolution:
* Update the definition for Relevant Period stopTime to: “when the medication is no longer active.”
* Implementers can use this updated definition for evaluating eCQMs using QDM 5.3 (2019 reporting), QDM 5.4 (2020 reporting) and QDM 5.5 (2021 reporting).
* Subsequent versions QDM will include this updated definition.

### QDM Laboratory Test Performed Timing QDM 5.4 and 5.5
The QDM datatype Laboratory Test, Performed includes several time-related attributes:
* Relevant dateTime – the time the laboratory test is performed when the laboratory test occurs at a single point in time.
 - Example – venipuncture to collect a blood specimen for fasting blood glucose.  
* Relevant Period – the start and stop time for a laboratory test that occurs over a time interval
  - startTime – the time the laboratory test begins
  - stopTime – the time the laboratory test ends
  - Example – a 24-hour urine collection to measure creatinine clearance (initiation of collection until it is completed.
  - Relevant dateTime and Relevant Period represent the clinically relevant time or time period for the test, sometimes called the physiologically relevant time.

* Result dateTime – The time the result report is generated and saved in the database.
* Author dateTime – one-time documentation of a reason the laboratory test is not performed. 
QDM Jira ticket [QDM-240](https://oncprojectracking.healthit.gov/support/browse/QDM-240) addresses the definition of the result dateTime attribute. Referencing HL7 FHIR R4 version, the concept most closely matches the [Observation.issued](http://hl7.org/fhir/r4/observation-definitions.html), “the date and time this version of the observation was made available to providers, typically after the results have been reviewed and verified.” 
* The QDM User Group reviewed the existing QDM 5.3, 5.4 and 5.5 definition and agreed to clarifying the definition for result dateTime.
Rationale for this change:
* Feedback from an implementation site and three vendors indicates that most systems reference two times for a laboratory test: the collection time of the sample and the result time that most closely aligns with ‘issued’ or made available.
* There are cases where a health information exchange (HIE) receives the result before making it available to the clinical site, thus potentially delaying availability. However, such differences in availability result from local implementation issues. 
#### Resolution:
* Update the definition for result dateTime consistent with FHIR R4 Observation.issued: The date and time this version of the observation was made available to providers, typically after the results have been reviewed and verified.
* Implementers can use this updated definition for evaluating eCQMs using QDM 5.3 (2019 reporting), QDM 5.4 (2020 reporting) and QDM 5.5 (2021 reporting).
* Subsequent versions QDM will include this updated definition.
* Example scenario:
  - A laboratory technician obtains a blood specimen for a serum glucose test at 0600
  - The laboratory receives the specimen at 0700 and begins the testing
  - The laboratory finalizes the result at 0800 and issues that result
  - The result dateTime is 0800.
* Laboratory Test, Performed author dateTime should only be used to reference the time for negation rationale, i.e., the time a physician enters a reason acceptable to the eCQM logic for not performing the laboratory test.

