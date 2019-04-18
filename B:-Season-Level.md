Information about the **period of time (season/campaign)** during which archaeological research was conducted.

These fields should be defined as completely as possible at the time of the initial setup of ARCS for a project, but updates to these records will be possible whenever relevant metadata comes to light.

_SEASON dcterms:isPartOf PROJECT_

_SEASON dcterms:hasPart EXCAVATION - SURVEY_

_Or sometimes..._

_SEASON dcterms:hasPart RESOURCE_

[Link to the versioned cvs page for this metadata level](https://github.com/matrix-msu/ARCSCore/blob/master/ARCS_2_SeasonSchema.csv)

### Project Associator
**Data Type:** Associator | Label: None - not displayed

**Definition:** KORA identifier for the Project record that describes the overarching archaeological enterprise when this field research season took place.

### Title
**Data Type:** Text | Label: Title**

**Definition:** Title given to a particular physical configuration of the named project in an officially-defined short span of time.

### Type
**Data Type:** Multi-list | Label: Research Activity**

**Definition:** Particular type of season (e.g. session, excavation, study).

This fixed ARCS controlled vocabulary cannot be changed.

**Comments:** ARCS choices: Survey | Excavation | Study 

[Click here for full list of Isthmia terms.](https://docs.google.com/spreadsheets/d/1VdOipeBvhOLRHo69wfv-vMAhpDqRbDEsdOyqmxpOm8Y/edit#gid=1348179400)

### Director
**Data Type:** Multi-list | Label: Director(s)**

**Definition:** Person(s) who bear responsibility for the execution of the season.

Define local controlled vocabulary for each project.

**Comments:** Develop and maintain a project-specific list of standardized names or use resources like ORCID or FOAF for registries or dictionaries of consistent and unique names or IDs.

### Registrar
**Data Type:** Multi-list | Label: Registrar(s)

**Definition:** Person(s) in an official position responsible for accurately recording season data.

Define local controlled vocabulary for each project.

**Comments:** Develop and maintain a project-specific list of standardized names or use resources like ORCID or FOAF for registries or dictionaries of consistent and unique names or IDs.

### Sponsor
**Data Type:** Multi-list | Label: Sponsor(s)

**Definition:** Entity/entities supporting the season.

Define local controlled vocabulary for each project.

**Comments:** Develop and maintain a project-specific list of standardized names or use resources like ORCID or FOAF for registries or dictionaries of consistent and unique names or IDs.

### Contributor
**Data Type:** List | Label: Contributor(s)

**Definition:** Person who participated in the project during this particular season.

Define local controlled vocabulary for each project.

List only 1 name in this field. Use Contributor 2, Contributor 3… for other people who contributed to the Season.

Identify the role(s) this contributor played during this season in the Contributor Role field.

**Comments:** Develop and maintain a project-specific list of standardized names or use resources like ORCID or FOAF for registries or dictionaries of consistent and unique names or IDs.

Add additional Contributor and Contributor Role field pairs for more than 1 Contributor.

### Contributor Role
**Data Type:** Multi-list | Label: Contributor Role(s)

**Definition:** Part or roles played by person identified in Contributor field.

Define local controlled vocabulary for each project.

**Comments:** Isthmia choices: Photographer | Assistant Director | Field Director | Archivist | Conservator | Architect | Trench Supervisor | Excavator | Student Volunteer… 

[Click here for full list of Isthmia terms.](https://docs.google.com/spreadsheets/d/1VdOipeBvhOLRHo69wfv-vMAhpDqRbDEsdOyqmxpOm8Y/edit#gid=1348179400)

### Contributor/Contributor Role
**Data Type:** List/Multi-list | Label: N/A

**Definition:** Additional pairs of fields to accommodate the names and roles of other Contributors from this Season.

### Earliest Date
**Data Type:** Date | Label: Beginning of Season

**Definition:** Earliest date associated with project activity in this particular season, expressed in yyyy/mm/dd format.

### Latest Date
**Data Type:** Date | Label: End of Season

**Definition:** Latest date associated with project activity in this particular season, expressed in yyyy/mm/dd format.

### Terminus Ante Quem
**Data Type:** Date | Label: Earliest Cultural Activity

**Definition:** Date at which the project location studied in this season begins to exhibit evidence of human activity.

**Comments:** This field should be inclusive of data recorded on the EXCAVATION - SURVEY and ARCHIVAL OBJECT levels and also should be recorded at the PROJECT level.

### Terminus Post Quem
**Data Type:** Date | Label: Latest Cultural Activity

**Definition:** Date at which the project location studied in this season ceases to exhibit evidence of human activity.

### Description
**Data Type:** Text | Label: Description of Season Activity

**Definition:** Concise narrative outlining the season, its goals, duration, outputs, etc.

### Orphan
**Data Type:** List | Label: None - not displayed

**Definition:** Indicates that the Season record is not associated or linked to the appropriate Project record.

This fixed ARCS controlled vocabulary cannot be changed.

**Comments:** TRUE = Not associated to Project record

FALSE = Associated to appropriate Project record

### Project Name
**Data Type:** Text | Label: None - not displayed

**Definition:** Includes the name given to the project exactly as it is recorded in the Name field in the Project scheme. This will create a link between this Season record and the appropriate Project record it belongs to.

This is redundant data for batch upload of records.