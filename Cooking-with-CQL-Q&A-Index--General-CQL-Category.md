# General CQL Q&A from Cooking with CQL Sessions

<span style="color: red;">Session 25- 5/31/18</span>

<details>
  <summary><strong>Databases in CQL</strong>: How do we actually use CQL against a database to generate results? Is this just another way to express measure functions, or does it run somewhere? (Session 25 - 5/31/18)</summary>

* CQL is designed to enable the description and distribution of eCQMs, but it also can be a basis for evaluation. There are at least two open source engine implementations of CQL that will actually evaluate the measures and supporting logic. 

</details>

<span style="color: red;">Session 20 - 11/30/17</span>

<details>
  <summary><strong>Drools</strong>: Is there any sample available for CQL to DRL (drools) conversion? (Session 20 - 11/30/17)</summary>

* There are no publicly available examples. However, a pilot in the Clinical Quality Framework initiative built a translator from CQL to Drools.

</details>

### Session 14 - 5/18/17

<details>
  <summary><strong>Encounter</strong>: Where is the encounter defined in the Hospitalization function? (Session 14 - 5/18/17)</summary>

* The encounter is passed as an argument to the function, so the logic operates on whatever encounter is passed in.

</details>

### Session 12 - 3/16/17

<details>
  <summary><strong>authorDatetime</strong>: For medication order, is authorDatetime a timestamp or is it a period? (Session 12 - 3/16/17)</summary>

* authorDatetime is a single timestamp, the time when the record was authored.

</details>

<details>
  <summary><strong>relevant Period</strong>: To compare a timestamp and relevant Period, is the comparison based on the start or end of the period? (Session 12 - 3/16/17)</summary>

* It depends whether you are asking for a before or after relationship. If you say, “timestamp before period”, then it’s based on the start of the period, but if you say, “timestamp after period”, then it’s based on the end of the period.

</details>

* Session 9 - 11/17/16

<details>
  <summary><strong>Comments</strong>: Will comments be included for reference when Bryn posts updated measure examples to the WIKI? (Session 9 - 11/17/16)</summary>

* Yes, the comments will be included in the updated examples.

</details>

* Session 3 - 6/8/16

<details>
  <summary><strong>Benefits of CQL</strong>: What is the driving benefit of CQL in eCQMs and does it justify extensive vendor resources to re-write parsing tools?] (Session 3 - 6/8/16)</summary>

* CQL implementation is designed to address many of the issues encountered with previous eCQL specifications (using QDM-logic). It allows for increased precision (reduced ambiguities) and improved specificity, provides the ability to share between decision support rule and quality measures, and improves the ease of building language processing applications. CQL-based eCQMs are intended to provide as much opportunity for automated interpretation as possible. QDM-based logic measures have often been manually translated for implementation, which results in ongoing costs as measure specifications are updated annually. While programmatic implementation and interpretation of CQL-based eCQMs has an initial cost, that cost is then significantly reduced for ongoing maintenance, as systems will only have to ingest any updated specifications. 

Learn more about the Benefits of CQL here (https://ecqi.healthit.gov/system/files/Benefits_of_CQL_Updated_1.15.2018_508.pdf)

</details>

<details>
  <summary><strong>CQL Author's Guide</strong>: Is the CQL Author's guide part of the HL7 documentation? Or where can this be accessed? (Session 3 - 6/8/16)</summary>

* Yes, it's part of the CQL specification available on the HL7 site 
Link: http://www.hl7.org/implement/standards/product_brief.cfm?product_id=400

</details>

<details>
  <summary><strong>CQL Implementation</strong>: Do you see CQL implementation impacting how vendors write their code to extract the data elements? (Session 3 - 6/8/16)</summary>

* It depends on the degree to which vendor’s existing code evaluates logic. In QDM, the data elements and the logic to write queries with them are specified together, making a clean separation between those two functions difficult, and preventing them from evolving at different rates. A primary design goal of CQL is to enable that separation at the specification level, and the reason for the approach taken of moving only the logic portion to CQL while retaining the QDM data model representation was to allow vendors to pivot their architectures as well. If a given architecture already drew a line between the data access layer and the logic evaluation, that architecture will be less impacted by this change than one that implemented the logic and retrieval together.

</details>
<details>
  <summary><strong>CQL vs Other Query Languages</strong>: How does CQL simplify more than other traditional query languages? (Session 3 - 6/8/16)</summary>

* CQL has dedicated constructs for the clinical domain, native support for intervals, and high-level phrasing around temporal relationships. This allows for as close to natural language expressions as possible without ambiguity.

</details>

<details>
  <summary><strong>Definition of Library</strong>: What is a library? Does it import something from another measure? (Session 3 - 6/8/16)</summary>

* A CQL library is text document (.cql, .xml, and .json) that contains CQL expressions, definitions, functions and other declarations that can be used across measures. Each eCQM contains a primary library that defines the criteria used by the populations of the measure. The HQMF document references this library and defines the populations by identifying which expressions in the CQL library define each population (e.g., Inpatient Encounter, terminologies, etc.). Measures may include references to a shared library, which can be either referenced throughout a single measure or across different measures (and even clinical decision support rules) to share definitions and functions like "Hospitalization". This library sharing minimizes efforts both with measure implementation and development.

</details>

<details>
  <summary><strong>Drools</strong>: How does CQL compare to DROOLS and is there any sample available for CQL to DRL (drools) conversion? (Session 3 - 6/8/16)</summary>

* DROOLS is a production rule language, whereas CQL is a functional language designed for expressing queries. Translators have been written to translate CQL to DROOLS, but they are not open source. Tooling exists to aid the translation of CQL to any target format in both the Java and .NET platforms. There are no publicly available examples. However, a pilot in the Clinical Quality Framework initiative built a translator from CQL to Drools.

</details>

<details>
  <summary><strong>Goal of CQL</strong>: Was the goal of CQL to encourage modularity for re-usability? (Session 3 - 6/8/16)</summary>

* Reusability was part of the goal, but also for ease in implementation. CQL's use of libraries enables sharing of logic expressions, definitions, functions and other declarations between different measures and clinical decision support rules, and provides the same language for data from different models.

</details>

<details>
  <summary><strong>Multi-source Example</strong>: In the multi-source example shown in slide 23, what is the result type?
The query in question is:

```
define "Emergency Department Encounters":["Encounter, Performed": "Emergency Department Visit"] ED
with "Inpatient Encounters" E such that ED.dischargeDateTime 1 hour or less before E.admissionDateTime
```
(Session 3 - 6/8/16)</summary>

* The “with” and “without” operations in CQL do not change the result type of the query, so it remains "Encounter, Performed". These operators only filter the results based on the presence or absence of a related record (using the “such that” criteria to determine existence). They are equivalent to “semijoin” and “semiminus” in a relational query language.

</details>

<details>
  <summary><strong>Purpose of Library</strong>: What's the purpose of the library here? Is this something you're creating for reuse in other measures? (Session 3 - 6/8/16)</summary>

* Measures may include references to a shared library, which can be either referenced throughout a single measure or across different measures (and even clinical decision support rules) to share definitions and functions like "Hospitalization". This library sharing minimizes efforts both with measure implementation and development.

For more information on libraries, refer to the Using Libraries to Shared Logic section of the CQL Implementation Guide (http://www.hl7.org/implement/standards/product_brief.cfm?product_id=400)

There are also at least two open source engine implementations of CQL that evaluate the measures and supporting logic.

JavaScript Open Source Engine:
https://github.com/cqframework/cql-execution

Java Open Source Engine:
https://github.com/dbcg/cql_engine

</details>

<details>
  <summary><strong>Temporal Operators</strong>: Where can I find more detailed description on the temporal operators used by CQL? (Session 3 - 6/8/16)</summary>

* The Clinical Quality Language Specification, available from HL7, has a complete description of all the operations and functions available in CQL. For the temporal operators specifically, section 2.5.5 of the Clinical Quality Language Specification provides a discussion of the available operators, and sections 9.8 and 9.9 of the reference define detailed semantics.
Link: http://www.hl7.org/implement/standards/product_brief.cfm?product_id=400

</details>
