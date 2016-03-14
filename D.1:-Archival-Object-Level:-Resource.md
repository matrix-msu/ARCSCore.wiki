Information about **1 archival object** (document, map, photograph, etc.) created during the archaeological field research process.

Subject of Observation records (see below) linked or associated to a record in this scheme will define the topic or subject of the original document.

_RESOURCE dcterm:isPartOf EXCAVATION - SURVEY_

_But sometimes_

_RESOURCE dcterm:isPartOf SEASON (for surface finds)_

_RESOURCE dcterms:hasPart PAGES_

[Link to the versioned cvs page for this metadata level](https://github.com/matrix-msu/ARCSCore/blob/master/ARCS_4_ResourceSchema.csv)

##Excavation - Survey Associator
**Data Type:** Associator

**Definition:** KORA identifier for the Excavation - Survey record that describes the field data collection unit when the archival object described in this Resource record was found.

##Season Associator
**Data Type:** Associator

**Definition:** KORA identifier for the Season record that describes the period of time (season/campaign) when the archival object described in this Resource record was found.

**Comments:**  Only use for Resources like surface finds that are not tied to an Excavation - Survey.
 
##Resource Identifier
**Data Type:** Text [dcterms:identifier]

**Definition:** Unambiguous reference to a resource within a given context.

**Comments:** For Isthmia: resource dependent code that uniquely identifies an artifact or archival document.

This code will be repeated in PAGES and SUBJECT OF OBSERVATION records.

For more information about the coding structure at Isthmia, consult the lengthy explanation [here.](https://docs.google.com/do cument/d/18W- KmLBZolxaQ3_j9DV5TJB oraFCL8qFDGZ6kr1MBiM/ edit?usp=sharing)

##Type
**Data Type:** List [dcterms:format]

**Definition:** Classification of an original archival document that has been digitized (e.g. drawing, photograph, report, etc.).

**Comments:** Define local controlled vocabulary for each project.

Isthmia choices: Notebook | Inventory card | Photograph | Plan or elevation | Drawing | Report | Photographic Negative...

[Click here for full list of Isthmia terms.](https://docs.google.com/a/ msu.edu/spreadsheets/d/1 VdOipeBvhOLRHo69wfv- vMAhpDqRbDEsdOyqmxp Om8Y/edit?usp=sharing)

##Title
**Data Type:** Text [dcterms:title]

**Definition:** Titles, identifying phrases, or names given to an original archival document that has been digitized.

**Comments:** Use only for titled pieces. ARCS will NOT use an invented or created title for untitled resources.

##Sub-title
**Data Type:** Text [dcterms:alternative]

**Definition:** Subordinate title that provides additional information about the contents of original archival document that has been digitized.

##Creator
**Data Type:** Multi-list [dcterms:creator]

**Definition:** Name or other unique identification of a known person or persons who created an original archival document that has been digitized.

**Comments:** Develop and maintain a project-specific list of standardized name or use resources like ORCID or FOAF for registries or dictionaries of consistent and unique names.

##Creator Role
**Data Type:** Multi-list

**Definition:** Part played by resource creator.

**Comments:** Define local controlled vocabulary for each project.

Role must be ordered appropriately to correspond with person identified in "Creator" field.

If the same Creator played more than one role (i.e. a Photographer who was also a Student Volunteer), record the name of the person twice in the Creator field and make sure both Creator Role terms are included in this field and ordered to correctly align with the appropriate person identified in Creator.

Isthmia choices: Photographer | Director | Assistant Director | Field Director | Archivist | Conservator | Architect | Trench Supervisor | Excavator ...

[Click here for full list of Isthmia terms.](https://docs.google.com/a/ msu.edu/spreadsheets/d/1 VdOipeBvhOLRHo69wfv- vMAhpDqRbDEsdOyqmxp Om8Y/edit?usp=sharing)

##Earliest Date
**Data Type:** Date [dcterms:created]

**Definition:** Earliest production date of an original archival document that has been digitized, expressed in yyyy/mm/dd format.

**Comments:** Recommended best practice is to use an encoding scheme, such as the W3CDTF profile of ISO 8601 [W3CDTF]

##Latest Date
**Data Type:** 

**Definition:** 

**Comments:** 

##Dimensions
**Data Type:** 

**Definition:** 

**Comments:** 

##Language
**Data Type:** 

**Definition:** 

**Comments:** 

##Description
**Data Type:** 

**Definition:** 

**Comments:** 

##Pages
**Data Type:** 

**Definition:** 

**Comments:** 

##Condition
**Data Type:** 

**Definition:** 

**Comments:** 

##Rights
**Data Type:** 

**Definition:** 

**Comments:** 

##Rights Holder
**Data Type:** 

**Definition:** 

**Comments:** 

##Access Level
**Data Type:** 

**Definition:** 

**Comments:** 

##Repository
**Data Type:** 

**Definition:** 

**Comments:** 

##Accession Number
**Data Type:** 

**Definition:** 

**Comments:** 
