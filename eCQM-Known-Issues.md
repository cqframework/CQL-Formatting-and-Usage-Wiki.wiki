# eCQM Known Issues

This document provides a listing of known issues relative to CQL-Based eCQM
support.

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
binding for measures authored in 2018 should be done using the same
mechanisms used now for the QDM-Based measures.

### Composite Measures

The base specifications, including CQL, HQMF, and the CQL-Based HQMF IG all
support the definition of composite measures using scoring methods of
“Opportunity”, “Linear”, “Weighted”, and “All-or-none”. However, there is
additional work to be done to determine exactly how each of those scoring
methods can be used with component measures. Specifically, guidance needs
to be established around whether and how measures with different scoring
methods (e.g. proportion vs ratio vs continuous variable) can be used in a
composite measure. In addition, a new composite scoring method of
‘patient-based linear’ is being considered by Mathematica and NCQA.

The current plan to address this is to work with measure developers and the
MAT team to provide this guidance as quickly as possible for potential
support of composite measures following the 2018 AU cycle.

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
measures. Suitable open-source validation tooling exists, but there was not
time to incorporate that tooling into the CQL-to-ELM translator prior to
the production release. The current plan is to add UCUM validation to at
least the CQL-to-ELM translator as part of a post-production release.
Guidance for using appropriate UCUM units is currently provided as part of
the MAT and Bonnie tooling, but additional UCUM validation would improve
measure developers’ ability to use new UCUM units within measure
definitions.

### Tooling Improvements and Optimizations

During the course of testing and implementation of CQL-Based eCQMs, several
non-critical issues as well as opportunities for performance improvement
were identified. These items are logged as issues in the CQL tooling
repository, and a process is in place to work through those post-production
and coordinate incorporating the new functionality into the tooling.

## Standards Issues

### CQL Clarifications and Enhancements

During the course of testing and implementation of CQL-Based eCQMs, several
non-critical clarifications as well as potential enhancements to CQL were
identifier. These items are all logged as STU comments on the HL7 CQL STU
page. These items will be discussed and resolved as part of the normal
process of comment resolution for an HL7 standard within the stewarding
work group (Clinical Decision Support). The current plan is to incorporate
these changes into a Normative ballot of CQL in May of 2018. Should the
need arise, an STU update process can be applied to address any critical
items prior to that Normative ballot.
