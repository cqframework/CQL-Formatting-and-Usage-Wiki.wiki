# eCQM Known Issues

This document provides a listing of known issues relative to CQL-Based eCQM
support.
* [Measure Authoring Issues](https://github.com/esacinc/CQL-Formatting-and-Usage-Wiki/wiki/eCQM-Known-Issues/_edit#measure-authoring-issues)
  - [Terminology Versioning](https://github.com/esacinc/CQL-Formatting-and-Usage-Wiki/wiki/eCQM-Known-Issues/_edit#terminology-versioning)
  - [Composite Measures](https://github.com/esacinc/CQL-Formatting-and-Usage-Wiki/wiki/eCQM-Known-Issues/_edit#composite-measures)
  - [All or Nothing Scoring](https://github.com/esacinc/CQL-Formatting-and-Usage-Wiki/wiki/eCQM-Known-Issues/_edit#all-or-nothing-scoring)
  - [Opportunity Scoring](https://github.com/esacinc/CQL-Formatting-and-Usage-Wiki/wiki/eCQM-Known-Issues/_edit#opportunity-scoring)
  - [Patient-Level Linear Combination Scoring](https://github.com/esacinc/CQL-Formatting-and-Usage-Wiki/wiki/eCQM-Known-Issues/_edit#patient-level-linear-combination-scoring)
  - [Additional Composite Measure Support](https://github.com/esacinc/CQL-Formatting-and-Usage-Wiki/wiki/eCQM-Known-Issues/_edit#additional-composite-measure-support)
  - [Risk Adjustment Models](https://github.com/esacinc/CQL-Formatting-and-Usage-Wiki/wiki/eCQM-Known-Issues/_edit#risk-adjustment-models)
* [Tooling Issues](https://github.com/esacinc/CQL-Formatting-and-Usage-Wiki/wiki/eCQM-Known-Issues/_edit#tooling-issues)
  - [UCUM Validation](https://github.com/esacinc/CQL-Formatting-and-Usage-Wiki/wiki/eCQM-Known-Issues/_edit#ucum-validation)
  - [Tooling Improvements and Optimizations](https://github.com/esacinc/CQL-Formatting-and-Usage-Wiki/wiki/eCQM-Known-Issues/_edit#tooling-improvements-and-optimizations)
* [Standards Issues](https://github.com/esacinc/CQL-Formatting-and-Usage-Wiki/wiki/eCQM-Known-Issues/_edit#standards-issues)
  - [CQL Clarifications and Enhancements](https://github.com/esacinc/CQL-Formatting-and-Usage-Wiki/wiki/eCQM-Known-Issues/_edit#cql-clarifications-and-enhancements)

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

### Tooling Improvements and Optimizations

Many tooling issues identified during the 2018 AU cycle were addressed (including all critical issues), but there are still some non-critical issues outstanding. These items continue to be logged as issues in the CQL tooling repository and they are being addressed as part of the tooling maintenance process.

## Standards Issues

### CQL Clarifications and Enhancements

All critical items found during the 2018 AU cycle, as well as other comments that were submitted as part of the CQL STU were incorporated in an updated CQL specification that was balloted in May 2018. This ballot resulted in an updated CQL specification, version 1.3 (Release 1 STU 3) that is now published. Additional comments will be logged as STU comments during the STU period, which is currently through August 2019. These items will be discussed and resolved as part of the normal process of comment resolution for an HL7 standard within the stewarding work group (Clinical Decision Support). The current plan is to incorporate
these changes into a Normative ballot of CQL in May of 2019. Should the need arise, an STU update process can be applied to address any critical items prior to that Normative ballot.
