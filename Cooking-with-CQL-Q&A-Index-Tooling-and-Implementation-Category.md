### Each Q&A has the Cooking with CQL session number and date. For the most current and accurate information, please check the CQL Qs&As for a more recent answer to your question.

 

<details>
  <summary><strong>Hospitalization Function</strong>: Is the hospitalization function posted on the Wiki? Is Hospitalization function in a library on MAT 5.3 staging? (Session 16 - 11/30/17)</summary>

* Yes, it is. Specifically,  https://github.com/esacinc/CQL-Formatting-and-Usage-Wiki/blob/master/Source/Cooking%20With%20CQL/14/22_CMS72_HospitalizationApproach.cql#L58
In addition, the function is available as part of the MAT Global Common Functions library in the MAT.

</details>

<details>
  <summary><strong>Length of Stay Function</strong>: Can the Length of Stay function be included in the MAT tool? (Session 16 - 11/30/17)</summary>

* The ability to do this is currently in the MAT by creating a standalone CQL library and include this function within it and call it out as needed.

</details>

<details>
  <summary><strong>List of Values (LOV)</strong>: How is terminology maintained? For Example, List of Values (LOVs). (Session 20 - 11/30/17)</summary>

* Measure developers maintain and publish terminologies to the Value Set Authority Center (VSAC). They are distributed with measure definitions as part of the overall process. Those value sets are updated not just when the measures are published, but also periodically to capture additional terminology changes. 

</details>

<details>
  <summary><strong>List of Values (LOV)</strong>: How do I indicate a change version of the LOVs? (Session 20 - 11/30/17)</summary>

* The VSAC maintains the value set definitions including codes involved and versions of the terminology those codes came from, hence extensions are determined with versioning in mind. 

</details>

<details>
  <summary><strong>Sharing Measures</strong>: Can measures be shared to use as examples? (Session 12 - 3/16/17)</summary>

* Measures in the Measure Library can only be shared by the owner. However, users of the MAT can see all shared measures and look them up by title or CMS ID.

</details>

<details>
  <summary><strong>Source Code</strong>: Any source code implementing CQL? What programming language(s) are samples written in? (Session 20 - 11/30/17)</summary>

* The CQL specification defines the high level CQL grammar as well as the schema for Expression Logical Model (ELM). For source code, we have reference implementations in production use in the Measure Authoring Tool and Bonnie testing tool. The source code for the translator from CQL to ELM is available in the Clinical Quality Framework GitHub repository . For evaluation, a JavaScript CQL interpreter is used to evaluate the measures within the Bonnie testing tool. There is also a .NET-based framework that was built as part of the Heath eDecisions initiative. It is a little outdated but provides a general framework for language processing applications for ELM. 

</details>



