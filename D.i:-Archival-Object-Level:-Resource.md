Information about **1 archival object** (document, map, photograph, etc.) created during the archaeological field research process.

Subject of Observation records linked or associated to a record in this scheme will define the topic or subject of the original document.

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

[Click here for full list of Isthmia terms.](https://docs.google.com/spreadsheets/d/1VdOipeBvhOLRHo69wfv-vMAhpDqRbDEsdOyqmxpOm8Y/edit#gid=956026279)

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

[Click here for full list of Isthmia terms.](https://docs.google.com/spreadsheets/d/1VdOipeBvhOLRHo69wfv-vMAhpDqRbDEsdOyqmxpOm8Y/edit#gid=956026279)

##Earliest Date
**Data Type:** Date [dcterms:created]

**Definition:** Earliest production date of an original archival document that has been digitized, expressed in yyyy/mm/dd format.

**Comments:** Recommended best practice is to use an encoding scheme, such as the W3CDTF profile of ISO 8601 [W3CDTF]

##Latest Date
**Data Type:** Date [dcterms:created]

**Definition:** Latest date for the creation of an original archival document that has been digitized, expressed in yyyy/mm/dd format.

**Comments:** This is used for archival documents created during a span of time, for example field notebooks.

##Dimensions
**Data Type:** Multi-text [dcterms:extent]

**Definition:** Measured size of an original archival document that has been digitized.

**Comments:** For Isthmia: Measurements for photographs, slides, negatives, maps and books are in meters written as whole numbers or decimal fractions to the nearest millimeter.

Required format: Type of measurement: numerical value unit of measurement

_For example:_

_Length: 0.279 m_

_Width: 0.216 m_

Document project specific guidelines for recording information in this field.

For recommendations to standardize and document approach to this field, click [here.](https://docs.google.com/do cument/d/1MYZkYRpIVnD_SVCgFvuHsu1Df- RPziPdHs5Ufzqs9F8/edit? usp=sharing)

##Language
**Data Type:** Multi-list [dcterms:language]

**Definition:** Language(s) of the resource itself.

**Comments:** Recommended best practice is to use a controlled vocabulary.

Isthmia choices: English | Greek...

[Click here for full list of Isthmia terms.](https://docs.google.com/spreadsheets/d/1VdOipeBvhOLRHo69wfv-vMAhpDqRbDEsdOyqmxpOm8Y/edit#gid=956026279)

##Description
**Data Type:** Text [dcterms:description]

**Definition:** Characteristics of an original archival document that has been digitized.

##Transcription
**Date Type:** Text [not DC]

**Definition:** Typed representation of words written in and/or on the document or resource.  

**Comments:** Will not display on the frontend

##Pages
**Data Type:** Text

**Definition:** Number of pages in the document or resource.

**Comments:** Use numeric expression only.

Use for all resources in repository including documents, images, maps, and photographs.

##Condition
**Data Type:** List

**Definition:** Description of current physical state of original archival document that has been digitized.

**Comments:** Choices: Good | Fair | Poor...

[Click here for full list of Isthmia terms.](https://docs.google.com/spreadsheets/d/1VdOipeBvhOLRHo69wfv-vMAhpDqRbDEsdOyqmxpOm8Y/edit#gid=956026279)

##Rights
**Data Type:** Text [dcterms:rights]

**Definition:** Information about rights management; may include copyright and other intellectual property statements required for use regarding the resource and/or its associated electronic file.

**Comments:** For Isthmia use the following CC license:
Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)

##Rights Holder
**Data Type:** Multi-list [dcterms:rightsHolder]

**Definition:** Person or organization owning or managing rights over the resource.

##Permissions
**Data Type:** List

**Definition:** Defines record-viewing privileges; specifies the type of user who can access this Resource record. 

**Comments:** Options: 
Public [open web];
Member [logged into ARCS];
Special [designated by Admin; based on ARCS username]

"Special" usernames are included in "Special Permissions" field of Resource record. ARCS Admin designates "Special Permission" users.

[Click here for full list of Isthmia terms.](https://docs.google.com/a/msu.edu/spreadsheets/d/1VdOipeBvhOLRHo69wfv-vMAhpDqRbDEsdOyqmxpOm8Y/edit?usp=sharing)

##Special User
**Data Type:** Text

**Definition:** Information about the person or people who have rights to access/view record and related metadata and digital files.

**Comments:** ARCS Admin designates "Special Permission" users.

Required Format: Username | Username. Use " | " (SpacePipeSpace) between Usernames.

##Repository
**Data Type:** List [dcterms:source]

**Definition:** The name of the repository that is currently responsible for the resource including general institutional address (state/region, country).

**Comments:** Repeat info in this field in the PROJECT.Records Archive field.

##Accession Number
**Data Type:** Text [dcterms:source]

**Definition:** Any unique identifiers assigned to an original archival document that has been digitized by the current or last known repository.

##Orphan
**Data Type:** List

**Definition:** Indicates that the Resource record is not associated or linked to the appropriate Excavation - Survey or Season record. 

**Comments:** TRUE = Not associated to Excavation - Survey or Season record 

FALSE = Associated to appropriate Excavation - Survey or Season record

##Excavation - Survey Name
**Data Type:** Text

**Definition:** Includes the name given to the excavation or survey exactly as it is recorded in the Name field in the Excavation - Survey scheme. This will create a link between this Resource record and the appropriate Excavation - Survey record it belongs to.

**Comments:** This is redundant data for batch upload of records.

##Season Title
**Data Type:** Text

**Definition:** Includes the name given to the season exactly as it is recorded in the Title field in the Season scheme. This will create a link between this Resource record and the appropriate Season record it belongs to.

**Comments:** This is redundant data for batch upload of records.

Only use for a Resource like surface finds that are not tied to an Excavation - Survey.