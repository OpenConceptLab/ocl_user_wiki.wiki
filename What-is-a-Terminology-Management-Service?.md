In the health and informatics space, management and adoption of evolving standards-based data dictionaries is complex and requires significant expertise.
 
![TMS icon](http://i.imgur.com/xoJJPHy.png)


A **Terminology Management Service** (TMS) is an open-source software solution that exists to support health administrators in the most common data dictionary management activities. It  reduces ambiguity in data collection and reporting guidelines published by health authorities, simplifies, and encourages adoption of standards by stakeholders throughout the health system.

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

![Back icon](http://i.imgur.com/mrjpoWA.png) [[Home]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[[About OCL]]![Forward icon](http://i.imgur.com/XrOWTZL.jpg)