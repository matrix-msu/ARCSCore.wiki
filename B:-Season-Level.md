Information about the **period of time (season/campaign)** during which archaeological research was conducted.

These fields should be defined as completely as possible at the time of the initial setup of ARCS for a project, but updates to these records will be possible whenever relevant metadata comes to light.

_SEASON dcterms:isPartOf PROJECT_

_SEASON dcterms:hasPart EXCAVATION - SURVEY_

_Or sometimes..._

_SEASON dcterms:hasPart RESOURCE_

[Link to the versioned cvs page for this metadata level](https://github.com/matrix-msu/ARCSCore/blob/master/ARCS_2_SeasonSchema.csv)

##Project Associator
**Data Type:** Associator

**Definition:** KORA identifier for the Project record that describes the overarching archaeological enterprise when this field research season took place.

##Title
**Data Type:** Text

**Definition:** Title given to a particular physical configuration of the named project in an officially-defined short span of time.

##Type
**Data Type:** Multi-list

**Definition:** Particular type of season (e.g. session, excavation, study).

**Comments:** Define local controlled vocabulary for each project. 

Isthmia choices: Survey | Excavation | Study

[Click here for full list of Isthmia terms.](https://docs.google.com/spreadsheets/d/1VdOipeBvhOLRHo69wfv-vMAhpDqRbDEsdOyqmxpOm8Y/edit#gid=805984711)

##Director
**Data Type:** Multi-list

**Definition:** Person(s) who bear(s) responsibility for the execution of the season.

**Comments:** Develop and maintain a project-specific list of standardized name or use resources like ORCID or FOAF for registries or dictionaries of consistent and unique names.

##Registrar
**Data Type:** Multi-list

**Definition:** Person(s) in an official position responsible for accurately recording season data.

**Comments:** Develop and maintain a project-specific list of standardized name or use resources like ORCID or FOAF for registries or dictionaries of consistent and unique names.

##Sponsor
**Data Type:** Multi-list

**Definition:** Entity/entities supporting the season.

**Comments:** Develop and maintain a project-specific list of standardized name or use resources like ORCID or FOAF for registries or dictionaries of consistent and unique names.

##Contributor
**Data Type:** List

**Definition:** Person who participated in the project during this particular season.

**Comments:** Develop and maintain a project-specific list of standardized name or use resources like ORCID or FOAF for registries or dictionaries of consistent and unique names.

Identify the role(s) this contributor played during this season in the Contributor Role field.

Add additional Contributor and Contributor Role field pairs for more than 1 Contributor.

List only 1 name in this field. Use Contributor 2, Contributor 3… for other people who contributed to the Season.

##Contributor Role
**Data Type:** Multi-list

**Definition:** Part or roles played by person identified in Contributor field.

**Comments:** Define local controlled vocabulary for each project. 

Isthmia choices: Photographer | Assistant Director | Field Director | Archivist | Conservator | Architect | Trench Supervisor | Excavator | Student Volunteer

[Click here for full list of Isthmia terms:](https://docs.google.com/spreadsheets/d/1VdOipeBvhOLRHo69wfv-vMAhpDqRbDEsdOyqmxpOm8Y/edit#gid=805984711)

##Contributor/Contributor Role
**Data Type:** List/Multi-list

**Definition:** Additional pairs of fields to accommodate the names and roles of other Contributors from this Season.

##Earliest Date
**Data Type:** Date

**Definition:** Earliest date associated with project activity in this particular season, expressed in yyyy/mm/dd format.

##Latest Date
**Data Type:** Date

**Definition:** Latest date associated with project activity in this particular season, expressed in yyyy/mm/dd format.

##Terminus Ante Quem
**Data Type:** Date

**Definition:** Date at which the project location studied in this season begins to exhibit evidence of human activity.

**Comments:** This field should be inclusive of data recorded on the EXCAVATION - SURVEY and ARCHIVAL OBJECT levels and also should be recorded at the PROJECT level.

##Terminus Post Quem
**Data Type:** Date

**Definition:** Date at which the project location studied in this season ceases to exhibit evidence of human activity.

##Description
**Data Type:** Text

**Definition:** Concise narrative outlining the season, its goals, duration, outputs, etc.

##Orphan
**Data Type:** List

**Definition:** Indicates that the Season record is not associated or linked to the appropriate Project record.

**Comments:** TRUE = Not associated to Project record

FALSE = Associated to appropriate Project record

##Project Name
**Data Type:** Text

**Definition:** Includes the name given to the project exactly as it is recorded in the Name field in the Project scheme. This will create a link between this Season record and the appropriate Project record it belongs to.

**Comments:** This is redundant data for batch upload of records.