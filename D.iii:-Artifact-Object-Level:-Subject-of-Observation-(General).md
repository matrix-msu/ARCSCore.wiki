Information about the archeological item that is the **topic of study** in the archival document (i.e. topic or subject of the inventory card).

Fields D:34-D:44 broadly describe a generic Artifact or Structure that is the topic or subject of the archival resource.

While each individual project must determine for itself which field names and controlled vocabularies best suit its unique needs, at the very least, the 11 fields listed in this section (D:35-D:45) should be defined for each artifact or structure described in a resource in the ARCS system. In determining which additional fields should be used (D:46-D:65), each project is encouraged to follow as closely as possible the ArchaeoCore metadata schema.

_SUBJECT OF OBSERVATION - general dcterm:isPartOf RESOURCE_

_SUBJECT OF OBSERVATION - General includes SUBJECT OF OBSERVATION - Detailed_

[Link to the versioned cvs page for this metadata level](https://github.com/matrix-msu/ARCSCore/blob/master/ARCS_6_SubjectObservationSchema.csv)

### Pages Associator
**Data Type:** Associator | Label: Page ID with Topic Info

**Definition:** KORA identifier for the specific page of the Resource that this Subject of Observation record describes.

**Comments:** Subject of Observation record contains descriptions about 1 topic of study on 1 page of the original archival document.

### Resource Identifier
**Data Type:** Text | Label: None - not displayed

**Definition:** Unique identifier given to the original archival resource that has been scanned. This is the same as RESOURCE.Resource Identifier.

For Isthmia: resource dependent code that uniquely identifies a an artifact or archival document.

**Comments:** Use this field to create a direct reference to appropriate Archival Object Level RESOURCE record.

### Subject of Observation Associator
**Data Type:** Associator | Label: Other Records with Topic Info

**Definition:** KORA identifier for the Subject of Observations record(s) that describe the exact same artifact/structure.

**Comments:** Subject of Observation (SOO) records about the same artifact/structure will be linked together. Use this field to connect SOO records created for an inventory card and a photograph of the exact same coin. This link indicates that both records describe the exact same artifact, that is, the same coin is referenced in both the inventory card and in the photograph.

### Artifact - Structure Classification
**Data Type:** List [dcterms:subject] | Label: Artifact/Structure Classification

**Definition:** Specific category of artifact or structure according to a stated system.

Define local controlled vocabulary for each project.

**Comments:** Isthmia choices: Arretine | Black Figure | Candarli ...

[Click here for full list of Isthmia terms.](https://docs.google.com/spreadsheets/d/1VdOipeBvhOLRHo69wfv-vMAhpDqRbDEsdOyqmxpOm8Y/edit#gid=0)

### Artifact - Structure Type
**Data Type:** Multi-list [dcterms:subject] | Label: Artifact/Structure Type

**Definition:** Physical characteristic of artifact or structure.

Define local controlled vocabulary for each project.

**Comments:** Isthmia choices: Amphora | Antefix | Ashlar | Base ...

[Click here for full list of Isthmia terms.](https://docs.google.com/spreadsheets/d/1VdOipeBvhOLRHo69wfv-vMAhpDqRbDEsdOyqmxpOm8Y/edit#gid=0)

### Artifact - Structure Type Qualifier
**Data Type:** Text | Label: Type Qualifier

**Definition:** Common and/or published system according to which an Artifact - Structure Type has been determined.

### Artifact- Structure Material
**Data Type:** Multi-list [dcterms:subject] | Label: Artifact/Structurer Material*

**Definition:** Matter from which the artifact or structure has been produced.

Define local controlled vocabulary for each project.

**Comments:** Isthmia choices: Poros brick | Terracotta brick | Tile | White Marble...

[Click here for full list of Isthmia terms.](https://docs.google.com/spreadsheets/d/1VdOipeBvhOLRHo69wfv-vMAhpDqRbDEsdOyqmxpOm8Y/edit#gid=0)

### Artifact - Structure Technique
**Data Type:** Multi-list | Label: Manufacturing technique*

**Definition:** Manner of production of artifact or structure.

Define local controlled vocabulary for each project.

**Comments:** Isthmia choices: Chiseled | Drafted | Fired | Flaked ...

[Click here for full list of Isthmia terms.](https://docs.google.com/spreadsheets/d/1VdOipeBvhOLRHo69wfv-vMAhpDqRbDEsdOyqmxpOm8Y/edit#gid=0)

### Artifact - Structure Archaeological Culture

**Date Type:** Multi-list | Label: Associated Archaeological Culture
 
**Definition:** Recognizable and recurring assemblage of artifacts from a specific time and place. Thought to constitute the material remains of a particular past human society or group.

Define local controlled vocabulary for each project.

This field will most often have a 1-to-1 pairing with a Period identified in **Artifact - Structure Period** field.

**Comments:** ARCS recommends developing a useful controlled vocabulary based on terms defined in: Getty, Pleiades, or Open Context.

Repeat data in this field in the **PROJECT > Archaeological Culture** field.

### Artifact - Structure Period
**Data Type:** Multi-list [dcterms:temporal] | Label: Artifact/Structure Period*

**Definition:** Named, defined portion of time whose characteristics are represented in the artifact or structure.

Define local controlled vocabulary for each project.

**Comments:** Isthmia choices: Archaic | Byzantine | Classical | Early Bronze Age...

Isthmia uses PeriodO for this controlled vocabulary.

### Artifact - Structure Terminus Ante Quem
**Data Type:** Date | Label: Earliest Possible Date of Artifact/Structure*

**Definition:** Date(s) before which an artifact or structure could not have been produced.

**Comments:** Data in this field should be recorded at the PROJECT, SEASON, and EXCAVATION - SURVEY levels.

### Artifact - Structure Terminus Post Quem
**Data Type:** Date | Label: Latest Possible Date of Artifact/Structure*

**Definition:** Date(s) after which an artifact or structure could not have been produced.

### Orphan
**Data Type:** List | Label: None - not displayed

**Definition:** Indicates that the Subject of Observation record is not associated or linked to the appropriate Resource record.

**Comments:** ARCS choices: 

TRUE = Not associated to Resource record 

FALSE=Associated to appropriate Resource record