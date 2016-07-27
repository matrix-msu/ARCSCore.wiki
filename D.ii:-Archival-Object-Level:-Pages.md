Technical and organizational information about a **single scanned page** of the digitized archival document.

_PAGES dcterm:isPartOf RESOURCE_

[Link to the versioned cvs page for this metadata level](https://github.com/matrix-msu/ARCSCore/blob/master/ARCS_5_PagesSchema.csv)

##Resource Associator
**Data Type:** Associator

**Definition:** KORA identifier for the Resource record that this Pages record is part of.

**Comments:** This Pages record contains a digital file and technical metadata for 1 scanned page of the referenced Resource.

##Resource Identifier
**Data Type:** Text

**Definition:** Unique identifier given to the original archival resource that has been scanned. This is the same as RESOURCE.Resource Identifier.

**Comments:** Use this field to create a direct reference to appropriate Archival Object Level RESOURCE record.

For Isthmia: resource dependent code that uniquely identifies a an artifact or archival document.

##Format
**Data Type:** List [dcterms:format]

**Definition:** Digital or electronic format of the access or distribution file of the resource.

**Comments:** Use Internet Media Types [MIME].

Choice: jpeg...

[Click here for full list of Isthmia terms.](https://docs.google.com/spreadsheets/d/1VdOipeBvhOLRHo69wfv-vMAhpDqRbDEsdOyqmxpOm8Y/edit#gid=1898732664)

##Type
**Data Type:** List [dcterms:type]

**Definition:** Broad term describing the nature or genre of digital file.

**Comments:** Controlled vocabulary DCMI Type Vocabulary (DCMITYPE)

Choices:

StillImage = Static visual representation other than text (used for drawings, plans, maps)

Text = Consisting primary of words for reading

[Click here for full list of Isthmia terms.](https://docs.google.com/spreadsheets/d/1VdOipeBvhOLRHo69wfv-vMAhpDqRbDEsdOyqmxpOm8Y/edit#gid=1898732664)

##Page Identifier
**Data Type:** Text [dcterms:identifier]

**Definition:** Unique numeric or alphanumeric identification.

**Comments:** Alpha/numeric character string of file name for page including file extension.

##Scan Number
**Data Type:** Text

**Definition:** Number indicating the scan sequence for a resource.

**Comments:** Begin sequence with 1, for the first scan of resource, followed by 2, 3, and 4... for subsequent scans.

Scan Number is used to display image files associated to the original Archival Object RESOURCE in the correct order on the website. Scan Number does not record the actual page number of a book, for example.

##Image Upload
**Data Type:** File

**Definition:** Upload jpeg image file of scanned archival document.

##Scan Specifications
**Data Type:** Text

**Definition:** Description of the dimensions, resolution, type of digitization and any other information pertinent to the creation of the electronic file.

**Comments:** Data types and formats:

Bit-depth (e.g., 8-bit, 16-bit, 24-bit, etc.);

color mode (e.g., RGB, CMYK, or grayscale);

resolution (pixels per inch.)

For example:

_24 bit RGB mode - 400 PPI_ or _8-bit grayscale mode - 400 PPI_

##Scan Equipment
**Data Type:** Text

**Definition:** Name or other unique identifier of the device used to create an electronic file.

**Comments:** Data types and formats: Scanner or digital camera brand, name, and model number; software name and version.

##Scan Date
**Data Type:** Date [dcterms:created]

**Definition:** Production date of the electronic file, expressed in yyyy/mm/dd format.

##Scan Creator
**Data Type:** Date [dcterms:creator]

**Definition:** Name or other unique identification of a known person responsible for the creation of the electronic file.

**Comments:** Develop and maintain a project-specific list of standardized name or use resources like ORCID or FOAF for registries or dictionaries of consistent and unique names.

##Scan Creator Status
**Data Type:** List

**Definition:** Information concerning whether the identification of a known person may appear in a publicly accessible format.

**Comments:** The purpose of this field it to "protect" information about volunteers including students who do not want name published.

Public = Display name on website 

Private = Do not display name

[Click here for full list of Isthmia terms.](https://docs.google.com/spreadsheets/d/1VdOipeBvhOLRHo69wfv-vMAhpDqRbDEsdOyqmxpOm8Y/edit#gid=1898732664)

##Rights
**Data Type:** Multi-list [dcterms:rights]

**Definition:** Information about rights management; may include copyright and other intellectual property statements required for use regarding the resource and/or its associated electronic file.

**Comments:** For Isthmia, use the following CC license: Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)

##Orphan
**Data Type:** List [not DC]

**Definition:** Used during batch upload of image files to indicate that the Pages record is not associated or linked to the appropriate Resource record.

**Comments:** TRUE=Not Associated to Resource record

FALSE=Associated to appropriate Resource record
