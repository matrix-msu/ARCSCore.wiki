Technical and organizational information about a **single scanned page** of the digitized archival document.

_PAGES dcterm:isPartOf RESOURCE_

[Link to the versioned cvs page for this metadata level](https://github.com/matrix-msu/ARCSCore/blob/master/ARCS_5_PagesSchema.csv)

### Resource Associator
**Data Type:** Associator | Label: None - not displayed

**Definition:** KORA identifier for the Resource record that this Pages record is part of.

**Comments:** This Pages record contains a digital file and technical metadata for 1 scanned page of the referenced Resource.

### Resource Identifier
**Data Type:** Text | Label: None - not displayed

**Definition:** Unique identifier given to the original archival resource that has been scanned. This is the same as RESOURCE.Resource Identifier.

For Isthmia: resource dependent code that uniquely identifies an artifact or archival document.

**Comments:** Use this field to create a direct reference to appropriate Archival Object Level RESOURCE record.

### Format
**Data Type:** List [dcterms:format] | Label: None - not displayed

**Definition:** Digital or electronic format of the access or distribution file of the resource.

This fixed ARCS vocabulary cannot be changed.

Internet Media Types [MIME].

**Comments:** ARCS choice: jpeg

[Click here for full list of Isthmia terms.](https://docs.google.com/spreadsheets/d/1VdOipeBvhOLRHo69wfv-vMAhpDqRbDEsdOyqmxpOm8Y/edit#gid=1898732664)

### Type
**Data Type:** List [dcterms:type] | Label: Type**

**Definition:** Broad term describing the nature or genre of digital file.

This fixed ARCS controlled vocabulary cannot be changed.

DCMI Type Vocabulary (DCMITYPE)

**Comments:** ARCS choices:

StillImage = Static visual representation other than text (used for drawings, plans, maps)

Text = Consisting primary of words for reading

[Click here for full list of Isthmia terms.](https://docs.google.com/spreadsheets/d/1VdOipeBvhOLRHo69wfv-vMAhpDqRbDEsdOyqmxpOm8Y/edit#gid=1898732664)

### Page Identifier
**Data Type:** Text [dcterms:identifier] | Label: None - not displayed

**Definition:** Unique numeric or alphanumeric identification.

Alpha/numeric character string of file name for page including file extension.

### Scan Number
**Data Type:** Text | Label: None - not displayed

**Definition:** Number indicating the scan sequence for a resource.

Begin sequence with 1, for the first scan of resource, followed by 2, 3, and 4... for subsequent scans.

Scan Number is used to display image files associated to the original Archival Object RESOURCE in the correct order on the website. Scan Number does not record the actual page number of a book, for example.

### Image Upload
**Data Type:** File | Label: None - not displayed

**Definition:** Upload jpeg image file of scanned archival document.

### Scan Specifications
**Data Type:** Text | Label: None - not displayed

**Definition:** Description of the dimensions, resolution, type of digitization and any other information pertinent to the creation of the electronic file.

**Recommended data and format:**

Bit-depth (e.g., 8-bit, 16-bit, 24-bit, etc.)

color mode (e.g., RGB, CMYK, or grayscale)

resolution (pixels per inch.)

**For example:**

_24 bit RGB mode - 400 PPI_

_8-bit grayscale mode - 400 PPI_

### Scan Equipment
**Data Type:** Text | Label: None - not displayed

**Definition:** Name or other unique identifier of the device used to create an electronic file.

Recommended data: Scanner or digital camera brand, name, and model number; software name and version.

### Scan Date
**Data Type:** Date [dcterms:created] | Label: Date Resource Scanned**

**Definition:** Production date of the electronic file, expressed in yyyy/mm/dd format.

Date archival resource scanned

### Scan Creator
**Data Type:** Date [dcterms:creator] | Label: Creator of Scanned Resource**

**Definition:** Name or other unique identification of a known person responsible for the creation of the electronic file.

Name of the person who scanned archival resource.

**Comments:** Develop and maintain a project-specific list of standardized names or use resources like ORCID or FOAF for registries or dictionaries of consistent and unique names.

### Scan Creator Status
**Data Type:** List | Label: None - not displayed

**Definition:** Information concerning whether the identification of a known person may appear in a publicly accessible format.

This fixed ARCS controlled vocabulary cannot be changed.

The purpose of this field it to "protect" information about volunteers including students who do not want name published.

**Comments:** ARCS choices:

Public = Display name on website 

Private = Do not display name

[Click here for full list of Isthmia terms.](https://docs.google.com/spreadsheets/d/1VdOipeBvhOLRHo69wfv-vMAhpDqRbDEsdOyqmxpOm8Y/edit#gid=1898732664)

### Orphan
**Data Type:** List [not DC] | Label: None - not displayed

**Definition:** Indicate that the Pages record is not associated or linked to the appropriate Resource record.

This fixed ARCS controlled vocabulary cannot be changed.

**Comments:** ARCS choices:

TRUE=Not Associated to Resource record

FALSE=Associated to appropriate Resource record
