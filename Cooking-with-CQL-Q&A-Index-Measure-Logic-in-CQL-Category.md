# Measure Logic in CQL Q&A from Cooking with CQL Sessions

<details>
  <summary><strong>AgeInYearsAt()</strong>: Which is recommended; use patient directly or patient.birthdatetime? (Session 29 - 10/25/18)</summary>

* For the simplest case of determining the age of the patient in years, use the `AgeInYearsAt()` function directly.

</details>

<details>
  <summary><strong>Ambulatory Numerator</strong>: In the example below, N (line 8) is the alias of Ambulatory Numerator. Does that definition return a list of the dates? (Session 43 - 4/23/20)</summary>

```
define "Ambulatory Numerator Days":
  "Ambulatory Numerator" N
    return date from start of N.relevantPeriod
```

```
define OneEncounterPerDay:
	  "Ambulatory Numerator Days" D
	    return Last(
	      "Ambulatory Numerator" N
	        where N.relevantPeriod starts same day as D
	        sort by end of relevantPeriod
	    )


```


* Ambulatory Numerator is an alias in the CQL using list of elements, each described by a QDM “Encounter, Performed”. In the first line of the example, the Ambulatory Numerator Days definition is used to range over the days that had an encounter that ended. Since we are dealing with ambulatory, it’s unlikely that the encounter will be more than one day, but it is a possibility. 

</details>

<details>
  <summary><strong>Ambulatory Numerator</strong>: When using the Quality Data Model (QDM) 5.5 as shown in the example, does this return a date?(Session 43 - 4/23/20)</summary>

```
define "Ambulatory Numerator Days":
	  "Ambulatory Numerator" N
	    return date from start of N.relevantPeriod

```
* Yes, the return is saying for every entry in the "Ambulatory Numerator" N input, return this date from start of N.relevantPeriod output. Since the Ambulatory Numerator is a list of encounters, this expression will be evaluated for each encounter in that list so you’ll get the dates. The result of that expression is then a list of System.Date as shown in the popup:

```
define "Ambulatory Numerator Days":
       "Ambulatory Numerator" N
         return date from start of N.relevantPeriod
list<System.Date>

```
</details>

<details>
  <summary><strong>Attribute Result vs Attribute Component</strong>: I see there is an attribute result. How does this differ from the attribute component?  (Session 25 - 5/31/18)</summary>

* The attribute component is the list of results. This example illustrates that. For example, a diagnostic study performed may have a single result or a result and a code. It is a way to represent both components within the QDM datatype.

```

library StudyComponents

using QDM version '5.3'

valueset "Macular Exam": '1.1' // { ME001: Macular Exam }
valueset "Retinopathy Severity Finding": '2.1' // { F001: Retinopathy Severity }
valueset "Level of Severity of Retinopathy Findings": '3.1' // { Mild: Mild Retinopathy, Moderate: Moderate Retinopathy, Severe: Severe Retinopathy }
valueset "Macular Edema Finding": '2.2' // { F002: Macular Edema Finding }
valueset "Macular Edema Findings Absent": '3.2' // { Absent: No macular edema findings }
valueset "Macular Edema Findings Present": '3.3' // { Present: Macular edema findings present }

parameter "Measurement Period" Interval<DateTime>

context Patient

define "Appropriate Macular Exam":
  ["Diagnostic Study, Performed": "Macular Exam"] Study
    where exists ( Study.components component1
      where component1.code in "Macular Exam"
        and component1.result in "Level of Severity of Retinopathy Findings"
    )
      and exists ( Study.components component2
        where component2.code in "Macular Exam"
          and ( component2.result in "Macular Edema Findings Absent"
            or component2.result in "Macular Edema Findings Present"
          )
      )

define "Retinopathy Findings":
  ["Diagnostic Study, Performed": "Macular Exam"] Study
    where Study.result in "Level of Severity of Retinopathy Findings"
   
define "Macular Edema Findings":
  ["Diagnostic Study, Performed": "Macular Exam"] Study
    where Study.result in "Macular Edema Findings Absent"
      or Study.result in "Macular Edema Findings Present"

```

</details>



<details>
  <summary><strong>Blood Pressure as an Observation vs Component of an Observation</strong>: Is blood pressure identified as an observation or as a component of an observation?  (Session 28 - 9/27/18)</summary>

* For blood pressure, there is a physical exam result or components result and the challenge depends on what you're looking for. It is a single observation, but it depends on how it is recorded.

</details>

<details>
  <summary><strong>CalculateAgeInYearsAt()</strong>: For the calculate age in years expression, do we have to add the date from patient birth time and the date from start of measurement period?  (Session 29 - 10/25/18)</summary>

*   `CalculateAgeInYearsAt(date from Patient.birthDatetime, date from start of "Measurement Period")`

</details>

<details>
  <summary><strong>Change of Status from Outpatient to Inpatient</strong>: Does the logic shown cover a scenario where the patient goes from outpatient status directly to inpatient? 

```

define function "Hospitalization with Observation"(Encounter "Encounter, Performed" ):
  Encounter E
    let 
      ObsVisit: Last(["Encounter, Performed": "Observation"] O
          where O.relevantPeriod ends 1 hour or less on or before start of E.relevantPeriod
            sort by end of relevantPeriod),
      VisitStart: Coalesce(start of ObsVisit.relevantPeriod, start of E.relevantPeriod),
      EDVisit: Last(["Encounter, Performed": "Emergency Department Visit"] ED
          where ED.relevantPeriod ends 1 hour or less on or before VisitStart
            sort by end of relevantPeriod
        )
    return Interval[Coalesce(start of EDVisit.relevantPeriod, VisitStart), end of E.RelevantPeriod]

```
(Session 28 - 7/26/18)</summary>

* Yes, because there would be no observation or ED visit. The outpatient visit can be compared to the start of the encounter’s relevant period.

</details>

<details>
  <summary><strong>Combining Several Definitions into 1</strong>: For the measure CMS646, Bladder Cancer (https://oncprojectracking.healthit.gov/support/browse/CQLIT-206), how do you express specific references for bladder cancer and combine several definitions into one? (Session 40 - 12/5/19)</summary>

* The clinical workflow presented by the measure developer is that bladder cancer is diagnosed and then the tumor is staged and coded with either Ta HG (noninvasive papillary carcinoma – high grade), Tis (carcinoma in situ), or T1 (tumor has spread to the connective tissue). Bacillus Calmette-Guerin (BCG) is the standard immunotherapy drug (regardless of tumor stage) for bladder cancer and will be administered up to six times, but for this measure we are only interested in the first administration. The intent of this measure is to assure that staging occurs prior to the first BCG administration. The measure only looks at the first BCG administration, not at BCG dose/frequency/etc., even if the staging occurred up to six months prior; we are interested in the first encounter after the bladder cancer diagnosis within the measurement period. Note, the diagnosis must overlap the measurement period. The first BCG given is associated with the staging and obviously the encounter. We are specifically checking that the BCG administered happened after the staging.

The suggested approach is to look for any qualifying encounter that occurred during the submission period and we define Qualifying Encounter, Initial Population, Bladder Cancer Staging, Bladder Cancer Diagnosis, and First BCG Administered as:

Qualifying Encounter:

```
define "Qualifying Encounter":
	["Encounter, Performed": "Office Visit"] Encounter
	      where Encounter.relevantPeriod during "Measurement Period"

```

Initial Population:

```
define "Initial Population:
	  exists ( "Bladder Cancer Diagnosis" )
	    and "Most Recent Bladder Cancer Staging Tumor Ta HG, Tis, T1"
	    and exists "Qualifying Encounter"

```

Bladder Cancer Staging:

```
Define "Most Recent Bladder Cancer Staging Tumor Ta HG, Tis, T1":
	  "Bladder Cancer Staging".result ~ "T1: Tumor invades lamina propria or submucosa (finding)"
	    or "Bladder Cancer Staging".result ~ "Ta: Noninvasive papillary carcinoma (urinary tract) (finding)"
	    or "Bladder Cancer Staging".result in ( "Bladder Cancer Staging Tis for Urology Care" )

```

Bladder Cancer Diagnosis:

```
Define "Bladder Cancer Diagnosis":
	  ["Diagnosis": "Bladder Cancer for Urology Care"] BladderCancer
	    where BladderCancer.prevalencePeriod starts same day or before
	    end "Measurement Period"

```

First BCG Administered:

```
define "First BCG Administered":
	  First(["Medication, Administered": "BCG Bacillus Calmette Guerin for Urology Care"] BCG
	      with "Bladder Cancer Diagnosis" BladderCancer
	        such that BCG.relevantPeriod starts 6 months or less after start BladderCancer.prevalencePeriod
	          and BCG.relevantPeriod overlaps "Measurement Period"
	      sort by start of relevantPeriod
	  )

```

Solutions:
1.	Use exists() function to provide Boolean (true/false) results for Initial Population definitions.
2.	Remove singleton from office visit expression since timing requirements addressed by other definitions.
3.	Use ~ equivalence function for code but use in() function to Value Set Authority Center object identifiers for tumor staging definition.

</details>

<details>
  <summary><strong>Contraception.code</strong>: “Most or Moderately Effective Contraception Provided” Contraception
	Return Contraception.code
This will return different types of contraceptives including counseling. Do they need to be listed independently or can a definition be used in the supplemental element? (Session 26 - 6/28/18)

* The supplemental data element definition can just return the code, even though that will, in general, return multiple different types of contraceptives. For each actual instance, the specific code in the reporting system will be returned. In a summary report, these would be aggregated by code. In an individual report, the data for this individual would be returned.

</details>

<details>
  <summary><strong>Define Function</strong>: Can the ‘define function’ pattern be used to customize measures where an outpatient visit is not to be considered as an episode of care? (Session 28 - 7/26/18)

* Yes, in that case, you would use the Hospitalization with Observation function rather than the Hospitalization with Outpatient function. In addition, measures that did not consider observation status to be part of the episode of care would continue to use the current Hospitalization function.

</details>


<details>
  <summary><strong>Diagnosis Appears in Both the Encounter Diagnosis and in the Present on Admission Indicator and a Diagnosis Record</strong>: In the example measure on Pressure Injury, how would the code for diagnosis display the information if the diagnosis appears in both the Encounter diagnosis and in the Present on Admission indicator and a diagnosis record? It seems that you would say there is a diagnosis record and it has the same code as the diagnosis code in the encounter diagnosis. (Session 36 - 6/27/19)</summary>

* When you’re talking about a pressure ulcer like this, the location is not necessarily in a pre-coordinated SNOMED term, it’s just pressure ulcer, but there are some ICD-10 codes that have a location attached. The Encounter diagnosis attribute includes some components, but it doesn’t specify anatomical location as a component.  However, the CQL expression could reference a diagnosis with anatomical location = right (or left) and that diagnosis.id could be used to reference the Encounter diagnosis. Thus, the CQL can allow further definition of the Encounter diagnosis to address laterality, as needed, for this measure. Alternatively, you could use the pre-coordinated code (i.e., ICD-10 with location attached). 

You can incorporate a definition for Pressure Injury Diagnosis and would name the anatomical location site with Pressure Injury Diagnosis as part of the New Pressure Injury measure.

```

[“Diagnosis”: “Pressure Injury”]

“Denominator” EncounterWithQualityingAge
	with “Pressure Injury Diagnosis” PressureInjury
		such that PressureInjury.prevalencePeriod during EncounterWithQualifyingAge.relevantPeriod
			and exists (“Pressure Injury Diagnosis” SeparateInjury
				where separateInjury.prevelancePeriod during EncounterWithQualifyingAge.relevancePeriod and
 PressureInjury.anatomicalSiteLocation !~ SeparateInjury.anatomicalSiteLocation

```

</details>

<details>
  <summary><strong>Encounter with Pressure Injury</strong>: CMS826v0 - Hospital Harm - Pressure Injury – How would you express an encounter with a new harmful pressure injury?(Session 40 - 12/5/19)</summary>

* Paraphrased description of the measure: This measure assesses the proportion of inpatient encounters of patients 18 years of age or older at admission, who have a pressure ulcer present on admission (POA) and suffer the harm of developing a new pressure injury (stage 2, stage 3, stage 4, deep tissue pressure injury, or nonstageable pressure injury) subsequent to admission. The measure does not consider the number of new pressure injuries per encounter, it is only concerned about a new pressure injury in patients admitted with an existing pressure injury. Thus, the measure must identify a pressure injury that is POA and a new pressure injury in a different anatomical location identified at least 24 hours after arrival. This new harmful pressure injury’s prevalence period overlaps, but starts after an existing pressure ulcer.
 
For this particular encounter, the measure is looking for the presence of an Encounter diagnosis consistent with codes in a specific value set ‘diagnosis: Pressure Ulcer Stage’ with a ‘Pressure injury stage’ (e.g., containing values: stage 2, stage 3, stage 4, nonstageable pressure ulcer, pressure injury of deep tissue). This approach will set up an alias for pressure injury POA where that diagnosis (harmful pressure injury) has a POA indicator. Next, we are looking for a ‘harmful pressure injury’ during the hospitalization period where the anatomical location site is not the same as the one that was POA and it starts more than 24 hours after the start of hospitalization.

Option 1 (using ‘let’):

```

define "Encounter With New Harmful Pressure Injury":
	"Denominator" EncounterWithQualifyingAge
		  let PressureInjuryPOA:
			  "Harmful Pressure Injury" PressureInjury
				  where PressureInjury.prevalencePeriod
						during "Hospitalization, Potentially Starting in Emergency Department and
or with Observation"(EncounterWithQualifyingAge)
						and exists (
							EncounterWithQualifyingAge.diagnoses EncounterDiagnosis
								where EncounterDiagnosis.code ~ PressureInjury.code // Best 
approximation in QDM, no way to link encounter diagnoses directly to Diagnosis elements
								  and EncounterDiagnosis.presentOnAdmissionIndicator ~ "y"
						)
			where exists ("Harmful Pressure Injury" PressureInjury
			  where PressureInjury.prevalencePeriod during "Hospitalization, Potentially Starting in Emergency
 Department and or with Observation"(EncounterWithQualifyingAge)
				  and AllTrue(
						PressureInjuryPOA POA
						  where PressureInjury.prevalencePeriod starts more than 24 hours after 
start of "Hospitalization, Potentially Starting in Emergency Department and or with Observation"
(EncounterWithQualifyingAge)
							  and PressureInjury.anatomicalLocationSite !~ 
POA.anatomicalLocationSite
							return true
					)
			)

```
 
Option 2 (using a ‘with’ statement in place of the ‘let’ and include a ‘such that’ statement, only if there is one condition):
 
```

define "Encounter With New Harmful Pressure Injury":
	"Denominator" EncounterWithQualifyingAge
		with (
			"Harmful Pressure Injury" PressureInjury
				where PressureInjury.prevalencePeriod
					during "Hospitalization, Potentially Starting in Emergency Department and or with
 Observation"(EncounterWithQualifyingAge)
						and exists (
				EncounterWithQualifyingAge.diagnoses EncounterDiagnosis
								where EncounterDiagnosis.code ~ PressureInjury.code // Best 
approximation in QDM, no way to link encounter diagnoses directly to Diagnosis elements
								and EncounterDiagnosis.presentOnAdmissionIndicator ~ "y"
								)
					)  PressureInjuryPOA
						such that exists ("Harmful Pressure Injury" PressureInjury
						  where PressureInjury.prevalencePeriod during "Hospitalization,
 Potentially Starting in Emergency Department and or with Observation"(EncounterWithQualifyingAge)
							  and AllTrue(
									PressureInjuryPOA POA
									  where PressureInjury.prevalencePeriod starts more 
than 24 hours after start of "Hospitalization, Potentially Starting in Emergency Department and or with Observation"
(EncounterWithQualifyingAge)
										  and PressureInjury.anatomicalLocationSite
 !~ POA.anatomicalLocationSite
										return true
								)
						)

```
 
The difference between the ‘with’ and ‘let’ is that the ‘let’ introduces “PressureInjuryPOA” so you can talk about it in multiple places throughout the query, whereas the ‘with’ only lets you talk about it within ‘such that’. If you need to talk about it in a subsequent ‘with’ or ‘where’ then the ‘let’ permits you to repeatedly talk about the same expression. The ‘with’ only references the Pressure Injury POA within the ‘such that’ condition. The scope of the ‘let’ variable goes on after the initial ‘where’ or filtering that is done. As far as performance, expressing it as a ‘with’ or a ‘let’ depends on how the underlying implementation decides to deal with it because it might translate into a ‘join’ in a structured query language database environment vs. an ‘apply’. It is up to the optimizer of the target system to determine how best to run it.
 
Regardless of whether the expression uses ‘let’ or ‘with’, the following issue may represent a challenge in testing and evaluating this measure. A potential challenge with this approach is the terminology used when recording an anatomical site. For example, if the anatomical location site is recorded as hip ulcer, but didn’t specify laterality (right or left) and then a new hip ulcer developed on the other hip, the straight code comparison here wouldn’t differentiate the two. Conversely, if the existing ulcer code indicates “greater trochanter,” and a separate reference to the same pressure ulcer used the code “hip,” the result might suggest there are two pressure ulcers when only one exists. Thus coding variation could lead to missing a new pressure ulcer or over-counting an existing pressure ulcer as newly developed. A possible solution would be to develop very specific value sets that distinguish the encounter.

</details>

<details>
  <summary><strong>Median Admit Decision Time to ED Departure Time for Admitted Patients</strong>:  or measure CMS111, Median Admit Decision Time to ED Departure Time for Admitted Patients (https://oncprojectracking.healthit.gov/support/browse/CQLIT-207), we are having a measure observation calculation issue, where some duration calculation results are based on the ending interval (end time of encounter). If the emergency department (ED) encounter does not include the facility location, it should not calculate a "Visit" encounter for the measure observation time. If the ED facility location departure time is missing, a measure observation time should not be calculated, but in Bonnie this does occur. Is this due to the logic below? Should we add a null clause in the Initial Population to indicate if there is no ED facility location departure time the encounter will not be included?(Session 40 - 12/5/19)</summary>

```
Global.HospitalizationLocations (Encounter "Encounter, Performed") Encounter Visit
    let EDVisit: Last(["Encounter, Performed": "Emergency Department Visit"] LastED
        where LastED.relevantPeriod ends 1 hour or less on or before start of
          Visit.relevantPeriod
        sort by end of relevantPeriod)
        return if EDVisit is null then Visit.facilityLocations
            else flatten
            { EDVisit.facilityLocations, Visit.facilityLocations }

```

* The measure intent is to capture the median time interval from when the admit decision is made (represented by an AssessmentPerformed.relevantDatetime or by an AdmitOrder.authorDatetime) to when the patient leaves the ED (represented by the end of HospitalLocation.locationPeriod).

```

define function "AdmitDecisionUsingAssessment"(Encounter "Encounter, Performed" ):
	Last(["Assessment, Performed": "ED Evaluation"] EDEvaluation
	      where EDEvaluation.relevantDatetime during "RelatedEDVisit"(Encounter).relevantPeriod
	        and EDEvaluation.result in "Admit Inpatient"
	      sort by relevantDatetime
	  )

```


The “EDDepartureTime”(“RelatedEDVisit”(Encounter)) is represented by the end of HospitalLocations.locationPeriod. However, if HospitalLocations.code is present (ED Department), but the end of the locationPeriod is missing (null), then the time interval calculation would continue to infinity. If the ED Location EndTime was not noted, the measure performs the calculation until infinity, or the end of time, instead of to zero. To address this calculation issue, the initial encounter is expressed so that it includes an EDEncounter code and could not be null for the EDDepartureTime. In this case, the only ones passing through the measure would have an observation measure time. 

```

define “Initial Population”:
    Global."Inpatient Encounter" EncounterInpatient
        with "ED Encounter with Decision to Admit" EDAdmit
            such that EDAdmit.relevantPeriod 1 hour or less before or on start of   EncounterInpatient.relevantPeriod

```

```

define “ED Encounter with Decision to Admit”:
  ( ( Global."ED Encounter" EDVisit where          "AdmitDecisionUsingAssessmentDuringRelatedEDBeforeDeparture"
(EDVisit).relevantDatetime
        during EDVisit.relevantPeriod)
    union ( Global."ED Encounter" EDVisit where "AdmitDecisionUsingEncounterOrderDuringRelatedEDandBeforeDeparture"
(EDVisit).authorDatetime
        during EDVisit.relevantPeriod
  ) ) EDVisitAdmit
  where EDVisitAdmit.facilityLocations.locationPeriod is not null

```

If an ED visit is followed by an inpatient encounter, it’s safe to assume there’s missing data that wasn’t reported so you could assert that the end of the location period where it isn’t specified is the start of the inpatient encounter that wasn’t specified. Another thing you could do is to introduce a stratification that would detect the cases where EDFacilityLocation doesn’t have an ending date. This is a way to get the measure to indicate how many we’re getting that don’t have an end date documented. The measure observation would still be calculated but the AdmitTime would take place of the EDDepatureTime. 

</details>

<details>
  <summary><strong>Medication Present on Admission</strong>: What is the best way to specify in Clinical Quality Language (CQL) that a medication was present on admission for an inpatient encounter? There have been conversations recently about a "presentOnAdmissionIndicator" for diagnoses in Quality Data Model (QDM) 5.5, but not something equivalent for medications. (Session 37 - 7/25/19)</summary>

* This will be documented as “Medication Active at Admission”.

```

define "Medications Active at Admission":
["Medication, Active"] M
with ["Encounter, Performed"] E
such that M.relevantPeriod contains start of E.relevantPeriod

```

The Medication, Active must have a relevant period that includes the start date of the encounter. Note also that this is only addressing the simplest case of an inpatient admission. It may need to be expanded to account for an immediately preceding emergency department visit, depending on measure intent. Also note that the Quality Data Model (QDM) specifies relevant period start for a Medication, Active as the time when the patient is first known to have been taking the medication. Whether this is captured by the electronic health records is a question for investigation.

</details>

<details>
  <summary><strong>No End Date</strong>: If you have overlapping depression periods with no end-date in the measurement period, do you get a query with all the diagnoses? (Session 30 - 12/6/18)</summary>

* That's correct because when you don't have an end to the prevalence period and it’s characterized with a closed brace, which is typically how they are characterized, then that means it goes to the end of time. So, when we intersect that with the measurement period, we only get the portion of the prevalence period that is entirely within the measurement period. For example, if you have a diagnosis that starts in March and another that starts in April and they both have no end-date then you'll just get one result.

</details>

<details>
  <summary><strong>Present Upon Arrival with an Active Diagnosis Record</strong>: In discussing CLONE Hospital Harm – Pressure Injury Draft 0.00, the measure assesses the proportion of inpatient encounters for patients 18 years and older upon admission and the presence of stage 2, 3, or 4 deep tissue pressure injury or unstageable deep tissue pressure injury. This measure documents deep tissue pressure injury upon arrival or 24 hours after admission. (May be a need to create value sets for anatomical sites to support this measure.)
The measure code will be written (continued in the answer). (Session 36 - 6/27/19)</summary>

* The measure code will be written:

```

“Denominator” EncounterwithQualifyingAge
with [“Diagnosis”: “Pressure Ulcer Stage”] PressureInjuryStage
such that (PressureInjuryStage.code ~ Pressure Ulcer Stage 2 (disorder)”
or PressureInjuryStage.code ~ Pressure Ulcer Stage 3 (disorder)”
or PressureInjuryStage.code ~ Pressure Ulcer Stage 4 (disorder)”
or PressureInjuryStage.code ~ Nonstageable Pressure Ulcer(disorder)”
or PressureInjuryStage.code ~ Pressure Injury of Deep Tissue (disorder)”
and PressureInjuryStage.prevelancePeriod starts more than 24 hours after start of “Hospitalization, Potentially Starting in 
Emergency Department and or with Observation” (EncounterwithQualifyingAge)
and PressureInjuryStage.prevelancePeriod during “Hospitalization, Potentially Starting in Emergency Department and or with 
Observation” (EncounterwithQualifyingAge)

```

The primary issue seems to be a need to relate a diagnosis that is indicated as present upon arrival with an active Diagnosis record and be able to reliably ensure they are the “same” diagnosis. How do you accomplish this?

ANSWER: This is done by comparing the codes of the diagnosis to the diagnosis as seen upon arrival. The diagnosis code is written as:

```

“Denominator” EncounterwithQualifyingAge
where [“Diagnosis”: “Pressure Ulcer Stage”] PressureInjuryStage
such that (PressureInjuryStage.code ~ Pressure Ulcer Stage 2 (disorder)”
or PressureInjuryStage.code ~ Pressure Ulcer Stage 3 (disorder)”
or PressureInjuryStage.code ~ Pressure Ulcer Stage 4 (disorder)”
or PressureInjuryStage.code ~ Nonstageable Pressure Ulcer(disorder)”
or PressureInjuryStage.code ~ Pressure Injury of Deep Tissue (disorder)”
and PressureInjuryStage.prevelancePeriod starts more than 24 hours after start of “Hospitalization, Potentially Starting in
 Emergency Department and or with Observation” (EncounterwithQualifyingAge)

```


Notice that “with” has been changed to “where”.

The code for a Pressure Injury Present On Admission is as:

```

“Initial Population” Encounter
with [Diagnosis] Dx
such that Dx.prevelencePeriod overlaps Encounter.relevantPeriod
and Dx.code in (Encounter.diagnoses D return D.code)
where exists (Encounter.diagnosis EncounterDiagnosis where EncounterDiagnosis.code in “Pressure Injury” and 
EncounterDiagnosis.presentOnAdmissionIndicator ~ “Y”)

```


This “Pressure Injury” will return an error since it does not have the value sets.


Note that in QDM 5.5, we added support for “PresentOnAdmission” using the model: 

```

define “Encounter with “Ischemic Stroke Diagnosis Present On Admission”:
[“Encounter. Performed”: “Inpatient”] E
where exists (E.diagnoses D where D.code in “Ischemic Stroke”
and D.presentOnAdmissionIndicator ~” Y”)

```

</details>

<details>
  <summary><strong>QDM Medication Elements</strong>: In calculating methods for determining doses per day using the QDM medication elements, can active medications be used instead of ordered, assuming the patient is taking the medication as directed? (Session 28 - 9/27/18)</summary>

* If the frequency is available, then the QDM medication elements calculation would work, but if you are using the supply and the relevant periods to back into a daily value, that might not work because there is no certainty that supply is correlated with the relevant period. Refer to the Cooking with CQL presentation for this session for examples on how to calculate using both methods: https://github.com/esacinc/CQL-Formatting-and-Usage-Wiki/blob/master/Source/Cooking%20With%20CQL/28/68_DosesPerDayCalculations.cql

</details>

<details>
  <summary><strong>Risk Adjustment</strong>: What value is returned in risk adjustment? Is it different between EP measures vs. EH measures? (Session 30 - 12/6/18)</summary>

* No, risk adjustment variables can return any value. They are presented in the context of the patient and can return anything. For example, consider this risk adjustment variable definition from the TestRiskAdj_CQL example measure from the CQL-Based HQMF IG:

```

define "Bilirubin Test": ["Laboratory Test, Performed": "Bilirubin"] L
    with "CABG_Open and Endoscopic During Encounter" C
      such that L.relevantPeriod starts before start of C.relevantPeriod
    with "Encounter Inpatient 365" E
      such that L.relevantPeriod starts during E.relevantPeriod
    where L.result as Quantity > 2 'mg/dL'

```
This returns all Bilirubin Tests for the patient that occurred during an Open and Endoscopic CABG during a qualifying encounter and with a result > 2 'mg/dL'.

</details>

<details>
  <summary><strong>Structured Query Language (SQL) joins</strong>: How do you represent Structured Query Language (SQL) joins in Clinical Quality Language (CQL)? (Session 37 - 7/25/19)</summary>

* In Structured Query Language (SQL), joins are used to combine data from multiple tables. In Clinical Quality Language (CQL), the focus is on simplest possible expression of single-source queries. But multi-source queries are possible as well. Some examples:

```

define "Semi-join Example":
["Encounter, Performed": "Outpatient"] Encounter
with ["Laboratory Test, Performed": "Streptococcus Test"] Test
such that Test.resultDatetime during Encounter.relevantPeriod

```

```

define "Semi-minus Example":
["Encounter, Performed": "Outpatient"] Encounter
without ["Laboratory Test, Performed": "Streptococcus Test"] Test
such that Test.resultDatetime during Encounter.relevantPeriod

```

```

define "Join Example":
from
["Encounter, Performed": "Outpatient"] Encounter,
["Laboratory Test, Performed": "Streptococcus Test"] Test
where Test.resultDatetime during Encounter.relevantPeriod
return { Encounter: Encounter, Test: Test }

```

```

define "Join Example with Select":
from
["Encounter, Performed": "Outpatient"] Encounter,
["Laboratory Test, Performed": "Streptococcus Test"] Test
where Test.resultDatetime during Encounter.relevantPeriod
return {
encounterId: Encounter.id,
encounterCode: Encounter.code,
encounterRelevantPeriod: Encounter.relevantPeriod
testId: Test.id,
testCode: Test.code,
testResultDatetime: Test.resultDatetime,
   testResult: Test.result
}

```

```

define "Cartesian-product Example":
from
["Encounter, Performed": "Outpatient"] Encounter,
["Laboratory Test, Performed": "Streptococcus Test"] Test

```

The Default result from a multi-source query is a tuple with an element for each query source
{ Encounter: "Encounter, Performed", Test: "Laboratory Test, Performed" }

```

define "Left-outer-join Example":
["Encounter, Performed": "Outpatient"] Encounter
let Test: singleton from (["Laboratory Test, Performed": "Streptococcus Test"] LabTest
  where LabTest.resultDatetime during Encounter.relevantPeriod)
return { Encounter: Encounter, Test: Test }

```

Note, there is an open source project that allows you to translate CQL to SQL. It was a pilot project in the Healthe-Decisions initiative. It is available on the Clinical Quality Framework Repository. It’s a little outdated, but the structure is there.

You can have a native environment that runs SQL directly. There are vendor systems that can do this and three open source implementations of a SQL engine that runs SQL directly. On the GitHub Wiki, there is a community projects page that has links to all of those open source implementations.

</details>

<details>
  <summary><strong>Unions in ED Encounter Expression</strong>: In the ED encounter observation expression, can the union be used with both option 1 (use of an Encounter code to model observation) and option 2 (use of an Encounter facility location to model observation)? 

```

/*
O) As a different type of Encounter, separate from the Inpatient and Emergency Department encounters:
*/

define "Observation (Approach O)":
  ["Encounter, Performed": "Observation"]
  
/*
P) As a different location within the Inpatient Encounter:
*/

define "Observation (Approach P)":
  ["Encounter, Performed": "Encounter Inpatient"] E
    return E.facilityLocations L where L.code in "Observation"

/*    
NOTE: Observation beds are often scattered throughout the hospital and are not 
necessarily designated as observation beds

```
(Session 27 - 7/26/18)</summary>

* The “union” in this question is referring to the common use of unions to bring together encounters from different value sets in to a single expression for consideration. With option 1, because the observation status is determined by looking at a facility code, the encounter codes are still used in the way that they are now (i.e. to represent the type of encounter: inpatient, outpatient, etc.). With option 2, however, “Observation” is represented as another type of encounter, so you wouldn’t be able to distinguish other types of encounters within Observation. 

</details>