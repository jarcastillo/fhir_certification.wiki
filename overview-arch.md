# Apuntes principales

At its core, FHIR contains two primary components:

1. Resources - a collection of information models that define the data elements, constraints and relationships for the “business objects” most relevant to healthcare.
2. APIs – a collection of well-defined interfaces for interoperating between two applications. Although not required, the FHIR specification targets RESTful interfaces for API implementation. 

**FHIR resources and RESTful APIs represent the “Physical Models” and “Interface Implementations” within the Platform Specific Specifications layer of the Information Models and the Behavioral Models Viewpoints, respectively.**

## Architecture Frameworks and FHIR Alignment
 - TOGAF: FHIR addresses aspects of architecture views related to information model definition and data exchange [ver](https://www.opengroup.org/togaf)
 - ZachMan: FHIR fits within the What and the How dimensions of the Architect, Engineer and Technician Perspectives [ver](https://www.zachman.com/)
- SAIF: FHIR resources and RESTful APIs represent the “Physical Models” and “Interface Implementations” within the Platform Specific Specifications layer of the Information Models and the Behavioral Models Viewpoints, respectively [ver](http://www.hl7.org/implement/standards/product_brief.cfm?product_id=3)

## FHIR and Architectural Principles 
FHIR’s primary purpose is to address interoperability with well-structured, expressive data models and simple, efficient data exchange mechanisms. In addition, FHIR aligns to the following architectural principles: