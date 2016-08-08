Information about 1 **field data collection unit** when archaeological research was conducted.

These fields should be defined as completely as possible at the time of the initial setup of ARCS for a project, updates to these records will be possible whenever relevant metadata comes to light.

_EXCAVATION - SURVEY dcterm:isPartOf SEASON_

_EXCAVATION - SURVEY dcterms:hasPart RESOURCE_

[Link to the versioned cvs page for this metadata level](https://github.com/matrix-msu/ARCSCore/blob/master/ARCS_3_Excavation-SurveySchema.csv)

##Season Associator
**Data Type:** Associator

**Definition:** KORA identifier for the Season record that describes the period of time (season/campaign) during which this Excavation - Survey took place.

##Name
**Data Type:** Text

**Definition:** Spatial section composed of material items and features, within codes developed for the project.

**Comments:** Use a consistent format for representing the Unit Name, Unit Number, Sub-unit Number, for example Name - # - #.

For Isthmia: YY-XXX-NN where YY is 2-digit code for year of excavation, XXX is 2 or 3 letter code for location, and NN is the number of the trench.

##Type
**Data Type:** List

**Definition:** Type of excavation or survey (e.g. open area, test trench, intensive).

**Comments:** Define local controlled vocabulary for each project. 

Isthmia choices: Trench | Survey | Study ...

[Click here for full list of Isthmia terms.](https://docs.google.com/spreadsheets/d/1VdOipeBvhOLRHo69wfv-vMAhpDqRbDEsdOyqmxpOm8Y/edit#gid=1348179400)

##Supervisor
**Data Type:** Multi-list

**Definition:** Person(s) who directly supervised the excavation or survey of a spatial section.

**Comments:** Develop and maintain a project-specific list of standardized name or use resources like ORCID or FOAF for registries or dictionaries of consistent and unique names.

##Earliest Date
**Data Type:** Date

**Definition:** Earliest date associated with project activity for this particular excavation/survey, expressed in yyyy/mm/dd format.

##Latest Date
**Data Type:** Date

**Definition:** Latest date associated with project activity for this particular excavation/survey, expressed in yyyy/mm/dd format.

##Terminus Ante Quem
**Data Type:** Date

**Definition:** Date at which the excavation/survey unit begins to exhibit evidence of human activity.

**Comments:** This field should be inclusive of data recorded on the ARCHIVAL OBJECT level and also should be recorded at the PROJECT and SEASON levels.

##Terminus Post Quem
**Data Type:** Date

**Definition:** Date at which the excavation/survey unit ceases to exhibit evidence of human activity.

##Excavation Stratigraphy
**Data Type:** Text

**Definition:** Concise narrative description of the successive levels of excavated material.

##Survey Conditions
**Data Type:** Text

**Definition:** Concise narrative description of the condition of the surveyed area (e.g. terrain, ground cover).

##Post Dispositional Transformation
**Data Type:** Text

**Definition:** Concise narrative description of anthropogenic alterations to the excavation / survey unit.

##Orphan
**Data Type:** List

**Definition:** Indicates that the Excavation - Survey record is not associated or linked to the appropriate Season record. 

**Comments:** TRUE = Not associated to Season record 

FALSE = Associated to appropriate Season record

##Season Title
**Data Type:** Text

**Definition:** Includes the name given to the season exactly as it is recorded in the Title field in the Season scheme. This will create a link between this Excavation - Survey record and the appropriate Season record it belongs to.

**Comments:** This is redundant data for batch upload of records.