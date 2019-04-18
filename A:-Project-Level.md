Information about **the overarching archaeological enterprise**, including data that define the
project in the modern era and the project location in antiquity.

Define these fields as completely as possible at the time of the initial setup of ARCS for a project, but any relevant metadata omitted at this point can be entered for an individual resource and used to supplement/edit a field at a later time.

_PROJECT dcterms:hasPart SEASON_

[Link to the versioned cvs page for this metadata level](https://github.com/matrix-msu/ARCSCore/blob/master/ARCS_1_ProjectSchema.csv#L1)

##Name
**Data Type:** Text | Label: Name

**Definition:** Titles, identifying phrases, or names given to an archaeological space.

##Country
**Data Type:** List

**Definition:** A type of “nationality” field, though not in adjectival form; country refers to the modern name of the nation state in which the project is located.

**Comments:** For Isthmia: Pleiades

##Region
**Data Type:** List

**Definition:** Geographic area where the project is located (modern).

**Comments:** For Isthmia: Pleiades

##Modern Name
**Data Type:** List

**Definition:** The modern toponym of the geographic location of the project.

**Comments:** For Isthmia: Pleiades

##Location-Identifier
**Data Type:** Text

**Definition:** Systematically assigned alphanumeric code identifying project location, if applicable.

##Location-Identifier Scheme
**Data Type:** Text

**Definition:** Scheme used to generate identification code Location-Identifier, if applicable.

##Geolocation
**Data Type:** Multi-text

**Definition:** Coordinate pair(s) (latitude and longitude) that establishes a general location of project. 

**Formatting:** Latitude,Longitude for example: 41.255678,13.435335

**Comments:** Use [this site](http://www.latlong.net/) for latitude and longitude coordinates.
N.B. There is no space between the coordinate pair -- only a comma.

##Elevation
**Data Type:** Text

**Definition:** Highest and lowest recorded altitudes of the project location, expressed as a range in meters according to the WGS 84 system.

##Earliest Date
**Data Type:** Date

**Definition:** Earliest date associated with project activity, expressed in yyyy/mm/dd format.

##Latest Date
**Data Type:** Date

**Definition:** Latest date associated with project activity, expressed in yyyy/mm/dd format.

##Records Archive
**Data Type:** Multi-list

**Definition:** Location(s) of project documentation and records. Uniform name of the physical repository or repositories with full address.

**Comments:** This field will also include information recorded in RESOURCE.Repository field and ARTIFACT- STRUCTURE.Repository.

##Persistent Name
**Data Type:** Text

**Definition:** Name by which the location of the project is traditionally known. 

##Complex Title
**Data Type:** Text

**Definition:** The name of the complex of which the project is a part, if applicable.

**Comments:** Example: The Ohio State University Excavations at Isthmia.

##Terminus Ante Quem
**Data Type:** Date

**Definition:** Date at which the project location begins to exhibit evidence of human activity.

**Comments:** This field should be inclusive of data recorded on the SEASON, EXCAVATION - SURVEY, and ARCHIVAL OBJECT levels.

##Terminus Post Quem
**Data Type:** Date

**Definition:** Date at which the project location ceases to exhibit evidence of human activity.

##Period
**Data Type:** Multi-list

**Definition:** Term that identifies the named, defined period(s) whose characteristics are represented in the project location.

**Comments:** PeriodO - Each ARCS project will connect with PeriodO to make sure the period, like "Classical" or "Roman" is appropriately defined.

##Archaeological Culture
**Data Type:** Multi-list

**Definition:** Recognizable and recurring assemblage of artifacts from a specific time and place. Thought to constitute the material remains of a particular past human society or group.

**Comments:** Figure out useful controlled vocabulary or define local vocabulary based on: Getty / Pleiades / Open Context.

This field should be inclusive of data recorded in **RESOURCE > Archaeological Culture**.

##Description
**Data Type:** Text

**Definition:** Concise narrative outlining the project, its goals, duration, etc.

**Comments:** Other areas to cover might include: Feature(s): Identifiable features that are physically attached in an integral way to the project location; natural or created by human activity. Topography: Description of the general surface features of the project location. Transformation: Description of the anthropogenic alterations to the project location.

##Brief Description
**Data Type:** Text

**Definition:** Two sentence narrative describing the project. Will appear on the home page of the public site.

##Permitting Heritage Body
**Data Type:** Multi-list

**Definition:** Name of the heritage body granting permission for project.