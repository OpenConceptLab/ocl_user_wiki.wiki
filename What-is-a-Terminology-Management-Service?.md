###Overview
Data dictionaries are important tools in improving the value and interoperability of data. A data dictionary achieves this by providing standard definitions for data that is collected, analyzed, or reported. However, organizations often struggle to maintain and adopt data dictionaries, which limits their value.

A terminology management service (TMS) is software designed specifically to support organizations in the ongoing management and adoption of data dictionaries, increasing the value and interoperability of their data. A TMS does this in three ways:

1. Serves as an authoritative source of data and indicator definitions
2. Facilitates common data dictionary management activities, such as collaborative data dictionary development and publication, search, versioning, mapping to international standards, and subsetting
3. Supports distribution, through web and mobile interfaces, downloads and exports, and an API for interfacing directly with other information systems.

In health systems, the challenge of effectively and efficiently using patient data is enormous, especially given the large number of data sources, data consumers, and data standards. The following diagram depicts how a Ministry of Health might use a terminology management service to host its national health data dictionary to provide data standards to health workers and to other health information systems.

![TMS icon](http://i.imgur.com/xoJJPHy.png)

In addition to hosting data dictionaries, a TMS serves as 

###OpenHIE

OpenHIE is a community of practice to support implementers in 
Dedicated to improve the health of the underserved through open and collaborative, development and support of country driven, large scale health information sharing architectures.

 reduces ambiguity in data collection and reporting guidelines published by health authorities, simplifies, and encourages adoption of standards by stakeholders throughout the health system.

The ongoing management and use of evolving data dictionaries is complex and requires significant expertise.





A TMS is a foundational component of a national health enterprise architecture and can support a broad range of use cases for digital health information exchange, including data dictionary development, maintenance, publication, and use.

Typical functions of a TMS include: 

* Code System Query: _Is SNOMED CT available?_
* Concept/Code Validation: _Is Code ‘123456789’ in SNOMED CT?_
* Code Translation: _What is the LOINC code for clinic A’s ‘CBC’ code?_
* Value Set (Subset) Query: _Is the Maternal Health Value Set available?_
* Value Set Resolution: _Return the contents of Maternal Health Value Set._

**Example:**
>One ambulatory clinic might refer to a lab test as a “white count”. A hospital, however, might call the same test a “WBC”. For a computer to report and analyze these tests accurately, both synonyms may be resolved to a shared code in the Columbia International eHealth Laboratory Interface Dictionary, CIEL:678 "White Blood Cells". The Terminology Service knows that CIEL:678 is mapped to the industry standard LOINC:6690-2 "Leukocytes [#/volume] in Blood
by Automated count” and can report the data in multiple formats.


####_Open Concept Lab (OCL) is an example of a Terminology Management Service designed to support collaborative management, use, and distribution of data dictionaries._


#### To do:
* Add link to OpenHIE TS Implementers Guide


***

![Back icon](http://i.imgur.com/mrjpoWA.png?2) [[Home]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[[About OCL]]![Forward icon](http://i.imgur.com/XrOWTZL.jpg?2)